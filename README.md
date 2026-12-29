# Skull-Coupled Payment Token That Compares Private and Overheard Answers to Free Scam Captives

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Digital Anthropology](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=digital-anthropology)

---

### Why We Invented This Technology
In 'digital arrest' scams, callers posing as police hold people, often older adults, on a video call for hours or days, forbid them to tell anyone, and drain their savings. India logged 22,151 complaints and about Rs 850 crore lost by 27 November 2026, or roughly Rs 3.8 lakh (about USD 4,000-4,500) per complaint, according to a Home Ministry status report covered by The Open Press (https://theopenpress.in/article/digital-arrest-scams-decline-victims-lose-rs-850-crore-2026). One Noida family was reportedly held for 38 days and lost Rs 3.21 crore (https://www.tribuneindia.com/news/delhi/noida-family-loses-rs-3-21-crore-in-38-day-digital-arrest-scam). Reach is modest and the government says cases have fallen since 2024, but the depth is severe: retirement money is lost along with trust and safety, and these counts only include people who complained. If nothing changes, tens of thousands of households a year could keep facing this. The new opening is ORACLE (arXiv 2605.16363, a preprint, May 2026, https://arxiv.org/abs/2605.16363), which reports earlier scam warnings with fewer false alarms by reading partial traces of phone app activity as they arrive, tested on 12 scam types drawn from telecom fraud cases and criminal records. That addresses detection but not rescue: a frightened person who believes the caller is the police may dismiss an on-screen warning, or be told to. Today's best options are awareness campaigns, helplines, account bans and phone scam alerts, and they mostly depend on the victim already doubting the caller. A timed 'kill switch' for long calls was proposed in India's Supreme Court case, but the searches found no sign that it has been rolled out. The gap sits between messaging apps, phone makers, banks, police and families, so nobody owns the hours when the victim is still on the call and the money can still be saved.

### The Innovation
## Abstract
Fake-police callers control the victim's phone, so any warning on it is seen, explained away or punished. This concept moves the warning into the victim's skull. A small bank token, held behind the ear to obtain a payment code, speaks through bone conduction that is matched to the head and mismatched to air. It asks silently what the bank also asks openly, and the wearer replies by thumb squeeze. The difference between the two sets of answers estimates how far surveillance is changing the customer's behaviour. Those answers travel inside an ordinary-looking code, so the coerced customer unknowingly carries the alarm out. The money pauses, a trusted person comes, and no call is monitored or cut.

## Background & Prior Work
Incumbent practice is phone warnings, staff questions and delays. RBI's April 2026 paper proposed [a one-hour delay on transfers above ₹10,000](https://telanganatoday.com/rbi-proposes-delay-for-digital-transfers-above-rs-10000-to-curb-rising-frauds), but captivity can last days. The closest patents cover [wearable-capable coercion checks](https://patents.google.com/patent/US11727408B2/en), [silent-alarm data inside passcodes](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8984609) and [private bone-conduction audio](https://patents.google.com/patent/US11176925B1/en). None, in the excerpts reviewed, compares private with overheard answers.

**Incumbent and margin:** against staff questions and phone warnings, this design adds a two-way channel the caller cannot overhear, which neither offers, at about 65 times lower sound pressure than speech.

**Basis:** conversation is about 60 dB SPL (recalled); the token's calculated bound is 24 dB SPL at 30 cm; 60 − 24 = 36 dB, and 10^(36/20) ≈ 65.

## Competitive Landscape & Strategic Edge
Banks, fraud-analytics vendors and phone platforms mostly analyse calls, transactions or behaviour, then display a warning or ask a question. Their blind spot is the audience: a coached customer answers for the scammer, not for the bank. More questions on the same channel simply collect more coached answers. Trusted-person approval helps, but the [reported November 2026 draft](https://pocketly.in/news/rbi-new-rules-stop-switch-trusted-person-bank-fraud) makes it voluntary, and victims are ordered to stay silent. This design uses the scammer's own incentive. He wants the payment, so he must let the victim complete the step that reaches her privately. It needs no call access, no phone-maker cooperation and no fraud-detection model.

## Core Concept
**Where it acts.** The token is required for a first payment to a new payee above ₹50,000 (cumulative over seven days) and for early closure of deposits. One version sits at branch counters for walk-in customers. The other is issued to consenting customers at home. A public label truthfully says: "Hold behind ear. Listen about two minutes for your code." An enrolled customer without the token must use a branch or accept a 24-hour hold. The token has no microphone, camera or radio.

**Matched to bone, mismatched to air.** A stock voice-coil exciter drives a 175 mm² contact plate. The magnet, CR123A cell and housing form a 60 g counter-mass, joined to the plate by a 2,000 N/m suspension. A holding force of 3–5 N compresses it about 2 mm. Skin over the mastoid behaves roughly as Z_s = R + K/(jω), with K ≈ 4.5×10⁵ N/m and R ≈ 20 N·s/m (approximate, from recall; to be measured). Plate mass is chosen so its reactance cancels skin stiffness:

m = K/(2πf₀)²

For f₀ ≈ 2.2 kHz, the centre of the consonant band, m ≈ 2.4 g. At that frequency the force reaching the skin is |Z_s|/R ≈ 1.9 times the drive force, a gain of 5–6 dB. A 10 g plate would lose about 9 dB instead. Speech is band-limited to 700–3,500 Hz, avoiding low frequencies where bone hearing needs much more force. The initial force budget is 0.024 N rms, roughly 45 dB above normal bone-conduction threshold at 1 kHz.

Airborne leakage comes mainly from housing recoil. Treating the back face as a monopole gives a conservative design rule:

p ≈ ρ·S·F/(4π·r·M)

With S = 24 cm², M = 60 g and r = 0.3 m, p ≈ 3×10⁻⁴ Pa, or 24 dB SPL. Leakage therefore falls with higher counter-mass and smaller area.

**Impedance phase as a privacy lock.** A scammer may order the victim to press the token against the phone or a table. Audio therefore plays only against something that behaves like a head. Faint 5 mN pilot tones at 300 and 600 Hz drive the plate, while a MEMS accelerometer measures its motion. Every 100 ms the controller computes Z_load = F/v − jωm.

| Contact | Estimated Z at 300 Hz | Phase | Audio |
|---|---|---|---|
| Mastoid | ~240 N·s/m | about −85° (spring) | On |
| 200 g phone | ~380 N·s/m | about +90° (mass) | Off |
| 18 mm board table | ~1,100 N·s/m | about 0° (resistive) | Off |
| Air | ~0 | undefined | Off |

Speech is enabled when fitted stiffness lies between 2×10⁵ and 9×10⁵ N/m and phase lies between −95° and −50° at both tones. It stops at the first failed reading.

**The paired experiment.** The bank openly asks its standard questions, by teller or app. The token privately asks the same four, answered with one squeeze for yes and two for no on a no-travel force pad hidden under the thumb:

- Two *sensitive* items: "Has anyone told you what to say today?" and "Have you been asked to keep this payment secret?"
- Two *neutral* items with bank-known answers of mixed polarity, such as "Is this your own account?"

Whether the open or the private round comes first is randomised, with the bank's system prompting the order. Only the caller's ability to overhear is deliberately changed, so each customer acts as her own control:

Δ = mean(sensitive answers changing from open "no" to private "yes") − mean(neutral errors)

The neutral items are negative controls. They subtract button mistakes and general differences between channels, and they expose anyone coached to answer "no" to everything. A genuine customer on a long call has no reason to answer differently, so the call itself never counts against her.

**Reaching a believer.** Arguing with someone who trusts the caller often fails, so the token makes predictions instead. It says, "Only you can hear this. Nobody has told me about your call." It then reads five scripted statements in shuffled order, plus one deliberately false control. Examples are "You were told not to tell your family," "You were shown a warrant on screen," and "You were promised the money back after checking." Let S be the number of true matches; a "yes" to the false control voids S. The same answers thus serve as evidence for the bank and as a demonstration to the victim that her "case" is a script. If S ≥ 3, the token explains that police do not arrest people by video, then plays a 20-second message recorded at enrolment by someone she chose. It ends: "You need not say anything. Give the code as normal."

**The code carries the answers out.** Four private answers (4 bits) and S or its void state (3 bits) form a 7-bit field, b:

code = Truncate₈(HMAC(K_token, counter ‖ b))

The bank tests 128 possible fields across three counter values. A random eight-digit number is accepted with probability 384/10⁸ ≈ 4×10⁻⁶. Question order is derived from the same key and counter, so the server can reconstruct it. Every outcome yields a normal-looking code.

**Release logic.**
1. Flag if Δ ≥ 0.5 or S ≥ 3. If both neutral answers are wrong, or S is void, repeat once, then refer to staff.
2. Show everyone the same truthful notice: "Received. First payments may take up to 24 hours."
3. Release unflagged payments after a random 0.5–4 hours, so an early delay reveals nothing.
4. Hold flagged payments. Within two hours, bank staff contact the nominated person by a separate number and ask for a visit in person. If unavailable, request a police welfare visit.
5. Release after an unobserved conversation confirms the customer's wishes.

## Physics & Logical Feasibility
Vibration enters tissue efficiently because the plate is tuned to tissue stiffness, whereas air presents at most about 0.07 N·s/m over the contact area. No energy is gained: matching only improves transfer. At an estimated 100 mW, a two-minute session uses 12 J, while a CR123A stores roughly 16 kJ. The 5 mN pilot produces about 4 mg of acceleration, against roughly 0.3 mg of sensor noise in a 10 Hz bandwidth.

If coerced customers admit each scripted statement with probability 0.7 and genuine customers with 0.05, independently, S ≥ 3 catches 84% and falsely flags about 0.1%. At 0.5 admission, it catches 50%. These are illustrative assumptions, not results. Δ provides a second route. Users with hearing loss may need 15 dB more output, raising leakage to about 39 dB at 30 cm; the phone should then be farther away.

## Implementation Readiness & Key Constraints
All parts are available: exciter, accelerometer, microcontroller, flash memory, force sensor and battery. Estimated development cost is $850,000: engineering $220,000, tooling and certification $130,000, bank integration $200,000, 2,500 devices $50,000, trial and ethics $150,000, contingency $100,000.

- **Months 0–4:** measure mastoid impedance, intelligibility and leakage on adults over 60, using phones at 10–100 cm.
- **Months 4–9:** harden keys, build the code verifier, and rehearse with actors playing callers.
- **Months 9–15:** install 500 counter units with one bank.
- **Months 15–24:** issue 2,000 home tokens.

The main dependencies are the bank's authority to pause flagged payments, local-language recordings and a response desk that meets the two-hour target.

## Utility & Purpose
The design serves people who are isolated, frightened and convinced they are helping the police, particularly older customers with savings in fixed deposits. It is immediately useful at a branch where the victim arrives with the caller listening from a pocket or handbag. Staff can follow their normal script while the token asks what they cannot safely say aloud. At home, it reaches a watched customer when payment is attempted. It cannot end captivity before then, nor protect accounts outside participating banks. It never records or inspects calls, and genuine callers experience no interruption. Being flagged causes a pause and a human visit, not an accusation.

## Potential Applications & Impact
The same handset could support private safety questions at pharmacies, clinics, remittance counters and benefits offices, where a controlling companion may be listening. Each setting would need its own safeguarding response. The impedance-phase lock could also give hearing-accessible authentication devices a way to stop speaking when removed from the head.

For digital anthropology, Δ offers a consent-based measure of how an unseen audience changes what people say, without recording the conversation. As an enabling technology, it lets institutions test interventions under real surveillance rather than relying on interviews after rescue. The broader shift is from detecting suspicious calls to measuring whether a customer can speak freely. That principle should outlast particular scam scripts, although the scripted statements will need regular updates.

## Market/Adoption Feasibility (If Applicable)
Estimated unit cost is $15–20 at 10,000 units. A counter unit serving 1,000 high-value new-payee transactions would therefore add about two cents each, excluding staff time and cleaning. Branch deployment comes first because it avoids mass distribution and helps customers who never enrolled. Home tokens can follow for customers who opt in. The code enters through existing one-time-code fields, though the verifier and payment rules need modification. RBI's proposed delays and customer controls make banks more receptive, but the drafts are not final authority for this workflow. Barriers include customer inconvenience, liability for delayed payments and reluctance to add hardware.

## Risk & Counterarguments
Publication lets scammers coach victims to deny everything. Mixed-polarity controls catch blanket answers, but careful coaching can still succeed. A victim may also reveal the message; the pause remains, although the caller may threaten her. Sessions therefore never ask her to confront him, and responders must treat threats as urgent. Padding a phone to imitate skin could defeat the phase lock and needs adversarial testing. An abusive relative could be the nominated contact, so customers need private enrolment and an alternative. Privacy law requires consent, short retention and no reuse of answers for credit decisions. Severe deafness, tremor and cognitive impairment require staff-supported alternatives.

## Open Questions & Future Research Directions
How widely does mastoid stiffness vary with age, hair and holding force? Can phone microphones recover leaked speech after noise suppression? Does Δ remain informative when victims sincerely volunteer the caller's instructions? A randomised study should compare a scripted-prediction message with prediction plus family voice, analysed by assignment, with customer-initiated cancellation as the outcome. Detecting an improvement from 40% to 60% needs about 100 flagged customers per arm at 80% power, so several banks may be required. An optional embodiment could add a radio alert, but this brings pairing, battery and discovery risks; the offline code remains primary.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. Bone-conduction privacy ([US11176925B1](https://patents.google.com/patent/US11176925B1/en)), passcode alarm channels ([US8984609](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8984609)) and wearable-capable coercion checks ([US11727408B2](https://patents.google.com/patent/US11727408B2/en)) are known and not claimed individually. The new mechanism is a payment-gated paired experiment: identical questions are answered overheard and unheard, corrected by negative controls, then used to control release. Its private condition is physically enforced by the sign and size of contact impedance, and its answers leave through the coerced user's own code. The searches found no disclosure of this combination. Only excerpts were reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [US11727408B2](https://patents.google.com/patent/US11727408B2/en), biometric coercion response
- [US8984609](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8984609), auxiliary passcode information
- [US11176925B1](https://patents.google.com/patent/US11176925B1/en), private bone conduction
- [US10455085B1](https://patents.google.com/patent/US10455085B1/en), real-time scam-call protection
- [RBI delay proposal, Telangana Today](https://telanganatoday.com/rbi-proposes-delay-for-digital-transfers-above-rs-10000-to-curb-rising-frauds)
- [November draft, Pocketly](https://pocketly.in/news/rbi-new-rules-stop-switch-trusted-person-bank-fraud) (secondary source)
- Recalled: ISO 389-3 (bone-conduction thresholds); IEC 60318-6 (mechanical coupler); RFC 4226 (HOTP)

**Prior art searched:**
1. "bone conduction one-time passcode token private audio duress response coerced customer bank transfer covert channel patent" (the tool reported running a shortened version). Used: US11176925B1, US8984609.
2. "digital arrest scam 2026 RBI banks delay high-value transfer trusted person approval kill switch bank staff stopped victims losses crore". Used: Telangana Today, Pocketly.
3. "patent detect customer coached or coerced by scammer listening on phone call, bank asks same question openly and through private tactile or bone conduction channel, compare answers, hold transfer without alerting scammer". Used: US11727408B2, US10455085B1.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/skull-coupled-payment-token-that-compares-private-and-overheard-answers-to-free-scam-captives)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-skull-coupled-payment-token-that-compares-private-and-overheard-answers-to-free-scam-captives)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-skull-coupled-payment-token-that-compares-private-and-overheard-answers-to-free-scam-captives)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Skull-Coupled-Payment-Token-That-Compares-Private-and-Overheard-Answers-to-Free-Scam-Captives.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Skull-Coupled-Payment-Token-That-Compares-Private-and-Overheard-Answer.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Skull-Coupled-Payment-Token-That-Compares-Private-and-Overheard-Answ.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/1VYi7YKvLVb8kPmyhPml5daB-ebepDUlrN3HYzRtetg)
- [View Implementation Guide on Arweave](https://arweave.net/qFgcgSbIu15bgS154Vz8FLcJoTx1s8xlAtHeDvr8zPk)

**Suggested Citation:**
> Unpatentable.org (2026). *Skull-Coupled Payment Token That Compares Private and Overheard Answers to Free Scam Captives.* Defensive Publication Series.
> https://unpatentable.org/innovation/skull-coupled-payment-token-that-compares-private-and-overheard-answers-to-free-scam-captives

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Digital Anthropology",
  "published": "2026-12-29",
  "arweave_main_tx": "1VYi7YKvLVb8kPmyhPml5daB-ebepDUlrN3HYzRtetg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "qFgcgSbIu15bgS154Vz8FLcJoTx1s8xlAtHeDvr8zPk",
  "value_unlocked": "$1B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
