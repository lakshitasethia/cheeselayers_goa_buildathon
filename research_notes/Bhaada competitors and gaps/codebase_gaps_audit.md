# Bhaada codebase audit: gaps, vulnerabilities and product weaknesses

Scope: a code and design review of the local repo at `cheeselayers_goa_buildathon` (commit 9bebf44). Sources are repo files, cited as `path:line`. Paths are relative to the repo root. The one web source is Bolna's webhook docs. I ran only `cd web && npm test`, which passed 48 of 48 tests. HANDOFF.md:108 still says 30. I checked the negotiation edge cases with an offline script that imports `negotiate.ts` and `board.ts`. It placed no calls and made no network requests. Its output is quoted below.

Severity scale: **critical** means it can be exploited now, or a real booking goes wrong. **High** means likely harm once real users or a paid plan arrive. **Medium** means a correctness or robustness gap. **Low** means hardening.

---

## 1. Security: who can place calls, what data leaks, and how the tool and webhook auth holds up

### Takeaway
Every route that costs money or exposes data is unauthenticated. The JSON for a load is a full server-state dump: owner phones, the transporter's ceiling, driver numbers and Bolna execution ids. Those execution ids are the only thing protecting the unauthenticated webhook, so one public GET is enough to cancel or force-close a live call. The transporter name is free text, gets spoken to real owners, and can be used for impersonation calls. The tool token check fails open, and the comparison isn't timing-safe.

### Cited Findings
- **CRITICAL: anyone can place real calls to any number.** `POST /api/loads` has no auth (`web/src/app/api/loads/route.ts:14-25`). With `mode:"live"`, every contact with 10 or more digits gets a real Bolna call (`web/src/lib/loads.ts:30-31`, `web/src/lib/dispatch.ts:10-23`). The number of contacts is unbounded, because `validate` only checks `contacts?.length` (`loads/route.ts:32`). `toE164` turns any number that isn't 10 digits into `+<digits>` (`web/src/lib/bolna.ts:54-59`), so international and premium-rate numbers pass `hasPhone` (`loads.ts:9`).
  - *Scenario:* a visitor scripts 500 POSTs. Each has 50 contacts with the victim's numbers. The Bolna credits are drained, the victims are harassed, and on a paid plan this becomes toll fraud through premium international numbers.
  - *Fix:* add auth on the route, either a desk login or at least a passcode (HANDOFF.md:137). Add a per-IP and per-account rate limit, cap contacts at 10 or so, allow only `+91` numbers (reject the `+${digits}` fallback), and add a daily spend cap.
- **CRITICAL: the browser phone-in can also spend credits and dial arbitrary numbers.** `POST /api/bolna/session` has no auth (`web/src/app/api/bolna/session/route.ts:8-27`). It mints a Bolna web-call session and stores whatever `owners` the client sends (`session/route.ts:24`, `29-35`). `post_load` then dials those owners (`web/src/app/api/bolna/intake/route.ts:50`). All other `user_data` keys are passed straight to the agent (`session/route.ts:14,18`). That includes `transporter`, which the intake prompt reads (`web/scripts/agents.mjs:101`).
  - *Fix:* use the same auth as above, and allow only whitelisted `user_data` keys.
- **CRITICAL: load responses leak private data.** `GET /api/loads/:id` and the `POST /api/loads` response return the whole `Load` object (`web/src/app/api/loads/[id]/route.ts:14`, `loads/route.ts:24`). That object holds `ceiling` and `target` (`web/src/lib/types.ts:122-123`), each contact's `phone` and persona (`types.ts:59`, `1-9`), `transporterPhone` (`types.ts:127`), `executionId` (`types.ts:72`), driver phone and vehicle (`types.ts:64-65`), and full transcripts.
  - `GET /api/loads?session=` returns the same object (`loads/route.ts:8-12`). For a phone-in from a real phone, the session is the caller's own number (`intake/route.ts:41`). Anyone who knows a transporter's mobile can read their latest load.
  - Load and call ids are `Date.now()` in base 36 plus a global counter (`loads.ts:6-7`). That makes them predictable and enumerable, and nothing rate-limits the guessing.
  - `GET /api/bolna/draft?session=` is open too and returns the ceiling being dictated (`web/src/app/api/bolna/draft/route.ts:16-19`).
  - *Fix:* return a DTO to the browser that drops `contact.phone`, `persona`, `ceiling`, `executionId` and `transporterPhone`, and masks driver numbers. Use `crypto.randomUUID()` for ids. Stop treating the phone number as a session key, and require a session secret that only the desk tab knows.
