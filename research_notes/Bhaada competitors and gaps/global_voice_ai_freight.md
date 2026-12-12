# Global voice-AI / AI-agent solutions for freight carrier sales and load booking (as of Dec 2026)

Note on sources: most data on these companies comes from the vendors themselves (press releases, product pages, help docs), vendor-run comparison pages, or third-party directories (Teardown, Neuronfeed). All metrics below are company-reported unless stated otherwise. Third-party "best AI voice agent" roundups are SEO or vendor content and are used only for positioning.

## Q0. Who the players are and their status (roster)

### Takeaway
The live US market has split into two camps. (1) Voice/agent platforms that sell to brokers: HappyRobot, Lanesurf, FleetWorks, Parade CoDriver, Vooma, Pallet, Augment/Augie. (2) Incumbents adding AI to existing assets: Loadsmart, Uber Freight, DAT, Truckstop, Trucker Path, Greenscreens/Triumph. Lanesurf is the closest analogue to Bhaada: parallel outbound calls and emails to many trucks for one load, negotiation that is aware of the other calls, then booking the best truck. Its founders are IIT Delhi alumni. Convoy is defunct.

### Cited Findings
- **HappyRobot** (YC S23): an AI-worker platform for logistics covering carrier sales, rate negotiation, track-and-trace, appointments, POD collection and payment status. Funding: Series A $15.6M led by a16z (Dec 4, 2024); Series B $44M led by Base10 (Sep 3, 2025); ~$62M raised in total. 70+ enterprise customers as of Sep 2025, including DHL, Ryder, Schneider, Werner and Flexport. — [Teardown: HappyRobot](https://www.teardown.ai/companies/happyrobot)
  - One blog reports a $150M Series C at a $1.2B post-money valuation, dated 2026-08-04. **Unverified.** It comes from a secondary blog and I did not confirm it with a primary source. — [Frenchy Digital](https://frenchydigital.com/blog/top-ai-agents-freight-logistics-2026)
- **Lanesurf** (YC S25, San Francisco, team of 14): "find nearby empty trucks, call/email them in parallel, negotiate rates, and book the best available truck." Founders are Pratham Bansal (CEO) and Sarthak Singh Chauhan (CTO), both IIT Delhi. Tagline: "Book any load in 10 minutes." — [YC company page](https://www.ycombinator.com/companies/lanesurf)
  - A directory lists ~$500K seed funding (Jan 2025). This is unverified. — [Neuronfeed](https://neuronfeed.com/startups/lanesurf)
- **FleetWorks** (YC, founded 2023 by an ex-Uber Freight PM): raised $17M (Oct 2025) led by First Round Capital. The product has two sides: an AI carrier rep for brokers and an "always-on dispatcher" for carriers, which launched Oct 2025. Sources disagree on whether the $17M was all Series A or was cumulative. — [Yahoo/Benzinga](https://finance.yahoo.com/news/ex-uber-freight-product-manager-173218360.html); [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks)
- **Parade (CoDriver)**: capacity-management software for brokers. It runs CoDriver Voice (inbound carrier calls), CoDriver email negotiation, and outbound email. The release log says "CoDriver Voice is now negotiating" as of 10/16/2025. — [Parade help: feature releases](https://help.parade.ai/en/collections/2199571-feature-releases-updates); [Parade: CoDriver Voice 2.0](https://www.parade.ai/resources/codriver-voice-2-0)
- **Augment (Augie)**: an "AI teammate" for brokers covering quoting, load building, carrier sourcing and booking, track & trace, document collection and invoice audit. Augment reports a $100M Series B. — [Augment: freight brokerages](https://www.goaugment.com/freight-brokerages)
- **Vooma**: AI co-workers across the load lifecycle (quoting, load building, covering, scheduling, tracking, POD). Its voice product handles inbound load bookings and carrier check calls. — [Vooma vs Augment (vendor page)](https://pages.vooma.com/compare/vooma-augment)
- **Pallet**: agents that work over email, voice, API and remote desktop and cover "quote request to POD." — [Augment: Vooma alternatives (competitor page)](https://www.goaugment.com/answers/vooma-alternatives)
- **Greenscreens.ai**: an ML rate-prediction engine trained on contributory broker data. It was acquired by Triumph and folded into Triumph's Intelligence segment. Sources disagree on the deal value: $160M per one report, "$140M cash plus stock" per another. — [StockTitan: Triumph completes acquisition](https://www.stocktitan.net/news/TFIN/triumph-completes-acquisition-of-greenscreens-vsy25ykajx6u.html); [Keelway 2026 comparison](https://www.keelway.com/compare/best-ai-tools-for-freight-brokers-2026)
- **Loadsmart**: in Sep 2026 it launched six AI agents for enterprise shippers (documents, tracking, tender failures, load audit, claims, scheduling), "with freight operators behind them." These are shipper-side agents, not carrier-sales voice. — [Yahoo: Loadsmart launches AI agents](https://finance.yahoo.com/technology/ai/articles/loadsmart-launches-ai-agents-come-110000409.html); [Loadsmart press release](https://blog.loadsmart.com/press-release-loadsmart-ai)
- **Uber Freight**: in May 2025 it launched a suite of AI features for shippers, including "more than 30 AI agents," and an AI-powered TMS. I found no 2026 carrier-voice product. — [TechCrunch, May 2025](https://techcrunch.com/2025/05/21/uber-freight-bets-big-on-ai-tools-to-grow-its-business); [Logistics Mgmt: Uber Freight AI TMS](https://www.logisticsmgmt.com/article/uber_freight_launches_ai_powered_tms_platform/tms)
- **Truckstop**: launched **AVA** on July 7, 2026, a "voice-native AI carrier assistant." Drivers use voice to search the live load board, check whether a rate is competitive, and start a negotiation or booking. AVA then connects the carrier to the load owner. — [Truckstop press release](https://truckstop.com/press-releases/truckstop-launches-ava-voice-assistant/)
- **DAT**: DAT One provides AI-assisted rate suggestions and load matching in higher-tier plans. One guide says the carrier plan starts at $59/month. — [Rework 2026 tools list](https://resources.rework.com/tools/ai-tools/best-ai-tools-for-logistics-2026)
- **Trucker Path**: a carrier app with the TruckLoads board. It has integrated Truckstop's load board and Loadsmart capacity. Its stated goal is "a truly automated load board." — [FreightWaves: Trucker Path + Truckstop](https://www.freightwaves.com/news/trucker-path-truckstop-integration); [FreightWaves: evolutionary load board](https://www.freightwaves.com/news/the-evolutionary-load-board); [FreightWaves: Trucker Path + Loadsmart](https://www.freightwaves.com/news/trucker-path-partners-with-loadsmart-to-provide-more-capacity)
- **Convoy (DEFUNCT, Oct 2023)**: the digital broker was valued at $3.8B in Apr 2022 and shut its core operations in Oct 2023, citing a "massive freight recession." Flexport acquired its tech stack in Nov 2023. — [CNBC](https://www.cnbc.com/2023/10/19/bezos-backed-freight-firm-convoy-shuts-down-read-ceo-memo-here.html); [FreightWaves obituary](https://www.freightwaves.com/news/death-from-overfunding-an-obituary-for-convoy)
- **Voice-fraud niche vendors**: WireBee screens inbound carrier calls with voice AI. CloneOps.ai offers voiceprint enrollment that alerts when one voice shows up across several DOT numbers. Both descriptions come from vendor or sponsored content. — [FreightWaves: WireBee](https://www.freightwaves.com/news/securing-the-voice-layer-wirebees-fight-against-freight-fraud); [FreightCaviar sponsored](https://www.freightcaviar.com/how-stronger-carrier-screening-and-voice-verification-protect-brokers-from-dot-impersonation)

### Inferences
- Lanesurf is the direct blueprint for Bhaada's core loop (parallel outbound, shared negotiation context, book the cheapest). Its founders' Indian background also suggests they could expand to India themselves. Watch them.
- The money has gone to horizontal "AI workforce for brokers" platforms (HappyRobot, Augment), not to narrow carrier-sales bots. Over time each player expands from carrier sales into tracking, documents and payments.

### Gaps
- I could not verify the HappyRobot Series C. I found no primary details for Pallet or Vooma (funding, metrics). I found no 2026 carrier-voice product from Uber Freight or Trucker Path.

## Q1. Where they get carrier contacts and capacity, and how they match carriers to lanes

### Takeaway
No one cold-calls the whole FMCSA database. Capacity comes from four places: (a) inbound calls and emails from carriers responding to loads posted on DAT or Truckstop; (b) the broker's own TMS carrier list and lane history; (c) carrier "trucklists" (emailed capacity) parsed into structured data; (d) ELD/GPS data for location. FMCSA/MC data is used for **vetting**, not for discovery.

### Cited Findings
- In its demo, Lanesurf found trucks from a DAT posting and the broker's network. The AI then made "forty-eight outbound calls and twenty-eight outbound emails" in parallel for a single load (Bolingbrook, IL to Columbus, GA). — [FreightWaves via Yahoo, Dec 2 2025](https://finance.yahoo.com/news/ai-booked-load-10-minutes-180922733.html)
- Lanesurf says it finds "nearby empty trucks." It does not disclose how. — [YC page](https://www.ycombinator.com/companies/lanesurf)
- Augie answers carrier calls and emails on posted loads, "converts carrier trucklists into usable capacity in your TMS," and works "your full matched carrier list when a load goes uncovered." Its quotes use live market data plus lane history. DAT, Truckstop and Carrier411 appear as integrations. — [Augment](https://www.goaugment.com/freight-brokerages)
- HappyRobot's inbound flow: a carrier calls about a posted load, a router agent parses intent, and a specialist agent asks for the MC number and validates it against the broker's rules before discussing the load. Load lists are refreshed from the TMS (McLeod, MercuryGate) every 30 minutes through browser scrapers, because TMS API access has been slow. — [Teardown: HappyRobot](https://www.teardown.ai/companies/happyrobot)
- FleetWorks runs a two-sided network. The carrier-side dispatcher "calls, emails, or texts you when high-paying loads match your truck." It reports 10,000+ carriers / 5,000+ trucks and a goal of connecting half of active US carriers by Aug 2026. — [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks); [Yahoo](https://finance.yahoo.com/news/ex-uber-freight-product-manager-173218360.html)
- Parade's outbound is email only, to carriers that the broker selects. Its voice product is inbound. — [Parade CoDriver Voice 2.0](https://www.parade.ai/resources/codriver-voice-2-0)
- Augie's Track & Trace pulls status from carriers and ELDs. HappyRobot scrubs raw Samsara coordinates before they reach the model. — [Augment](https://www.goaugment.com/freight-brokerages); [Teardown: HappyRobot](https://www.teardown.ai/companies/happyrobot)

### Inferences
- Capacity discovery is the moat. FleetWorks builds a carrier-side app/dispatcher so that it owns supply. Truckstop (AVA) and Trucker Path come at the same goal from the load-board side.
- In India the equivalent sources are the transporter's own phonebook/WhatsApp contacts, transport-nagar agents, and apps like BlackBuck/Vahak. A Bhaada "trucklist parser" for WhatsApp forwards of truck availability ("gaadi khali hai") is the direct analogue of Augie's trucklist feature.

### Gaps
- No vendor publicly details an empty-truck prediction model. Lane-history scoring for picking which carriers to call is only implied.

## Q2. Negotiation design: who sets price, how LLM overpay is prevented, escalation, rounds

### Takeaway
The industry pattern matches Bhaada's: **the broker or a rate engine sets the target and ceiling, and the LLM never sees the max.** Parade's design is the most documented. It requires a "Book Now" rate plus a max, makes one negotiation attempt per carrier per load, chooses from a fixed menu of scripted tactics with dollar thresholds, and uses odd-number counters between Book Now and max. HappyRobot puts a proxy layer between the model and the max buy rate so the model cannot leak it.

### Cited Findings
- HappyRobot: "The model never gets the max buy rate, so it cannot leak it mid-negotiation." A proxy layer enforces thresholds. — [Teardown: HappyRobot](https://www.teardown.ai/companies/happyrobot)
- An open-source HappyRobot-based inbound agent negotiates "within set thresholds," checks MC numbers via FMCSA, and logs summaries, outcome classification and sentiment for each call. — [GitHub FreightPilot](https://github.com/Raunak017/FreightPilot)
- Parade's CoDriver email negotiation:
  - Requires a Book Now rate (example: Book Now $1,600, max $1,650).
  - Triggers only when the carrier quote is above Book Now, and runs "once per carrier per load."
  - Never runs within 2 hours of pickup.
  - Tactics: "Small Margin from Book Now (Outlier)" when the quote is ≥$80 over; "Sense of Urgency," "Direct Ask to Lower," and "Reference Other Carrier Quotes" (needs 3+ quotes on the load) when the quote is under $50 over. One viable tactic is picked at random.
  - "Odd-Number Counter Offer": Book Now plus a small random bump, capped at max, avoiding prices ending in 0 or 5.
  - The AI stops if a rep counters manually. — [Parade help center](https://help.parade.ai/en/articles/12246669-codriver-negotiation-ai-powered-email-negotiations)
- Parade Voice 2.0: price is asked once, at a fixed point in the call. Negotiation can run "even without preset target rates." The final rate is captured even if the carrier changes it late in the call. Voice negotiates toward the book-now rate, then transfers to a rep (direct or warm). — [Parade CoDriver Voice 2.0](https://www.parade.ai/resources/codriver-voice-2-0); [Parade staged adoption](https://www.parade.ai/resources/codriver-voice-adoption-stages)
- Lanesurf negotiates with "memory from past calls and awareness of other calls happening in parallel." Demo: a $1,900 carrier offer against a $2,100 standard rate settled at $2,000. Lanesurf has not published who sets the limits. — [FreightWaves via Yahoo](https://finance.yahoo.com/news/ai-booked-load-10-minutes-180922733.html)
- FleetWorks "negotiates initial rates" and routes calls to the right human. — [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks)
- Rate engines:
  - Greenscreens/Triumph offers buy-rate predictions and "Verified Buy Rates" built from ML models tailored to each broker's history, plus contract-rate forecasts up to 12 months out. It has a documented McLeod PowerBroker integration. I found no public integration between Greenscreens and any voice agent. — [Keelway](https://www.keelway.com/compare/best-ai-tools-for-freight-brokers-2026); [StockTitan: Triumph intelligence](https://www.stocktitan.net/news/TFIN/triumph-expands-intelligence-offering-for-brokers-to-include-pricing-d0uxejwvpbug.html)
  - DAT and Truckstop include AI rate predictions in their subscriptions. — [Rework](https://resources.rework.com/tools/ai-tools/best-ai-tools-for-logistics-2026)

### Inferences
- Bhaada's "server-side pricing, LLM never decides price" rule is industry best practice. Parade's rules are concrete enough to copy almost directly:
  - one counter per carrier per load;
  - tactic menu keyed to the gap above target;
  - odd-number counters, which signal a "calculated" number;
  - no negotiation close to pickup.
- The "Reference Other Carrier Quotes" tactic needs a shared quote board, which Bhaada already has ("doosri gaadi 18,500 mein mil rahi hai").
- Lanesurf's parallel-aware negotiation is the differentiator over Parade's sequential, inbound-first model.

### Gaps
- No vendor publishes how many voice rounds it allows. Parade's voice flow says only that price is "asked once." I found no data on how often AI negotiation overpays relative to humans.

## Q3. Inbound vs outbound

### Takeaway
Most US deployments started **inbound**: answering carrier calls on loads posted to DAT or Truckstop. That is lower risk, and the carrier has already shown intent. Outbound parallel dialing (Lanesurf, FleetWorks, Augie for uncovered loads) is the newer, more aggressive mode. Bhaada is outbound-first, which is right for India, where loads are not posted to a public board.

### Cited Findings
- Parade: voice is inbound; outbound is email only. "30% of inbound carrier calls go unanswered" is the problem it pitches. — [Parade](https://www.parade.ai/resources/codriver-voice-2-0)
- HappyRobot: started with inbound carrier sales. Circle Logistics expanded from an inbound pilot to booking "18% of all its freight with zero human touch" (vendor claim). MODE Global's proof of concept was inbound. Outbound is used for check calls. — [HappyRobot: MODE story](https://www.happyrobot.ai/customer-story/mode); [Thoughtly roundup](https://thoughtly.com/blog/best-ai-voice-agents-freight-brokers); [Teardown](https://www.teardown.ai/companies/happyrobot)
- FleetWorks: does both. It claims its reps make "50% more outbound calls instead of waiting for inbound calls." — [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks)
- Lanesurf: outbound-first, parallel voice plus email. — [YC](https://www.ycombinator.com/companies/lanesurf)
- Truckstop AVA flips the direction: the carrier's own voice assistant searches loads and starts the negotiation with the broker. — [Truckstop](https://truckstop.com/press-releases/truckstop-launches-ava-voice-assistant/)

### Inferences
- Bhaada should add an inbound line ("missed call / call back on the number that called you"). Truck owners will call back the number that dialed them, and today those calls go unanswered.

### Gaps
- No public split of inbound vs outbound volume for any vendor.

## Q4. Trust and fraud: vetting, double brokering, identity

### Takeaway
Vetting happens **before** the load or price is discussed. Vendors plug into existing compliance tools (Highway, RMIS, MyCarrierPortal, Carrier411) instead of building their own. US fraud has moved to identity theft: stolen MC/DOT numbers and AI-cloned voices. That is pushing the market toward voiceprint and caller verification.

### Cited Findings
- Parade's "strict compliance mode" integrates Highway, RMIS or MyCarrierPortal "so disqualified carriers never reach reps." It also recognizes repeat callers and confirms their identity. — [Parade](https://www.parade.ai/resources/codriver-voice-2-0)
- HappyRobot checks tenure, safety and prior penalties against the broker's rules before discussing the load, and declines invalid carriers. — [Teardown](https://www.teardown.ai/companies/happyrobot)
- Lanesurf runs compliance vetting, including through third-party providers, before it collects quotes. — [FreightWaves via Yahoo](https://finance.yahoo.com/news/ai-booked-load-10-minutes-180922733.html)
- Augie lists Carrier411 integration and carrier risk assessment. — [Augment](https://www.goaugment.com/freight-brokerages)
- Double brokering "always starts with an identity theft." Standard checks miss identity takeovers because authority and insurance still look valid. — [FreightWaves: fraud has gone corporate](https://www.freightwaves.com/news/freight-fraud-has-gone-corporate); [TT News: ghost carriers](https://www.ttnews.com/articles/ghost-carriers-broker)
- Estimates of annual US losses conflict: $500–700M in one source, ">$100M" in another. — [FreightWaves](https://www.freightwaves.com/news/fmcsa-checklist-a-freight-brokers-guide-to-spotting-fraud)
- AI-generated calls are increasingly used to scam brokers. CloneOps offers voiceprint alerts across DOT numbers (sponsored content). — [FreightWaves: GenAI fraud](https://www.freightwaves.com/?p=534917); [FreightCaviar](https://www.freightcaviar.com/how-stronger-carrier-screening-and-voice-verification-protect-brokers-from-dot-impersonation)
- FMCSA defines fraud as using another carrier's USDOT number without authorization. — [FMCSA](https://www.fmcsa.dot.gov/mission/help/broker-and-carrier-fraud-and-identity-theft)

### Inferences
- India analogue: verify the truck's RC (vehicle number) through Vahan/mParivahan and check that the owner name matches. Check fitness, permit and insurance validity. Match the caller's phone number to the registered owner or a known driver.
- Cross-call voice or phone dedup (one phone number "owning" many unrelated trucks) is cheap to build and catches the Indian version of double brokering (bichauliya/agent re-brokering).

### Gaps
- No public detail on how voice agents verify that a caller is the real holder of an MC number beyond lookups and repeat-caller recognition.

## Q5. Integrations and post-booking work

### Takeaway
Winners plug into the broker's TMS, phone system and email, then grow into post-booking work: rate confirmation, check calls, POD, invoice audit and payment status. That is where per-load value compounds. SMS and email matter in the US. No vendor mentions WhatsApp.

### Cited Findings
- HappyRobot:
  - Telephony: 8x8, Dialpad and Vonage.
  - TMS: McLeod and MercuryGate, through browser scrapers.
  - Also connects to email, Slack, ERP and load boards.
  - Templates cover track-and-trace, appointments, POD and payment status.
  - Ships an "AI Auditor" for QA scoring of calls.
  - Uses forward-deployed engineers for deployment. — [Teardown](https://www.teardown.ai/companies/happyrobot)
- Augie channels: email, voice, text, portals, EDI and TMS. Post-booking it does Track & Trace from carriers and ELDs, POD document collection, invoice audit against the rate confirmation, and answers an AP inbox. WhatsApp is not mentioned. — [Augment](https://www.goaugment.com/freight-brokerages)
- Vooma's coverage reportedly stops at POD collection, before invoice audit (Augment's claim on Vooma's comparison page). — [Vooma vs Augment](https://pages.vooma.com/compare/vooma-augment)
- FleetWorks plugs into the brokerage TMS and does track-and-trace. — [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks)
- Parade routes callbacks on covered loads to the broker who booked the load. Transfers are direct or warm. — [Parade](https://www.parade.ai/resources/codriver-voice-2-0)

### Inferences
- For India, the TMS is usually a notebook, Excel or Tally, and the channel is WhatsApp. After booking, Bhaada should:
  - send a WhatsApp booking confirmation (the rate-con equivalent) with vehicle number, driver phone and rate;
  - run automated Hindi check calls;
  - collect POD/bilty photos over WhatsApp.
- This mirrors Augie and Vooma's expansion path.

### Gaps
- No vendor documents WhatsApp support. No details on how rate-confirmation documents are generated or signed by the voice agents.

## Q6. Published metrics (all company-reported)

### Takeaway
The headline metrics are time to cover (minutes instead of hours), share of loads booked with zero human touch (~18%), quotes per call, and margin per load ($50–114). None of them is independently audited.

### Cited Findings
- Lanesurf:
  - Covers a load in "under ten minutes."
  - Contacted 96 carriers at once in its demo.
  - Reports "hundreds of thousands of carrier conversations."
  - Claims +$50 average margin per load. — [FreightWaves via Yahoo](https://finance.yahoo.com/news/ai-booked-load-10-minutes-180922733.html)
  - YC page: "tens of thousands of carrier calls a month," "thousands of loads without human intervention." — [YC](https://www.ycombinator.com/companies/lanesurf)
- HappyRobot:
  - Circle Logistics books 18% of freight with zero human touch, and passed 100,000 AI-handled calls by mid-2024.
  - Customers report call times roughly halved and operating costs down about a third.
  - Revenue above $10M at Series B, roughly 10x the level ten months earlier. — [Teardown](https://www.teardown.ai/companies/happyrobot); [Thoughtly](https://thoughtly.com/blog/best-ai-voice-agents-freight-brokers)
- Parade:
  - 27% more quotes from the same call volume (A/B test).
  - "Book 4x more freight" (no supporting data).
  - AI negotiation cuts rates by $114 on average (no methodology given). — [Parade Voice 2.0](https://www.parade.ai/resources/codriver-voice-2-0); [Parade search snippet](https://www.parade.ai/blog)
- Augie:
  - 2–3x more loads per rep, 60% fewer manual touches, 90% of load building automated (Armstrong).
  - 87% of tracking automated (NTG). — [Augment](https://www.goaugment.com/freight-brokerages)
- FleetWorks: 40+ brokerages, including 15 of the top 100. — [Teardown: FleetWorks](https://www.teardown.ai/companies/fleetworks)
- Loadsmart: about 80% of agent-handled tasks resolve without a human. — [Yahoo](https://finance.yahoo.com/technology/ai/articles/loadsmart-launches-ai-agents-come-110000409.html)

### Inferences
- For a Bhaada pitch, report: minutes to cover, trucks contacted per load, ₹ saved against the transporter's opening rate, and % booked with zero human touch. These match the industry's vocabulary.

### Gaps
- No vendor publishes calls-per-booked-load or connect rates.

## Q7. Pricing and business model

### Takeaway
Pricing is uniformly hidden behind sales calls. HappyRobot is usage-based (per call minute or subscription, with seven-figure enterprise deals) and deploys with forward-deployed engineers. Load boards sell monthly subscriptions. The go-to-market is a pilot on inbound carrier sales that expands to more workflows ("land and expand").

### Cited Findings
- HappyRobot: pay-as-you-go on call minutes, or usage-based subscriptions rather than per-seat, with seven-figure enterprise deals. Pricing docs are behind an access code. — [Teardown](https://www.teardown.ai/companies/happyrobot)
- HappyRobot, Parade, Vooma, Greenscreens, DAT RateView and Highway were all demo-gated or contact-sales as of June 2026. — [Keelway](https://www.keelway.com/compare/best-ai-tools-for-freight-brokers-2026)
- Loadsmart offers a free proof of concept on one workflow. — [Rework](https://resources.rework.com/tools/ai-tools/best-ai-tools-for-logistics-2026)
- DAT One carrier plan starts at $59/month, with AI rate features in higher tiers. — [Rework](https://resources.rework.com/tools/ai-tools/best-ai-tools-for-logistics-2026)
- Lanesurf is hiring a founding SDR ($160–170K) and a "Deployment Strategist." This points to a sales-led, hands-on deployment model. — [YC](https://www.ycombinator.com/companies/lanesurf)
- Parade sells staged adoption: qualify only, then load details, then negotiation. — [Parade staged adoption](https://www.parade.ai/resources/codriver-voice-adoption-stages)
- Convoy lesson: blitzscaling fits brokerage poorly, because it lacks network effects, switching costs and barriers to entry. Competing on share became "a race to the bottom" on carrier rates and margins, and the company was "unfinanceable in a downturn." — [FreightWaves obituary](https://www.freightwaves.com/news/death-from-overfunding-an-obituary-for-convoy); [FreightWaves: Convoy shutdown](https://www.freightwaves.com/news/convoy-shutdown-trucking-startup); [Sacra](https://sacra.com/chat/h/83ff7935-458e-448b-beb4-11466c938a3b/)
- Another Convoy lesson: its tech focus may have obscured the importance of the human element. — [FreightWaves](https://www.freightwaves.com/news/convoys-tech-focus-may-have-obscured-importance-of-human-element)

### Inferences
- Bhaada should sell software to transporters (per booked load or per call minute) rather than become a broker that takes balance-sheet and margin risk, as Convoy did. A per-booked-load fee (₹ per truck booked) fits Indian SMB willingness to pay better than seats.
- Parade's staged adoption (qualify only, then full negotiation) is a good trust ramp for transporters who are skeptical.

### Gaps
- No public price points for any voice agent.

## Q8. What transfers to India and what doesn't

### Takeaway
The architecture transfers: rule-based server pricing, vetting before price, parallel outbound with shared quote awareness, a fixed tactic menu, human handoff, and expansion into post-booking work. The inputs do not: DAT/Truckstop posting, FMCSA MC lookups, TMS scraping, email/EDI, ELD feeds. Bhaada has to replace them with WhatsApp, phonebooks/contact lists, Vahan RC checks and Hindi feature-phone voice.

### Cited Findings (US mechanisms and their dependence on US infrastructure)
- Inbound flows depend on public load-board postings (DAT, Truckstop). — [Teardown: HappyRobot](https://www.teardown.ai/companies/happyrobot); [FreightWaves via Yahoo](https://finance.yahoo.com/news/ai-booked-load-10-minutes-180922733.html)
- Vetting depends on MC/DOT and FMCSA data plus Highway/RMIS/MyCarrierPortal. — [Parade](https://www.parade.ai/resources/codriver-voice-2-0)
- Rate engines (Greenscreens, DAT) are trained on large contributory datasets of broker loads. — [Keelway](https://www.keelway.com/compare/best-ai-tools-for-freight-brokers-2026)
- US channels are phone, SMS, email and EDI. — [Augment](https://www.goaugment.com/freight-brokerages)

### Inferences (not sourced; analysis)
- **Transfers directly:**
  - LLM never sees max buy (HappyRobot proxy).
  - Parade-style tactic menu with thresholds, one counter per carrier, odd-number counters.
  - Vetting gate before price.
  - Lanesurf-style parallel calling with shared quote awareness.
  - Repeat-caller recognition.
  - Warm transfer to a human.
  - Call QA/auditor scoring.
  - Staged adoption.
- **Transfers with substitution:**
  - FMCSA becomes Vahan RC lookup (owner name, fitness, permit, insurance, PUCC).
  - DAT posting becomes WhatsApp group broadcasts plus the transporter's own contact list.
  - Trucklist parsing becomes parsing WhatsApp "truck available" forwards.
  - ELD tracking becomes driver phone location or FASTag toll events, plus Hindi check calls.
  - Email rate-con becomes a WhatsApp confirmation message or PDF.
- **Does not transfer:**
  - Contributory market-rate engines. There is no Indian Greenscreens, so Bhaada must bootstrap its own lane price board from its own calls.
  - TMS-scraping integrations (most Indian transporters have no TMS).
  - Email/EDI-heavy workflows.
  - US-style compliance vendors.
- **India-specific needs absent in the US:**
  - Hindi and dialect ASR on noisy feature-phone calls (Lanesurf highlights noisy calls as a technical moat).
  - Negotiation norms that include advance payment percentage, loading/unloading charges and detention as part of the rate.
  - Agents (dalals) answering on behalf of owners.
  - Trust built through voice and a known contact.
- **Convoy lesson for India:** don't subsidize rates to buy share. Stay software and keep the transporter as principal.

### Gaps
- I did not research Indian players (BlackBuck, Vahak, TruckSuvidha, Bolna-based agents) in this note. That is out of scope for this researcher.
