# RWA Tokenization Framework — Operational Companion

## Version 2.4.1 — Public Release Edition (Errata)

**Author role: Founder and Principal Architect — Amirhossein Gorbaniyan**

**Date: 4 December 2026**

License: This document is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). You are free to share and adapt this Companion, including for commercial purposes, provided you give appropriate credit to the author. To view a copy of this license, visit https://creativecommons.org/licenses/by/4.0/.

---

## Preface: Purpose and Relationship to the Framework

This Companion is the operational companion to the RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan, Version 2.4.1 — Public Release Edition (Errata) (referred to throughout as "the Framework"). This Companion itself is Version 2.4.1 — Public Release Edition (Errata), dated 4 December 2026. It sets out the operational substance that supports implementation of the Framework: the detailed risk matrix, the full damage compensation reserve fund, asset-layer and registry operations, worked token models, the detailed redemption procedure, the responsibility matrix and government revenue model, jurisdictional adaptation examples, the implementation roadmap, the governance memorandum, the special-circumstances guide, the full simulation, the extended protocols, the education and public-trust operations, the soft-failure operations, and the lighter-weight company layer.

**Errata status.** Version 2.4.1 is a transparent correction release and supersedes Version 2.4 for future use. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026; this edition does not alter that submitted record. Detailed version history is in the Appendix.

The regulatory references in Section 8 and Framework Section 10 were source-audited on 4 December 2026. That audit is a source check, not independent legal verification; detailed legal checklists remain future work for adopters and licensed local counsel.

This Companion has the same status as the Framework: it is a technical-legal proposal, non-binding until its provisions are incorporated, by reference or in substance, into a duly executed Implementation Agreement between the parties concerned. It has never been tested in a live environment and is not endorsed by any government, central bank, or regulator. Adopting governments remain responsible for aligning the Framework and this Companion with their own legislation, with the support of licensed local counsel (Framework, Section 7.2).

This Companion supersedes the operational appendices and reserved-clauses lists of the earlier editions (Versions 1.19–1.22). No royalty, no veto, no logo licensing, and no staged identity disclosure applies under this edition; those provisions of Version 1.22 were removed in Version 2.0 and are not reintroduced here. The sole condition of use is attribution to the official document name, "RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan" (Framework, Section 6). "Founder and Principal Architect" is the author's role description only and is not part of the official document name.

Notice on modified versions and misuse. The same conditions stated in Framework Section 6.6 apply to this Companion: any modified version must be clearly marked as modified and must not present itself as the original; nothing in the license permits any person to imply the author's endorsement of any use; the author may request removal of his name from any version he considers a misuse, including any fraudulent or deceptive use; and the author bears no responsibility for modified versions or for any use made of them. The canonical version of this Companion is the version published by the author.

### Coverage of the Framework's future-provisions list

Framework Section 7.4 lists sixteen provisions. This Companion, Version 2.4.1, covers all sixteen, as mapped to Framework, Version 2.4.1:

| Framework §7.4 item | Companion section |
|---|---|
| 1. Damage Compensation Reserve Fund (full version) | Section 2 |
| 2. Detailed Risk Matrix | Section 1 |
| 3. Long-Term Governance Transition | Section 10.7 |
| 4. Full Comparative Examples | Section 8 |
| 5. Full Implementation Roadmap | Section 9 |
| 6. Full Governance Memorandum | Section 10 |
| 7. Special Circumstances Guide | Section 11 |
| 8. Full Simulation | Section 12 |
| 9. Force Majeure — Extended Version | Section 13.1 |
| 10. Severability — Extended Version | Section 13.2 |
| 11. Mechanism for Submitting Development Proposals | Section 10.6 |
| 12. Emergency Continuity Protocol — Extended Version | Section 13.3 |
| 13. Global Transparency Ledger Mechanism | Section 13.4 |
| 14. Graduated Hardship Extension for Fixed Terms Under Special Circumstances | Section 11.5 |
| 15. Individual-Initiated Tokenization Mechanism, for the purpose of generating long-term income, including consent requirements, valuation, and gradual or full sale models | Section 5.5 |
| 16. A second, lighter-weight layer of this document for companies and manufacturers (distinct from the sovereign-governance layer for governments), reconciled with the actual findings of pilot-phase reporting | Section 16 |

Two further Framework sections have Companion counterparts outside the §7.4 list: Framework Section 3.4 (Education and Public Trust Layer) is developed in Section 14, and Framework Section 13 (Soft Failure Protocol) is developed in Section 15. Framework Section 13.2 (registry disruption) is developed in Section 13.5 of this Companion, and mirrored in Section 15.3.

### A note on sources

This Companion is reconstructed from the operational archive of Versions 1.19–1.21. Where the archive held a complete text (the risk matrix, the compensation fund, the governance provisions, the simulation), it is translated in full. Where the archive held only an outline (the comparative examples, the implementation roadmap, the extended protocols), the Companion develops that outline from the Framework's own provisions and says so in the text. The per-jurisdiction statute and licence references in Section 8.3 are drawn from the regulation research, and detailed legal checklists remain future work for adopters and local counsel; the Section 9.1 budget template lists cost categories only and invents no figures; the Section 12.8 five-year projection is illustrative, with stated assumptions. Sections 14 and 15 are developed from Framework Sections 3.4 and 13 respectively: the archive held no operational detail for the education program or for soft-failure handling, so these sections build directly on the Framework's own provisions. Sections 5.5, 11.5, and 16 are new in Version 2.1, drafted from the Framework's own descriptions and principles; the archive held no operational material for them.

New figures introduced in the previous edition — including the risk add-on, the per-claim and aggregate caps, the 90-day replenishment period, the 90-day Interim Trustee term, and the liquidity buffer and standby facility requirements — are proposed pilot requirements to be set by the national regulator, not statements of existing law. They are labelled as proposed wherever they appear. New figures introduced in this edition — the initial capitalisation amount and the Funding Adequacy Certificate (Section 2.10), and the offline-recovery identifiers in Section 13.5 — are likewise proposed pilot requirements set by the national regulator, not statements of existing law.

Cross-references in this Companion use a marker convention: references that name the Framework — of the form "Framework, Section X" in parenthetical citations or "Framework Section X" in running prose — are to the Framework, Version 2.4.1, which is the current Framework edition accompanying this Companion, Version 2.4.1; bare references of the form "Section X" are to sections of this Companion, Version 2.4.1. The two documents share section numbering (for example, "Section 12" is the simulation in both), so the "Framework" marker is what distinguishes them.

---

## Table of Contents

1. Detailed Risk Matrix
2. Damage Compensation Reserve Fund (Full Version)
3. Asset-Layer Operations
4. Registry and Market Operations
5. Token Models in Operation
6. Redemption Procedure (Detailed)
7. Responsibility Matrix and Government Revenue Model
8. Comparative Examples — Jurisdictional Adaptation
9. Implementation Roadmap — Phases 0–5
10. Governance Memorandum
11. Special Circumstances Guide
12. Full Simulation — Singapore
13. Extended Protocols
14. Education and Public Trust — Operations
15. Soft Failure — Operations
16. Lighter-Weight Layer for Companies and Manufacturers
- Concluding Note

---

## 1. Detailed Risk Matrix

This section is the Detailed Risk Matrix (Framework, Section 7.4, Item 2). It covers the operational phase; the risks specific to the pilot phase are set out in Framework Section 12.1. Likelihood and severity are assessed before mitigation, using the method in Section 1.1; the residual level is assessed after the stated mitigation is applied, and is re-measured by the same method.

### 1.1 Risk Scoring Methodology

Every rating in the matrix is produced by the same method, so a rating can be checked, challenged, and re-scored. The method is judgement-based, not a certification.

**Scales.** Likelihood is the assessed probability within the next 12 months: **Low (1)** — under 10%, no occurrence in comparable pilots or markets; **Medium (2)** — 10–40%, or occurred in comparable settings; **High (3)** — over 40%, or occurred repeatedly. Impact is the severity if it occurs: **Low (1)** — absorbable within normal operating revenue, no interruption to trading or redemption; **Medium (2)** — draws on the Fund (Section 2) or interrupts trading or redemption for a limited period, without a stop condition; **High (3)** — exceeds the Fund's balance, causes loss of redemption capability, or triggers a stop condition (Framework, Section 2.6).

**Data.** Each score must state its data: the incident log and soft-failure test results (Section 15.7); audit findings and custody oversight reports (Section 3.1); valuation records, including appraisal discrepancies (Section 3.2); registry and platform records, including settlement times and redemption volumes (Sections 4.1, 6); the Fund's balance, claims history, and stress-test results (Sections 2.5, 2.9). Where no local data exists — as in a first pilot — the score must say so and rest on the closest comparable setting, named. A score with no stated data source is an assertion, and the regulator must not accept it.

**Who verifies.** The risk owner named in the matrix proposes the scores, with data and reasoning in writing. Verification is independent of the proposer: the independent auditor verifies operational and financial risks, and the national regulator confirms the scores before issuance and at each annual review, and may require a re-score.

**How residual risk is measured.** Residual risk is measured by re-scoring after mitigation, not by asserting that mitigation works. For each mitigation the assessor records whether it reduces likelihood, impact, or both, and by how much; the evidence that it is in place and operating (a passed liquidity test, Section 6.5; a named and funded backstop; a completed independent verification, Section 13.5); and the residual scores. The rating is read from the score (likelihood × impact): 1–2 **Low**, 3 **Low–Medium**, 4 **Medium–Low**, 6 **Medium**, 9 **High**. Paper-only mitigation reduces no score. Scores are reviewed at least annually and on any material change; a failed test re-opens the affected scores at once.

### 1.2 Worked example — liquidity risk: justifying the Medium–Low residual rating

The liquidity-risk row rates inherent likelihood **Medium (2)** and inherent impact **High (3)**, an inherent score of 6 (Medium). Likelihood is Medium because the pilot record itself identifies limited liquidity as a potential risk of a small secondary market (Framework, Section 12.1): few participating traders, projected daily volume of 10,000 tokens, 5% of the total (Section 12.5), and a surge in redemption requests listed as a soft-failure trigger (Section 15.2). Impact is High because failure of redemption funding is a stop condition under Framework Section 2.6, item 7 (loss of redemption capability).

The mitigations — the mandatory liquidity specification with a named funding source and designated backstop (Section 6.5), the redemption queue and anti-run mechanism (Sections 6.2, 6.5), and failure to pay as a stop condition — are assessed as reducing **impact**, not likelihood: they do not make a demand surge less likely, but they contain its consequences (published payment order, temporary crisis limits, funds in a defined order, new issuance halted and the queue frozen). On the evidence that they are in place — funding pre-agreed and pre-tested before go-live, the buffer named with its amount or formula, the backstop named in the issuance terms (Section 6.5) — impact falls from High (3) to Medium (2): a surge can still interrupt redemption timing, but it is handled in an orderly, published sequence rather than as an uncontrolled loss exceeding the Fund's balance. Residual likelihood stays Medium (2) and residual impact is Medium (2): a residual score of 4, **Medium–Low**.

**Correction rule.** The rating holds only while the evidence holds. If the verifier finds the funding source was not pre-tested, the buffer has no stated amount or formula, or the backstop has no defined obligation, the impact reduction is withdrawn: impact returns to High (3), the score becomes 6, and the rating must be corrected to **Medium** and reported to the regulator and in the next transparency report.

---

## 2. Damage Compensation Reserve Fund (Full Version)

This section is the full version of the Damage Compensation Reserve Fund (Framework, Section 7.4, Item 1). It builds on the pilot-specific escrow in Framework Section 3.1 and applies to the operational phase. This section was substantially revised in the previous edition: the 0.5% flat rate is retired as the sole rule, the EU deposit-guarantee analogy is deleted, and the tail-risk model is corrected so that there is no ultimate backstop. This edition adds the Initial Capitalisation Mechanism (Section 2.10) and requires the annual stress test to be independent (Section 2.9).

### 2.1 Purpose

The Fund compensates losses arising from custodian default or operational disruption of a licensed platform. It does not compensate ordinary market price fluctuations or the physical loss of an asset: price risk rests with the investor, and physical loss is covered by the custodian's insurance at full asset value (Framework, Section 3.1). The Fund is capped at its balance: it pays no more than it holds, and no party — including the government — guarantees payments beyond the Fund's balance (see Section 2.7).

### 2.2 Pilot escrow and operational fund distinguished

- **Pilot escrow:** during the pilot, the parties open an escrow account, held with a third party and supervised by the regulatory authority, equal to at least the risk-based minimum set out in Section 2.4 — a pilot floor of 0.5% of the value of the tokenized assets plus a regulator-set risk add-on (Framework, Section 3.1). The figure for each pilot is set by the national regulator in writing before issuance.
- **Operational fund:** during the operational phase, the Fund is maintained on a flow basis, as set out in Section 2.3 below. The pilot escrow is folded into the operational fund at the start of the operational phase or returned, as the Implementation Agreement provides.

### 2.3 Funding

The Fund is funded from three sources:

- **Automatic levy:** at least 0.1% of all registration and transaction fees is allocated automatically to the Fund.
- **Annual membership:** licensed institutions (each custodian or trading platform) pay an annual membership contribution (indicative figure from the archive: USD 1,000 per institution; the exact figure is set by the adopting government).
- **Compliance fines:** fines levied for breaches of the Framework's rules are paid into the Fund.

Fee income is variable (Section 12.5); any shortfall against the risk-based minimum is met under the Initial Capitalisation Mechanism (Section 2.10), never from government funds.

### 2.4 Minimum threshold — risk-based

The minimum threshold of the Fund is risk-based. It is set by the national regulator for each pilot and for the operational phase, in writing, before issuance, and reviewed at least annually. The rule is:

**Risk-based minimum = pilot floor of 0.5% of the value of the tokenized assets PLUS a regulator-set risk add-on.**

The risk add-on is set by the national regulator on the basis of the following inputs, assessed per asset and per pilot (see also Section 3.5):

- **Asset class:** the type of asset and its inherent risk (for example, a standardised warehoused commodity versus a unique, illiquid, or hard-to-value asset);
- **Custodian concentration:** the share of total tokenized value held by a single custodian, and the number of custodians operating in the jurisdiction (see the concentration cap in Section 3.1);
- **Valuation uncertainty:** the reliability and frequency of valuation, the size of past appraisal discrepancies, and the availability of independent appraisers;
- **Operational history:** the track record of the custodian, registry, and platform concerned, including prior incidents, audit findings, and compliance history.

The regulator states the add-on figure, and the reasoning for it, in writing before issuance. The add-on may be zero only where the regulator so determines in writing on the basis of the four inputs above; it is not zero by default. The minimum is revised for the operational phase on the basis of the risk assessment of each asset and the determination of the national regulator.

**The EU Deposit Guarantee Directive analogy is deleted.** Earlier editions justified the 0.5% pilot ratio by reference to Directive 2014/49/EU (the EU Deposit Guarantee Schemes Directive), Article 10, which sets the target level for deposit guarantee schemes at 0.8% of covered deposits, with a minimum reduced target level of 0.5% in justified cases. That analogy is not comparable and is withdrawn as a justification. Bank deposits are standardised monetary claims on a bank; a tokenized real-world asset is a claim linked to a specific physical asset carrying custody risk, valuation risk, and legal risk that have no counterpart in a deposit guarantee scheme. The 0.5% figure is retained only as a pilot floor — a proposed pilot requirement set by the national regulator — not as a figure derived from deposit-guarantee practice, and not as law. The Directive does not govern this Framework.