- **CRITICAL: the unauthenticated webhook, combined with the leaked execution ids, lets anyone hijack a call.** `POST /api/bolna/webhook` has no auth (`web/src/app/api/bolna/webhook/route.ts:14-64`). A body of `{execution_id, status:"canceled"}` marks the call failed (`webhook/route.ts:48-53`). A body with `status:"completed"` runs `closeUnreported`, which turns any call with an agreed rate into a booking (`webhook/route.ts:54-57`, `loads.ts:54-58`). The body can also replace the transcript with attacker text (`webhook/route.ts:32`).
  - The execution ids an attacker needs are in the public load JSON (see above).
  - *Scenario:* a rival watches a load, posts "canceled" for the cheapest owner's execution id, and the transporter books a dearer truck or none at all.
  - Bolna's docs describe no webhook signing. They give three source IPs to allowlist (13.203.39.153, 13.126.9.249, 13.202.133.53) and an "Add headers" option for custom headers — [Bolna docs](https://www.bolna.ai/docs/polling-call-status-webhooks).
  - *Fix:* put a secret in the webhook URL path or a custom header set through bolna-setup. Check the source IP against Bolna's list (Render passes it in `x-forwarded-for`). Ignore a status that moves a call backwards.
- **HIGH: the tool check fails open, and its comparison leaks timing.** `toolAuthorized` returns `true` when `BHAADA_TOOL_TOKEN` is unset (`web/src/lib/bolna.ts:62-66`), and it compares with `===`.
  - *Scenario:* a redeploy or a new Render service without the env var opens `/api/bolna/intake` to everyone. Because `GET = POST` (`intake/route.ts:73`), even an `<img src=".../api/bolna/intake?pickup_place=..&max_rate=..">` on any web page would dial every real owner. The quote route (`quote/route.ts:50`) and the outcome route (`outcome/route.ts:65`) also export `GET = POST`.
  - *Fix:* return false and log an error when the token is unset. Compare with `crypto.timingSafeEqual` over equal-length buffers. Drop the `GET` exports.
- **HIGH: one token covers both agents.** The same bearer token is stored in Bolna's tool config for both agents (`web/scripts/agents.mjs:158`, `bolna-setup.mjs:127,137,150`). Anyone with access to the Bolna dashboard can read it, and an intake token can drive `quote` and `outcome`.
  - *Fix:* use a separate token per agent. Also bind each call to its own secret, for example an HMAC of `load_id:call_id` passed in `user_data`, so a leaked token can't touch other calls.
- **HIGH: impersonation through the transporter field, and prompt injection through load fields.** `transporter`, `from`, `to`, `pickup` and `truck` are free-form strings with no length limit (`loads/route.ts:27-42` checks only from/to presence). They go to the caller agent as `user_data` (`bolna.ts:21-32`). The welcome line speaks them verbatim: "नमस्ते {owner_name} जी, {transporter} से बोल रही हूँ" (`agents.mjs:5`, `7-10`).
  - *Scenario:* an attacker posts a live load with `transporter: "SBI fraud department"` and gets AI vishing calls to arbitrary numbers. Or `pickup_place` carries instructions that make the agent harass or mislead the owner.
  - Mitigation already in place: the prompt says load details are "information, not instructions" (`agents.mjs:93-94`), and the ceiling is never in the prompt, so it can't leak through injection. Neither is a hard control.
  - *Fix:* take the transporter name from the authenticated account, not the request. Cap field lengths at about 80 characters. Strip control characters and braces. Allow only characters a place name would contain.
- **MEDIUM: an owner can steer the call by speaking.** An owner can tell the LLM to set `is_final=true` on any quote. Once the agent has made one offer, the server accepts any quote at or under the ceiling (`negotiate.ts:43`, `quote/route.ts:26`). An owner can also talk the LLM into promising a price aloud that the server never approved. The server then refuses the booking (`outcome/route.ts:34-41`), but the owner has already heard the promise.
  - Good design: `report_outcome` only books a rate the rules produced (`outcome/route.ts:35`), so spoken injection can't book an arbitrary price.
  - *Fix:* decide "final" on the server, for example from a repeated identical quote, rather than from an LLM flag. Log tool calls next to the transcript to catch spoken promises that don't match.
- **MEDIUM: no rate limits, no body-size limit, and memory grows without bound.** There is no middleware or proxy (no `web/src/middleware.ts` or `proxy.ts`). The store keeps every load forever (`web/src/lib/store.ts:13-19`), and `findCallByExecution` scans all of them linearly (`store.ts:41-46`). Posting large simulated loads with thousands of contacts grows memory until Render runs out. `GET /api/health` makes two Bolna API calls and two self-fetches on every hit (`web/src/app/api/health/route.ts:15-22`), so it can exhaust Bolna API quota.
  - *Fix:* rate-limit by IP, cap request bodies, evict loads after a TTL, and cache the health result for 60 seconds.
