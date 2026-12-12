# India vernacular voice AI for outbound business calling, and the rules that apply (as of Dec 2026)

Researched 12 Dec 2026. Not legal advice. Most pricing and performance figures come from vendor pages or third-party comparison blogs and are not independently verified. Two official TRAI PDFs (PR 119/2026, PR 164/2026) are image scans that could not be machine-read, so several regulatory details below rest on secondary summaries. They are marked as such.

## Part A1: Who does vernacular outbound voice AI in India, and what do they serve?

### Takeaway
The market splits into developer platforms (Bolna, Smallest.ai, Vapi/Retell with Indian STT/TTS), enterprise or managed-outcome vendors (SquadStack, Gnani.ai, Skit.ai, Haptik, Ringg), and model providers (Sarvam). Logistics is a served vertical, but mostly delivery/NDR and rider onboarding. Freight-rate negotiation with truck owners is rare. The closest analogues are SquadStack x WheelsEye (rate-card collection from truckers) and a BlackBuck return-load agent prototype built on Sarvam + GPT-4o.

### Cited Findings
- Bolna lists logistics use cases: delivery confirmation, address/landmark verification, NDR re-attempt booking, shipment tracking, and driver onboarding/partner activation. It claims "25,000+ partners called in one month" for an unnamed "India's largest intra-city logistics platform", 99.9% uptime, 3 retries for unanswered calls with a WhatsApp update between retries, and Hindi/Tamil/Telugu/Kannada for driver calls (22+ languages plus Hinglish overall). The page states no latency, concurrency, DTMF or rate figures. — [Bolna logistics](https://www.bolna.ai/logistics)
- SquadStack markets voice AI for logistics, quick commerce and mobility, including rider/driver hiring and onboarding in Hindi. Its Delhivery case study claims a 4x cut in rider acquisition cost (vendor-reported). — [SquadStack logistics](https://www.squadstack.ai/logistics-quickcommerce-mobility); [Delhivery case](https://www.squadstack.ai/success-story-with-delhivery)
- SquadStack has a case study titled "WheelsEye boosts rate card collection 87% at 50% lower cost with SquadStack voice AI". Only the title was seen: the page returned 404 when fetched on 12 Dec 2026, so details are unverified. This is the closest known analogue to Bhaada (a truck-fleet platform collecting rates from transporters by voice). — [SquadStack WheelsEye case (title via search)](https://www.squadstack.ai/case-study/wheelseye-boosts-rate-card-collection-87-at-50-lower-cost-with-squadstack-voice-ai)
- A 2026 case study describes "Sonal", an outbound Hindi/Hinglish agent for BlackBuck truck drivers. After a drop-off, it offers a matched return-leg load and records book, counter-offer or decline. Its only lever is a one-time 25% loading advance, and other counter-offers go to a human. It answers up to 3 FAQs, escalates the 4th to a dispatcher, targets under 3 minutes per call, and uses a classifier with 8 closing conditions. The stack was Sarvam ASR/TTS, OpenAI GPT-4o (after Azure produced silent-response bugs) and an unnamed no-code Indian voice platform. Only 15+ test calls are reported, with no production results. — [Medha Ojha case study](https://medhaojha.com/case-studies/blackbuck-voice-agent)
- Other small Indian vendors pitch trucking voice agents: Bolti ("India-first HappyRobot" for load confirmation, freight payment follow-up and POD chasing) and WeBuildTech (a Hindi agent that collects truck and route details from truck owners using Sarvam TTS, with human fallback). Both are vendor marketing. — [Bolti](https://bolti.co.in/use-cases/trucking-logistics-calls); [WeBuildTech](https://webuildtech.in/blog/hindi-voice-agent-logistics)
- Gnani.ai's named customers are BFSI and consumer firms (Bank of Baroda, Poonawalla Fincorp, Sun Direct). No logistics driver deployment was found. — [CB Insights](https://www.cbinsights.com/company/gnani/customers)
- Coverage describes Skit.ai as focused on debt collection and customer service (ICICI Bank as a reference) and Haptik as general CX automation. No logistics driver deployments were found for either. — [search summary of Ozonetel roundup](https://ozonetel.com/best-voicebot-platforms/); [Haptik](https://www.haptik.ai/voice-ai-agents-request-demo)
- Funding context: Indian voice-AI firms have raised about $450M, with Sarvam alone over $350M (Tracxn, via The Ken, 16 Oct 2026). ElevenLabs plans to invest "hundreds of millions" in India (Reuters, via The Ken). — [The Ken](https://the-ken.com/story/gnani-eleven-labs-cheap-human-like-calls-face-a-regulatory-test/)

### Inferences
- Bhaada's niche (multi-turn freight negotiation with small fleet owners, plus capture of vehicle and driver numbers) sits between SquadStack's managed "rate card collection" and HappyRobot-style broker agents. WheelsEye/SquadStack is the most direct competitor reference to cite.
- Bhaada already uses the same stack as the BlackBuck prototype (Sarvam + OpenAI on an Indian platform), so differentiation must come from workflow and data (lanes, rates, verified numbers), not from the voice stack.

### Gaps
- No primary data found for Caller.digital, Exotel/Ozonetel AI, Smallest.ai or Vapi/Retell logistics deployments in India. Fleet-loan collections by voice AI (e.g. for truck financiers) were not found in this pass.
- WheelsEye case-study details (volumes, method, hybrid model) could not be fetched.

## Part A2: Hindi/Hinglish ASR accuracy, latency, cost, concurrency

### Takeaway
No vendor publishes Hindi accuracy for digits, addresses or vehicle registration numbers specifically. The practical evidence (BlackBuck prototype) is that Hindi transcripts degrade on noisy road audio and that numbers and place names need design workarounds. All-in pricing in India clusters around Rs 4-8 per connected minute.

### Cited Findings
- Sarvam Saarika v2.5 is reported at about 11.8% Hindi WER (citing Sarvam's internal docs) and Saaras v3 at about 19.3% on IndicVoices. These come from a secondary blog and are unverified. — [callmissed blog](https://www.callmissed.com/blog/sarvam-ai-vs-deepgram-indian-languages-accuracy-2)
- Sarvam STT is reported at about Rs 30/hour (Rs 45 with diarization). Bulbul TTS prices are cited inconsistently (Rs 3, 15 or 30 per 1,000 chars, depending on version). Check sarvam.ai/api-pricing. — [usagepricing](https://www.usagepricing.com/blueprint/sarvam-ai); [distk](https://distk.in/blog/how-to-use-sarvam-ai-2026.html)
- In the BlackBuck prototype, Hindi transcripts were inaccurate in noisy road tests, so the builder listened to audio instead. TTS read "92,000" badly, so prices were spoken in full words and vehicle IDs character by character. Place names were mispronounced and were replaced by region descriptions. Long Hindi sentences were truncated, so lines were cut 40-50%. Interruption (barge-in) settings were tuned so the agent yields to the driver. — [Medha Ojha](https://medhaojha.com/case-studies/blackbuck-voice-agent)
- Pricing from third-party comparisons, approximate and conflicting:
  - Bolna: about $0.06/min PAYG (about $0.045 on larger top-ups), plus telephony and a platform fee. Enterprise rates are reportedly "as low as Rs 1.5/min". — [MyOperator pricing](https://myoperator.com/blog/voice-ai-agent-pricing-india-2026); [Samcom](https://www.samcomtechnologies.com/blog/voice-ai-pricing-in-india-2026-ai-voice-agent-cost-per-minute-compared)
  - Ringg: about Rs 6 per connected minute all-in (telephony included), plus Rs 499/month per number. — [Trikon](https://www.trikon.tech/blog/ai-voice-agent-pricing-comparison-india)
  - Smallest.ai: $0.09-0.21/min depending on model, with negotiated deals down to about $0.05. — [botcadence](https://botcadence.com/blogs/best-ai-voice-agents-india)
  - Gnani: enterprise custom pricing only. — [MyOperator top 10](https://myoperator.com/blog/top-10-voice-ai-agents-india-2026)
- The Ken (16 Oct 2026) reports that TRAI's new A2P rules could "mess up voice-AI companies' fragile unit economics". This refers to the proposed termination charge, now deferred (see Part B). — [The Ken](https://the-ken.com/story/gnani-eleven-labs-cheap-human-like-calls-face-a-regulatory-test/)

### Inferences
- For a 2-3 minute negotiation call, expect roughly Rs 10-20 per connected call all-in on Bolna + Sarvam + Plivo + OpenAI, before retries. This is an estimate built from the per-minute figures above.
- Vehicle numbers (e.g. "MH 12 AB 1234") and 10-digit phone numbers are the highest-risk fields. The design should not trust single-pass ASR for them.

### Gaps
- No published Hindi digit or alphanumeric accuracy, and no end-to-end latency or concurrency figures, for Bolna, Sarvam, Gnani or Ringg. Bhaada should benchmark this on its own recorded calls.

## Part A3: Approaches Bhaada could copy

### Takeaway
Proven patterns are: a narrow negotiation envelope with human escalation, read-back confirmation of numbers spoken digit by digit, retry plus WhatsApp nudges, and capturing structured outcomes per call.

### Cited Findings
- Bolna retries unanswered calls up to 3 times and sends a WhatsApp update between attempts. — [Bolna logistics](https://www.bolna.ai/logistics)
- The BlackBuck agent gives one bounded concession (25% advance, offered once), logs all other counter-offers for a human, caps FAQs at 3 before escalating, and ends every branch with a classified outcome. — [Medha Ojha](https://medhaojha.com/case-studies/blackbuck-voice-agent)
- Vehicle IDs are spoken character by character and prices in full words. — [Medha Ojha](https://medhaojha.com/case-studies/blackbuck-voice-agent)
- WeBuildTech's truck-owner agent includes human fallback. — [WeBuildTech](https://webuildtech.in/blog/hindi-voice-agent-logistics)

### Inferences (recommendations, not sourced practice)
- Number capture: have the agent read each phone or vehicle number back in digit groups ("nau-aath-sat-teen...") and get a yes/no. On a failed confirmation, fall back to DTMF keypad entry for phone numbers. Then send a WhatsApp message with the captured numbers for one-tap confirmation.
- Validate formats server-side: Indian mobile numbers are 10 digits starting with 6-9, and vehicle numbers follow the state code + RTO + series + number pattern. Re-ask on mismatch.
- Escalate to a human dispatcher when the price goes outside a set band, or after N failed confirmations.

### Gaps
- No vendor documentation was found that confirms built-in DTMF capture on Bolna. Check Bolna/Plivo docs.

## Part B1: TRAI TCCCPR and AI/robocalls (status as of Dec 2026)

### Takeaway
The TCCCPR Third Amendment (notified 18 Sep 2026, No. 05 of 2026) brings AI voice calls under a new "A2P call" category. Automated or artificial-voice calls must be declared in advance to the originating operator and recorded on DLT. Undeclared A2P calls are treated as spam, which can lead to a 15-day bar on the sender's telecom resources across operators, and on repeat a 1-year disconnection and blacklist. The proposed termination charge (up to Rs 0.05/min) is deferred by the Fourth Amendment (4 Nov 2026) until TRAI notifies a start date. Logistics companies have been directed onto the 1601xx series for service/transactional calls.

### Cited Findings
- The Third Amendment to TCCCPR 2018 was notified 18 Sep 2026 as Regulations No. 05 of 2026 (official PDF and press release PR 119/2026 exist; the PDF is an image scan and its text was not read directly). The draft was issued 13 Mar 2026, and comments closed 19 Apr 2026 (Airtel, Jio, GSMA, IAMAI and others filed). — [TRAI Regulation PDF](https://www.trai.gov.in/sites/default/files/2026-09/Regulation_18092026.pdf); [TRAI PR 119/2026](https://www.trai.gov.in/sites/default/files/2026-09/PR_No119of2026.pdf); [TRAI consultation page](https://trai.gov.in/consultation-draft-telecom-commercial-communications-customer-preference-third-amendment)
- The following come from a secondary summary of the Third Amendment:
  - Definition: an A2P call is a voice call started by an application or automated platform without direct human dialing, including autodialing, robocalls and "artificial voice technologies". AI is not named explicitly, but AI voice agents fall in scope. TRAI kept the definition despite requests to exclude calls with a live person involved.
  - Declaration: senders must declare A2P calls and their CLI ranges in advance to their Originating Access Provider, recorded on DLT. An undeclared A2P call counts as unsolicited commercial communication (UCC).
  - Commencement: most provisions apply 30 days after Gazette publication. The A2P declaration and termination charge apply after 60 days, and annexure changes after 90 days.
  - Enforcement trigger: 3+ complaints from different people within 10 days plus an AI flag, or 5+ complaints within 10 days. Outgoing services are then suspended pending investigation.
  - Penalties: a first instance bars outgoing services on all of the sender's resources across all operators for 15 days. A repeat disconnects all resources for 1 year, blacklists the sender and blocks the devices used.
  - Termination charge: up to Rs 0.05/min on A2P calls outside the 140xx/1600xx/1601xx series. The Fourth Amendment (4 Nov 2026) defers it until a TRAI notification.
  - — [Dograh summary](https://www.dograh.com/hub/blogs/trai-rules-ai-calls); [TRAI Fourth Amendment PDF](https://www.trai.gov.in/sites/default/files/2026-11/Regulation_TCCCPR_04112026.pdf)
- Number series: 140xx is for promotional calls. 1600xx is for service/transactional calls by RBI/SEBI/IRDAI/PFRDA-regulated entities and government. 1601xx is for service/transactional calls in other sectors. Calls from these series may not be flagged as suspected spam. Sources disagree on 1600 vs 1601 for BFSI, so check the TRAI text. — [Dograh](https://www.dograh.com/hub/blogs/trai-rules-ai-calls); [Mantis](https://mantisai.in/resources/trai-cold-calling-rules); [TheTelephony](https://www.thetelephony.co/india/blog/trai-a2p-ai-voice-call-rules-2026)
- The 1601 series Directions came in two waves:
  - 10 Aug 2026: utilities, logistics and courier companies.
  - 27 Nov 2026 (PR 164/2026): retail, e-commerce, hospitals, telcos/ISPs, airlines, food and ride-hailing apps, and lending service providers, with a turnover threshold of Rs 500 crore or more in one of the last 3 financial years.
  - Operators have 180 days to onboard senders. Promotional use of 1601 is prohibited.
  - It is unclear from the summary whether the Rs 500 cr threshold applies to all named sectors or only to the 27 Nov list.
  - — [Dograh](https://www.dograh.com/hub/blogs/trai-rules-ai-calls); [TRAI PR 164/2026](https://www.trai.gov.in/sites/default/files/2026-11/PR_No164of2026.pdf)
- Earlier baseline: the TCCCPR Second Amendment (Feb 2025) set 140 for promotional and 1600 for service/transactional calls, plus tougher UCC penalties. — [TRAI PR 11/2025](https://trai.gov.in/sites/default/files/2025-02/PR_No.11of2025.pdf)
- Consent under the amended framework (secondary summary):
  - A service call to an existing customer about a product they already have needs no explicit consent.
  - A service call that helps a person complete an ongoing purchase or use needs explicit consent, valid 7 days (renewable).
  - "Existing relationship" now includes an inquiry in the last 7 days or an application in the last 3 months.
  - Promotional calls must respect DND/preferences unless explicit consent is recorded through the DLT Digital Consent Acquisition process.
  - — [Dograh](https://www.dograh.com/hub/blogs/trai-rules-ai-calls); [Ringg compliance guide](https://www.ringg.ai/voice-ai-compliance-india)

### Inferences
- Bhaada's calls are automated (AI-initiated), so they are A2P calls. Bhaada (or the telephony provider, e.g. Plivo, as principal entity/telemarketer) needs DLT registration and advance declaration of the CLI ranges used. Calling from ordinary 10-digit numbers without declaration is the main enforcement risk: a few complaints could bar all of Bhaada's numbers for 15 days.
- Nothing found shows that B2B calls to truck owners are exempt. Small fleet owners are individual telecom subscribers on personal mobiles, and TCCCPR is framed around the recipient subscriber, not their business status. A call asking a truck owner to quote or accept a load for a specific shipment is arguably a "service/transactional" call (existing relationship or inquiry), and a cold call pitching Bhaada is promotional (140 series, DND applies). This classification is an inference, not established law.
- Bhaada qualifies as a logistics entity under the 10 Aug 2026 1601 Direction only if the direction's scope and any turnover threshold cover it. Check with Plivo/the operator.

### Gaps
- The OCR'd text of the Third Amendment and the two press releases was not read. Exact clause numbers, B2B treatment and whether "inquiry-based" consent covers a trucker who registered on a load board all need checking against the Gazette text.
- No specific DoT action on AI voice calls in 2025-2026 was found. DoT's Chakshu/Sanchar Saathi fraud-reporting work was not covered in this pass.

## Part B2: DPDP Act 2023 and DPDP Rules 2025

### Takeaway
The DPDP Rules were notified 13 Nov 2025 with a phased start: Board provisions immediately, Consent Manager rules 13 Nov 2026, and most fiduciary duties (notice, consent, security, breach, retention, rights) by 13 May 2027. A Jan 2026 MeitY proposal to compress this to 12 months (around Nov 2026) was reported, but no notified amendment was found. Bhaada should treat the duties as imminent.

### Cited Findings
- The Rules were notified 13 Nov 2025 (G.S.R. 846(E)), after the draft of 3 Jan 2025. Phases:
  - Definitions and Data Protection Board: immediate.
  - Rule 4 (Consent Managers): +12 months, around 13 Nov 2026.
  - Rules 3, 5-16, 22 and 23 (notice, consent, security, breach, retention, rights): +18 months, around 13 May 2027.
  - — [DPDPA Forum](https://dpdpaforum.org/bulletin/the-rules-2025-notified); [Wikipedia](https://en.wikipedia.org/wiki/Digital_Personal_Data_Protection_Rules,_2025); [Legismith](https://legismith.com/dpdp-rules-2025-timeline/)
- In Jan 2026 MeitY consulted on cutting the timeline from 18 to 12 months, including bringing Rule 8(3) (one-year retention) into effect within about 3 months. Feedback was due 4 Feb 2026. No final notification was found (status unresolved as of Dec 2026). — [SS Rana](https://ssrana.in/articles/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs/); [Storyboard18](https://www.storyboard18.com/amp/digital/meity-seeks-industry-views-on-fast-tracking-dpdp-act-rollout-proposes-12-month-compliance-timeline-88332.htm); [Takshashila](https://takshashila.org.in/content/blogs/20260126-meity-considers-reducing-dpdpa-compliance-timelines.html)
- Retention:
  - Rule 8(3) requires personal data, traffic data and processing logs to be kept for at least 1 year for Seventh Schedule purposes.
  - Rule 6(1)(e) requires logs for detecting unauthorised access to be kept for 1 year.
  - Otherwise, data must be erased when the purpose ends, with 48-hour advance notice for the Third Schedule classes.
  - Processors (Bolna, Sarvam, OpenAI, Plivo) must be contractually bound to the same.
  - — [gevox Rule 8](https://www.gevox.in/dpdp/rule-8); [dpdprules.org](https://dpdprules.org/tools/retention-erasure); [Konfirmity](https://www.konfirmity.com/blog/dpdp-data-retention-and-erasure)
- Voice-AI calls that collect names, numbers or recordings fall under DPDP. Duties include notice, consent, use for the stated purpose only, security safeguards, breach reporting and erasure. Penalties run up to Rs 250 crore. — [Ringg compliance guide](https://www.ringg.ai/voice-ai-compliance-india)

### Inferences
- Driver phone numbers given by the truck owner are personal data of a third party (the driver) who has not consented to Bhaada. Under DPDP, Bhaada needs a lawful basis for processing them. Consent from the driver, or possibly "legitimate use" under s.7, are the candidate grounds, and whether s.7 covers this is uncertain. A practical approach: get notice and consent from the driver at first contact (e.g. a WhatsApp/SMS notice with an opt-out), limit use to trip coordination, and set a short retention period.
- The truck owner's own data needs an itemised notice (data collected, purpose, how to withdraw or complain). This can be given briefly at the start of the call and fully by SMS/WhatsApp link.
- Sending audio and transcripts to OpenAI (outside India) is a cross-border transfer. DPDP currently allows this unless a country is blacklisted, but SDF restrictions were also proposed. Confirm.

### Gaps
- No Khaitan/Trilegal/AZB/CAM primary memos were retrieved. Section 7 "legitimate use" applicability to driver data was not researched in depth.

## Part B3: AI disclosure, call recording consent, other 2025-2026 actions

### Takeaway
No Indian law found as of Oct-Dec 2026 requires business callers to disclose that the caller is an AI. RBI's FREE-AI report (Aug 2025) recommends disclosure for regulated entities, and the MeitY IT Rules amendment (in force 20 Feb 2026) on labelling synthetic media covers intermediaries, not business calls. India has no general statute requiring call-recording consent. The DPDP notice duty effectively requires telling people their call is recorded and why.

### Cited Findings
- AI disclosure:
  - No Indian rule requires AI disclosure on business calls (as of the 20 Oct 2026 guide).
  - RBI's FREE-AI report (13 Aug 2025) recommends telling customers when they deal with AI (RBI-regulated entities only).
  - MeitY's IT Rules amendment (in force 20 Feb 2026) requires intermediaries to label AI-generated audio and video, not business calls.
  - — [Ringg compliance guide](https://www.ringg.ai/voice-ai-compliance-india)
- Call recording: IRDAI requires insurers/telemarketers to record calls and inform customers. No general recording-consent law for other sectors was cited. Best practice is to announce recording and set a written retention period. — [Ringg compliance guide](https://www.ringg.ai/voice-ai-compliance-india)
- RBI recovery-agent rules (12 Aug 2022) bar recovery calls before 8am or after 7pm. These are relevant only if Bhaada ever does fleet-loan collections. — [Ringg compliance guide](https://www.ringg.ai/voice-ai-compliance-india)

### Inferences
- Disclosing the AI anyway ("Main Bhaada ki AI sahayak bol rahi hoon, yeh call record ho rahi hai") costs little. It likely lowers complaint rates, which matters because the TCCCPR enforcement trigger is complaint-driven, and it supports DPDP notice.

### Gaps
- No DoT circular specifically on AI voice agents was found. Whether the Telecommunications Act 2023 user-protection rules add anything for AI calls was not checked.
