# Bhaada: Project Overview

> *Bhaada* (भाड़ा) = "freight charge". A Hindi voice-agent system that books trucks for Indian transporters. Built for the Bolna x Symphony Buildathon 2026.

## 1. What the project is

A transporter makes **one Hindi phone call** and states the load (pickup, drop, time, truck type, weight, max rate). Bhaada then **phones many truck owners in parallel**, bargains with each in Hindi, collects vehicle and driver details, and **books the cheapest truck that agreed**, releasing the rest.

It ships as:
- A **landing page** and a **booking desk** (`/desk`) showing live calls and a shared price board.
- Two **Bolna voice agents** (intake + caller).
- A **Next.js server** that holds all pricing logic, state and validation.
- A **simulator** so the full flow can be demoed without placing real calls.
- An optional **self-hosted TTS server** (Chatterbox), currently unused.

## 2. Problem being solved

- Indian trucking is ~15 lakh owners, mostly with 1–3 trucks, who work by phone and referral. Apps and load boards don't reach them.
- A transport agent covering a load spends **an hour phoning owners one at a time**, asking availability and haggling.
- The rate paid depends on **how many owners they had time to call**, not the best available market price.
- Existing voice-AI freight players (HappyRobot, Lanesurf, FleetWorks) are **US-only and English-only**. No Hindi freight voice agent was found (not verified as a universal claim).

Bhaada turns a sequential, hour-long, human phone job into a **parallel, few-minute, automated one**.

## 3. Tech stack

| Layer | Technology |
|---|---|
| Web app + API | Next.js 16 (App Router, route handlers), React 19, TypeScript |
| UI / motion | CSS Modules, GSAP, Lenis |
| Voice platform | Bolna (agents, call handling, `@bolna/web-call` browser SDK) |
| Agent LLM | OpenAI `gpt-5.4-mini` via Bolna |
| Speech-to-text | Sarvam `saaras:v4` (Hindi) |
| Text-to-speech | Sarvam `bulbul:v3` (voice Suhani); optional Chatterbox Multilingual (FastAPI, GPU) via Bolna Custom TTS |
| Telephony | Plivo via Bolna |
| Alerts | Telegram Bot API (coded, not configured) |
| Hosting | Render (API, free tier, Node 24) + Vercel (pages; `/api/*` rewritten to Render) |
| Storage | In-memory store, single process |
| Tests | Node built-in test runner (offline, 30 tests) |

## 4. Agents and architecture

### Agents (two, both on Bolna)

| Agent | Role | Tools |
|---|---|---|
| **Intake** | Takes the transporter's call, collects every field, reads it back, posts only after confirmation | `save_details` (live form fill on desk), `post_load` |
| **Caller** (one instance per owner, run in parallel) | Rings one owner, negotiates, collects vehicle/driver numbers, closes | `submit_quote`, `report_outcome` |

Prompts and tool definitions live in `web/scripts/agents.mjs`; `bolna-setup.mjs` creates/updates both agents on Bolna.

### Flow

```mermaid
flowchart TD
    T[Transporter] -->|one Hindi call| I[Intake agent]
    I -->|post_load| S[Bhaada server]
    S -->|one call per owner| A[Caller agents A..F]
    A <-->|submit_quote / report_outcome| P[Shared price board]
    P -->|all calls ended| W[Book cheapest, release others]
    W --> D[Desk + Telegram alert]
```

### Key architectural decision: the LLM never decides price

The voice model is only the "mouth and ears". Every price decision is a **tool call to server code**:

- `negotiate.ts`: opening at target, meet halfway in ₹500 steps, max 3 counters, hard ceiling, "final" handling, plausibility check (rejects mishearings such as a dropped "हज़ार": <¼ or >4× ceiling).
- `board.ts`: **shared price board**. Once one agent locks a rate, every other agent's ceiling drops to ₹500 under it, and that real rate is returned as truthful leverage (`rival`). `quoteGuard` stops agreed rates being raised or finished calls reopened.
- `vehicle.ts`: validates vehicle/driver numbers, two retries, then books flagged for human confirmation.
- `outcome` route: only a rate the rules accepted or offered can be booked.
- `bolna.ts`: bearer-token check on tool calls.
- `dispatch.ts`: starts the parallel calls; `simulate.ts` / `demo.ts`: scripted owners on the same board; `store.ts`: in-memory state.

### Voice tuning (from real call failures)
Hindi-only Devanagari output with amounts as words, digit-by-digit number collection, 700 ms endpointing, transcriber hints for truck terms and state codes, ask-for-rate after a bare refusal, auto hang-up.