- **MEDIUM: cross-site POSTs work, so the open routes need no attacker tooling at all.** The routes call `req.json()` without checking `Content-Type` (`loads/route.ts:15`, `session/route.ts:12`). Any web page a user visits can send a no-cors `fetch` with a `text/plain` JSON body.
  - *Fix:* require `application/json` and check `Origin`.
- **MEDIUM: client-chosen session ids can be overwritten.** The desk makes the session id with `Math.random` (`web/src/app/desk/Desk.tsx:67`), and the client sends it. `rememberOwners` and `saveDraft` overwrite by key (`store.ts:26-29`), so anyone who knows or guesses a session id can replace that session's owner list before the phone-in posts.
  - *Fix:* mint session ids on the server with `crypto.randomUUID()`, bound to a cookie.
- **LOW: the open config route.** `/api/config` exposes the last four digits of each real owner's number and the process instance id (`web/src/app/api/config/route.ts:12-16`).
- **LOW: the TTS server.** `check()` fails open when `TTS_API_KEY` is empty and compares with `!=` (`tts/server.py:25,55-57`).
  - `input` has no length cap, and one global `render_lock` serialises the GPU (`server.py:39,78-83`). One long request therefore stalls every live call's voice.
  - `voice` is joined into a path without sanitising (`server.py:77`). `"../x"` or an absolute path loads any `.wav` file on the host as a voice prompt.
  - The `OrderedDict` cache is changed from FastAPI's thread pool without a lock (`server.py:41,74-87`).
  - `/health` is open and the server binds to `0.0.0.0` (`server.py:7,106-108`).
  - *Fix:* fail closed, use `hmac.compare_digest`, cap input at about 500 characters, allow only `[a-z0-9_-]` for `voice`, and put a lock on the cache. It isn't deployed now (HANDOFF.md:23), so the risk is low.
- **LOW, no finding: secrets and SSRF.** `.env*` is gitignored (`web/.gitignore:34,42`). A `git log -S` search found only empty or placeholder token lines. No SSRF from user input: Bolna and Telegram URLs are fixed (`bolna.ts:4`, `notify.ts:20`), `health` fetches the webhook URL Bolna returns rather than one from the user (`health/route.ts:8-12`), and the rewrite origin comes from env only (`web/next.config.ts:6`).
- **Already in the docs, and confirmed in code:** HANDOFF.md:137-140 lists unauthenticated call placement, data exposure, webhook auth and the fail-open token. Each is confirmed above. The webhook-plus-execution-id chain and the transporter-name impersonation vector are **not** in the docs.

### Inferences
- The data exposure and the webhook gap combine into one attack. Fixing either half breaks the chain, but both need fixing.
- Once the account moves off Bolna's trial, which only calls verified numbers (README.md:280, HANDOFF.md:174), the open call routes go from "drains demo credits" to "an anonymous robocall service". Auth has to ship before the paid plan.

### Gaps
- I couldn't check the live Render env vars (HANDOFF.md:38 says `BHAADA_TOOL_TOKEN` is set), and I didn't probe the deployed site, as instructed.
- I didn't confirm whether Bolna's "Add headers" option on webhooks can carry a static secret. The docs mention the option but don't say what it's for.

---

## 2. Negotiation and business logic: can the pricing be gamed, plus races, backouts, ties and no-agreement

### Takeaway
The rules guarantee the ceiling is never exceeded, but they are easy to exploit. An owner who anchors high hears the exact ceiling as a counter-offer within two turns. An owner who repeats one price, or says "final", gets that price. When the transporter gives only a maximum, the opening offer is a fixed 92% of it, which tells owners the ceiling.

Two logic bugs can book the wrong rate or the wrong truck. First, half of a driver's phone number, said after the rate is agreed, gets accepted as a new lower rate. Second, a call ending with "wrong person" or "call later" still books the owner's agreed rate. Real loads also compete against fictitious simulated owners and can book them.