**Worked example — why the floor alone is insufficient.** Take the Singapore pilot asset (Section 12.1): an aluminium warehouse valued at SGD 2,000,000, approximately USD 1.5 million. The 0.5% pilot floor on that asset is approximately USD 7,500. That sum is insufficient on its own as compensation for custodian default or operational disruption: a single custody failure, a valuation dispute, or a platform outage affecting that asset could produce losses many times larger than USD 7,500, and the Fund would be exhausted by a single modest claim. The floor is therefore only a starting point. The regulator must set a risk add-on for the pilot — taking account of the asset class (warehoused commodity), custodian concentration (a single custodian holding 100% of the pilot asset's value in Phase A), valuation uncertainty, and the parties' operational history — and must state the resulting total figure in writing before issuance. The worked example shows why a flat 0.5% rate cannot be the sole rule.

### 2.5 Management

The Fund is administered by an independent auditor appointed by the board of the community governance body, where one exists, or by the adopting government. A financial report on the Fund is presented annually to the adopting governments. The Fund's accounts are kept separate from the operating accounts of any custodian, platform, or governance body.

**Annual public reporting of the balance.** The Fund administrator publishes, at least annually, a public report stating: the Fund's balance; the risk-based minimum in force and the add-on figure set by the regulator; contributions received (levy, membership, fines); any claims paid, with the per-claim and aggregate caps applied (Section 2.6); any draw and the replenishment status (Section 2.8); and the result of the annual stress test (Section 2.9). The report is included in the transparency reporting under Section 14.4.

### 2.6 Activation and caps

The Fund is activated on the default of a custodian or a trading platform, or on operational disruption that causes loss to token holders. Claims are assessed by the independent auditor against documented loss; payment is limited to the loss actually suffered and to the balance available in the Fund.

Two caps apply, both set by the national regulator in writing before issuance and published to token holders (these are proposed pilot requirements set by the national regulator, not law):

- **Per-claim cap:** the maximum payable on any single claim, expressed as an amount or as a proportion of the Fund's balance at the time of the claim.
- **Aggregate cap:** the maximum payable in total in respect of a single event or in a single reporting period, which may not exceed the Fund's balance.

Where valid claims exceed the aggregate cap, the auditor pays claims pro rata up to the cap, in the order the regulator prescribes, and records the unpaid balance. The unpaid balance is not a debt of the government and is not guaranteed by any party (see Section 2.7). The interaction with redemption payment failure is set out in Section 6.5: a redemption payment failure is first a matter for the redemption obligor, the liquidity backstop, and the cure and escalation procedure; the Fund is not a redemption funding source.

### 2.7 Extreme tail risk — no ultimate backstop

For losses exceeding the Fund's balance (extreme tail risk), there is no ultimate backstop. This corrects the tail-risk model in earlier editions, which provided for emergency national injection or international insurance as a contingency of last resort. That provision is deleted. The position in this edition is:

- **The Fund is capped at its balance.** It pays no more than it holds.
- **The government does not guarantee the Fund.** No emergency national injection is provided for, and no government guarantee of any kind attaches to the Fund, to redemptions, or to token values.
- **Physical loss is covered by insurance at full asset value.** The custodian is required, separately from the Fund, to hold insurance against physical loss of the tokenized asset at full asset value (Framework, Section 3.1). Physical loss is therefore not a claim on the Fund.
- **Custodian liability insurance is separate and mandatory.** The custodian must also maintain professional-indemnity, fidelity/crime, and, where available on commercially reasonable terms, cyber insurance with a licensed insurer, at a minimum limit set in writing by the national regulator before issuance by reference to custodied value and operational risk. Material exclusions, deductibles, aggregate limits, and claims-made conditions must be disclosed to the regulator and summarised for token holders before issuance, and the certificate and continued cover verified at least annually and on any material change (Framework, Section 3.1). This cover does not substitute for segregation, bankruptcy-remoteness, Independent Custody Oversight, or the Fund; the Fund remains first-loss operational compensation capped at its balance, not a guarantee of principal.
- **Custodian default beyond the Fund is borne under insolvency and priority rules.** Losses from a custodian default that exceed the Fund's balance are borne in accordance with the insolvency and priority rules of the host jurisdiction and the legal-rights and asset-linkage model (Framework, Section 4.4): tokenized assets are held bankruptcy-remote from the custodian's own estate, and token holders hold legal priority in insolvency as the Implementation Agreement and host law provide. The Fund does not substitute for those rules, and no party is obliged to make up the shortfall.

The following model is suggested, not mandatory, for the orderly handling of a loss that exceeds the Fund's balance; its trigger, decision-maker, and process must be defined before the operational phase begins:

- **Trigger:** losses exceeding the Fund's balance, confirmed by the independent auditor.
- **Decision-maker:** the national regulator, acting on the auditor's assessment, with notice to the adopting governments and to token holders.
- **Process:** the auditor applies the per-claim and aggregate caps (Section 2.6), pays pro rata up to the Fund's balance, records the unpaid balance, and refers the matter to the insolvency and priority process under Framework Section 4.4. The regulator publishes a report on the event. No injection, guarantee, or make-whole payment is implied by this process.

### 2.8 Replenishment

After any draw on the Fund, the Fund must be replenished to its risk-based minimum within 90 days of the draw (proposed pilot requirement set by the national regulator, not law). Replenishment is funded from the levy (Section 2.3) and, where the Implementation Agreement so provides, from additional contributions by the licensed institutions concerned. If the Fund is not replenished within 90 days, the fund administrator reports the shortfall to the national regulator, and the shortfall is a soft-failure trigger (Section 15.2) and is reported in the next transparency report (Section 14.4). The regulator may suspend new issuance until replenishment is complete.

### 2.9 Annual stress test — independent

The Fund is subject to an annual stress test, commissioned by the national regulator. The stress test must be **independent**: it is performed by a party independent of the issuer, the custodian, the platform, and the registry — never by the issuer itself, and never by a party that designed, operates, or profits from the arrangements being tested. Independence means: (a) no financial interest in the issuer, custodian, platform, or registry, and no fee contingent on the outcome; (b) the tester did not design the Fund's rules, the liquidity specification, or the valuations under test; (c) access to the Fund's accounts, claims history, custody and valuation records, and registry data, reporting directly to the regulator, not through the issuer; and (d) appointment by the regulator, with appointment, scope, and fee recorded in writing. An issuer-run test does not satisfy this section.

The test is performed annually, before go-live of the operational phase, and again on any material change (new asset class, change of custodian, draw on the Fund, failed liquidity test under Section 6.5). It assesses whether the Fund's balance, at its risk-based minimum, would cover plausible loss scenarios — single-custodian default, simultaneous operational disruption, valuation failure — and whether the risk add-on (Section 2.4) remains adequate; the same independence requirement applies to the Singapore model (Section 12.9). Results go to the regulator and are summarised in the annual public report (Section 2.5). Where the minimum is shown inadequate, the regulator revises the add-on in writing, and any shortfall before the operational phase is dealt with under Section 2.10, or under replenishment (Section 2.8) after a draw.

### 2.10 Initial Capitalisation Mechanism — proof of funding adequacy before the operational phase

The funding sources in Section 2.3 — the 0.1% levy on fees, annual membership, and fines — are flow income, and in a first pilot projected, not observed, income: the Singapore simulation projects annual transaction fees of SGD 50,000 on the Phase A asset (Section 12.5), of which the 0.1% levy is a small fraction. That flow cannot capitalise a Fund whose minimum is set per asset (Section 2.4): on the Singapore asset the 0.5% floor alone is SGD 10,000, plus the add-on. This section closes that gap, for the transition from pilot escrow to operational fund (Section 2.2).

**Who funds the initial shortfall.** If projected fee income over the first 12 months of the operational phase is insufficient to reach the risk-based minimum, the shortfall — the **Initial Capitalisation Amount**: the risk-based minimum, minus the Fund balance carried over from the pilot escrow, minus projected 12-month fee income, each figure stated in writing — is funded by the pilot parties, in this order, and by no other party: (1) **the issuer**, by an upfront contribution stated in the Implementation Agreement; then (2) **the licensed institutions concerned** (each custodian and platform), by a capitalisation levy apportioned by the value each custodies or the volume each trades, as the Agreement provides; then (3) **a standby facility named in the Agreement**, where one has been agreed, drawn only to the extent the first two sources fall short. The government does not fund the shortfall, under any circumstances: it does not guarantee the Fund (Section 2.7), does not fund redemptions (Section 6.5), and does not act as liquidity backstop. Amounts and dates are stated in writing before the operational phase begins.

**Proof of funding adequacy — required before the operational phase.** The operational phase may not begin until the regulator has received and approved a **Funding Adequacy Certificate**, signed by the independent auditor (Section 2.5), stating the risk-based minimum and add-on, the Fund balance carried over from the pilot escrow, projected 12-month fee income with assumptions stated (the Singapore projection in Section 12.5 or the pilot's actual trading record as its basis), the Initial Capitalisation Amount if any and the contributions received or irrevocably committed against it by source, and the auditor's opinion that the Fund will hold at least the risk-based minimum on the first day of the operational phase. If the Certificate is not provided or not approved, the operational phase does not begin, the pilot escrow remains in place or is returned as the Agreement provides, and no new issuance takes place under operational-phase rules. Where the parties cannot fund the Amount, the operational phase is deferred, not underwritten. The Fund is never operated below its risk-based minimum on expected future fee income.

---

## 3. Asset-Layer Operations

This section gives the operational detail for the off-chain asset layer (Framework, Section 3.1).

### 3.1 Custody

- Assets are held by a licensed primary custodian (the direct physical custodian of the asset), subject to Independent Custody Oversight — independent verification and oversight of the primary custodian's actions, performed by a party independent of the primary custodian.
- **Custodian succession:** where a custodian becomes insolvent, loses its licence, or is operationally incapacitated, the national regulator appoints a successor custodian. Transfer is orderly and under the regulator's supervision: an inventory of the assets, verification of their condition, and an update of the registry record. The Independent Custody Oversight verifies the transfer and the asset's condition. Insurance cover and the escrow arrangements continue without interruption during the transfer (Framework, Section 3.1).
- **Custodian insurance:** the custodian holds (a) physical-loss insurance at full asset value and (b) separate professional-indemnity, fidelity/crime, and, where available on commercially reasonable terms, cyber insurance at the regulator-set minimum limit, with material exclusions disclosed before issuance and cover verified at least annually (Framework, Section 3.1; Section 2.7). Neither policy substitutes for segregation or bankruptcy-remoteness.
- **Concentration cap (operational phase):** in the operational phase, once four or more custodians operate in a jurisdiction, no single custodian holds more than 30% of the total value of tokenized assets in that jurisdiction, unless the national regulator approves a higher limit in writing. The cap does not apply to the pilot phase, in which the primary custodian necessarily holds the whole of a single asset's value.

### 3.2 Valuation

- For assets exceeding USD 10 million, at least two independent appraisers licensed by the national regulator are required. A discrepancy exceeding 5% triggers a third appraiser; the final value is the weighted average of the two closest appraisals.
- **Frequency:** valuation is repeated annually for illiquid assets and every six months for high-volatility assets, or more frequently if the regulator requires it.
- **Cost:** the cost of valuation is borne by the token issuer.

### 3.3 Micro-asset tokenization

Assets valued below USD 500,000 may be tokenized under simplified rules:

- Valuation by regional statistical method and sampling is permitted, in place of a full individual appraisal.
- A minimum of 10,000 tokens must be issued for the asset.
- Token holders hold economic rights only; they have no voting or management rights in the underlying asset.

### 3.4 Disclosure and audit

- Full disclosure of the asset's legal status, liabilities, and environmental (ESG) obligations is required before issuance.
- Periodic financial and environmental audits of the custodied assets are required; the frequency is set by the national regulator.

### 3.5 Risk-add-on inputs for the regulator

The national regulator uses the following inputs when setting the risk add-on for the Damage Compensation Reserve Fund (Section 2.4) and when assessing the risk of each asset and pilot. These inputs are assessed per asset and per pilot, and the regulator's determination is made in writing before issuance:

- **Asset class:** the type of asset and its inherent risk — a standardised warehoused commodity, a unique or indivisible asset, a residential unit, an industrial asset — including its liquidity, its susceptibility to physical damage, and the complexity of its legal title.
- **Custodian concentration:** the share of total tokenized value held by a single custodian; the number of custodians operating in the jurisdiction; and whether the pilot phase necessarily concentrates 100% of an asset's value with one custodian (Section 3.1).
- **Valuation uncertainty:** the reliability and frequency of valuation; the size of past appraisal discrepancies and whether a third appraiser was triggered (Section 3.2); the availability of independent appraisers; and, for micro-assets, the use of statistical or sampling valuation (Section 3.3).
- **Operational history:** the track record of the custodian, registry, and platform concerned, including prior incidents, audit findings, compliance history, and the results of the soft-failure test (Section 15.7) and of any prior stress test (Section 2.9).

The regulator records the assessment of each input and the resulting add-on figure in the pilot file. The assessment is revisited at least annually and whenever a material change occurs — for example, a change of custodian, a new asset class, or an incident.

---

## 4. Registry and Market Operations

This section gives the operational detail for the sovereign registry layer and the regulated market layer (Framework, Sections 3.2 and 3.3).

### 4.1 Registry — minimum common requirements

In addition to the requirements in Framework Section 3.2 (supervision by the national authority, free choice of technology, maximum settlement time of T+2 business days, secure API for regulatory access):

- **Audit reporting:** the registry must be capable of issuing audit reports on the basis of ISO 27001 or an equivalent standard.
- **Cryptographic storage:** records are stored encrypted, with the ability to upgrade to post-quantum algorithms.
- **Dual confirmation:** the creation and the destruction (burning) of tokens each require confirmation by two authorized parties.
- **Convergence readiness:** the registry should be designed to converge with central bank digital currencies (CBDCs), authorized stablecoins, and tokenized deposits, where the jurisdiction permits them.
- **Role-based access control (RBAC):** registry functions are subject to role-based access control, with least-privilege access (Framework, Section 3.5).
- **Event logging:** all registry operations are recorded in an immutable event log.
- **Key management:** procedures cover generation, storage, rotation, and recovery of keys, without prescribing algorithms.
- **Backup and recovery:** backup and recovery procedures are in place, with tested restore procedures.
- **Data separation:** identity (KYC) data is separated from transaction data.
- **Incident reporting:** security incidents are reported to the regulator without undue delay.
- **Independent security review:** an independent security review is conducted before go-live and periodically thereafter.

### 4.2 Market — anti-fraud protection system

The following ten-layer protection system applies to all licensed platforms and issuers. Layers 1–5 and 7–8 restate obligations already in the Framework; layers 6, 9, and 10 are operational recommendations of this Companion.

| Layer | Mechanism | Responsible party |
|---|---|---|
| 1 | Licensed custodian holds the physical asset or commodity | Independent licensed custodian |
| 2 | Independent valuation: two appraisers, with a third on a discrepancy above 5% | Licensed appraisers |
| 3 | Mandatory physical-loss insurance at full asset value, plus separate custodian professional-indemnity/fidelity/crime (and cyber where available) insurance at the regulator-set limit | Licensed insurer; custodian arranges cover; regulator verifies certificate and exclusions |
| 4 | Periodic audit of inventory and asset condition | Independent auditor |
| 5 | Supervisory API giving the national regulator online access to registry data | Licensed registry |
| 6 | Daily volatility cap on the trading platform, to prevent artificial bubbles and sudden collapses | Licensed platform |
| 7 | Damage Compensation Reserve Fund (Section 2) | Fund administrator |
| 8 | Strict KYC/AML identification of buyers and sellers | Licensed platform |
| 9 | Initial purchase cap: for fungible token issuances, no single buyer may acquire more than 20% of an asset's tokens at issuance, to prevent monopolization (not applicable to non-fungible tokens, each of which represents 100% of its asset) | Licensed registry |
| 10 | Full transparency: all transactions traceable on the registry (blockchain or DLT where used) | Licensed registry |

### 4.3 Market operations

- Trading is permitted only on licensed platforms. AML/KYC is enforced automatically, and applicable taxes are applied at the time of the transaction.
- The national regulator has access to a live supervisory dashboard.
- The government bears no obligation to provide liquidity.

### 4.4 Verifiable-attestation identity model

This section was introduced in the previous edition. It gives the operational identity model for the registry and market layers, consistent with the data-protection requirements of Framework Section 3.5.

- **Identity data is held only by the licensed KYC provider.** Personal identity data collected for AML/KYC purposes — names, identification documents, addresses, and verification records — is held only by the licensed KYC provider that performed the verification. It is not held by the platform, the registry, or the custodian as a matter of course.
- **The platform and the registry receive only an attestation.** The KYC provider issues a verifiable attestation to the platform and the registry stating only what is needed to permit or refuse a transaction: whether the person is eligible or not, the person's jurisdiction, and any applicable limits (for example, a purchase cap or a jurisdictional restriction). The attestation carries a reference that allows the KYC provider to re-identify the person if lawfully required, but the reference itself discloses no personal data.
- **No raw identity in transaction data.** Transaction data — registry entries, transfer records, settlement records, and the immutable event log (Section 4.1) — contains no raw identity data. A transaction is recorded against the attestation reference and the wallet or account identifier, not against the person's name or documents.
- **Regulator access only via lawful process.** The regulator does not have routine access to raw identity data. It may obtain identity data from the KYC provider only through lawful process under the law of the host jurisdiction — for example, a court order, a statutory information request, or an equivalent lawful authority — and only to the extent that process requires. The supervisory API (Section 4.2, layer 5) gives the regulator access to registry and transaction data, not to raw identity data.
- **No zero-knowledge claim is made.** This Companion does not claim that the attestation model uses zero-knowledge proofs or any other specific cryptographic technique. The model is an organisational and procedural separation — identity held by one licensed party, attestations passed to the others — and it must not be described to investors or regulators as zero-knowledge or as anonymous. The KYC provider's verification procedures, the attestation format, and the lawful-process route for regulator access are set out in the Implementation Agreement and confirmed with local counsel before issuance.

### 4.5 Token-native minimum and the honest value of tokenisation

This section was introduced in the previous edition. It states the token-native minimum (Framework, Section 3.6) and what tokenisation does and does not add where a traditional centralised system is used.

The registry, whether built on DLT or on a traditional centralised system, must satisfy the following token-native minimum:

- **The registry is the authoritative record** of who holds which tokens and in what quantity; no separate paper or platform record overrides it.
- **Fractional transfer** is supported: a holding may be transferred in part, down to the smallest token unit defined at issuance.
- **Programmable transfer restrictions are enforced at the registry:** restrictions set in the issuance terms — for example, eligibility limits, jurisdictional limits, the initial purchase cap (Section 4.2, layer 9), and any lock-up — are enforced by the registry itself at the point of transfer, not left to the good faith of the parties.
- **An immutable audit log** records every issuance, transfer, redemption, and administrative change, and cannot be altered or deleted (Framework, Section 3.5).
- **A supervisory API** gives the national regulator online access to registry data (Section 4.2, layer 5).

**Honest statement of distinct value.** Where the registry is a traditional centralised system rather than a distributed ledger, this Companion states honestly that the distinct value of tokenisation, compared with classic securitisation, is fractional ownership, auditability, and registry discipline — the ability to hold and transfer small fractions of a specific asset, with every holding and transfer recorded in a single authoritative, auditable registry under transfer restrictions enforced at the registry. It is not settlement speed: the maximum settlement time of T+2 business days is a ceiling, not a speed advantage, and a traditional centralised registry settles no faster than the settlement system it is built on. Adopters must not claim that tokenisation under this Framework delivers faster settlement, disintermediation, or any other benefit that the chosen registry technology does not in fact provide. T+2 is a ceiling that every registry must meet; it is suspended only during a disruption, under Section 13.5, and any suspension is disclosed.

---

## 5. Token Models in Operation

This section gives worked examples for the token legal model (Framework, Section 4). The legal substance is in the Framework; this section shows how the models operate in practice.

### 5.1 Fungible tokens (FT) — gradual ownership

Framework Section 4.1 permits gradual purchase: the total number of tokens for an asset is set at issuance, and — for example — 1,000 tokens may represent 100% ownership of an asset.

**Co-Ownership Deed — required before issuance.** For any residential or fractional asset offered under gradual ownership, a per-asset Co-Ownership Deed must be confirmed by local counsel before issuance. The deed is a condition of issuance, not a matter to be settled after tokens are sold. It must cover, at minimum:

- maintenance and service charges: who pays them, in what proportion, and what happens on non-payment;
- tax on each transfer: which taxes arise on each token transfer and who bears them;
- use and occupation rights: who may occupy or use the asset, on what terms, and how use is allocated among co-owners;
- holder death and inheritance: how a deceased holder's tokens pass, and how the successor's rights are recorded;
- holder or intermediary bankruptcy: how the tokens and the underlying asset are treated if a holder, the issuer, or an intermediary becomes insolvent, consistent with Framework Section 4.4;
- co-owner disputes: the forum and procedure for disputes between co-owners, consistent with the three levels of dispute resolution (Framework, Section 3.3);
- exit: how a holder exits — sale on the secondary market, redemption under Section 6, or title transfer on reaching 100% — and any notice periods or pre-emption rights.

The deed must be confirmed by licensed local counsel in the host jurisdiction before issuance, and a summary of its terms must be disclosed to investors before their first purchase (Section 14.7). Where local law does not permit a deed of this kind, gradual ownership of that asset does not proceed.

**Restriction to Phase B / operational phase for housing.** Gradual ownership of housing — residential units acquired progressively by occupants or small investors — is restricted to Phase B of the pilot and to the operational phase. It is NOT permitted in Phase A. Phase A tests a single non-residential asset (Section 12.1) and does not test the co-ownership, occupation, tax, and inheritance questions that housing raises. Housing gradual ownership may begin only after Phase A success against the Phase A gate criteria (Framework, Section 2.5), separate regulator approval for Phase B, and confirmation of the Co-Ownership Deed by local counsel.

**Worked example — a tenant acquiring a 100 m² residential unit over three years.** This example applies only in Phase B or the operational phase, and only where a Co-Ownership Deed has been confirmed by local counsel before issuance as required above. The deed governs maintenance and service charges, tax on each transfer, use and occupation, death and inheritance, bankruptcy, co-owner disputes, and exit, as listed above; the table below shows only the accumulation of tokens.

| Year | Tokens acquired | Cumulative ownership | Status |
|---|---|---|---|
| 1 | 200 | 20% | Tenant with economic rights |
| 2 | 300 | 50% | Half-owner |
| 3 | 500 | 100% | Owner |

On reaching 100%, the holder chooses between:

- **(A) Title transfer** — obtaining formal title to the asset, through the legal mechanism recognized in the host jurisdiction (Framework, Section 4.1); or
- **(B) Sale** — selling the tokens on the secondary market; or
- **(C) Retention** — holding the tokens, including for rental income where the unit is let.

A holder is not obliged to use the tokens for acquisition: tokens may be bought and held purely as an investment, and sold at any time on the secondary market.

**Limits.** Gradual ownership does not confer occupation rights beyond those stated in the Co-Ownership Deed; it does not extinguish the rights of other co-owners; and it does not guarantee that a buyer will be found on the secondary market or that redemption funds will be available at the moment of redemption (Section 6.5). Where the deed and the issuance terms conflict, the deed prevails for that asset unless local law provides otherwise.

### 5.2 Non-fungible tokens (NFT) — indivisible assets

Framework Section 4.2 covers unique, physically indivisible assets: an oil platform, a land parcel, a factory, a bridge, a port. Each token represents 100% of the asset; gradual purchase does not apply.

Worked example — an oil platform:

| Step | Description |
|---|---|
| Tokenization | The government or company tokenizes the platform; one token represents the whole platform |
| Purchase | An investor buys the token |
| Income | Revenue from the sale of oil is distributed to the token holder |
| Physical delivery | Not possible — the platform cannot be moved |
| Exit | The holder may sell the whole token to another buyer |

Whether to tokenize the land or the product of the land (for example, the oil rather than the parcel) is a decision for the issuing government or company in each case.

### 5.3 Currency neutrality — worked examples

Under Framework Section 4.3, all payments, valuations, and transactions are conducted in the official currency of the host country; the US dollar serves only as a reference unit for international reporting. The following examples are illustrative; each is equivalent to approximately USD 2 million for reporting purposes, but no party transacts in dollars:

| Country | Asset | Local value | Tokens | Price per token |
|---|---|---|---|---|
| Iran | Copper warehouse | IRR 100,000,000,000 | 100,000 | IRR 1,000,000 |
| Japan | Aluminum warehouse | JPY 300,000,000 | 300,000 | JPY 1,000 |
| Germany | Gold warehouse | EUR 2,000,000 | 200,000 | EUR 10 |

Note on currency volatility: the token is linked to the physical asset, not to the currency. If the local currency depreciates, the token's price in that currency rises and its real value is unchanged. The number of tokens for a given asset remains fixed (Framework, Section 4.1).

### 5.4 Optional physical delivery (FT only)

Where the token issuer agrees, a holder of 100% of an asset's fungible tokens may request physical delivery of the underlying asset instead of cash redemption. Conditions:

- The issuer must have agreed to physical delivery in the issuance terms; it is optional, not mandatory.
- The asset must be held in the custodian's warehouse and available for delivery.
- Storage, insurance, and delivery costs are borne by the requesting holder, as is transport.
- Warranty and after-sales service follow the issuer's own terms.

Physical delivery is practical for movable goods (a mobile phone, a console, gold). It is not applicable to immovable assets (real estate title is transferred under Section 5.1, not delivered) or to NFT assets.

### 5.5 Individual-Initiated Tokenization Mechanism

New in Version 2.1. This section covers Framework Section 7.4, Item 15. An individual who owns an asset may initiate its tokenization for the purpose of generating long-term income from it.

- **Consent:** the owner's written consent is required; where the asset has co-owners or lienholders, their consent is required as well. Consent is recorded in the registry before issuance.
- **Valuation:** the asset is valued by independent appraisal under Section 3.2; micro-assets (below USD 500,000) may use the simplified valuation under Section 3.3.
- **Sale models:** under the gradual sale model, the owner sells tokens over time while retaining a share of the asset (Section 5.1); under the full sale model, the owner sells 100% of the tokens at once. Where the asset is residential or fractional, the gradual sale model requires a Co-Ownership Deed confirmed by local counsel before issuance (Section 5.1), and housing gradual ownership is restricted to Phase B / the operational phase.
- **Income distribution:** rental income or revenue from the asset is distributed to token holders in proportion to their holdings; the platform administers distribution and the registry records it.
- **Limits:** tokenization under this section proceeds only through a licensed platform; no public solicitation beyond the pilot rules is permitted, and the investor-education and disclosure requirements of Section 14 apply.

---

## 6. Redemption Procedure (Detailed)

This section gives the detailed redemption procedure for Framework Section 5. Timelines are those of the Framework (a maximum of 10 business days for FTs and 45 days for NFTs); the shorter figures in earlier drafts are superseded.

**The timelines are maximums, conditional on a pre-agreed, pre-tested funding source.** The 10-business-day (FT) and 45-day (NFT) maximums apply only where the per-pilot redemption liquidity specification (Section 6.5) is complete — the redemption obligor is named, the funding source is identified and pre-agreed, and the liquidity buffer or standby facility has been tested before go-live. A pilot that has not completed and tested its liquidity specification may not begin trading, and its redemption timelines do not run. A guaranteed redemption right is not guaranteed liquidity (Section 6.5).

### 6.1 Standard redemption

1. The holder submits a fully digital redemption request; no direct contact with the physical asset is required.
2. The registry verifies the holding and the request.
3. The redemption is executed within the applicable timeline: 10 business days for FTs, 45 days for NFTs — subject to the condition stated above and to the redemption queue (Section 6.5).
4. On execution, the cash equivalent of the tokens is paid to the holder's account and the redeemed tokens are burned.

### 6.2 Anti-run mechanism

In a crisis, queuing and temporary liquidity limits apply to redemption requests, to prevent a panic run. The limits are set by the national regulator and published in advance.

### 6.3 Temporary suspension

- The national regulator may suspend redemptions temporarily, for a maximum of 30 days, with reporting on days 7, 14, 21, and 30.
- Token holders who together hold at least 10% of an asset's tokens may object to the suspension and request independent arbitration, subject to the dispute-resolution forum specified in the Implementation Agreement (Framework, Section 9.1).
- After 30 days, either the suspension is lifted or the matter is referred to the forum specified in the Implementation Agreement (Framework, Section 9.1), such as the administrative court where the agreement so provides.
- Redemption rights themselves are never extinguished by a suspension: even during a trading halt, investors' redemption rights remain legally in force and are executed under the continuity procedure (Framework, Sections 5 and 8.2).

### 6.4 Disputes

A dispute-resolution mechanism between the investor and the exchange or custodian is available, following the three levels set out in Framework Section 3.3: (1) regulatory complaint handling by the national regulator, within its statutory powers; (2) alternative dispute resolution under the mechanism specified in the Implementation Agreement; (3) judicial or arbitral resolution by the courts or arbitral tribunal specified under Framework Section 9.1. The national regulator is not the final forum for all disputes (Framework, Section 5).

### 6.5 Per-pilot redemption liquidity specification (mandatory)

Each pilot must specify the following before trading begins, as Framework Section 5 requires. The pilot may not begin trading until the specification is complete, and the liquidity test below has been passed. These are proposed pilot requirements set by the national regulator, not law.

| Item | Operational guidance |
|---|---|
| Redemption Obligor | The party obliged to redeem is named in the issuance terms. |
| Funding Source | The source of redemption funds is identified before trading begins — for example, sale of the asset, issuer reserves, or a redemption facility. The source must be pre-agreed, not merely intended. |
| Liquidity Buffer / Standby Facility | A liquidity buffer or standby facility is named, with its amount or formula stated in the issuance terms. It is never stated as "to be decided". The buffer or facility must be sufficient, on the regulator's assessment, to meet redemptions within the 10/45-day maximums under normal volumes and under the stress scenarios in the annual stress test (Section 2.9). |
| Liquidity Backstop | A designated liquidity backstop role is named in the issuance terms: a redemption facility, a standby buyer, or a liquidator, as the pilot provides. The backstop is a named party with a defined obligation; it is NOT the government. The government does not fund redemptions and does not act as liquidity backstop. |
| Liquidity Test | The funding source and the buffer or facility are tested before go-live and at each reporting point: a test redemption is executed end-to-end, from request to payment, within the applicable timeline, and the result is recorded in the pilot's reporting. A failed test blocks go-live or, after go-live, blocks new issuance until it passes. |
| Redemption Queue | The queue for redemption requests is published in advance (see also the anti-run mechanism, Section 6.2). The queue states the order and priority of requests when demand exceeds available liquidity, and the maximum waiting time under the queue. |
| Payment Failure — cure and escalation | Payment failure triggers notice to the holder, a cure period, escalation to the regulator, and interaction with the compensation fund per Section 2.6. The cure period and the escalation steps are stated in the issuance terms. |
| Physical Delivery | Physical delivery follows Section 5.4, where the issuer has agreed to it in the issuance terms. |
| Dispute Process | Disputes follow the three levels in Section 6.4. |

**Failure to pay is a stop condition.** If the redemption obligor fails to pay within the applicable maximum, or if the liquidity test fails, that is a loss of redemption capability under Framework Section 2.6 (stop condition 7): the pilot is halted, suspended, or terminated as the regulator decides. The failure is reported to the regulator immediately, the redemption queue is frozen in its published order, and no new issuance takes place until the failure is cured and a further liquidity test is passed.

A guaranteed redemption right is not guaranteed liquidity: the right to redeem does not by itself ensure that funds are available at the moment of redemption. Nothing in this section obliges the government to fund redemptions. The government provides no liquidity and no price guarantee.

---

## 7. Responsibility Matrix and Government Revenue Model

### 7.1 Responsibility matrix

| Domain | Directly responsible party |
|---|---|
| Custody of the asset | Licensed custodian |
| Custody oversight | Independent custody overseer |
| Registration and issuance | Licensed registry |
| Trading | Licensed platform |
| Supervision | National regulator |
| Identity holding and verification (KYC) | Licensed KYC provider — holds identity data; issues verifiable attestations only (Section 4.4) |
| Redemption payment | Redemption obligor named in the issuance terms (Section 6.5) |
| Redemption liquidity backstop | Designated liquidity backstop — redemption facility, standby buyer, or liquidator named in the issuance terms (Section 6.5); not the government |
| Damage Compensation Reserve Fund | Fund administrator (independent auditor); national regulator sets the risk-based minimum and the caps (Section 2) |
| Standardization and updating | Community governance body, where one exists; otherwise the adopting governments |
| Investor education | Licensed platform (delivery) under regulator-approved content; national regulator (approval and oversight) |
| Soft-failure response | Response committee (Framework, Section 13.1); national regulator (escalation and emergency declaration) |
| Emergency continuity and Interim Trustee | Interim Trustee, appointed as set out in Section 13.3; national regulator (oversight and renewal) |
| Co-Ownership Deed (gradual ownership assets) | Issuer, with confirmation by licensed local counsel before issuance (Section 5.1) |
| Initial capitalisation and funding adequacy | Issuer and licensed institutions (funding the Initial Capitalisation Amount, Section 2.10); independent auditor (Funding Adequacy Certificate); national regulator (approval before the operational phase) |
| Independent stress testing | Independent tester appointed by the national regulator (Sections 2.9, 12.9); never the issuer |

No executive, supervisory, or technical decision-making responsibility is transferred to the author. The author bears no executive, regulatory, financial, or advisory responsibility in any adoption process (Framework, Section 7.2).

### 7.2 Government revenue model — revenue without risk

Government revenue under the Framework, where national law provides for it, may be derived from issuance fees, transaction fees, digital taxes, and compliance fines. No particular amount or sustainability of revenue is guaranteed. This revenue:

- is not dependent on the price of the underlying asset;
- is based on the volume of activity;
- is fully adjustable at national level (each government sets its own fee rates);
- requires no upfront expenditure by the government under the Framework design, although ordinary regulatory and administrative costs remain a matter for national budgeting.

The government assumes no price or liquidity risk (Framework, Section 1). No fee of any kind is payable to the author or to any company for use of this Framework; the Framework is free to use under CC BY 4.0 (Framework, Section 6).

---

## 8. Comparative Examples — Jurisdictional Adaptation

This section is the comparative-examples appendix (Framework, Section 7.4, Item 4; formerly Appendix A). The archive held this appendix as an outline only — the jurisdictions to be covered and the adaptation approach — so this section states the approach and the per-jurisdiction adaptation notes, and marks detailed legal checklists as future work for adopters and local counsel. The notes below were source-audited on 4 December 2026 and must still be confirmed with licensed local counsel before any activity begins; the audit is a source check, not independent legal verification of any jurisdiction-specific conclusion.

### 8.1 Adaptation approach

The Framework is designed to require minimal changes to existing legislation (Framework, Section 1). Adaptation in each jurisdiction follows the same method:

1. Map the four layers onto existing institutions: licensed custodians, the national registry function, licensed trading platforms, and the national regulator (Framework, Section 3).
2. Classify the token under existing law: the token represents defined economic and contractual rights, not direct physical ownership; it is held off the execution platform's balance sheet (bankruptcy-remote), with token holders holding legal priority in insolvency (see also Framework, Section 4.4, on the per-asset legal rights and asset-linkage model).
3. Confirm the pilot's legal classification (authorization, registration, exemption, or other requirements) in the host jurisdiction before any activity begins (Framework, Section 2.2). The limited scale of a pilot does not by itself establish an exemption from applicable law.
4. Competition law: adoption must comply with applicable competition and antitrust law in each jurisdiction; no provision of the Framework is to be applied in a way that creates an unlawful restriction of competition.

The minimal-legislative-change design rests on a substance-over-form perimeter principle (Framework, Section 10.1): a token conferring rights amounting to a security or financial instrument does not escape existing securities regulation merely because DLT is used, but qualification and legal identity are case-by-case. Adaptation therefore begins by classifying each token under the law already in force. Three areas may nevertheless genuinely require new legislation in some jurisdictions (Framework, Section 10.2): (a) property rights in tokens — whether a token can be the object of property rights is not settled everywhere, and the UNIDROIT Principles on Digital Assets and Private Law are non-binding unless enacted domestically; (b) stablecoin issuance — public issuance/offering of regulated fiat-referenced stablecoins is generally restricted to authorised or permitted issuers, with instrument- and activity-specific perimeters, so any settlement stablecoin must be issued by, or routed through, an issuer authorised or permitted for that activity; and (c) DLT market infrastructure at scale — pilot/sandbox in the EU and UK, but Switzerland has a permanent DLT trading-facility licence and Germany a permanent eWpG register regime (Framework, Section 10.2(c)). Adopters should isolate these three areas as points at which legislation or a permanent statutory route must be confirmed under local law. These three gating legislative areas apply at scale; a pilot operating within an existing sandbox or pilot regime does not by itself resolve them.

### 8.2 Jurisdictional notes

| Jurisdiction | Regulator | Adaptation note |
|---|---|---|
| Singapore | MAS (Monetary Authority of Singapore) | The Framework's pilot scenario (Framework, Section 12) is set in a Singapore free trade zone. The registry and market layers map onto MAS-supervised institutions; the pilot proceeds by consultation with MAS and legal assessment before issuance. Tokenised instruments that constitute capital markets products under the Securities and Futures Act 2001 are regulated under the SFA; MAS Project Guardian outputs — including the Guardian Tokenised Collateral Framework (19 Nov 2026, an industry/operational framework, not law) — inform collateral and custody design without creating legal perfection or priority. |
| Hong Kong | HKMA / SFC | The registry layer maps onto Hong Kong's licensed virtual-asset and securities framework; custody, trading-platform licensing, and investor-protection rules are to be confirmed with local counsel. Fiat-referenced stablecoin issuance within scope is licensed under the Stablecoins Ordinance, Cap. 656 (passed 21 May 2025; in force 1 Aug 2025; first issuer licences 10 Apr 2026). Project Ensemble / EnsembleTX is a controlled pilot; from 2 Nov 2026 participating banks settle tokenised deposit transactions in tokenised central bank money on a 24x7 basis. |
| Japan | FSA (Financial Services Agency) | Electronically recorded transferable rights/security tokens are regulated under the Financial Instruments and Exchange Act (FIEA) since 1 May 2020; Act No. 64 of 2026 (enacted 15 Jul 2026, promulgated 23 Jul 2026) will move crypto-asset transaction regulation into the FIEA on commencement of its principal provisions, which were not yet in force on 4 Dec 2026. Token classification and exchange licensing are to be confirmed under Japan's existing digital-asset regime; the Framework's AML/KYC and tax-at-transaction requirements align with existing Japanese practice. |
| South Korea | FSC (Financial Services Commission) | Security tokens will be legally recognised as a digitised form of securities, with the distributed ledger recognised as a securities registry, from 4 Feb 2027 under the Electronic Registration Act and FSCMA amendments (passed 15 Jan 2026, promulgated 3 Feb 2026, staggered commencement). Custody and platform licensing, and the treatment of fractional ownership interests, are to be confirmed with local counsel. |
| European Union | ESMA / national authorities | Tokenised securities fall under MiFID II, not MiCA. MiCA, Regulation (EU) 2023/1114, entered into force on 29 Jun 2023, applied to asset-referenced and e-money tokens from 30 Jun 2024 and otherwise from 30 Dec 2024 (CASP transitional outer expiry 1 Jul 2026); the classification of each token type must be determined per asset before issuance. DLT trading and settlement operate under the DLT Pilot Regime, Regulation (EU) 2022/858 (applicable since 23 Mar 2023); the reform package proposed 4 Dec 2025 and the Council negotiating position of 9 Oct 2026 are pending, not law. |
| United Kingdom | Bank of England / FCA | Property rights in tokens are settled by statute: the Property (Digital Assets etc) Act 2025 received Royal Assent on 2 December 2025 and came into force that day, opening a third category of personal property. DLT issuance, trading, and settlement operate within the Digital Securities Sandbox (in force 8 Jan 2024; ceases to have effect 8 Jan 2029). DIGIT is a planned pilot issuance, not yet issued as of 4 Dec 2026, with the first transaction expected by Q1 2027. |
| United States | SEC / CFTC / OCC | Tokenised securities remain ordinary securities under existing law. The GENIUS Act (enacted 18 Jul 2025, effective 18 Jan 2027) covers payment stablecoins as statutorily defined only (OCC final rule for OCC-jurisdiction entities issued 21 Oct 2026). The SEC/CFTC Joint Interpretation (17 Mar 2026) sets out a five-part crypto-asset taxonomy; the proposed Regulation Crypto Assets (issued 18 Aug 2026) is not final. The CLARITY Act (H.R. 3633) is not law: on 15 Sep 2026 the Senate did not invoke cloture on the motion to proceed (49–50). |
| United Arab Emirates | DLD / VARA / CMA / DFSA | An earlier simulation was set in the Jebel Ali Free Zone; it was superseded by the Singapore scenario for geopolitical neutrality. The UAE remains a candidate jurisdiction. The DLD Real Estate Tokenisation Project is a government-run controlled pilot (Phase II secondary-market resale from 20 Feb 2026); VARA's Guidance on the Virtual Asset Issuance Rulebook including ARVA requirements (9 Apr 2026, indicative guidance) and the federal CMA Resolution No. (04/Chairman) of 2026 (issued 13 Feb 2026, in force 28 Feb 2026; Virtual Assets Framework announced 13 Apr 2026) govern asset-referenced virtual assets and federal licensing within their stated scopes. Tokenised RWAs are within CMA scope only where they represent securities or a regulated virtual-asset activity. Free-zone and federal rules are to be confirmed with local counsel. |
| Switzerland | FINMA | Permanent DLT trading-facility licence under FinMIA Art. 73a ff., in force 1 Aug 2021; FINMA announced the first licence (BX Digital AG, small facility, no custody) on 18 Mar 2025. Local counsel must confirm asset eligibility, participant, custody, clearing, and settlement conditions. |
| Germany | BaFin | Permanent eWpG electronic/crypto-securities register regime in force 10 Jun 2021; keeping a crypto-securities register is, as a rule, BaFin-authorised. Registration is distinct from trading-venue authorisation. |
| International | UNIDROIT / IOSCO / BIS | The UNIDROIT Principles on Digital Assets and Private Law (adopted 10 May 2023) are legislative guidance/soft law — the Framework's natural private-law anchor for token property rights, requiring domestic enactment. IOSCO's tokenization reports (Nov 2025, 18 Nov 2026) are non-binding guidance. BIS Project Promissa (final report 23 Apr 2025) is a proof of concept, and SNB Project Helvetia is a pilot to run until at least Jun 2028 without a permanent wCBDC commitment; neither is a rule. |

### 8.3 Per-jurisdiction statute and licence references

The table below collects the key statute or instrument and the licence or registration position for each jurisdiction surveyed, drawn from the regulation source audit (4 December 2026) and the notes in Section 8.2. It is a reference list, not a legal checklist: it states which statute or instrument governs each layer's licensing question, so that adopters and local counsel start from the correct instrument.

| Jurisdiction | Key statute/instrument | Licence/registration note |
|---|---|---|
| Singapore | Securities and Futures Act (the operative statute for tokenised capital markets products) | A CMS licence under the Act applies where the token constitutes a capital markets product; MAS said on 19 Nov 2026 that it is updating its Guide on Tokenisation of Capital Markets Products to clarify regulatory and risk-management requirements. The Guardian Tokenised Collateral Framework (19 Nov 2026) is an industry/operational framework, not law. |
| Hong Kong | Stablecoins Ordinance, Cap. 656 (passed 21 May 2025; in force 1 Aug 2025); SFC circulars on tokenised securities-related activities and tokenisation of SFC-authorised investment products (2 Nov 2023, latter revised 20 Apr 2026) | Fiat-referenced stablecoin issuers within scope require an HKMA licence (first licences 10 Apr 2026); secondary trading of tokenised SFC-authorised investment products on SFC-licensed virtual asset trading platforms was piloted under the Apr 2026 framework, with first approved secondary trading reported in Oct 2026. |
| Japan | Financial Instruments and Exchange Act (FIEA); Act No. 64 of 2026 amending the FIEA and Payment Services Act (enacted 15 Jul 2026, promulgated 23 Jul 2026) | Electronically recorded transferable rights/security tokens are regulated under the FIEA since 1 May 2020; crypto-asset transaction regulation moves from the Payment Services Act into the FIEA only on commencement of Act No. 64 principal provisions, not yet in force on 4 Dec 2026. |
| South Korea | Electronic Registration Act (Act No. 21318) and FSCMA (Act No. 21324) amendments (promulgated 3 Feb 2026; main security-token provisions effective 4 Feb 2027) | Security tokens legally recognised as a digitised form of securities from 4 Feb 2027; draft subordinate rules were proposed 1 Oct 2026 (comment period 2 Oct–11 Nov 2026) and final text must be confirmed. |
| European Union | MiFID II (tokenised securities); MiCA, Regulation (EU) 2023/1114 (in force 29 Jun 2023; applied 30 Jun 2024 for Titles III–IV and otherwise 30 Dec 2024; CASP transitional outer expiry 1 Jul 2026); DLT Pilot Regime, Regulation (EU) 2022/858 (applicable since 23 Mar 2023) | Tokenised securities fall under MiFID II, not MiCA; CASPs require a MiCA licence; DLT trading and settlement operate under the DLT Pilot Regime. The reform package proposed 4 Dec 2025 and Council negotiating position of 9 Oct 2026 are pending, not law. |
| United Kingdom | Property (Digital Assets etc) Act 2025 (Royal Assent 2 Dec 2025); Digital Securities Sandbox (SI 2023/1398, in force 8 Jan 2024 – 8 Jan 2029) | Token property rights are settled by statute — the Property (Digital Assets etc) Act 2025 received Royal Assent on 2 December 2025 and came into force that day (a third category of personal property); DLT issuance, trading, and settlement operate within the Sandbox; the full cryptoasset regime commences 25 Oct 2027. |
| United States | Existing federal securities law (tokenised securities remain ordinary securities); GENIUS Act (enacted 18 Jul 2025, effective 18 Jan 2027) | From 18 Jan 2027, payment stablecoin issuance is limited to permitted issuers under the GENIUS Act (OCC final rule for OCC-jurisdiction entities issued 21 Oct 2026); the proposed Regulation Crypto Assets (issued 18 Aug 2026) is not final; the CLARITY Act (H.R. 3633) is not law. |
| United Arab Emirates | CMA Resolution No. (04/Chairman) of 2026 (issued 13 Feb 2026, in force 28 Feb 2026) and Virtual Assets Framework (announced 13 Apr 2026); VARA Virtual Asset Issuance Rulebook and Guidance incl. ARVA requirements (9 Apr 2026); DFSA updated Crypto Token rules (in force 12 Jan 2026) | Federal framework with eight regulated virtual-asset activities; ARVAs under VARA issuance framework in Dubai (ex-DIFC); DIFC Crypto Token regime and Tokenisation Regulatory Sandbox under DFSA. Tokenised RWAs are within CMA scope only where they represent securities or a regulated virtual-asset activity. |
| Switzerland | FinMIA Art. 73a ff. (DLT trading facilities, in force 1 Aug 2021) | FINMA licence required to operate a DLT trading facility; first licence announced 18 Mar 2025 (BX Digital AG, small facility). |
| Germany | Electronic Securities Act (eWpG, in force 10 Jun 2021) | Keeping a crypto-securities register is, as a rule, a BaFin-authorised financial service under the KWG; eWpG registration is not by itself trading-venue authorisation. |
| International | UNIDROIT Principles on Digital Assets and Private Law (adopted 10 May 2023, soft law) | No licensing function: the Principles are the Framework's private-law anchor for token property rights and require domestic enactment. |

Detailed legal checklists for each jurisdiction — the specific filings and tax treatments for each layer — were outlined but never written in the archive. They are future work for adopters, to be prepared with licensed local counsel in each jurisdiction and contributed back to the community.

### 8.4 Regulatory Change Log — template

Each pilot maintains the regulatory change log required by Framework Section 10.4, recording changes in the law or rules that affect the pilot, with their official source and their impact on the pilot.

| Date | Law or rule changed | Official source | Impact on the pilot |
|---|---|---|---|
| [date] | [law or rule changed] | [official source] | [impact on the pilot] |

---

## 9. Implementation Roadmap — Phases 0–5

This section is the implementation roadmap for a first adoption (Framework, Section 7.4, Item 5; formerly Appendix B). The archive named six phases (0–5) and their end state — adoption in up to ten countries — without detailing each phase. The phases below are developed from the Framework's own pilot timeline (Framework, Section 12) and adoption definitions. Phase budgets are set by each adopter; the Framework imposes no license cost.

| Phase | Objective | Key activities | Exit criteria |
|---|---|---|---|
| 0 — Conceptual design and legal assessment | Establish that the Framework can operate in the host jurisdiction | Legal assessment; consultation with the national regulator; submission of the proposal for initial feedback; finalization of agreements with the primary asset owner | Written legal assessment complete; regulator feedback received; primary asset owner committed |
| 1 — Pilot preparation | Put the pilot's institutions and reserves in place | Opening of the pilot escrow account at the risk-based figure set by the regulator in writing (Framework, Section 3.1; Section 2.4) — the 0.5% pilot floor plus the regulator-set risk add-on, never the floor alone; registration of the Phase A asset; appointment of custodians, appraisers, registry, platform, licensed KYC provider, and designated liquidity backstop; completion and testing of the redemption liquidity specification, including the liquidity test before go-live (Section 6.5); approval of the investor education program and transparency reporting templates (Section 14) | Escrow funded at the risk-based figure set in writing; Phase A asset registered; all licensed parties appointed; liquidity backstop named and liquidity test passed; education program approved; Funding Adequacy Certificate for the operational phase prepared in draft (Section 2.10) — the operational phase itself does not begin until the Certificate is signed by the independent auditor and approved by the regulator |
| 2 — Issuance and limited trading | Test issuance and the secondary-market mechanism (Phase A — single asset) | Token issuance for the Phase A asset; commencement of limited trading; reporting to the regulator; at least one standard buy-and-sell transaction between two independent parties for the Phase A asset; at least one test redemption request, executed under the redemption walkthrough in Section 6.5 | Tokens issued and trading; test redemption submitted and completed within the applicable maximum; Phase A assessed against the Phase A gate criteria (Framework, Section 2.5). Phase A excludes housing gradual ownership (Section 5.1). |
| 3 — Continued operation | Complete the adoption test (Phase B — controlled multi-asset validation) | Entry to Phase B on Phase A success + separate regulator approval; tokenization by 2–3 additional factories/companies; secondary-market evaluation with multiple assets and parties; completion of at least one full, successful redemption cycle (Framework, Section 5), executed under the redemption liquidity specification (Section 6.5); soft-failure simulation exercise conducted and reported (Section 15.7); independent evaluation of the pilot's final report (Framework, Section 2.7). Housing gradual ownership may begin in Phase B only, where a Co-Ownership Deed has been confirmed by local counsel before issuance (Section 5.1). | Successful Adoption achieved: at least 12 months of activity without mandatory suspension (except in cases of force majeure under Framework, Section 8.1), together with one full redemption cycle, the meeting of the pilot success criteria (Framework, Section 2.5), and confirmation by the independent pilot evaluator (Framework, Section 2.7) |
| 4 — Operational phase | Expand beyond the pilot | Additional asset classes; larger participant group; a second jurisdiction; transition from pilot escrow to the full compensation fund (Section 2), maintained at the risk-based minimum with annual independent stress testing (Sections 2.4, 2.9), subject to the Funding Adequacy Certificate approved by the regulator before the operational phase begins (Section 2.10) | Operational phase running in the first jurisdiction; second jurisdiction in Phase 0–1 |
| 5 — Multi-jurisdiction adoption | Reach scale | Adoption in additional jurisdictions, up to ten countries; optional establishment of a community governance body (Framework, Section 7.3), at whatever point adopters judge it useful | Framework operating in multiple jurisdictions under community governance, where established |

### 9.1 Phase Budget Template

The template below lists the cost categories of a pilot and who bears each cost. This template lists cost categories only; it contains no figures. Each adopter budgets its own pilot.

| Cost category | Borne by | Notes |
|---|---|---|
| Legal assessment and local counsel | As the Implementation Agreement provides | Confirms the pilot's legal classification in the host jurisdiction (Section 8.1) |
| Custodian fees | Token issuer | Archive range 0.1–0.5% of asset value per year (Section 11.1) |
| Independent valuation/appraisal | Token issuer | The cost of valuation is borne by the token issuer (Section 3.2) |
| Registry setup and operation | As the Implementation Agreement provides | Operational charge of the licensed registry, not a payment for the Framework |
| Platform fees | As the Implementation Agreement provides | Operational charge of the licensed platform, not a payment for the Framework |
| Insurance (physical asset) | As the Implementation Agreement provides | Custodian arranges cover at full asset value (Section 4.2, layer 3; Section 2.7) |
| Investor education program | Adopting government, from transaction fees, or platform, from operating revenue | Funded from transaction fees (Section 14.3); the basic program is free to the investor |
| Damage Compensation Reserve Fund contributions | Pilot parties (escrow); automatic levy on fees (operational fund) | Pilot escrow at the risk-based figure set in writing (Framework, Section 3.1; Section 2.4); operational levy 0.1% of fees (Section 2.3) |
| Liquidity buffer / standby facility | As the Implementation Agreement provides | Named amount or formula in the issuance terms (Section 6.5); not a government obligation |
| Independent security review | As the Implementation Agreement provides | Required before go-live and periodically thereafter (Framework, Section 3.5) |
| Independent pilot evaluation | As the Implementation Agreement provides | Evaluator appointed by the regulator (Framework, Section 2.7) |
| Transparency reporting and audit | As the Implementation Agreement provides | Annual independent review commissioned by the regulator (Section 14.4) |

Indicative timing (from Framework, Section 12): Phases 0–2 cover approximately the first six months; Phase 3 covers months 7–12. Phases 4–5 depend on the pilot's assessed results and on each government's separate decision to expand (Framework, Section 2.4).

---

## 10. Governance Memorandum

This section is the governance memorandum (Framework, Section 7.4, Item 6; formerly Appendix C). It concerns the optional community governance body described in Framework Section 7.3. The establishment of such a body is optional; the Framework's availability and usability do not depend on it.

Status of this section — suggested, not mandatory. The Foundation (the community governance body) is a suggested clause, not a mandatory one: each adopting government decides for itself whether to implement it. There is no membership threshold for establishing it — no minimum number of adopting governments is required, and adopters may establish one whenever they judge it useful, or never. Everything in this section is a proposal: adopting governments may change any of these clauses freely when establishing a Foundation, or adopt a different governance arrangement entirely. If no Foundation is ever established, everything remains as it is — the Framework continues to operate unchanged, governed by its adopters (Framework, Section 7.1).

### 10.1 Establishment — suggested two-stage third-party process

The community governance body described in this section is the Foundation referred to in Framework Section 7.3; the two terms denote the same body. The process below is a suggested model only; adopters may follow it, adapt it, or choose a different establishment route entirely.

- The suggested body would be a non-profit entity established in a neutral jurisdiction (Switzerland, Singapore, or a similar jurisdiction).
- **Stage 1 — Shortlist (suggested):** the adopting governments would jointly prepare a shortlist of three to five reputable global institutions. Each would be expected to demonstrate: (a) at least ten years of impartial activity in standardization or international law; (b) headquarters in a neutral jurisdiction; (c) no financial or contractual relationship with any party to the adoption. Illustrative examples from the archive: the University of St. Gallen (Switzerland), the law firm Lenz & Staehelin, the Sustainability Accounting Standards Board (SASB).
- **Stage 2 — Selection (suggested):** the shortlist would be put to the adopting governments, who would select one institution by simple majority. If there is a single adopting government, it would select alone.
- **Interim body (before any adoption):** before the first adoption, an interim body may be appointed to hold the Framework's documents and receive non-binding proposals from governments. It would have no power to update, change, or interpret the standard. On the first adoption, the adopting government may, within six months, replace the interim appointment.

### 10.2 Board (suggested)

- The suggested board would have five to seven members, of whom at least half (three to four) would be representatives of adopting governments or international regulatory bodies (IOSCO, BIS). The remainder would be academics and independent experts.
- Under this suggested model, no change to the standard would be effective without the approval of at least two-thirds of the board, including the approval of a majority of the government representatives. Quorum, member selection, independence, conflicts of interest, and the publication of official versions are set out in Section 10.9.
- Fundamental changes to the founding principles would require a two-thirds vote and publication 90 days before taking effect.

### 10.3 Funding (suggested)

The suggested model funds the body solely by the voluntary contributions of adopting governments; adopters may fund it differently, or not fund it at all (in which case no body is established). Two suggested options are available to each government:

- **Option A — Fee-based funding:** the government would contribute 0.2% of the total fees collected from the Framework's operation (registration and transaction fees) to the body. The body would present an annual financial report to the governments.
- **Option B — Fixed annual membership:** the government would pay an annual membership fee (indicative figure from the archive: USD 5,000, adjustable by agreement between the parties).

### 10.4 Voting rights conditional on contribution (suggested)

- Under the suggested model, only governments that have chosen Option A or Option B (or otherwise agreed a financial arrangement with the body) would have voting rights on the board. Governments that do not contribute may attend meetings as observers without a vote.
- Each government would choose an option at the outset and may change it annually, or withdraw from contribution (losing its vote), by written notice to the body.
- **Minimum budget:** if at any time the governments' contributions are insufficient to cover the body's minimum essential costs (secretariat, domain, communications), the body would reduce its activity to the minimum possible (maintaining the existing versions of the standard and answering simple questions), but it would not be dissolved. In that case the governments may collectively agree a replacement funding method.

### 10.5 Budget structure (suggested)

The proposed budget allocation for the body is:

| Allocation | Share |
|---|---|
| Development and maintenance of the standard | 50% |
| Supervision and compliance | 30% |
| Education and promotion | 10% |
| Contingency reserve | 10% |

**Reconciled table — the 5% legal-defence allocation.** The archive also records a 5% legal-defence allocation alongside the four above. Since those four already total 100%, it cannot be an additional 5% on top (that would total 105%). It is resolved explicitly: the legal-defence fund is **funded from within the 10% contingency reserve**, not as a separate levy — the reserve splits into 5% general contingency and 5% legal-defence reserve, ring-fenced for legal defence costs only. The reconciled budget is therefore:

| Allocation | Share | Funded from |
|---|---|---|
| Development and maintenance of the standard | 50% | Operating budget |
| Supervision and compliance | 30% | Operating budget |
| Education and promotion | 10% | Operating budget |
| Contingency reserve — general contingency | 5% | Operating budget (within the 10% contingency reserve) |
| Contingency reserve — legal-defence reserve (ring-fenced) | 5% | Operating budget (within the 10% contingency reserve) |
| **Total** | **100%** | — |

No separate levy is charged for legal defence under this model. If adopters prefer a separate levy instead, they must state it as an additional contribution on top of the 100% operating budget, with its amount in writing — they must not present a 105% operating budget as a 100% one. The legal-defence reserve is drawn only for the body's legal defence costs, is accounted for separately, and any unused balance is reported in the annual financial report (Section 10.3).

### 10.6 Mechanism for submitting development proposals

Any adopting government, implementation partner, or member of the public may submit written proposals to improve, develop, or add capabilities to the Framework (Framework, Section 7.4, Item 11):

1. **Submission:** proposals are submitted in a standard format to the community governance body, where one exists; where no such body exists, proposals go through the Framework's public channel or whatever coordination arrangement the adopting governments choose.
2. **Review:** the body would, within 90 days of receipt, conduct a technical and legal review, state its expert opinion in writing, and, if it accepts the proposal, apply it in the next version of the standard.
3. **Rejection:** the body may reject a proposal, provided it gives documented and acceptable reasons. In the event of a dispute, the matter would be referred to the review panel (Section 10.8).
4. **Worked example:** a proposal to add a cross-border token marketplace — allowing a person in one country to buy tokens in assets located in another, with the buyer paying in local currency, the issuer receiving in local currency, and conversion performed by the licensed platform — would be handled through this mechanism.

### 10.7 Long-term governance transition

After 15 years from the first successful implementation, or adoption in ten jurisdictions, governance may transition to a more decentralized structure if the adopting governments wish. The standard should not remain under the control of a single body indefinitely. Any transition is decided by the adopting governments; it does not affect the Framework's open license or the attribution requirement (Framework, Section 6).

### 10.8 Accountability of the governance body (suggested)

The following accountability mechanism is proposed for the community governance body:

- **Gross misconduct** would be limited to: (a) deliberately changing the standard in a way that reduces its economic value to token holders or adopting governments by more than 30%; (b) deliberately disclosing confidential information of adopting governments without authorization; (c) giving or receiving a bribe above USD 100,000, proven in court or arbitration; (d) deliberately dissolving the body without a replacement within six months, except with the approval of two-thirds of the adopting governments.
- **Equivalent misconduct:** conduct outside this list that is equivalent in severity and effect (for example, systematic financial misconduct below the stated threshold) may be referred to the review panel, which would decide whether it amounts to gross misconduct. This note exists to prevent abuse of the closed list and is not a general extension of it.
- **Minor breaches:** any other breach would be a minor breach, addressed first by a written warning and a 90-day opportunity to remedy.
- **Review panel:** disputes would be referred to a three-member panel — one representative of the adopting governments, one representative of the governance body, and one independent expert agreed by both. The panel's opinion would be binding on the parties.

---

### 10.9 Governance voting and dispute rules (suggested)

This section states the voting and dispute rules for the community governance body, where one is established, mirroring Framework Section 7.3: optional, suggested, in a neutral jurisdiction, funded solely by members' contributions, with no obligation to the author beyond attribution (Framework, Section 6).

**Member selection.** The board is selected as in Section 10.2: five to seven members, at least half (three to four) representatives of adopting governments or international regulatory bodies (IOSCO, BIS), the remainder academics and independent experts. Government representatives are nominated by the adopting governments; academic and expert members are selected by the board from government nominations, for a fixed term in the body's constitution, renewable once. No member is appointed by the author, who holds no seat, vote, or veto (Framework, Section 7.2).

**Independence.** Every member must disclose in writing, before taking a seat, any financial or contractual relationship with any adopting government, licensed custodian, registry, platform, issuer, or Implementation Partner, and update it whenever it changes. A member with such a relationship with a party affected by a decision is not independent for that decision. Academic and expert members must not hold a paid role with a licensed custodian, registry, platform, or issuer operating under the Framework during their term.

**Quorum.** A meeting is quorate only if a majority of members are present, including a majority of the government representatives. Changing the standard requires two-thirds of the board, including a majority of the government representatives; a fundamental change to the founding principles requires the same vote and publication 90 days before taking effect (Section 10.2). Routine decisions, including accepting or rejecting a development proposal (Section 10.6), require a simple majority of those present at a quorate meeting.

**Conflicts of interest.** A member with a direct interest in a decision — or whose nominating government or institution has one — must disclose it before discussion, withdraw from the discussion and the vote, and not seek to influence it; disclosure and withdrawal are minuted.

**Official version publication.** The body, where one exists, publishes each official version with its number, date, and a summary of changes; the canonical version is the version published by the author or, where entrusted with publication, through the body's official channel as the adopting governments agreed. Any modified version must be marked as modified, describe the changes, and not present itself as the original, and nothing permits implying the author's endorsement (Framework, Section 6.6).

**Inter-state dispute resolution.** Disputes between adopting governments, or between a government and the body, follow the same three levels as Framework Section 3.3: (1) regulatory complaint handling with the regulator(s) concerned; (2) alternative dispute resolution under the mechanism in the Implementation Agreement between the parties; (3) judicial or arbitral resolution by the courts or tribunal specified under Framework Section 9.1. The Framework makes no prescription as to governing law or dispute resolution (Framework, Section 9.1): the parties to each Implementation Agreement specify the governing law and forum by mutual agreement, so this Companion names no forum of its own.

---

## 11. Special Circumstances Guide

This section is the special-circumstances guide (Framework, Section 7.4, Item 7; formerly Appendix D). It addresses adoption in jurisdictions where the Framework's standard institutions are weak or absent.

### 11.1 Jurisdictions without licensed custodians or appraisers

In countries where no licensed custodian or independent appraiser exists to domestic standards, international custodians may be used — for example, trust companies registered in Switzerland, Singapore, or Dubai. These custodians, acting remotely and under international legal contracts, take on the custody and verification of physical assets (for example, gold held in a foreign vault). The cost of these services is typically 0.1% to 0.5% of the asset's value per year and is borne by the token issuer; this is a commercial service charge for custody work, not a payment for use of the Framework.

### 11.2 Weak financial institutions

Where domestic financial institutions cannot support a registry or a market layer, the registry function may be operated by an authorized international consortium under the supervision of the national regulator, and trading may take place on a licensed platform in another adopting jurisdiction, subject to the host government's approval and to applicable law in both jurisdictions.

### 11.3 High-inflation economies

In high-inflation economies, the Framework's currency-neutrality principle (Framework, Section 4.3) and fixed token supply (Framework, Section 4.1) apply with particular force: the token is linked to the physical asset, not to the currency, so depreciation of the local currency raises the token's price in that currency without changing its real value. Valuation frequency should be increased for volatile assets (Section 3.2).

### 11.4 Sanctioned jurisdictions

Sanctions affecting an adoption are addressed through the force majeure protocol (Framework, Section 8.1 and Section 13.1 of this Companion): executive obligations are suspended for up to 12 months, after which the parties may withdraw without penalty. No payment workaround is provided in this Companion: the earlier editions' sanctions provisions concerned the payment of a personal royalty, which no longer exists under the public release.

### 11.5 Graduated Hardship Extension for Fixed Terms Under Special Circumstances

New in Version 2.1. This section covers Framework Section 7.4, Item 14. It is a suggested protocol; adopters may adapt it. Where hardship arises under special circumstances (sanctions, natural disaster, weak institutions — Sections 11.1–11.4), fixed terms such as redemption timelines, reporting deadlines, and escrow terms may be extended in graduated steps:

1. **Short extension:** the national regulator may extend a term by up to 30 days on documented evidence of hardship.
2. **Longer extension:** a longer extension requires agreement of the parties, with the regulator's approval.
3. **Persistent hardship:** if hardship persists beyond the force majeure window, the force majeure protocol applies (Framework, Section 8.1; Section 13.1).

The decision-maker is the national regulator, acting on documented evidence. Extensions never extinguish redemption rights; the extended terms and new deadlines are published to token holders.

**Hardship extensions on fractional residential assets.** Where a hardship extension affects a fractional residential asset held under gradual ownership, the extension is read together with the Co-Ownership Deed for that asset (Section 5.1): the deed's provisions on maintenance and service charges, tax, use and occupation, death and inheritance, bankruptcy, co-owner disputes, and exit continue to apply during the extension, and any change to a payment or occupation term during hardship requires the agreement of the parties and the regulator's approval under step 2 above. An extension does not transfer any holder's share, does not dilute any holding, and does not suspend the deed.

---

## 12. Full Simulation — Singapore

This section is the full simulation (Framework, Section 7.4, Item 8; formerly Appendix E). It expands the simulation in Framework Section 12 with the issuance process, secondary-market projections, and the redemption walkthrough. An earlier variant of this simulation was set in the Jebel Ali Free Zone (Dubai); it was superseded by the Singapore scenario for geopolitical neutrality.

Note: the scenario below is purely hypothetical, intended to demonstrate how the Framework would function in an actual regulatory environment. It does not represent the endorsement, cooperation, or official participation of the Monetary Authority of Singapore (MAS) or the Government of Singapore.

The simulation is phased. Phase A (months 1–6) validates a single asset — the warehouse in Section 12.1 — with one issuer and limited participants; the figures in Sections 12.5 and 12.7 cover the Phase A asset. Phase B (months 7–12) adds two to three additional assets under the same small-scale conditions, gated on Phase A success against the Phase A gate criteria (Framework, Section 2.5) and separate approval by MAS.

### 12.1 The asset

| Item | Detail |
|---|---|
| Asset | Aluminum storage warehouse, 500 tonnes |
| Assessed value | SGD 2,000,000 (approximately USD 1.5 million) |
| Owner | "Asia Metals Pte. Ltd." (fictional) |
| Location | Singapore free trade zone |

### 12.2 Token structure (FT)

| Item | Detail |
|---|---|
| Total tokens | 200,000 |
| Price per token | SGD 10 |
| Minimum investment | 100 tokens (SGD 1,000) |

### 12.3 Licensed institutions

| Role | Institution |
|---|---|
| Primary custodian | "Escrow Trust Singapore" (registered with MAS) |
| Independent Custody Oversight | "Meridian Custody Singapore" (fictional; provides independent verification and oversight of the primary custodian) |
| Registry and issuance | Singapore digital asset registry (under MAS supervision) |
| Secondary market | "RWA Exchange Singapore" (under MAS supervision) |
| Licensed KYC provider | Holds identity data and issues verifiable attestations only (Section 4.4) |
| Liquidity backstop | Designated standby facility / standby buyer, named in the issuance terms (Section 6.5); not the government |
| National regulator | Monetary Authority of Singapore (MAS), financial innovation unit |

### 12.4 Issuance process

1. "Asia Metals Pte. Ltd." applies to the registry to tokenize the warehouse.
2. Two independent appraisers (accredited by MAS) value the warehouse at SGD 1,980,000 and SGD 2,020,000 respectively — a discrepancy of 2%, below the 5% threshold, so no third appraiser is required. Two appraisers were used as best practice, although a second appraiser is not required for an asset below the USD 10 million threshold (Framework, Section 3.1).
3. The custodian holds the warehouse title deed in its vault in the free trade zone.
4. The registry issues 200,000 tokens on the authorized permissioned blockchain.
5. Before issuance, MAS sets the risk-based escrow figure in writing (Section 12.7): the 0.5% pilot floor plus a risk add-on assessed on the asset class, custodian concentration, valuation uncertainty, and operational history (Section 3.5). The redemption liquidity specification is completed and the liquidity test is passed before trading begins (Section 6.5).

### 12.5 Secondary-market projection (first 12 months)

| Item | Figure |
|---|---|
| Estimated daily trading volume | 10,000 tokens (5% of the total) |
| Transaction fee (government) | 0.2% of transaction value (SGD 0.02 per token at SGD 10) |
| Average daily fees | SGD 200 |
| Estimated annual transaction fees (250 working days) | SGD 50,000 |

This projection covers the Phase A asset only; Phase B assets add their own volumes. The projection is illustrative: it assumes the stated daily volume and fee rate hold for 250 working days, and it is not a guarantee of revenue (see Section 12.9).

### 12.6 Redemption walkthrough

An investor submits a digital redemption request at any time. The maximum redemption time is 10 business days for FTs (Framework, Section 5), conditional on the pre-agreed, pre-tested funding source (Section 6). The walkthrough runs as follows:

1. **Request and verification.** The holder submits a fully digital redemption request; the registry verifies the holding and the request (Section 6.1).
2. **Funding.** Payment is made from the funding source named in the issuance terms (Section 6.5) — in this simulation, issuer reserves supplemented by the designated standby facility. The liquidity buffer / standby facility is named, with its amount stated in the issuance terms; it is never "to be decided".
3. **Queue.** If redemption requests exceed available liquidity on a given day, requests are paid in the published redemption queue order (Section 6.5), within the 10-business-day maximum. The anti-run mechanism (Section 6.2) applies in a crisis.
4. **Backstop.** If the obligor cannot pay from the primary funding source, the designated liquidity backstop — the standby buyer / redemption facility named in the issuance terms — performs. The backstop is not the government; the government does not fund redemptions.
5. **Payment and burn.** On approval, the cash equivalent of the tokens (SGD 10 per token) is paid to the investor's account and the redeemed tokens are burned.
6. **Failure.** If payment is not made within 10 business days, the cure and escalation procedure applies (Section 6.5): notice to the holder, a cure period, escalation to MAS, and interaction with the compensation fund per Section 2.6. Failure to pay is a stop condition under Framework Section 2.6.

A test redemption is executed end-to-end before go-live as the liquidity test (Section 6.5), and repeated at each reporting point.

### 12.7 Costs and fees (for simulation purposes only)

| Item | Amount |
|---|---|
| Issuance fee (0.5%) | SGD 10,000 |
| Optional annual maintenance fee (0.1%) | SGD 2,000 |
| Estimated annual transaction fees | SGD 50,000 |
| Pilot escrow (risk-based) | 0.5% pilot floor on SGD 2,000,000 = SGD 10,000 (approximately USD 7,500), PLUS the risk add-on set by MAS in writing before issuance (Section 2.4). The floor alone is insufficient as compensation for custodian default or operational disruption (Section 2.4); the add-on is set on the asset class, custodian concentration (a single custodian holding 100% of the pilot asset's value in Phase A), valuation uncertainty, and operational history. |

Note: the figures above are illustrative only. The 0.5% issuance fee is distinct from the 0.5% pilot escrow floor (Framework, Section 3.1): the fee is a charge for issuance, while the reserve is an escrow held against custodian default or operational disruption; likewise, the 0.1% annual maintenance fee on asset value is distinct from the 0.1% levy on registration and transaction fees funding the Damage Compensation Reserve Fund (Section 2.3). No fee of any kind is payable to the author or to any company for use of this Framework; the Framework is free to use under CC BY 4.0 (Framework, Section 6). The fees in this table are operational charges of the licensed registry, the platform, and the government, not payments for the Framework itself.

### 12.8 Summary

- The host government earns revenue from fees and taxes with no upfront expenditure.
- Small investors can participate in a physical asset from SGD 1,000.
- The full process, from application to issuance, is achievable in approximately three to four months.
- An illustrative five-year projection for the Phase A asset is set out below; a multi-jurisdiction projection remains future work.
- The pilot's final report is reviewed by an independent evaluator appointed by MAS (Framework, Section 2.7); Successful Adoption requires the evaluator's confirmation.

**Illustrative five-year projection (Phase A asset only).** The table below is illustrative, built from the 12-month figures in Sections 12.5 and 12.7. Assumptions: a single Phase A asset only; constant trading volume; constant fee rates; no additional assets; figures in SGD, nominal. The one-off issuance fee (SGD 10,000) and the annual maintenance fee (SGD 2,000 per year) are separate from the transaction fees in the table. **The projections in this table are not guaranteed revenue.** They are arithmetic extensions of the first-year illustrative figures under stated assumptions; they are not a forecast, not a commitment by any party, and not a basis for any investment decision. Actual fee income depends on the validation items in Section 12.9, none of which has been tested: if trading volume is lower, if fee rates change, or if the pilot does not proceed to the operational phase, actual revenue will be lower, and may be zero. No party — not the government, not the issuer, not the platform — guarantees any figure in this table.

| Year | Annual transaction fees (SGD) | Cumulative transaction fees (SGD) |
|---|---|---|
| 1 | 50,000 | 50,000 |
| 2 | 50,000 | 100,000 |
| 3 | 50,000 | 150,000 |
| 4 | 50,000 | 200,000 |
| 5 | 50,000 | 250,000 |

---

### 12.9 Singapore Pilot Financial Validation — requirements and independent stress testing

Before the Singapore pilot's financial case is relied on for any decision — including entry to the operational phase (Section 2.10) — each item below must be evidenced in writing in the pilot file and confirmed by the independent pilot evaluator (Framework, Section 2.7). No validation is recorded as performed, because none has been. The simulation is hypothetical (Section 12, introductory note) and does not represent the endorsement, cooperation, or official participation of MAS or the Government of Singapore.

| # | Validation item | What must be evidenced |
|---|---|---|
| 1 | Real custody costs | Actual custody fees for the Phase A asset, in SGD, against the archive range of 0.1–0.5% of asset value per year (Section 11.1) |
| 2 | Real insurance costs | Actual premium for physical-loss cover at full asset value (Framework, Section 3.1), from a licensed insurer, in SGD |
| 3 | Licensing costs | Actual licensing, registration, and regulatory fees in Singapore, in SGD |
| 4 | Real investor demand | Demand from Pilot Participants only (Framework, Section 2.2): approved participants and subscriptions actually received — not public-market demand, which the pilot does not test |
| 5 | Trading volume | Actual daily volume in Phase A against the projected 10,000 tokens per day (Section 12.5) |
| 6 | Liquidity-funding cost | Actual cost of the liquidity buffer or standby facility (Section 6.5), including test costs |
| 7 | Redemption-counterparty default probability | Assessed probability that the redemption obligor or backstop fails to pay, assessed under Section 1.1; assessment, data, and verifier recorded in writing |

**Independent stress testing of the Singapore model.** The Fund and the Singapore model are stress-tested under Section 2.9: commissioned by MAS as regulator for this simulation, performed by a party independent of the issuer ("Asia Metals Pte. Ltd."), custodian, registry, and platform — never by the issuer itself — covering single-custodian default, simultaneous disruption, valuation failure, a surge in redemption requests, and failure of the funding source or backstop. The test is performed before go-live of the operational phase and annually thereafter. Where it shows the minimum or buffer inadequate, the regulator revises the add-on (Section 2.4) or requires a larger buffer, and any shortfall before the operational phase is dealt with under Section 2.10.

**No guaranteed revenue.** The five-year projections in Section 12.8 are not guaranteed revenue. Until items 1–7 are evidenced from the pilot's actual record, the projections are illustrative arithmetic, not a financial case.

---

## 13. Extended Protocols

### 13.1 Force majeure — extended version

This section extends Framework Section 8.1 (Framework, Section 7.4, Item 9).

**Triggering events.** Force majeure covers events beyond the parties' control: war or threat of war; widespread international sanctions, including sanctions under Chapter VII of the UN Charter; natural disaster; global pandemic; widespread internet disruption; and a legal or regulatory change that renders continued performance of a material obligation impossible or unlawful.

**Notification.** Each party must notify the others within 30 days of the event, stating the nature of the event and its expected effect on performance.

**Suspension.** All executive obligations are suspended for up to 12 months. No party is liable for loss arising from delay or non-performance during the suspension. After 12 months, the parties have the right to withdraw without penalty.

**Rights during suspension.** Investors' redemption rights remain legally in force throughout the suspension and are executed under the continuity procedure, subject to applicable law and asset safety (Framework, Section 8.2).

**Resumption.** When the event ends, the parties notify each other, verify that the conditions for performance have been restored, and resume activities in phases, beginning with registry integrity and redemption processing.

### 13.2 Severability — extended version

This section extends Framework Section 9 (Framework, Section 7.4, Item 10).

1. **Effect of invalidity.** Should any provision of the Framework or this Companion be invalidated by a competent authority, the remaining provisions continue in full force.
2. **Replacement process.** Any party may propose a replacement provision. The implementing parties must, within 90 days and in good faith, agree a replacement that most closely achieves the original intent.
3. **Coordination.** Where a community governance body exists, it coordinates the proposal and adoption of the replacement; the decision rests with the implementing parties.
4. **Interim effect.** Until a replacement is agreed, the parties apply the remaining provisions and, where the invalidated provision is operationally necessary, the closest lawful equivalent under the law of the host jurisdiction.

### 13.3 Emergency continuity protocol — extended version

This section extends Framework Section 8.2 (Framework, Section 7.4, Item 12). The graduated soft-failure handling that precedes an emergency is set out in Section 15; this section applies once the emergency is declared.

1. **Trading halt.** On activation of Investor Protection mode, new trading is suspended for a maximum of 72 hours. Public announcements are issued through official channels, stating the reason for the halt, its expected duration, and the status of redemption rights.
2. **Interim administration — the Interim Trustee.** The Interim Trustee is appointed as set out in Framework Section 8.2: the Interim Trustee is appointed by the national regulator, from a person or institution named in advance in the Implementation Agreement, or, if no such person is available, by the adopting governments in consultation with one another. The Trustee's role is a limited, temporary operational duty: it protects investor rights over a short window and does not transfer the price or liquidity risk of the tokenized assets to the host government. In full, the Interim Trustee is defined as follows (proposed terms for the Implementation Agreement; adopters may adapt them):
   - **Appointment:** the Trustee is appointed by the national regulator on declaration of Investor Protection mode, recorded in writing with the Trustee's name, the date of appointment, and the mandate below. If the appointed Trustee is a public authority, the appointment names the responsible office and accountable officer within that authority. The Trustee is never the host government merely because that government has the largest asset volume; appointment is by the national regulator under Framework Section 8.2.
   - **Mandate:** preserve the registry and its records; appoint a successor custodian where the custodian has failed; execute redemptions in the published queue order under Section 6.5, using the funding source and the liquidity backstop named in the issuance terms; and communicate with token holders and the regulator as set out in Section 15.4.
   - **Limits:** the Trustee may not authorise new issuance; may not transfer price or liquidity risk to the government; may not alter any holder's proportional claim on the underlying asset; and may not dispose of a tokenized asset except as the continuity procedure and applicable law require for the execution of redemptions.
   - **Funding:** the Trustee's costs are met from the escrow / Damage Compensation Reserve Fund and from transaction fees, capped at an amount stated in the appointment and accounted for in full. The Trustee may not draw on government funds beyond that cap.
   - **Liability:** the Trustee acts in good faith within its mandate and is not liable for loss arising from acts performed in good faith under this protocol; liability is retained for wilful misconduct and gross negligence (see item 6 below).
   - **Expiry:** the Trustee's mandate expires 90 days after appointment, renewable once by the national regulator for a further period of up to 90 days (proposed). Renewal requires a written decision of the regulator stating the reasons. On expiry, the Trustee hands over to the successor arrangements the regulator designates.
   - **Public report:** on expiry or on the end of the emergency, whichever is earlier, the Trustee publishes a public report covering what it did, what it spent, the state of the registry and custody, redemptions executed, and any matters outstanding.
3. **Asset-value preservation.** During the emergency, each token continues to represent the same proportional claim on the underlying asset; no new tokens are issued and no holder's share is diluted. Redemption is executed at the last valid valuation, adjusted only by a verified appraisal where the regulator requires one. The following is suggested model text for the Implementation Agreement; adopters may adapt it: redemption is executed at the last valid valuation; where the regulator requires a verified appraisal, a single emergency appraisal is made by an independent appraiser appointed by the regulator, completed within a period the regulator sets; no new tokens are issued and no holder's share is diluted.
4. **Interim legal framework.** All rights and obligations remain governed by the last valid version of the standard prior to the deviation.
5. **Exit from emergency.** The emergency ends when the conditions that triggered it are resolved and the regulator confirms that the registry, custody, and market functions are operating normally. Trading resumes with public notice; a report on the emergency and its handling is published.
6. **Liabilities and immunities of the Interim Trustee.** The Interim Trustee acts in good faith within its mandate and is not liable for loss arising from acts performed in good faith under this protocol; liability is retained for wilful misconduct. The following is suggested model text for the Implementation Agreement; adopters may adapt it: the Interim Trustee is not liable for loss arising from acts performed in good faith within its mandate; liability is retained for wilful misconduct and gross negligence; claims are brought in the forum specified in the Implementation Agreement (Framework, Section 9.1); the Trustee's mandate and its expiry are recorded in writing.
7. **Review and revision of the standard.** Following the emergency, the adopting governments arrange for the standard to be reviewed and, where necessary, revised within a reasonable period (target: 9 months), by the Implementation Partners or another qualified party (Framework, Section 8.2, item 4). The review draws on the published report on the emergency and its handling (item 5 above).

### 13.4 Global transparency ledger

This section sets out the Global Transparency Ledger mechanism (Framework, Section 7.4, Item 13), reframed for the public release: it is a transparency instrument, not an enforcement instrument.

- **The ledger.** A public registry, web-based or on a distributed ledger, recording each adoption of the Framework: the adopting jurisdiction, the version adopted, the registry's public reference, and the date of adoption.
- **Registration.** Each adopting government or institution registers its adoption. Registration is a factual public record; it creates no obligation beyond the Framework's own terms.
- **Status changes.** Changes of status — including suspension, withdrawal, or a change of version — are recorded with their dates and stated reasons.
- **Reference for investors.** The ledger serves as a public reference for investors and the wider community to verify which jurisdictions have adopted the Framework and under which version.
- **No enforcement function.** The ledger records facts; it imposes no penalty and makes no finding of fault. Disputes are handled under the applicable Implementation Agreement and the review mechanism in Section 10.8.

### 13.5 Registry disruption — extended version (Framework, Section 13.2)

This section was introduced in the previous edition. It extends Framework Section 13.2 (registry infrastructure disruption) and replaces the former 7-day paper-trading rule. Under the former rule, a disruption lasting more than 24 hours activated a manual backup mode in which transactions were recorded temporarily on paper or through an offline system and trading continued. That rule is replaced in full by the rule below. The soft-failure operations in Section 15.3 mirror this section.

1. **Threshold.** A disruption of the registry system lasting more than 24 hours triggers this protocol. The licensed registry reports the disruption to the national regulator immediately, and in any event within 24 hours of its onset.
2. **Halt new trades and new issuance.** On triggering, new trades are halted and no new issuance takes place until resumption under item 6 below. The halt is announced through official channels and on each affected platform, stating the reason, the expected duration, and the status of redemption rights.
3. **Offline log only.** During the disruption, intake is recorded only in a sequentially numbered, dual-signed offline log. Each entry is numbered in sequence without gaps, signed by two authorized persons, and time-stamped. No other record of intake is kept, and no entry is made outside the log.
4. **No settlement, no transfer of title, no redemption payment until reconciliation.** Until the registry is reconciled under item 5 below, there is no settlement of trades, no transfer of title to any token or underlying asset, and no redemption payment. Redemption rights remain legally in force throughout (Framework, Sections 5 and 8.2), but their execution waits for reconciliation; the 10/45-day maximums (Section 6) run from reconciliation where the disruption prevented execution, and the delay and the revised dates are disclosed to holders.
5. **Independent verification before resumption.** Before trading resumes, the offline log is independently verified against the registry: an independent party appointed by the regulator checks every entry in the log against the registry record, confirms that no entry is missing, duplicated, or inconsistent, and reports in writing to the regulator. Resumption requires that verification and the regulator's confirmation that the registry, custody, and market functions are operating normally.
6. **Maximum recovery and handover.** The maximum recovery period is 7 business days from the onset of the disruption. If the registry is not restored and reconciled within 7 business days, the matter is handed over to the emergency protocol (Framework, Section 8.2; Section 13.3 of this Companion): the regulator declares Investor Protection mode and the Interim Trustee is appointed.
7. **T+2 suspended and disclosed.** The T+2 settlement ceiling (Framework, Section 3.2; Section 4.5) is suspended during the disruption. The suspension, its reason, and its expected duration are disclosed to token holders and the regulator at the outset and in each update under Section 15.4.
8. **Double-spending prevention.** No token, holding, or entitlement may be recorded, transferred, or paid twice. The sequential numbering and dual signing of the offline log, together with the independent verification against the registry before resumption (item 5), are the double-spending controls: an entry that is not in the log has no effect; an entry that appears twice is treated as a single entry and the duplicate is void; and no settlement, title transfer, or redemption payment is made on the basis of any record other than the verified registry after reconciliation.
9. **Cryptographic offline recovery protocol.** The offline log in item 3 is kept under the following cryptographic protocol, the operational implementation of the shared halt-and-offline-log protocol of Framework Section 13.2 (halt; offline log only; no settlement, title transfer, or redemption payment until reconciliation; independent verification; 7-day maximum recovery). It is stated once here; Sections 15.3 and 15.5 cross-reference this item:
    - **Unique transaction identifier.** Every entry carries a unique transaction identifier, assigned once at intake and never reused: registry code, date of intake, and sequence number (for example, `SG-REG-20261201-0007`). It is the entry's identity in verification, reconciliation, and Trustee action under item 11.
    - **Hash chain linking records.** Each entry records the cryptographic hash of the previous entry, forming a single hash chain; the first entry records the hash of the last verified registry state before the disruption. Any later insertion, deletion, or alteration breaks the chain and is detectable at verification, when the verifier recomputes it.
    - **Verifiable digital signature.** Each entry is signed by two authorized persons (item 3), each with a verifiable digital signature made with a key whose public counterpart is registered with the regulator before the disruption. An unverifiable signature, or an entry with only one signature, is invalid and has no effect.
    - **Auditable time and order.** Each entry carries a time-stamp recorded at intake and its sequence number; order is the sequence order. Where two entries share a time-stamp, the sequence number decides. No entry is back-dated or re-numbered after intake.
    - **Duplicate control.** Before acceptance, the intake officer checks the identifier against every identifier already in the log; a duplicate is rejected, and the rejection is logged with the identifier and time. At verification the verifier checks for duplicate identifiers and hashes; a duplicate is treated as a single entry and the duplicate is void (item 8).
    - **Independent recovery and reconciliation.** Recovery is performed by a party independent of the registry operator and of the parties that kept the log, appointed by the regulator. That party recomputes the hash chain, verifies every signature against the registered keys, checks every identifier for duplication, and reconciles every entry against the registry in sequence order. Only entries passing all four checks are migrated into the registry; a failing entry is set aside, logged with its identifier and reason, and referred to the regulator. Resumption requires that party's written report that the chain is intact, every signature verifies, no duplicate survives, and every surviving entry is reconciled, plus the regulator's confirmation that registry, custody, and market functions operate normally (item 5).
10. **Custody of the log.** The offline log, with its hash chain and signatures, is kept in at least two separate physical locations under two different authorized persons. It is preserved as an audit record after reconciliation, available to the regulator and the independent pilot evaluator (Framework, Section 2.7).
11. **What the Interim Trustee does if recovery exceeds 7 days — including overdue payments.** If the registry is not restored and reconciled within 7 business days, the matter passes to the emergency protocol (item 6; Framework, Section 8.2; Section 13.3) and the Interim Trustee is appointed. The Trustee must: (a) take custody of the offline log and its hash chain and preserve it; (b) commission the independent recovery and reconciliation in item 9, and authorise no settlement, title transfer, or redemption payment until reconciliation is complete and the regulator confirms resumption; (c) list every redemption that fell due during the disruption and remains unpaid — **overdue payments** — by unique transaction identifier and in published queue order (Section 6.5), with amount, original due date, and revised date; (d) pay those overdue payments first, in published queue order, from the funding source and backstop named in the issuance terms, once reconciliation is complete — before any new redemption request, with no new issuance until they are paid or the regulator directs otherwise; (e) where the funding source or backstop cannot pay, apply the payment-failure cure and escalation procedure (Section 6.5) and report immediately to the regulator — the failure is a stop condition (Framework, Section 2.6, item 7), and the Trustee must not pay from government funds or from the Damage Compensation Reserve Fund, which is not a redemption funding source (Section 2.6); and (f) publish the overdue-payments list, revised dates, and recovery state in the Trustee's public report (Section 13.3, item 2), and notify each affected holder individually. No penalty interest is payable unless the issuance terms so provide.

---

## 14. Education and Public Trust — Operations

This section gives the operational detail for the education and public trust layer (Framework, Section 3.4). The archive held no operational detail for this layer, so this section is developed from the Framework's own provisions: a mandatory investor education program, funded through transaction fees, with periodic transparency reporting.

### 14.1 Who delivers the program

- The program is delivered by each licensed platform to its own investors, as a condition of its licence. The national regulator approves the curriculum and the delivery materials before the platform begins operating.
- Where a jurisdiction has an independent investor-education body (for example, a financial-literacy agency or a consumer-protection authority), the regulator may assign delivery to that body instead; the platform remains responsible for confirming that each investor has completed the program before the investor's first purchase.
- Delivery may be digital (online modules, in-platform guidance) or in person, in the language or languages of the host jurisdiction. Completion is recorded in the platform's records and is available to the regulator on request.
- No investor may complete a first purchase until the program is completed; completion is a precondition of trading, not a recommendation.

### 14.2 Content requirements

The program must cover, at minimum:

- what a token is and is not: a defined economic and contractual right, not direct physical ownership (Framework, Section 4);
- the risks: price risk rests with the investor, and the government provides no liquidity and no price guarantee;
- how value is established: independent valuation, and the limits of the compensation fund — it covers custodian default and operational disruption, not price falls (Section 2.1); the Fund is capped at its balance, the per-claim and aggregate caps apply (Section 2.6), and there is no ultimate backstop and no government guarantee (Section 2.7);
- redemption: how to request it, the timelines (10 business days for FTs, 45 days for NFTs) as maximums conditional on a pre-agreed, pre-tested funding source (Section 6), the redemption queue, and the anti-run mechanism (Sections 6.2, 6.5);
- the liquidity caveat: a redemption right is not guaranteed liquidity — payment depends on the funding source named in the issuance terms, on the liquidity buffer or standby facility, and on the designated liquidity backstop; the queue states the order of payment when demand exceeds available liquidity; failure to pay is a stop condition (Section 6.5);
- gradual ownership: how token accumulation works and what happens at 100% (Section 5.1), including the Co-Ownership Deed requirement for residential and fractional assets and the restriction of housing gradual ownership to Phase B / the operational phase;
- fees and taxes: what the investor pays, to whom, and when;
- how to verify a holding on the registry and how to read the transparency reports (Section 14.4);
- how to complain: the platform's internal mechanism, the custodian's mechanism, and the three levels of dispute resolution — regulatory complaint handling, alternative dispute resolution, and judicial or arbitral resolution (Framework, Section 3.3).

Content must be factual and neutral: education materials must not promote any particular asset or platform. The regulator reviews the materials at least annually.

### 14.3 Funding from transaction fees

- The program is funded from transaction fees, as Framework Section 3.4 provides: the adopting government earmarks a portion of the transaction fees it collects (Section 7.2) for investor education, or requires licensed platforms to fund delivery from their own operating revenue as a condition of their licence. The choice is for the adopting government; either way, the basic program is free to the investor.
- Funding is ring-fenced for education and transparency reporting. It is not a payment for use of the Framework: no fee of any kind is payable to the author or to any company for use of this Framework; the Framework is free to use under CC BY 4.0 (Framework, Section 6).
- The community governance body's own education allocation (Section 10.5, 10% of its budget), where such a body exists, is separate: it funds education about the standard at the community level, not the investor-education program in any one jurisdiction.

### 14.4 Transparency reporting

- The regulator, or the body it designates, publishes a transparency report at least quarterly, covering: assets tokenized and their valuations; tokens issued, traded, and redeemed; transaction volumes and fees collected; the balance of, and any payouts from, the compensation fund (Section 2), including the annual public report on the Fund (Section 2.5) and the results of the annual stress test (Section 2.9); incidents, suspensions, and soft-failure events (Section 15) and their outcomes; and the education program's completion figures.
- Each licensed platform publishes the same figures for its own activity, in the same reporting periods, so that investors can compare platforms.
- Reports are published in the language or languages of the host jurisdiction and in a machine-readable form where the registry permits it. An annual independent review of the reports' accuracy is commissioned by the regulator.
- During the pilot, reporting follows the pilot's periodic reporting; the soft-failure test results form part of it (Framework, Section 13.3).

### 14.5 Four-layer operational criteria

The four layers of Framework Section 3 must each satisfy the following criteria in operation. The education program (Sections 14.1–14.2) explains these criteria to investors, and the transparency reporting (Section 14.4) measures and publishes performance against them.

| Layer | Operational criteria |
|---|---|
| Asset layer (Framework, Section 3.1; Section 3) | A licensed primary custodian subject to Independent Custody Oversight; independent valuation at the required frequency, with a third appraiser on a discrepancy above 5%; valid physical-asset insurance at full asset value; full disclosure of legal status, liabilities, and ESG obligations before issuance; periodic financial and environmental audits. |
| Registry layer (Framework, Section 3.2; Section 4.1) | Supervision by the national authority; settlement within T+2 business days (suspended only during a disruption, under Section 13.5, and disclosed); audit reporting on the basis of ISO 27001 or equivalent; encrypted storage with a post-quantum upgrade path; dual confirmation for minting and burning; secure supervisory API for the regulator; the token-native minimum in Section 4.5. |
| Market layer (Framework, Section 3.3; Sections 4.2–4.3) | Trading only on licensed platforms; automated AML/KYC and tax at transaction; the ten-layer anti-fraud system in operation; a live supervisory dashboard for the regulator; an internal dispute-resolution mechanism on each platform, with complaints handled at the three levels set out in Framework Section 3.3; no government obligation to provide liquidity. |
| Education and public trust layer (Framework, Section 3.4; this section) | Mandatory investor education completed before first purchase; regulator-approved, neutral content, reviewed at least annually; funding from transaction fees, with the basic program free to investors; quarterly transparency reporting and an annual independent review; a published complaints channel, with disputes handled at the three levels set out in Framework Section 3.3. |

Failure of any layer to meet its criteria is a soft-failure trigger (Section 15.2) and is reported in the next transparency report.

### 14.6 Separation of powers in operations

Responsibilities are separated among the custodian, registrar, market, regulator, and the community governance body (Framework, Section 1; Section 7.1). The following incompatibilities apply in operation; no single party may hold two roles listed as incompatible for the same asset or adoption:

- **Custody and appraisal:** a custodian may not appraise assets it custodies; appraisers must be independent of the custodian and of the issuer (Section 3.2).
- **Custody and registry record-keeping:** the custodian of an asset must not control the registry entries for that asset; minting and burning require dual confirmation by two authorized parties (Section 4.1).
- **Registry and market operation:** where the same licensed entity operates both the registry function and a trading platform, the two functions must be operationally separated — separate staff, separate accounts, and separate reporting lines — under an arrangement approved in writing by the regulator.
- **Platform operation and education content:** a platform that delivers the education program (Section 14.1) may use only regulator-approved content; education materials must not promote the platform's own products, and the regulator reviews the materials at least annually (Section 14.2).
- **Supervision and operation:** the national regulator supervises; it does not operate custody, registry, or market functions, and does not hold tokenized assets.
- **Standard-setting and operation:** the community governance body, where one exists, standardizes and maintains the Framework; it does not operate custody, registry, or market functions, does not supervise adoptions, and holds no tokenized assets (Section 10).
- **Conflicts of interest:** any party that discovers a conflict between its roles must disclose it to the regulator and withdraw from the conflicting role until the regulator decides otherwise (see the conflict-of-interest row in Section 1).

### 14.7 Pilot Disclosure Statement — contents outline

Framework Section 3.4 requires a disclosure statement for each pilot. This outline states its mandatory contents; it is not a full template. The statement must cover:

1. what the pilot is and what a token is and is not (Section 14.2);
2. the risks: price risk, liquidity limits, and pilot-stage risk;
3. the investor's rights: the redemption right, its timelines, the anti-run mechanism, and the distinction between a redemption right and guaranteed liquidity (Sections 6.1–6.2, 6.5);
4. the liquidity caveat: the funding source for redemptions, the liquidity buffer or standby facility, the designated liquidity backstop, the redemption queue, and the fact that failure to pay is a stop condition — a redemption right is not guaranteed liquidity, and the government does not fund redemptions (Section 6.5);
5. the Fund cap: the Damage Compensation Reserve Fund is capped at its balance, the per-claim and aggregate caps apply, and there is no ultimate backstop and no government guarantee (Sections 2.6–2.7);
6. costs and fees: what the investor pays, to whom, and when;
7. exit conditions: the pilot stop conditions (Framework, Section 2.6) and force majeure (Section 13.1);
8. how to complain (Section 14.2; Framework, Section 3.3);
9. acknowledgment: the investor acknowledges receipt of the statement before the first purchase, and the acknowledgment is recorded by the platform.

---

## 15. Soft Failure — Operations

This section gives the operational detail for the soft failure protocol (Framework, Section 13). The archive held no operational detail for soft-failure handling, so this section is developed from the Framework's own provisions. A soft failure is a degradation that can be corrected while the system keeps operating; it is distinct from a hard failure, which activates the emergency continuity protocol (Section 13.3; Framework, Section 8.2). Throughout any soft failure, investors' redemption rights remain legally in force (Framework, Sections 5 and 8.2).

### 15.1 Scope and principles

Soft failure covers: loss of public trust (Framework, Section 13.1); technical disruption of the registry (Framework, Section 13.2); and operational degradation in any layer, where a layer fails its operational criteria (Section 14.5).

- **Degrade gracefully:** respond slowly and predictably, without a sudden shock to stakeholders (Framework, Section 13). Correct before escalating.
- **Communicate early and factually** (Section 15.4).
- **Never suspend redemption rights as a soft-failure measure:** suspension of redemptions is a regulator power under Section 6.3, not a soft-failure tool.

### 15.2 Triggers

| Trigger | Detection | Owner |
|---|---|---|
| Negative news or influential rumors about the pilot or an adoption | Media and social monitoring; complaint surge | Response committee (Framework, Section 13.1) |
| Sudden rise in redemption requests beyond normal volumes | Registry and platform monitoring | National regulator |
| Registry disruption (system unavailable, data discrepancy) | Registry monitoring; platform reports | Licensed registry, reporting to the regulator |
| Custodian delay or failure to perform (short of default) | Custody reporting; audit findings | National regulator |
| A layer fails its operational criteria (Section 14.5) | Transparency reporting; audit | National regulator |
| Compensation fund below its minimum threshold (Section 2.4), or not replenished within 90 days of a draw (Section 2.8) | Fund reporting | Fund administrator, reporting to the regulator |
| Liquidity test failure or redemption payment failure (Section 6.5) | Registry and platform monitoring; obligor reporting | Redemption obligor; national regulator |

Any party that detects a trigger must report it to the national regulator within 24 hours. The regulator classifies the event and assigns a response level (Section 15.3).

### 15.3 Graduated response steps

- **Level 1 — Monitor:** the trigger is logged; the responsible party investigates and reports to the regulator within 5 business days; no public action unless the regulator requires it. Applies where the trigger is minor and no investor impact is detected.
- **Level 2 — Respond:** the three-member response committee (host government representative, Implementation Partner representative, communications specialist) convenes within 48 hours and issues a clarifying public statement through official channels within 72 hours (Framework, Section 13.1). Marketing and promotional activity may be paused for up to 30 days, without suspending trading or investors' redemption rights. Applies where public trust is affected or the trigger persists beyond Level 1.
- **Level 3 — Operate under the disruption protocol:** for registry disruption lasting more than 24 hours, the disruption protocol in Section 13.5 applies in full and replaces the former manual paper-trading mode: new trades are halted and no new issuance takes place; intake is recorded only in a sequentially numbered, dual-signed offline log; there is no settlement, no transfer of title, and no redemption payment until reconciliation; the offline log is independently verified against the registry before resumption under the cryptographic protocol in Section 13.5, item 9, stated once there and not restated here; the maximum recovery period is seven business days, after which the matter is handed over to the emergency protocol (Framework, Section 8.2; Section 13.3), with the Interim Trustee's duties on overdue payments set out in Section 13.5, item 11; T+2 is suspended during the disruption and disclosed; and double-spending is prevented by the sequential numbering, dual signing, hash chain, and independent verification (Section 13.5, items 8–9). Redemption rights remain legally in force throughout and are executed under the continuity procedure once reconciliation is complete. Applies where a technical or operational failure prevents normal operation.
- **Escalation:** an event moves from Level 1 to Level 2 if it is not resolved within 5 business days or if investor impact appears; from Level 2 to Level 3 if the registry or another core function cannot operate normally. De-escalation follows the recovery criteria (Section 15.5).

### 15.4 Communication duties

- The response committee (Level 2) or the regulator (Levels 1 and 3) is responsible for communication; no other party issues public statements about the event without the regulator's agreement.
- An initial notice is issued within 24 hours of a Level 2 declaration, through official channels and on each affected platform, stating: what happened; what it means for token holders; what is being done; and when the next update will follow.
- Updates follow at least every 72 hours while the event continues, and a closing notice is issued when the event is resolved. All notices are factual; they do not speculate about causes that have not been established.
- The event and its handling are recorded in the next quarterly transparency report (Section 14.4).

### 15.5 Recovery criteria

- **Trust-layer events:** the rumor or negative report has been corrected through official channels; redemption volumes have returned to normal ranges for at least 10 business days; the response committee declares the event closed.
- **Technical events:** the registry is restored and its records reconciled with the offline log under the cryptographic protocol in Section 13.5, item 9; all offline-log entries have been independently verified against the registry and migrated; the regulator confirms normal operation. The maximum recovery period is seven business days (Framework, Section 13.2; Section 13.5); failure to recover within that period is a handover trigger (Section 15.6).
- **Operational events:** the layer again meets its operational criteria (Section 14.5), confirmed by the regulator; or the compensation fund is restored to its minimum threshold (Section 2.4).
- A post-event report is published within 30 days of closure, covering the cause, the response, and any changes to procedures.

### 15.6 Handover to the emergency continuity protocol

- A soft failure is handed over to the emergency continuity protocol (Section 13.3; Framework, Section 8.2) when any of the following occurs: registry disruption beyond the seven-business-day recovery period; custodian default; loss of the ability to execute redemptions; or a determination by the regulator that the failure can no longer be corrected while operating.
- **Handover procedure:** the regulator declares Investor Protection mode; the response committee transfers its records and its current assessment to the Interim Trustee; new trading is suspended for a maximum of 72 hours (Section 13.3, item 1); redemption rights remain legally in force throughout and are executed under the continuity procedure.
- Handover is a change of regime, not a failure of the soft-failure protocol: the soft-failure record forms part of the emergency report (Section 13.3, item 5) and of the subsequent review (Section 13.3, item 7).

### 15.7 Soft failure test

- Once during the pilot period, a simulation exercise involving a limited failure scenario (for example, a temporary loss of access to the registry system) is conducted (Framework, Section 13.3). In the operational phase, the exercise is repeated at least annually, as Companion guidance.
- The exercise is designed by the regulator with the registry and the platform; it tests detection, classification, the response levels (Section 15.3) — including the disruption protocol in Section 13.5 — communication (Section 15.4), and recovery (Section 15.5).
- Results, including the time taken at each step and any gaps found, are recorded and form part of the pilot's periodic reporting (Framework, Section 13.3) and, in the operational phase, of the quarterly transparency report (Section 14.4). Gaps found are corrected before the next exercise.

---

## 16. Lighter-Weight Layer for Companies and Manufacturers

New in Version 2.1. This section covers Framework Section 7.4, Item 16. It is a proposal adopters may adapt; it does not replace the sovereign layer for government adoptions.

### 16.1 Purpose and scope

This layer applies to companies and manufacturers tokenizing their own assets — inventory, equipment, receivables — under the same four-layer logic as the Framework, with lighter governance: no sovereign registry requirement where a licensed registry suffices, and no Foundation involvement. The company remains the legal owner of the asset; token holders hold defined economic and contractual rights, as in the sovereign layer (Framework, Section 4).

### 16.2 Simplified custody and registry

A single licensed custodian is permitted where the regulator agrees, with Independent Custody Oversight retained. The registry may be a licensed commercial registry under regulator supervision. Valuation, insurance, and audit requirements (Sections 3.2 and 3.4) apply as in the sovereign layer, adapted to the scale of the company issuer. The token-native minimum (Section 4.5) applies: the registry is the authoritative record, fractional transfer is supported, programmable transfer restrictions are enforced at the registry, an immutable audit log is kept, and a supervisory API is provided.

### 16.3 Disclosure and investor protection

The disclosure statement per Section 14.7 applies, adapted for company issuers; the redemption specification per Section 6.5 applies; compensation fund participation applies as the regulator requires. Investor education (Section 14.1) applies to company-issued tokens as it does to government-adopted ones.

**Risk-based fund and liquidity specification, scaled to company size.** The company layer also uses the risk-based Damage Compensation Reserve Fund (Section 2) and the per-pilot redemption liquidity specification (Section 6.5), scaled to the size of the company issuer: the risk-based minimum is the 0.5% pilot floor plus the regulator-set risk add-on assessed on the company's asset class, custodian concentration, valuation uncertainty, and operational history (Sections 2.4 and 3.5); the per-claim and aggregate caps, the 90-day replenishment period (proposed), the annual stress test, and the annual public reporting of the Fund balance apply as in Section 2; and the redemption liquidity specification — named obligor, named funding source, named liquidity buffer or standby facility with its amount or formula, designated liquidity backstop (not the government), liquidity test before go-live and at each reporting point, published redemption queue, and payment-failure cure and escalation — applies in full, with amounts scaled to the company's issuance. Failure to pay remains a stop condition, and the government does not fund redemptions.

### 16.4 Reconciliation with pilot findings

This layer is informed by pilot-phase reporting: adopters must reconcile it with the actual findings of the pilot's final report and the independent evaluator's conclusions (Framework, Section 2.7) before operating it at scale. Where pilot findings contradict a provision of this layer, the pilot findings prevail until the layer is revised.
---

## Appendix: Version History

Version 2.4.1 (4 December 2026) is an errata and correction release mirroring Framework Version 2.4.1: custodian liability-insurance requirements, revenue qualification, Interim Trustee appointment clarification, official-name/attribution alignment, regulatory source-audit updates, and movement of detailed version history from the Preface to this Appendix. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026.

Version 2.1 (24 November 2026) mirrors the Framework v2.1 changes (custody-role rename, phased pilot, dispute-resolution distinction, redemption specification, data protection, disclosure outline, independent evaluation, regulatory change log), closes the companion's own gaps (per-jurisdiction references in Section 8.3, a phase budget template in Section 9.1, suggested emergency valuation and trustee liability text in Section 13.3, a tail-risk model in Section 2.7, and an illustrative five-year projection in Section 12.8), and covers Framework Section 7.4 items 14–16 (Sections 11.5, 5.5, and 16). Version 2.2 (24 November 2026) mirrors the Framework v2.2 corrections (Phase A gate criteria, corrected governance matrix, harmonized attribution, and the stated basis for the 0.5% ratio in Section 2.4).

Version 2.4 (1 December 2026) revises this Companion in full against the Framework, Version 2.4, and makes the following changes:

- **Section 1 (Detailed Risk Matrix):** a Risk Scoring Methodology is added (Section 1.1) — how Low/Medium/High likelihood and impact are computed, what data is used, who verifies, and how residual risk is measured — with a worked example (Section 1.2) justifying the liquidity-risk Medium–Low residual rating and stating when it must be corrected to Medium.
- **Section 2 (Damage Compensation Reserve Fund):** an Initial Capitalisation Mechanism is added (Section 2.10) — who funds the initial shortfall if fee income is insufficient, with proof of funding adequacy, certified by an independent auditor and approved by the regulator, required before the operational phase; and the annual stress test (Section 2.9) must now be independent, not issuer-run.
- **Section 10 (Governance Memorandum):** voting and dispute rules are added (Section 10.9) — member selection, independence, quorum, conflicts, official version publication, and inter-state dispute resolution — mirroring Framework Section 7.3; and the budget (Section 10.5) is reconciled so the archived 5% legal-defence allocation is funded from within the 10% contingency reserve, with the reconciled table re-stated.
- **Section 12 (Full Simulation — Singapore):** a Financial Validation Requirements list is added (Section 12.9) — real custody and insurance costs, licensing costs, real investor demand, trading volume, liquidity-funding cost, and redemption-counterparty default probability — the five-year projections are stated explicitly not to be guaranteed revenue, and independent stress testing of the Singapore model is required.
- **Section 13.5 (Registry disruption):** the offline recovery protocol is specified as a cryptographic protocol — hash chain, unique transaction identifier, verifiable digital signature, duplicate control, independent recovery and reconciliation, auditable time and order — implementing the shared halt-and-offline-log protocol of Framework Section 13.2, stated once here and cross-referenced from Sections 15.3 and 15.5; the Interim Trustee's duties where recovery exceeds 7 days, including overdue redemption payments, are stated (Section 13.5, item 11).
- **Cross-references:** every cross-reference was re-checked against the Framework, Version 2.4. The Interim Trustee appointment in Section 13.3 is corrected to match Framework Section 8.2, and Section 8.2 now states that the Property (Digital Assets etc) Act 2025 received Royal Assent on 2 December 2025 and came into force that day. All version references throughout this Companion now say Version 2.4.

Version history. Version 2.1 (24 November 2026) mirrored the Framework v2.1 changes and closed the Companion's own gaps; Version 2.2 (24 November 2026) mirrored the Framework v2.2 corrections. Version 2.3 (1 December 2026) mirrored the Framework v2.3 corrections: the 0.5% flat rate was retired as the sole rule for the Damage Compensation Reserve Fund, replaced by a risk-based minimum (0.5% pilot floor plus a regulator-set risk add-on); the EU Deposit Guarantee Directive 2014/49/EU analogy was deleted as justification; per-claim and aggregate caps, 90-day replenishment after a draw (proposed), an annual stress test, and annual public reporting of the Fund balance were added; the tail-risk model was corrected so there is no ultimate backstop; the 10/45-day redemption timelines became maximums conditional on a pre-agreed, pre-tested funding source, with a mandatory liquidity specification and a designated backstop; the disruption rule was replaced (Section 13.5, extending Framework Section 13.2) with a halt-and-offline-log regime and a 7-business-day maximum recovery; the Interim Trustee was defined in full; and the verifiable-attestation identity model and the token-native minimum were added.

---

## Concluding Note

This Companion is published as a public, open standard, together with the Framework, Version 2.4.1. It is offered to governments, regulators, companies, and the public in the hope that it will be used, tested, adapted, and improved. Feedback, corrections, and contributions from adopters and the wider community are welcome; future development of the Framework and this Companion is a matter for their adopters.

The author's name remains attached to this Companion through the attribution requirement in Framework Section 6 — permanently, on every use and every derivative — unless the author himself requests its removal from a particular version under Framework Section 6.6.

End of Document — Operational Companion, Version 2.4.1, Public Release Edition (Errata), 4 December 2026

*RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan — Operational Companion, Version 2.4.1 · CC BY 4.0 · 4 December 2026*