## 5. Evaluation topics

### Innovation
- **Parallel multi-agent negotiation with a shared state.** Agents aren't independent: a locked price creates real, truthful competitive pressure on the others, which mimics a live auction run over phone calls.
- **Deterministic pricing outside the LLM.** Guardrails in code (ceiling, plausibility, guard on outcomes) mean no conversation can talk the agent past the transporter's budget. This addresses the biggest trust problem of voice-agent negotiation.
- **Hindi-first, Devanagari-native**, tuned on real ASR failures, in a market where the incumbents are English/US-only.
- **Voice in, voice out, with a live desk**: the browser phone-in fills the form live while the transporter speaks.
- **Simulated + real owners on one board**, which makes demos reliable despite trial-tier call limits.

### Feasibility
- **Working end to end on a real call**: one real owner bargained, supplied vehicle/driver numbers and beat simulated owners in 110 s; 30/30 offline tests pass; deployed on Render + Vercel.
- Built entirely on **free tiers** with off-the-shelf components (Bolna, Sarvam, Plivo), so no custom ML.
- **Known limits (honest):** in-memory data lost on restart, free tier sleeps (~46 s cold start), Bolna trial caps at 2 concurrent calls, ASR still mishears numbers, no timeout on a stuck live call, only one clean real call recorded, owner list is hard-coded.
- Path to production is conventional engineering: a DB (Postgres/Redis), auth, a paid Bolna plan, a dial-in number, outbound-calling compliance review.

### Relevance
- Freight is the **most-funded voice-AI vertical** (HappyRobot $1.22B valuation; Lanesurf YC S25 by IIT Delhi founders; FleetWorks).
- Indian logistics is a huge, fragmented, phone-first market with **no Hindi voice solution** in the evidence found.
- Matches what voice hackathons reward: an agent that **acts in the world**, a live-phone demo, a clear economic job, a visibly working end-to-end flow.
- Uses Bolna as intended (Indic voice agents) in a vertical Bolna's listed customers don't cover (hiring, onboarding, e-commerce).

### Impact
- **Time:** an hour of sequential calling becomes minutes of parallel calls (real run: 110 s). US benchmark: ~7 calls at ~2 min each to find one qualified carrier; brokers take 30–50 calls per load.
- **Cost to transporter:** more owners reached per load means a better rate; the board forces each agent to beat the best price already locked.
- **Reach:** serves small owners with feature phones through plain voice calls, with no app adoption needed.
- **Labour:** frees dispatchers/agents for exceptions and relationships.
- **Not yet measured:** actual savings in ₹ or booking-success rates; only one real call has been run.
- **Risks to manage:** automated-call compliance in India, owner trust in a bot, misheard numbers, public site currently lets anyone trigger live calls (needs auth before wide sharing).

### Technical approach
1. **Two-agent voice split**: intake (transporter side) and caller (owner side), both on Bolna with Sarvam STT/TTS for Hindi.
2. **Tool-call-driven decisions**: the LLM calls `submit_quote`/`report_outcome`; the server returns accept / counter / decline / ask-again. Prompt contains conversation behaviour only; **price logic never lives in prompts**.
3. **Shared board for coordination** across parallel calls, with guard functions for consistency (no raising an agreed rate, no reopening ended calls).
4. **Defense against ASR errors**: plausibility bounds, piecewise number capture, validation, retries, then human-flag fallback.
5. **Idempotency and auth**: repeated `post_load` doesn't duplicate loads; bearer token on Bolna tool calls (currently fails open if unset, and webhook/desk routes are unauthenticated: known gaps).
6. **Split hosting**: Vercel serves pages; `/api/*` is rewritten to a single Render instance, since the in-memory store requires one process.
7. **Testability**: simulator + offline tests for negotiation, board, vehicle validation, draft, quote guard, settlement and demo budget; no test places a call.
8. **Deployment workflow**: agent prompts live on Bolna, so `node scripts/bolna-setup.mjs` must be run after prompt changes; pushing alone doesn't update them.

## 6. Status and next steps

- **Done:** landing page, desk, intake and caller agents, price rules, shared board, simulator, deployment.
- **Untested on Render:** voice phone-in, two simultaneous real owners, real booking shown on the desk.
- **Before sharing widely:** add auth on live-call routes, strip phone numbers and ceilings from browser responses, make the tool check fail closed, add a call timeout.
- **Not built:** check calls to drivers, return-load matching, owner/transporter notifications, DB, accounts, per-lane owner network.