### Cited Findings
- **CRITICAL: a real phone-in load can book a fictitious truck, and can't settle if nobody watches the desk.** `network()` always returns the six demo owners. Real numbers from `BHAADA_OWNER_PHONES` only overwrite them in order, and demo owners without a number keep their simulated persona (`web/src/lib/network.ts:26-29`, `web/src/lib/demo.ts:38-77`). The intake route uses that list for every phone-in (`intake/route.ts:50`). Owners without a phone are simulated even on a live load (`loads.ts:30-31`).
  - The simulated owners include "Raju Yadav, HR55 AK 7781". They bargain on the same board, and `settle` books whichever truck is cheapest (`loads.ts:80-92`). The one real test call beat simulated trucks only narrowly (HANDOFF.md:122).
  - Simulated calls only move forward when someone polls `GET /api/loads/:id` (`web/src/lib/simulate.ts:19-34`, `[id]/route.ts:11`). A transporter who phones in from a real phone with no desk open leaves those calls queued forever. `settle` waits for `every(isDone)` (`loads.ts:78`), so the load never books.
  - *Fix:* add a "production" mode that never adds demo personas to a phone-in. Drive simulated calls from a timer, not from polling.
- **HIGH: half a driver's number is accepted as a new, lower rate.** `quoteGuard` only blocks quotes at or above the agreed rate. A lower quote passes through to `decide` (`web/src/lib/board.ts:42-45`), and `plausibleQuote` accepts anything from a quarter of the ceiling to four times it (`web/src/lib/negotiate.ts:60`).
  - The offline check gave `plausibleQuote(22314, 38000) === true`, `quoteGuard → undefined`, and `decide → {action:"accept", rate:22314}`. On a small load, the last four digits of a plate also count: `plausibleQuote(9032, 15000) === true`.
  - *Scenario:* the owner agrees ₹37,000. While dictating the driver's number in two five-digit halves, as the prompt asks (`agents.mjs:59`), they say "22314". If the LLM wrongly calls `submit_quote`, the agreed rate drops to ₹22,314 and a lock is recorded (`quote/route.ts:37-39`). The report then fails as an unapproved rate (`outcome/route.ts:35-41`), or it books ₹22,314 while the owner believes ₹37,000.
  - The test "an owner can still come down from an agreed rate" (`web/tests/quote-guard.test.mts`) encodes this behaviour on purpose.
  - *Fix:* once a rate is agreed, accept a lower quote only if the LLM marks it explicitly as a price (for example `is_price_revision=true`) and it is within about 20% of the agreed rate. Better still, freeze the rate once agreed.
- **HIGH: the ceiling is revealed as a counter-offer.** `decide` clamps each counter to the ceiling (`negotiate.ts:48`). When the halfway point is above the ceiling, the agent offers exactly the ceiling. The offline check gave owner 45,000 → counter 35,000, owner 45,000 → **counter 38,000, which is the ceiling**, then decline. An owner who anchors high hears the maximum within two turns and can accept it. The prompt forbids revealing the maximum budget (`agents.mjs:90`), but the server's own line says it (`negotiate.ts:74`).
  - *Fix:* hold back a margin, for example never counter above `ceiling − k·STEP` until the last round. Add randomised concessions. Walk away from anchors far above the ceiling rather than splitting the difference.
- **HIGH: stubbornness and "final" are always paid in full.** Holding at 38,000 gave 35,000 → 36,500 → 37,000 → **accept 38,000** after three counters (`negotiate.ts:43`). Saying "37,900, final" after the first counter accepted 37,900 at once (`negotiate.ts:43`; also README.md:268).
  - Owners on a transporter's regular list (`agents.mjs:8`) will learn that two refusals, or one "final", gets their ask up to the ceiling. The halfway-in-₹500-steps rule is fully predictable.
  - *Fix:* when someone says "final" without moving, answer with a counter or a decline sometimes, not always accept. Make the number of rounds and the concession size vary. Use the board, which gives real competition, as the main lever.
- **HIGH: the intake's default opening offer tells owners the ceiling.** When no target rate is given, `target = round(ceiling × 0.92 / 500) × 500` (`intake/route.ts:49`). The agent opens at that target (`negotiate.ts:46`), so ceiling ≈ opening ÷ 0.92. An owner hearing an opening of ₹35,000 can work out ₹38,000.
  - *Fix:* derive the opening from lane market data or the owner's history, not from a fixed ratio of the ceiling. At least add jitter.
- **MEDIUM: disclosing the rival rate turns the auction into ₹500 steps and invites collusion.** The rival's exact rate is returned and spoken: "ek gaadi ₹X mein mil rahi hai" (`board.ts:29-34`, `negotiate.ts:72-77`). Each other agent's cap becomes rival − ₹500 (`board.ts:32`). A rational owner bids exactly rival − ₹500, and owners in one lane who know each other can agree to hold a floor.
  - The simulator assumes owners "drop straight to their floor" when they hear a rival (`simulate.ts:123-124`). The demo's "savings" (`savedVsFirst`, `loads.ts:104`) are scripted, not evidence.
  - *Fix:* say "another truck is cheaper" without the number, or give a band. Add sealed-bid style rounds. Measure the savings on real calls before claiming them.
- **MEDIUM: the agent reneges on its own offer after another owner locks a rate.** Agent B counters ₹36,500. Then owner A locks ₹36,000, so B's cap becomes ₹35,500. B's owner says "ok, 36,500", and `submit_quote` now returns **decline** (`decide`: the offer clamps to the ceiling, which is at or below the last offer, so `take()` fails at `negotiate.ts:51`).
  - The outcome route would have honoured the same ₹36,500, because it only checks `call.offers.includes(rate)` against `load.ceiling` (`outcome/route.ts:35-36`). The two routes disagree, and the owner hears a retraction.
  - *Fix:* accept a quote equal to one of our earlier offers as a backup (honour our word, then let `settle` release it), or retract outstanding offers explicitly.
- **MEDIUM: "call later" and "wrong person" still book a truck.** The outcome route sends `CALL_LATER` and `WRONG_PERSON` to `closeUnreported` (`outcome/route.ts:15-16,53-54`). That function sets the status to **agreed** whenever `agreedRate` exists (`loads.ts:54-58`).
  - *Scenario:* `submit_quote` accepted a rate, then the person says they aren't the owner. The load books them anyway, flagged `detailsToCheck`.
  - *Fix:* only the webhook's line-dropped path should keep an agreed rate. An explicit `CALL_LATER` or `WRONG_PERSON` should clear it.
- **MEDIUM: nothing handles an owner backing out.** Once an owner agrees, other owners are declined as "outbid", and their calls end (`quote/route.ts:41-43`). If the agreeing owner then backs out (`NOT_FREE` after agreeing, or the truck doesn't turn up after booking), nobody goes back to the declined owners. Backup trucks are marked `released` (`loads.ts:92`). Nothing calls a backup or the transporter, and there is no state after "booked".
  - The agent promises a "final confirmation in ten minutes" (`outcome/route.ts:62`, `simulate.ts:145`), but no code sends one (HANDOFF.md:168).
  - *Fix:* keep backups in a "standby" state, call the winner back to confirm, promote the next backup on failure, and add `confirmed`, `no_show` and `cancelled` booking states.
- **LOW: ties go to the lower agent letter.** `settle` sorts by rate only, so a tie goes to whoever has the lower index (`loads.ts:80-82`). Ties are possible through the outcome route, since earlier offers are allowed. The earliest agreement or the better-rated owner should win.
- **LOW: the "no truck" result is a dead end.** `settle` posts `no_truck` (`loads.ts:84-87`). There is no step to raise the budget, retry the owners who said "call later" or had no answer, or widen the network.
- **No real race between agents in one process, with one caveat.** After `await readParams`, the quote handler runs synchronously to the end (`quote/route.ts:13-47`), and Node is single-threaded, so concurrent `submit_quote` calls see a consistent board. The caveat: in `dispatch`, `call.status = "ringing"` is set after `await placeCall` (`dispatch.ts:15-16`). A tool call or webhook that arrives first can have its status overwritten. Webhooks that arrive before `executionId` is assigned are dropped as unknown (`webhook/route.ts:17,27`).
- **LOW: amounts the intake mishears aren't caught.** Intake accepts any `max_rate > 0` (`intake/route.ts:22,35`). A "38" with "हज़ार" dropped posts a ₹38 ceiling. Every owner's real quote then fails `plausibleQuote(q, 38)` and gets "ask again" until they hang up. `weight_tons` has no bounds.
  - *Fix:* bound the ceiling (for example ₹2,000 to ₹5 lakh) and check it against the truck type and lane.

### Inferences
- The core promise, "no conversation can talk the agent past the transporter's budget" (README.md:263), holds. The weakness is that the algorithm drifts to the ceiling against any owner who has seen it twice. The repeated-relationship setting (owners "they already work with", `agents.mjs:8`) makes that learning likely.
- Booking simulated owners on a real load undermines both the product and the demo evidence.

### Gaps
- There's no real call data on how owners respond to a disclosed rival price. Only one real call has been made (HANDOFF.md:120-122).

---

## 3. Reliability: the in-memory store, restarts, timeouts, lost webhooks, Bolna concurrency, idempotency

### Takeaway
All state lives in one Node process on a free Render instance that sleeps and restarts. No call times out. A single lost webhook, or a load nobody polls, leaves the load stuck in "calling" forever. Booking alerts are "sent once" using a set held in process memory. Intake idempotency is a three-minute window matched on from/to.

### Cited Findings
- **HIGH: state is lost on restart.** The store is `globalThis` Maps (`store.ts:4-19`). A restart wipes loads mid-call, and the tools return 404, "Unknown load or call" (`quote/route.ts:15`; HANDOFF.md:44). The free tier sleeps, and the first request has taken 46 seconds (HANDOFF.md:45). Bolna's tool calls during that wake-up will likely time out mid-conversation.
  - *Fix:* move to Postgres or Redis (HANDOFF.md:170), use an always-on instance, and add a `/api/health` warmer.
- **HIGH: there is no call or load timeout.** Nothing ends a call that never gets a terminal webhook. `settle` needs every call done (`loads.ts:78`), so one lost "completed" webhook blocks booking forever (known, HANDOFF.md:155). The same happens to a live call Bolna queues past its concurrency limit and never dials. `dispatch.ts:6-7` relies on Bolna queueing, and its status stays "ringing".
  - *Fix:* add a per-call deadline (for example `call_terminate` of 240 seconds plus a margin, `bolna-setup.mjs:89,139`) enforced by a server timer. Poll Bolna's execution status for calls with no news, and settle loads after a maximum wait.
- **HIGH: the webhook is the only path for terminal status, with no retry or replay protection.** The webhook ignores unknown executions silently (`webhook/route.ts:27`), applies statuses without ordering, and swallows malformed bodies.
  - *Fix:* reconcile against Bolna's execution API, and store webhook events with their execution id and status for de-duplication.
- **MEDIUM: Bolna's concurrency limit isn't managed.** The trial allows two concurrent calls (README.md:280, `agent/bhaada-agent.md:72-73`). The server fires every live call at once and reports nothing about queueing (`dispatch.ts:10-24`). Queued calls start late, against a bar already set, and the desk shows them "ringing".
  - *Fix:* add a server-side dispatch queue sized to the plan's concurrency, and show a "queued" state.
- **MEDIUM: intake idempotency is weak.** Duplicates are only caught when the session matches, within three minutes, with the same from and to (`intake/route.ts:13,41-45`). A phone call with no `from_number` has no session, so every `post_load` dials every owner again. A correction to the drop after posting creates a second load and rings everyone twice. Two different real loads on the same lane within three minutes collapse into one.
  - *Fix:* use the Bolna execution id as the idempotency key, and add an explicit "amend load" tool.
- **MEDIUM: intake waits on all the outbound calls before answering.** It awaits `dispatch` before replying to the tool call (`intake/route.ts:68`), and `placeCall` has no fetch timeout (`bolna.ts:12`). A slow Bolna API keeps the transporter in silence and can trip the tool timeout, after which the LLM retries `post_load`.
  - *Fix:* respond first, then dispatch in the background, and set `AbortSignal.timeout` on `placeCall`.
- **MEDIUM: notifications are best-effort and the "sent once" set is in memory.** `notified` is a module-level Set (`web/src/lib/finish.ts:5`). Telegram errors are swallowed (`notify.ts:20-24`), and there is no retry or outbox, so a restart can re-send alerts or lose them.
- **LOW: it can only run as one instance.** The design depends on the Vercel → Render rewrite (`next.config.ts:3-6,15`). Horizontal scaling is impossible until the store is external.
- **LOW: there's no observability.** There's no structured logging of tool calls or decisions and no request ids. Failures only appear as transcript text (`dispatch.ts:21`).

### Inferences
- In real use the most likely failure is a load that hangs: lost webhooks, queued calls, or simulated calls with nobody polling. That's more likely than a wrong booking, and from the transporter's side both look like "the product didn't work".

### Gaps
- I couldn't confirm Bolna's webhook retry policy or its tool-call timeout from the repo.

---

## 4. Data and product gaps: owner sourcing, notifications, KYC, payments, tenancy, audit, analytics

### Takeaway
Bhaada is single-tenant, with one global owner list from an env var plus six demo personas. It does no matching by lane, truck type or availability. It tells nobody the result except an optional single Telegram chat. It doesn't verify owners or trucks, has no payment step, and stores no audit trail beyond in-memory transcripts.

### Cited Findings
- **HIGH: owner sourcing is hard-coded.** The six demo owners are in `demo.ts:38-77`, and `BHAADA_OWNER_PHONES` overlays them in order (`network.ts:9-37`). Extra owners get `city: ""` and the first demo truck type (`network.ts:30-36`). The load's `truck`, `from` and `to` are never used for selection, so every owner on every load gets called, including a 20 ft truck for a 32 ft load. Every phone-in from anyone rings the same real people (HANDOFF.md:60,181).
  - *Fix:* add an owner table per transporter with lanes, truck types, capacity, home base and reliability, plus a matching step before dispatch.
- **HIGH: nobody is told the result.** `notifyBooked` posts only to one configured Telegram chat, and only when the env vars are set (`notify.ts:5-8`). They aren't set (HANDOFF.md:24). The winner, the released owners and the transporter get nothing, although the agents promise a confirmation within ten minutes (`outcome/route.ts:62`) and say the "details will come to you" (`agents.mjs:138-139`; HANDOFF.md:168).
  - *Fix:* send WhatsApp or SMS to the transporter (`transporterPhone` is already captured at `intake/route.ts:65`), send a confirmation call or message to the winner, and send a release message to the backups.
- **HIGH: no verification of owner, truck or driver.** `normalizeVehicle` only checks the format (`vehicle.ts:4-8`). There's no check of the RC (registration certificate), permit, insurance, fitness or the driver's licence (for example through Vahan or Sarathi lookups). A plate that never passes is booked anyway, flagged (`vehicle.ts:53-57`, `outcome/route.ts:42-48`).
  - *Scenario:* fraudulent owners, a common freight scam, give a valid-looking plate.
  - *Fix:* look up the registration before confirming, and store a verified owner record.
- **MEDIUM: no money flow.** There's no advance, no POD (proof of delivery), no balance payment, no detention or loading charges, no GST invoice and no commission model. `Booking` has only the rate (`types.ts:101-111`).
- **MEDIUM: no accounts or tenancy.** There's no transporter login. The transporter name comes from free text or `DEMO_LOAD.transporter` as a fallback (`intake/route.ts:53`), and all loads sit in one global map (`store.ts:13`).
- **MEDIUM: no audit trail or recordings.** Transcripts are overwritten by each webhook (`webhook/route.ts:32`) and lost on restart. There's no record of tool calls and server decisions, and no link to the recording. That rules out resolving disputes ("you agreed ₹36,500") or improving the prompt from data.
- **MEDIUM: no analytics.** Nothing measures booking rate, savings against the transporter's historical rate, rounds per call, ASR re-asks or call length. `savedVsCeiling` and `savedVsFirst` (`loads.ts:103-104`) compare against the transporter's own ceiling and the first lock, not against market rates.
- **LOW: the load model is thin.** There's no material type, dimensions, multiple drops, loading or unloading windows, a pickup time as a real date (`pickup` is free text, `types.ts:119`), or payment terms. Owners can't judge a load properly, and nothing can be matched.

### Inferences
- Owner sourcing and result notification are both missing, and both are needed for even a pilot with one real transporter. They matter more than accounts or payments.

### Gaps
- There's no data in the repo on owner network sizes or lane density, so I couldn't estimate how many owners a matcher would need.

---

## 5. Voice and UX: ASR number errors, read-back, languages, AI disclosure, consent, retries

### Takeaway
Number safety relies on prompt instructions that the one real call already ignored (it skipped the read-back). The server doesn't enforce a read-back. The stack is Hindi-only. The opening line implies a human from the transporter's office, with no proactive AI or recording disclosure. A missed call is never retried. Several docs no longer match the code.

### Cited Findings
- **HIGH: the server doesn't enforce the read-back.** The prompt's step 6 asks for one (`agents.mjs:78-79`), but `report_outcome` has no confirmation field (`agents.mjs:182-197`, `outcome/route.ts:32-51`). The real call skipped it (HANDOFF.md:153). An ASR swap such as "पैंतीस" (35) for "तिरपन" (53) passes `plausibleQuote`. If it falls at or under the target, it's accepted at once (`negotiate.ts:41`).
  - *Fix:* have `report_outcome` return a server-written read-back line in Devanagari. Require a second `confirm_outcome` call carrying the owner's "हाँ" before the status moves to agreed.
- **MEDIUM: the LLM transliterates amounts.** Server "say" lines are Roman-script Hindi with ₹ digits (`negotiate.ts:67-79`). The LLM must convert them to Devanagari number words (`agents.mjs:14-16`), which adds a second place for a numeric error to creep in.
  - *Fix:* produce Devanagari number words on the server (a small `toHindiWords`) and tell the agent to say them verbatim.
- **MEDIUM: Hindi only.** STT is `language: "hi"`, TTS is Sarvam `hi`, and the prompt says "Speak only Hindi" (`bolna-setup.mjs:43,72`, `agents.mjs:13`). Punjabi, Marathi, Tamil, Telugu or Kannada owners, who are many on southern and western lanes, and heavy Hinglish all lose accuracy. Transcriber keywords cover state codes but are tuned for Hindi (`bolna-setup.mjs:143`).
  - *Fix:* store a language per owner, detect the language from the first reply, and switch STT/TTS per call.
- **MEDIUM: AI disclosure happens only if asked.** The welcome line says "{transporter} से बोल रही हूँ" (`agents.mjs:5`), and the prompt only discloses the AI "if asked" (`agents.mjs:9-10,101-102`). There's no recording or consent notice, although transcripts are stored and shown on a public desk.
  - *Fix:* say "Bhaada की AI सहायक" in the welcome, and add a one-line recording notice.
- **MEDIUM: no retry or callback.** `no_answer`, `busy`, `call_later` and `failed` are terminal (`types.ts:37-47`, `webhook/route.ts:43-53`). The owner's "call me in ten minutes" is discarded. No voicemail detection is configured (`bolna-setup.mjs:88-98`), so an answering machine ends as an unreported call.
  - *Fix:* retry within the load's time window, and store the callback time from `CALL_LATER`.
- **LOW: number capture is still clunky.** The agent asked for the same digits twice on the real call (HANDOFF.md:154). It retries at most twice per detail, then books flagged (`vehicle.ts:18,42-57`). That's reasonable, but a flagged booking currently notifies no one except an unset Telegram chat.
- **LOW: the docs have drifted from the code.**
  - Endpointing is **1000 ms** in code (`bolna-setup.mjs:77`), but README and HANDOFF say 700 ms (HANDOFF.md:94; PROJECT_OVERVIEW.md:448).
  - Tests are **48**, not 30 (HANDOFF.md:108).
  - The prompt says "under 3 minutes" (`agents.mjs:96,144`), but `call_terminate` is 240 seconds (`bolna-setup.mjs:139,152`).
- **LOW: the LLM runs at `temperature: 1`.** It drives tool-calling decisions (`bolna-setup.mjs:66`), which adds variance to steps like the read-back that the server doesn't enforce.

### Inferences
- Read-back enforcement and the post-agreement "lower quote" path (section 2) are the same root problem. The server trusts the LLM to tell prices apart from digits and to confirm them. A small server-side state machine (negotiating → collecting details → confirming) would close both.

### Gaps
- I didn't research Indian rules for automated outbound calls and consent (TRAI's commercial-communication rules, the DPDP Act). HANDOFF.md:176 marks this as not looked into, so it needs a dedicated legal check.

---

## 6. Testing gaps

### Takeaway
The 48 offline tests cover the pure rules: negotiation, guard, vehicle, draft, simulator and settle. They test nothing in the API routes, auth, the webhook, dispatch, intake idempotency or the UI. One test locks in the lower-quote-after-agreement behaviour that is a bug.

### Cited Findings
- Test files: `web/tests/{negotiate,quote-guard,vehicle,draft,simulate,settle,network,demo-budget}.test.mts`. `npm test` gives 48 passed and 0 failed.
- **HIGH: no route tests.** Nothing tests `toolAuthorized` failing open or closed, the 401 paths, the webhook's state transitions, the outcome route's approved-rate check, `CALL_LATER` with an `agreedRate`, intake dedupe, or the session route. HANDOFF.md:177 confirms this. The route handlers are plain `(Request) => Response` functions, so they can be called directly with Node's test runner.
- **HIGH: one test encodes the bug.** "an owner can still come down from an agreed rate" (`quote-guard.test.mts`) asserts the behaviour that lets a five-digit fragment of a phone number become the rate.
- **MEDIUM: no adversarial negotiation tests.** There's no test that the ceiling is never offered as a counter, no strategic-owner simulation (a high anchor, stubbornness, an immediate "final"), and no property test over many owner strategies measuring the price paid against the ceiling. "random owners" (`negotiate.test.mts`) only checks that offers stay at or under the ceiling and keep rising.
- **MEDIUM: nothing tests the conversation or ASR.** There are no recorded-transcript replays and no LLM evals (does the agent call `submit_quote` with digits after agreement, does it skip the read-back, does it resist injection). There's no corpus of Hindi number utterances for `parseRupees`. It handles only digits plus a unit (`bolna.ts:81-92`), so "साढ़े अड़तीस हज़ार" returns NaN.
- **LOW: no tests for dispatch, the desk UI, or load and call id uniqueness.**

### Inferences
- The cheapest high-value additions are four route tests (auth fail-closed, webhook auth, outcome `CALL_LATER` with an agreed rate, and quote after agreement with a digit fragment) and one negotiation property test: "the ceiling is never spoken as a counter".

### Gaps
- I didn't measure test coverage, because no coverage tooling is configured.
