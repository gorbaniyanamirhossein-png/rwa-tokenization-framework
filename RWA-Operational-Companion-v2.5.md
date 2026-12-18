# RWA Tokenization Framework — Operational Companion

## Version 2.5 — Public Release Edition

**Author role: Founder and Principal Architect — Amirhossein Gorbaniyan**

**Date: 18 December 2026**

License: This document is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). You are free to share and adapt this Companion, including for commercial purposes, provided you give appropriate credit to the author. To view a copy of this license, visit https://creativecommons.org/licenses/by/4.0/.

---

## Preface: Purpose and Relationship to the Framework

This Companion is the operational companion to the RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan, Version 2.5 (referred to throughout as "the Framework"). This Companion itself is Version 2.5, dated 18 December 2026. It sets out the operational substance that supports implementation of the Framework: the detailed risk matrix, the full damage compensation reserve fund, asset-layer and registry operations, worked token models, the detailed redemption procedure, the responsibility matrix and government revenue model, jurisdictional adaptation examples, the implementation roadmap, the governance memorandum, the special-circumstances guide, the full simulation, the extended protocols, the education and public-trust operations, the soft-failure operations, and the lighter-weight company layer. A companion document, LEGAL-ALIGNMENT-ALGORITHM.md, states the method by which an adopter tests each provision against host law; it is cross-referred to by name where the legal test, rather than the operational procedure, is what matters.

**Version status.** Version 2.5 supersedes Version 2.4.1 (4 December 2026, errata) for future use. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026; neither Version 2.4.1 nor Version 2.5 alters that submitted record, and neither was part of that submission. Version 2.5 is a substantive revision, not an errata release: it writes the risk matrix in full, gives the compensation fund a decision rule and a complete claims procedure, quantifies registry, market, and redemption requirements, replaces the governance memorandum with the single shared governance model, and rebuilds the Singapore simulation on stated assumptions. Detailed version history is in the Appendix.

**Precedence and conflicts.** The Framework states the principles, rights, and non-derogable protections; this Companion states the operating procedure that implements them. If the two conflict, the Framework prevails on principle and rights and this Companion prevails on procedure, except that where one provision is more protective of token holders than the other, the more holder-protective provision applies until the conflict is removed by a publicly logged errata. No provision of either document overrides mandatory host law. An adopter that identifies a conflict must record it in the regulatory change log (Section 8.4) and apply this rule in the interim; it must not silently choose the provision that suits it.

**Spelling convention.** This Companion uses American spelling — "tokenization", "tokenized", "license" (noun and verb) — except in official names, statutory titles, and direct quotations, which retain their original spelling (for example, a project or instrument officially named with "Tokenisation"). The same convention applies in the Framework.

The regulatory references in Section 8 and Framework Section 10 were source-checked for this edition, with sources accessed on 18 December 2026. That check confirms that a cited instrument exists and says what it is reported to say; it is not independent legal verification, not a survey of every jurisdiction's custody, property, insolvency, tax, consumer, and market-abuse law, and not a substitute for the clause-by-clause test in LEGAL-ALIGNMENT-ALGORITHM.md performed with licensed local counsel.

This Companion has the same status as the Framework: it is an open, non-binding proposal, released under CC BY 4.0, until its provisions are incorporated, by reference or in substance, into a duly executed Implementation Agreement between the parties concerned. It has never been tested in a live environment, is not law in any jurisdiction, and is not endorsed by any government, central bank, or regulator. It confers no personal privilege on the author: no royalty, no veto, no logo licensing, and no staged identity disclosure applies, and no fee of any kind is payable to the author for its use. Adopting governments remain responsible for aligning the Framework and this Companion with their own legislation, with the support of licensed local counsel (Framework, Section 7.2).

The sole condition of use is attribution to the official document name, "RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan" (Framework, Section 6). "Founder and Principal Architect" is the author's role description only and is not part of the official document name.

Notice on modified versions and misuse. The same conditions stated in Framework Section 6.6 apply to this Companion: any modified version must be clearly marked as modified, must be renamed so that it does not present itself as the original (Section 10.9), and must not imply the author's endorsement of any use; the author may request removal of his name from any version he considers a misuse, including any fraudulent or deceptive use; and the author bears no responsibility for modified versions or for any use made of them. The canonical version of this Companion is the author's release, identified by its SHA-256 hash recorded in the transparency ledger (Sections 10.9 and 13.4).

### Coverage of the Framework's future-provisions list

Framework Section 7.4 lists sixteen provisions. This Companion, Version 2.5, covers all sixteen, as mapped to Framework, Version 2.5:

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

**Provenance.** This Companion was reconstructed from the operational archive of Versions 1.19–1.21 and revised through Versions 2.1–2.4.1. Where the archive held a complete text, it was translated and then revised; where it held only an outline, the Companion develops that outline from the Framework's own provisions and says so in the text. Sections 5.5, 11.5, and 16 were new in Version 2.1; the Initial Capitalization Mechanism (Section 2.10) and the offline-recovery identifiers (Section 13.5) were new in Version 2.4, not in this edition. What is new in Version 2.5 is listed in the Appendix; nothing is described as new in this edition that an earlier edition already contained.

**Method and languages.** Regulatory statements in Section 8 rest on primary or official sources where available — statutes, regulator publications, and official gazettes or registers — checked in English; where the authoritative text is not in English, the statement is either drawn from an official English publication of the competent authority or expressly qualified as requiring confirmation against the authoritative text. Secondary reporting is used only to locate a primary source, never as the sole support for a statement of law. Citations give the instrument, its date, and a stable official URL accessed on 18 December 2026, without tracking parameters.

**Evidence grading.** Statements are graded implicitly by their wording, and the grade must not be upgraded by the reader: (i) *in force* — the instrument is enacted and commenced; (ii) *enacted, not yet in force* or *proposed* — it must not be relied on as current law; (iii) *guidance, pilot, sandbox, or industry framework* — non-binding, however authoritative its publisher; (iv) *not surveyed* — this Companion makes no statement, and the adopter must run the test in LEGAL-ALIGNMENT-ALGORITHM.md with local counsel. Figures introduced by this Companion — the risk add-on bands, caps, gates, buffers, timelines, and fee-allocation percentages — are proposed pilot requirements for the national regulator to set, not statements of existing law and not empirically calibrated values; they are labeled as proposed wherever they appear. The Section 9.1 budget template lists cost categories and payers and invents no prices; the Section 12 simulation is arithmetic on stated assumptions, labeled as such, with sensitivity ranges.

**Review by.** The regulatory references and the proposed figures in this edition should be reviewed no later than **30 June 2027**, or earlier on any material legal change recorded in the change log (Section 8.4). After that date they must be treated as stale until re-checked.

Cross-references use a marker convention: references that name the Framework — "Framework, Section X" or "Framework Section X" — are to the Framework, Version 2.5; bare references of the form "Section X" are to this Companion, Version 2.5. References to LEGAL-ALIGNMENT-ALGORITHM.md name that document and, where relevant, its step or test. The documents share section numbering in places, so the marker is what distinguishes them.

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
- Appendix: Version History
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

**Calibration and limits of the scores.** The 1–3 scales are ordinal: they rank risks against each other; they do not measure expected loss, and the product likelihood × impact is a ranking device, not a quantity. A score of 6 is not "twice" a score of 3, scores must not be averaged across risks, and no monetary provision may be derived from a score alone — monetary sizing comes from Section 2 (fund minimum and stress test) and Section 6.5 (liquidity specification). Each score carries a confidence level — **High** (local operating data), **Medium** (comparable-market data), or **Low** (judgment without comparable data, the normal position in a first pilot) — recorded beside it; a Low-confidence score must be re-scored after the first two quarters of operating data. **Correlation:** risks are not independent. Custodian failure, valuation failure, and a redemption surge commonly share a cause (a falling asset price, a platform outage, a loss of confidence), so the matrix must not be read as eleven separate exposures: the stress test in Section 2.9 models the correlated combinations, and where a common cause is identified the affected residual scores are raised together, not one at a time. **Impact is not reduced by procedure alone.** A control reduces impact only if it supplies money, a substitute performer, or a legally effective transfer of loss; a queue, a notice, or a published order reduces disorder and likelihood of escalation, but the impact of the underlying failure — for example, loss of redemption capability, which is a stop condition — remains High until funding or substitution is actually in place and tested. Section 1.3 applies this rule.


### 1.2 Detailed Risk Matrix

The matrix below is the operative matrix for a pilot or operational adoption. Scores shown are the starting assessment for a first single-asset pilot with no local operating history (confidence: Low throughout, to be re-scored on local data); an adopter must re-score for its own asset, institutions, and jurisdiction and record the data, confidence, and verifier for each row. "Controls" states the mitigation relied on for the residual score; if a control is absent or untested, the residual score reverts to the inherent score.

| Risk | Inherent L×I (score) | Controls relied on | Residual L×I (score) | Risk owner | Trigger / KPI |
|---|---|---|---|---|---|
| Liquidity — redemption demand exceeds available funding | 2×3 (6) | Named obligor, pre-agreed funding source, tested buffer/standby facility and backstop (§6.5); anti-run gate and queue (§6.2); failure to pay is a stop condition | 1×3 (3) Low–Medium | Redemption obligor; regulator verifies | Liquidity test result; queue length and oldest unpaid request; buffer utilization >50% |
| Custody — custodian default, misappropriation, or loss of asset | 2×3 (6) | Licensed custodian, segregation and host-law bankruptcy-remoteness (§8.1), Independent Custody Oversight, physical-loss insurance at full value, liability insurance, concentration cap, pre-committed successor (§3.1), Fund (§2) | 1×3 (3) Low–Medium | Custodian; custody overseer monitors | Missed inventory verification; insurance lapse; custodian share vs. cap; audit qualification |
| Valuation — material over- or under-valuation | 2×2 (4) | Independent appraisers, two-appraiser rule and 5% third-appraiser trigger (§3.2), stated frequency and stale-price rule, event-driven revaluation | 1×2 (2) Low | Issuer (pays); appraisers; regulator reviews | Appraisal discrepancy >5%; valuation older than its frequency limit; NAV vs. traded price gap >10% for 5 days |
| Fraud — issuer, insider, or third-party deception | 2×3 (6) | Ten-layer system (§4.2), KYC/AML attestations (§4.4), concentration cap after issuance (§4.2), market-abuse rules (§4.3), audit and disclosure (§§3.4, 14.7) | 1×3 (3) Low–Medium | Platform and issuer; regulator enforces | Wash-trading alerts; related-party share; unexplained volume/price moves; complaint rate |
| Cyber / registry integrity — compromise, key loss, data corruption | 2×3 (6) | Quantified registry requirements: key ceremony, threshold signing, HSM, RPO/RTO (Framework, §3.5), incident hours (§4.1); offline log and reconciliation (§13.5); security review | 1×3 (3) Low–Medium | Registry operator; platform for its systems | Incident count/severity; failed restore test; RTO breach; anomalous admin actions |
| Legal / regulatory — token reclassified, activity unauthorized, law changes | 2×3 (6) | Pre-issuance classification and LEGAL-ALIGNMENT-ALGORITHM.md test with local counsel (§8.1); change log (§8.4); severability (§13.2) | 1×3 (3) Low–Medium | Adopting government / issuer; local counsel advises | New law or regulator statement affecting classification; license condition breach; adverse court decision |
| Concentration — single custodian, holder, platform, or backstop dominates | 3×2 (6) | Custodian cap at any custodian count (§3.1); 20% holder cap at and after issuance (§4.2); backstop creditworthiness and replacement (§6.5) | 2×2 (4) Medium–Low | Regulator (sets caps); registry enforces holder cap | Largest custodian/holder share vs. cap; single-platform share of volume |
| Market integrity — manipulation, erroneous prices, disorderly trading | 2×2 (4) | Volatility cap with reference price and halt/reopen (§4.3), erroneous-trade rules, best-execution and surveillance duties | 1×2 (2) Low | Platform; regulator supervises | Halt frequency; spread and depth vs. §12 assumptions; cancelled-trade rate |
| Operational — process failure, settlement delay, key-person loss | 2×2 (4) | RACI (§7.1), succession for custodian/registry/platform (§§3.1, 4.1), tested backup/restore, incident reporting | 1×2 (2) Low | Each operator for its function; regulator oversees | Settlement beyond T+2; failed backup test; overdue reports |
| Governance — capture, deadlock, unauthorized change to the standard | 2×2 (4) | Single governance model: Adopters' Council, secretariat-only Foundation, quorum and amendment thresholds, canonical-version hash, fork renaming (§10) | 1×2 (2) Low | Adopting governments collectively | Votes failing quorum; disputed version claims; unlogged changes |
| Force majeure — war, sanctions, disaster, pandemic, infrastructure loss | 1×3 (3) | Narrowed triggers, partial performance, 72-hour notice, aggregate suspension cap, emergency continuity (§§13.1, 13.3) | 1×3 (3) Low–Medium (impact not reducible) | Adopting government and parties per Implementation Agreement | Event notice given; suspension days used vs. aggregate cap |

Residual impact remains High (3) for liquidity, custody, fraud, cyber, legal, and force-majeure risks: the controls reduce how likely the loss is, or supply a bounded fund, but if the event occurs at scale the consequence — loss of redemption capability, loss exceeding the Fund, or a stop condition — is still High as defined in Section 1.1. Any presentation of this matrix that shows those impacts as Medium without new money, insurance, or a substitute performer in place misstates the position.

### 1.3 Worked example — liquidity risk: why the residual rating is Low–Medium, and what would change it

The liquidity-risk row rates inherent likelihood **Medium (2)** and inherent impact **High (3)**, an inherent score of 6 (Medium). Likelihood is Medium because a small secondary market is inherently thin — few participating traders, illustrative daily volume of 5% of supply (Section 12.5), and a surge in redemption requests listed as a soft-failure trigger (Section 15.2). Impact is High because failure of redemption funding is a stop condition under Framework Section 2.6, item 7 (loss of redemption capability), and that definition does not change because a procedure exists.

The mitigations — the mandatory liquidity specification with a named obligor, pre-agreed funding source, tested buffer or standby facility, and designated backstop (Section 6.5), the quantified anti-run gate and queue (Section 6.2), and failure to pay as a stop condition — reduce **likelihood**, not impact: a tested, funded backstop makes an unpaid redemption less likely to occur. They do not reduce impact: if redemption funding nevertheless fails, the consequence is still loss of redemption capability and a stop condition, so impact stays **High (3)**. Residual likelihood is Low (1) only on evidence that the funding is pre-agreed and pre-tested, the buffer amount or formula is stated, and the backstop obligation is defined and creditworthy (Section 6.5). Residual score: 1 × 3 = 3, **Low–Medium**. (An earlier edition reached a Medium–Low residual by reducing impact to Medium; that was inconsistent with the impact definition in Section 1.1 and is corrected here — procedure contains disorder, it does not shrink the defined consequence.)

**Correction rule.** If the verifier finds the funding source was not pre-tested, the buffer has no stated amount or formula, or the backstop has no defined obligation or fails its creditworthiness test, the likelihood reduction is withdrawn: likelihood returns to Medium (2), the score becomes 6, the rating is corrected to **Medium**, and the correction is reported to the regulator and in the next transparency report. The same rule applies to every row: an untested control earns no score reduction.

---

## 2. Damage Compensation Reserve Fund (Full Version)

This section is the full version of the Damage Compensation Reserve Fund (Framework, Section 7.4, Item 1). It builds on the pilot-specific escrow in Framework Section 3.1 and applies to the operational phase. Earlier editions retired the 0.5% flat rate as the sole rule, deleted the EU deposit-guarantee analogy, corrected the tail-risk model so that there is no ultimate backstop, added the Initial Capitalization Mechanism (Section 2.10), and required the annual stress test to be independent (Section 2.9). Version 2.5 adds what those editions left open: a decision rule for the risk add-on (Section 2.4), a fee-allocation waterfall that funds the levy at a meaningful rate (Sections 2.3 and 7.2), segregated sub-funds, separated administrator/assessor/certifier roles, a complete claims procedure (Section 2.6), an assured replenishment source with working arithmetic (Section 2.8), and a specified stress-test design (Section 2.9).

### 2.1 Purpose

The Fund compensates losses arising from custodian default or operational disruption of a licensed platform. It does not compensate ordinary market price fluctuations or the physical loss of an asset: price risk rests with the investor, and physical loss is covered by the custodian's insurance at full asset value (Framework, Section 3.1). The Fund is capped at its balance: it pays no more than it holds, and no party — including the government — guarantees payments beyond the Fund's balance (see Section 2.7).

### 2.2 Pilot escrow and operational fund distinguished

- **Pilot escrow:** during the pilot, the parties open an escrow account, held with a third party and supervised by the regulatory authority, equal to at least the risk-based minimum set out in Section 2.4 — a pilot floor of 0.5% of the value of the tokenized assets plus a regulator-set risk add-on (Framework, Section 3.1). The figure for each pilot is set by the national regulator in writing before issuance.
- **Operational fund:** during the operational phase, the Fund is maintained on a flow basis, as set out in Section 2.3 below. The pilot escrow is folded into the operational fund at the start of the operational phase or returned, as the Implementation Agreement provides.

**Segregation and investment of escrow and Fund money.** Pilot escrow and Fund balances are held in accounts segregated from the own funds of the issuer, custodian, platform, administrator, and government, titled or otherwise recorded so that they are identifiable as held for token holders' compensation purposes under host law; the Implementation Agreement states the legal form (trust, escrow, segregated client-money account, or host-law equivalent) and local counsel confirms its insolvency effect — segregation is a host-law result, not a label (Section 8.1). Balances may be invested only in overnight or short-dated (≤ 90 days) host-government or central-bank instruments or insured deposits with a licensed bank unconnected with the custodian, in the host currency; no investment in tokenized assets, crypto-assets, related-party paper, or anything whose value correlates with the pilot asset. Investment income accrues to the Fund; investment loss is borne by the administrator if caused by breach of this rule, otherwise disclosed and made good under Section 2.8. Balances are reconciled monthly and the reconciliation is available to the regulator.

**Pooling decided: segregated sub-funds.** The Fund is **not** pooled across pilots or assets. Each pilot, and within the operational phase each asset (or regulator-approved asset class), has a segregated sub-fund with its own minimum, balance, claims, and replenishment obligation; a claim arising from one asset is paid only from that asset's sub-fund. Cross-subsidy between sub-funds is prohibited unless (a) it was disclosed to holders of both sub-funds before issuance, and (b) the regulator approves it in writing for a stated event and amount, recorded in the transparency report. This prevents a sound pilot's holders from silently funding a failed one, at the accepted cost of smaller individual balances — which is why the per-asset minimum in Section 2.4 must be adequate on its own. References below to "the Fund" mean the relevant sub-fund unless stated otherwise.

### 2.3 Funding

The Fund is funded from four sources, in this order of reliance:

- **Automatic levy — 15% of every transaction fee.** Every transaction fee charged under the Framework is allocated by the single fee-allocation waterfall in Section 7.2, of which the compensation-fund levy is **15% of the fee**. The levy is calculated on the fee actually charged, collected by the platform at settlement, and remitted to the relevant sub-fund within 5 business days; it is not a percentage of asset value and not 0.1% of fees (the former rate, which produced negligible amounts — see Section 2.10). Where the transaction fee is set at the illustrative 0.20% of transaction value (Section 12.5), the levy equals 0.03% of transaction value. An adopter that sets a lower transaction fee must either raise the levy share or accept, and disclose, slower fund accumulation and a larger contributor obligation under Section 2.8; the waterfall percentages may be varied only as Section 7.2 permits, and the levy share may not fall below 10% of the fee.
- **Contributor obligations.** The issuer and each licensed custodian and platform for the asset are **contributors** under the Implementation Agreement, which must state each contributor's share (by custodied value, traded volume, or fixed percentages summing to 100%) of initial capitalization (Section 2.10) and replenishment (Section 2.8). These obligations are mandatory terms, not voluntary contributions.
- **Annual membership contributions** from licensed institutions (indicative archive figure: USD 1,000 per institution, set by the adopting government), credited to the sub-funds of the assets each institution serves.
- **Compliance fines** levied for breaches of the Framework's rules, paid into the sub-fund of the asset concerned (or, if none, the emergency reserve, Section 7.2).

Fee income is variable (Section 12.5) and, in a first pilot, projected rather than observed; it therefore never substitutes for prepaid initial capitalization (Section 2.10) or for the assured replenishment source (Section 2.8), and shortfalls are never met from government funds.

### 2.4 Minimum threshold — risk-based

The minimum threshold of the Fund is risk-based. It is set by the national regulator for each pilot and for the operational phase, in writing, before issuance, and reviewed at least annually. The rule is:

**Risk-based minimum = pilot floor of 0.5% of the value of the tokenized assets PLUS a regulator-set risk add-on.**

The risk add-on is set by the national regulator on the basis of the following inputs, assessed per asset and per pilot (see also Section 3.5):

- **Asset class:** the type of asset and its inherent risk (for example, a standardized warehoused commodity versus a unique, illiquid, or hard-to-value asset);
- **Custodian concentration:** the share of total tokenized value held by a single custodian, and the number of custodians operating in the jurisdiction (see the concentration cap in Section 3.1);
- **Valuation uncertainty:** the reliability and frequency of valuation, the size of past appraisal discrepancies, and the availability of independent appraisers;
- **Operational history:** the track record of the custodian, registry, and platform concerned, including prior incidents, audit findings, and compliance history.

The regulator states the add-on figure, and the reasoning for it, in writing before issuance. The add-on may be zero only where the regulator so determines in writing on the basis of the four inputs above; it is not zero by default. The minimum is revised for the operational phase on the basis of the risk assessment of each asset and the determination of the national regulator.

**Decision rule for the add-on (proposed pilot requirement).** The regulator scores each of the four inputs in a band and sums the band values, expressed in percentage points (pp) of the tokenized asset value. Units are percentage points of asset value throughout; the add-on is the sum, subject to the maximum below.

| Input (weight in reasoning) | Band 0 | Band 1 | Band 2 | Band 3 |
|---|---|---|---|---|
| Asset class (30%) | Standardized, fungible, deep resale market: 0 pp | Standardized but thin market, or income-producing real asset: +0.25 pp | Unique/indivisible, or complex title: +0.50 pp | Illiquid, environmentally burdened, or untested class: +1.00 pp |
| Custodian concentration (25%) | Largest custodian ≤ cap (§3.1): 0 pp | Above cap with approved plan: +0.25 pp | Two custodians, largest >40%: +0.50 pp | Single custodian, 100% (typical Phase A): +1.00 pp |
| Valuation uncertainty (25%) | Continuous market price, daily: 0 pp | Two appraisers, discrepancy ≤5%, ≤6-monthly: +0.20 pp | Single appraiser or annual only, or past discrepancy >5%: +0.40 pp | Sampling/statistical valuation (micro-assets) or no independent appraiser available: +0.80 pp |
| Operational history (20%) | ≥3 years clean operation, audited: 0 pp | Operating, minor findings remedied: +0.15 pp | New parties, no track record: +0.30 pp | Prior incident, sanction, or failed test: +0.60 pp |

**Maximum and floor.** The add-on is capped at **3.50 pp**, so the total minimum never exceeds 4.00% of asset value under this rule; if the regulator judges that even 4.00% is inadequate, the correct response is to reduce pilot size, add custodians or insurance, or not proceed — not to raise the percentage without limit. The add-on may be zero only if every input scores Band 0, recorded in writing. The regulator records the band chosen for each input, the evidence for it, the sum, and the resulting currency amount in the pilot file before issuance, and re-scores at least annually and on any material change; a re-score that raises the minimum triggers Section 2.8 replenishment to the new figure.

**Worked calculation — Singapore Phase A (Section 12).** Asset SGD 2,000,000. Asset class: stored aluminum, standardized but thin token market, Band 1 = +0.25 pp. Concentration: single custodian holding 100%, Band 3 = +1.00 pp. Valuation: two appraisers, 2% discrepancy, Band 1 = +0.20 pp. History: new parties, Band 2 = +0.30 pp. **Add-on = 1.75 pp; total minimum = 0.50 + 1.75 = 2.25% of SGD 2,000,000 = SGD 45,000.** That amount — not the SGD 10,000 floor — is the figure that must be prepaid or irrevocably committed before trading (Section 2.10), and the figure replenishment must restore after a draw (Section 2.8).

**The EU Deposit Guarantee Directive analogy is deleted.** Earlier editions justified the 0.5% pilot ratio by reference to Directive 2014/49/EU (the EU Deposit Guarantee Schemes Directive), Article 10, which sets the target level for deposit guarantee schemes at 0.8% of covered deposits, with a minimum reduced target level of 0.5% in justified cases. That analogy is not comparable and is withdrawn as a justification. Bank deposits are standardized monetary claims on a bank; a tokenized real-world asset is a claim linked to a specific physical asset carrying custody risk, valuation risk, and legal risk that have no counterpart in a deposit guarantee scheme. The 0.5% figure is retained only as a pilot floor — a proposed pilot requirement set by the national regulator — not as a figure derived from deposit-guarantee practice, and not as law. The Directive does not govern this Framework.

**Worked example — why the floor alone is insufficient.** Take the Singapore pilot asset (Section 12.1): an aluminum warehouse valued at SGD 2,000,000, approximately USD 1.5 million. The 0.5% pilot floor on that asset is approximately USD 7,500. That sum is insufficient on its own as compensation for custodian default or operational disruption: a single custody failure, a valuation dispute, or a platform outage affecting that asset could produce losses many times larger than USD 7,500, and the Fund would be exhausted by a single modest claim. The floor is therefore only a starting point. Applying the decision rule above to that asset gives a total minimum of SGD 45,000 (2.25%), four and a half times the floor. The worked example shows why a flat 0.5% rate cannot be the sole rule.

### 2.5 Management

Three roles are separated and may not be held by the same person or firm for the same sub-fund: (1) the **fund administrator**, who holds and invests balances, collects the levy, and reports; (2) the **claims assessor** (Section 2.6), who decides claims; and (3) the **adequacy certifier**, who signs the Funding Adequacy Certificate (Section 2.10) and opines on the minimum. The administrator is appointed by the adopting government or, where one exists, by the Adopters' Council (Section 10) — never by the issuer or custodian whose default the Fund covers. The assessor and certifier must each be independent of the issuer, custodian, platform, registry, and administrator, on the independence criteria in Section 2.9. Fees for all three roles are stated in the Implementation Agreement and paid by the contributors, not deducted from claim payments. A financial report on the Fund is presented annually to the adopting governments. The Fund's accounts are kept separate from the operating accounts of any custodian, platform, or Foundation.

**Annual public reporting of the balance.** The Fund administrator publishes, at least annually, a public report stating: the Fund's balance; the risk-based minimum in force and the add-on figure set by the regulator; contributions received (levy, membership, fines); any claims paid, with the per-claim and aggregate caps applied (Section 2.6); any draw and the replenishment status (Section 2.8); the result of the annual stress test (Section 2.9); and the balance of each segregated sub-fund separately, with any approved cross-subsidy identified. The report is included in the transparency reporting under Section 14.4.

### 2.6 Activation and caps

The Fund is activated on the default of a custodian or a trading platform, or on operational disruption that causes loss to token holders. Claims are decided by the independent claims assessor (Section 2.5) under the procedure below; payment is limited to the loss actually suffered, to the caps, and to the balance available in the relevant sub-fund.

Two caps apply, both set by the national regulator in writing before issuance and published to token holders (these are proposed pilot requirements set by the national regulator, not law):

- **Per-claim cap:** the maximum payable on any single claim, expressed as an amount or as a proportion of the Fund's balance at the time of the claim.
- **Aggregate cap:** the maximum payable in total in respect of a single event or in a single reporting period, which may not exceed the Fund's balance.

Where valid claims exceed the aggregate cap or the sub-fund balance, claims are prorated under the claims-window rule below — not paid in filing order, which would reward speed over merit — and the unpaid balance is recorded. The unpaid balance is not a debt of the government and is not guaranteed by any party (see Section 2.7). The interaction with redemption payment failure is set out in Section 6.5: a redemption payment failure is first a matter for the redemption obligor, the liquidity backstop, and the cure and escalation procedure; the Fund is not a redemption funding source.

**Claims procedure (mandatory terms).** The Implementation Agreement and issuance terms must state the following; the summary given to holders (Section 14.7) must reproduce the deadline, caps, and proration rule in plain language.

1. **Who may claim.** The person who bore the loss: normally the holder of record at the time of the triggering event. If tokens were transferred after the event but before the loss was known, the claim follows the loss, not the token — the transferor claims for a loss already suffered, the transferee only for loss suffered after transfer — unless the transfer expressly assigned the claim in writing recorded with the registry. Duplicate claims for the same loss are consolidated and paid once.
2. **Deadline.** Claims must be filed within **180 days** of the later of the triggering event and its public announcement by the regulator or administrator; the assessor may extend by up to 90 days for a claimant who shows the announcement could not reasonably have reached them. Late claims are barred against the Fund (without prejudice to claims against the defaulter or its insurer under host law).
3. **Evidence and standard.** The claimant proves, on the balance of probabilities, holding, the triggering event, causation, and quantum, by registry records, transaction records, and documented loss. The assessor may rely on registry and administrator records without requiring the claimant to reproduce them, must give reasons in writing, and must decide within 60 days of a complete filing (extendable once by 30 days with notice).
4. **Priority and double recovery.** The Fund is **first-loss operational compensation, not a substitute for other recoveries**: physical loss is claimed first on the custodian's physical-loss insurance, liability loss on its liability insurance (Section 2.7), and the defaulter's estate is pursued under host insolvency law. The Fund pays the documented shortfall up to its caps, and may pay in advance of an insurance or insolvency recovery where delay would cause hardship, taking an assignment (subrogation) of the claimant's rights against the insurer or estate to the extent of the payment. No claimant may recover more than the loss: recoveries from any source reduce the Fund claim, and a later recovery after Fund payment is repaid to the sub-fund up to the amount paid.
5. **Proration with claims window and cut-off.** For an event expected to generate multiple claims, the assessor announces a claims window ending on the deadline in item 2. No payment (other than a hardship advance under item 4, capped at 25% of the assessed claim) is made until the window closes or the assessor certifies that all reasonably expected claims are filed. Valid claims are then aggregated; if they exceed the aggregate cap or balance, each is paid the same proportion of its assessed loss. This replaces any "pro rata in the order" formulation.
6. **Interest, tax, and currency.** Fund payments carry no interest for the period before the assessor's decision; amounts unpaid 30 days after decision bear interest at the host central bank policy rate plus 2 percentage points until paid. Payments are made in host currency; their tax treatment is the claimant's responsibility, and the administrator withholds only where host law requires it and states the withholding in the payment advice.
7. **Appeal.** A claimant may appeal to an independent adjudicator — a person or panel named in the Implementation Agreement, separate from the administrator, assessor, certifier, issuer, and custodian — within 45 days of the decision, on grounds of error of fact, law, or procedure. The adjudicator decides within 60 days; the decision binds the Fund. Further recourse is as host law provides. Appeal does not suspend proration for other claimants, but the assessor reserves the appealed amount until the appeal is decided.
8. **Surplus, refunds, unclaimed amounts, wind-down.** If a sub-fund exceeds 150% of its minimum for two consecutive quarters with no pending claims, the excess is applied first to reduce future contributor obligations, then, with regulator approval, refunded to contributors in proportion to contributions (levy-derived amounts are not refunded to traders; they reduce the levy share or transfer to the emergency reserve with disclosure). Unclaimed amounts after the deadline and any appeal period remain in the sub-fund. On wind-down of an asset, after all claims, appeals, and subrogation recoveries are settled, the remaining balance is distributed: first to unpaid assessed claimants up to their loss, then to contributors in proportion to net contributions, then any residue to the emergency reserve (Section 7.2) — never to the government as general revenue and never to the author.

### 2.7 Extreme tail risk — no ultimate backstop

For losses exceeding the Fund's balance (extreme tail risk), there is no ultimate backstop. This corrects the tail-risk model in earlier editions, which provided for emergency national injection or international insurance as a contingency of last resort. That provision is deleted. The position in this edition is:

- **The Fund is capped at its balance.** It pays no more than it holds.
- **The government does not guarantee the Fund.** No emergency national injection is provided for, and no government guarantee of any kind attaches to the Fund, to redemptions, or to token values.
- **Physical loss is covered by insurance at full asset value.** The custodian is required, separately from the Fund, to hold insurance against physical loss of the tokenized asset at full asset value (Framework, Section 3.1). Physical loss is therefore not a claim on the Fund.
- **Custodian liability insurance is separate and mandatory.** The custodian must also maintain professional-indemnity, fidelity/crime, and, where available on commercially reasonable terms, cyber insurance with a licensed insurer, at a minimum limit set in writing by the national regulator before issuance by reference to custodied value and operational risk. Material exclusions, deductibles, aggregate limits, and claims-made conditions must be disclosed to the regulator and summarized for token holders before issuance, and the certificate and continued cover verified at least annually and on any material change (Framework, Section 3.1). This cover does not substitute for segregation, bankruptcy-remoteness, Independent Custody Oversight, or the Fund; the Fund remains first-loss operational compensation capped at its balance, not a guarantee of principal.
- **Custodian default beyond the Fund is borne under insolvency and priority rules.** Losses from a custodian default that exceed the Fund's balance are borne in accordance with the insolvency and priority rules of the host jurisdiction and the legal-rights and asset-linkage model (Framework, Section 4.4): tokenized assets are held bankruptcy-remote from the custodian's own estate, and token holders hold legal priority in insolvency as the Implementation Agreement and host law provide. The Fund does not substitute for those rules, and no party is obliged to make up the shortfall.

The following model is suggested, not mandatory, for the orderly handling of a loss that exceeds the Fund's balance; its trigger, decision-maker, and process must be defined before the operational phase begins:

- **Trigger:** losses exceeding the Fund's balance, confirmed by the claims assessor.
- **Decision-maker:** the national regulator, acting on the assessor's assessment, with notice to the adopting governments and to token holders.
- **Process:** the assessor applies the per-claim and aggregate caps and the claims-window proration (Section 2.6), the administrator pays up to the Fund's balance, the unpaid balance is recorded, and the matter is referred to the insolvency and priority process under Framework Section 4.4. The regulator publishes a report on the event. No injection, guarantee, or make-whole payment is implied by this process.

### 2.8 Replenishment — assured source and arithmetic

After any draw, the sub-fund must be restored to its risk-based minimum within **90 days** (proposed pilot requirement). Levy income alone cannot assure this, and the arithmetic must be shown, not asserted: on the Singapore base case (Section 12.5) the levy yields SGD 7,500 per year (15% of SGD 50,000 fees), so restoring even a SGD 22,500 draw — half the SGD 45,000 minimum — from the levy alone would take three years. Replenishment therefore rests on an assured source, in this order:

1. **Contributor replenishment obligation (mandatory).** Each contributor (Section 2.3) must pay its stated share of the shortfall within 30 days of the administrator's call, and in any event so that the minimum is restored within 90 days. The obligation is a term of the Implementation Agreement, survives a contributor's loss of license for events arising while it operated, and is enforceable by the administrator for the benefit of holders.
2. **Standby contribution facility.** Before trading begins, the contributors must put in place a standby facility — a committed credit line, bank guarantee, or cash-collateralized commitment from an institution unconnected with the custodian — in an amount at least equal to the sub-fund minimum, drawable by the administrator if any contributor fails to pay within 30 days. Its provider, amount, expiry (no earlier than 12 months after the last token is redeemed), fee, and draw conditions are stated in the issuance terms; expiry without replacement is a soft-failure trigger (Section 15.2) and blocks new issuance.
3. **Levy rebuilding.** Levy income thereafter rebuilds any buffer above the minimum and repays facility drawings as the facility terms provide; it is the third source, not the assurance.

Worked arithmetic (Singapore): minimum SGD 45,000; draw SGD 22,500; balance SGD 22,500. Contributors are called for SGD 22,500 in their stated shares within 30 days; if a contributor defaults, the standby facility (≥ SGD 45,000) is drawn for that share. The minimum is restored within 90 days regardless of trading volume. If replenishment is not completed within 90 days, the administrator reports to the regulator, new issuance is suspended, the shortfall is a soft-failure trigger (Section 15.2), and the position is reported in the next transparency report (Section 14.4). The government never replenishes the Fund.

### 2.9 Annual stress test — independent

The Fund is subject to an annual stress test, commissioned by the national regulator. The stress test must be **independent**: it is performed by a party independent of the issuer, the custodian, the platform, and the registry — never by the issuer itself, and never by a party that designed, operates, or profits from the arrangements being tested. Independence means: (a) no financial interest in the issuer, custodian, platform, or registry, and no fee contingent on the outcome; (b) the tester did not design the Fund's rules, the liquidity specification, or the valuations under test; (c) access to the Fund's accounts, claims history, custody and valuation records, and registry data, reporting directly to the regulator, not through the issuer; and (d) appointment by the regulator, with appointment, scope, and fee recorded in writing. An issuer-run test does not satisfy this section.

The test is performed annually, before go-live of the operational phase, and again on any material change (new asset class, change of custodian, draw on the Fund, failed liquidity test under Section 6.5). It assesses whether the Fund's balance, at its risk-based minimum, would cover plausible loss scenarios — single-custodian default, simultaneous operational disruption, valuation failure — and whether the risk add-on (Section 2.4) remains adequate; the same independence requirement applies to the Singapore model (Section 12.9). Results go to the regulator and are summarized in the annual public report (Section 2.5). Where the minimum is shown inadequate, the regulator revises the add-on in writing, and any shortfall before the operational phase is dealt with under Section 2.10, or under replenishment (Section 2.8) after a draw.

**Stress-test design (minimum specification).** A test that does not state its shocks proves nothing. Each test must publish its assumptions and apply at least: (a) **shocks** — single largest custodian default with 40% recovery on custodied value after 18 months; simultaneous platform outage of 10 business days with redemption requests at 25% of supply; valuation fall of 30% (standardized assets) or 50% (unique/illiquid assets) over the horizon; fraud loss equal to the largest holder concentration; and failure of the standby facility provider; (b) **correlations** — the custodian-default, valuation-fall, and redemption-surge shocks are applied together as one combined scenario, because they share causes (Section 1.1), in addition to each shock alone; (c) **horizon and haircuts** — 12 months, with insurance recoveries haircut by 25% for coverage dispute and delay, facility drawings haircut by 10%, and levy income assumed at the low sensitivity case (Section 12.5), not the base case; (d) **pass/fail** — the sub-fund passes only if assessed claims in the combined scenario can be paid to at least 80% of assessed loss within the caps and the minimum can be restored within 90 days under Section 2.8 without government money; otherwise it fails, the add-on or facility is increased, and new issuance is suspended until a retest passes; (e) **reverse stress test** — the tester states the loss magnitude and combination that would exhaust the sub-fund and leave claims unpaid, and the regulator publishes that breaking point in summary. Assumptions, results, and the breaking point are summarized in the annual public report (Section 2.5); full working papers go to the regulator.

### 2.10 Initial Capitalization Mechanism — proof of funding adequacy before trading and before the operational phase

Flow income cannot capitalize the Fund, and the corrected arithmetic shows why. On the Singapore base case, annual transaction fees are SGD 50,000 (Section 12.5); the Fund's share under the waterfall is the 15% levy, i.e. **SGD 7,500 per year** — not SGD 50,000 (the whole fee, which was never the Fund's) and not SGD 50 (0.1% of fees, the former levy rate). Against a risk-based minimum of SGD 45,000 (Section 2.4), even the corrected levy would take six years to accumulate the minimum, assuming base-case volume from day one. Capitalization must therefore be prepaid.

**Day-one rule.** Only amounts **prepaid into the segregated sub-fund, or irrevocably committed** under an unconditional, drawable commitment (cash collateral, bank guarantee, or standby facility meeting Section 2.8) count toward the minimum. Projected fee income, expected membership contributions, and non-binding letters of intent count for **zero**. There is no contradiction to resolve by optimism: the Fund holds at least its minimum on the first day of trading and on the first day of the operational phase, or trading does not begin / the operational phase does not begin.

**Who funds the Initial Capitalization Amount.** The Amount is the risk-based minimum minus the prepaid balance carried over from pilot escrow, each figure stated in writing. It is funded by the contributors (Section 2.3) in their stated shares — issuer first where the Agreement so orders, then licensed custodians and platforms — and by no other party. The government does not fund it under any circumstances: it does not guarantee the Fund (Section 2.7), does not fund redemptions (Section 6.5), and does not act as liquidity backstop.

**Funding Adequacy Certificate.** Before trading begins, and again before the operational phase, the regulator must receive and approve a Funding Adequacy Certificate signed by the independent adequacy certifier (Section 2.5) — not the administrator and not the claims assessor — stating: the minimum and its band-by-band derivation (Section 2.4); the prepaid balance and the form and provider of any irrevocable commitment counted; the standby contribution facility (Section 2.8); projected levy income with assumptions, shown for information and expressly not counted toward day-one adequacy; and the certifier's opinion that the sub-fund holds at least the minimum on day one. If the Certificate is not provided or not approved, trading / the operational phase does not begin, pilot escrow remains in place or is returned as the Agreement provides, and no new issuance takes place. Where contributors cannot fund the Amount, the pilot is reduced in size or deferred, not underwritten. The Fund is never operated below its minimum on expected future income.

---

## 3. Asset-Layer Operations

This section gives the operational detail for the off-chain asset layer (Framework, Section 3.1).

### 3.1 Custody

- Assets are held by a licensed primary custodian (the direct physical custodian of the asset), subject to Independent Custody Oversight — independent verification and oversight of the primary custodian's actions, performed by a party independent of the primary custodian.
- **Pre-committed successor and succession timetable.** Before issuance, the Implementation Agreement names a successor custodian (or a ranked panel of at least two) that has agreed in writing to accept transfer on the terms stated, with its fees or fee formula fixed in advance. On a succession event — insolvency, loss of license, operational incapacity, or regulator direction — the timetable is: **day 0–1**, regulator freezes new issuance and custodian withdrawals except to preserve the asset, and notifies holders; **within 5 business days**, joint inventory and condition verification by the overseer and successor; **within 15 business days**, legal transfer of custody, registry update, and insurance endorsement to the successor; **within 30 calendar days**, completion report to the regulator and holders. Trading may be halted for the transfer window under Section 13.3/15.3; redemption rights are not extinguished and queue in published order.
- **Costs and disputed condition.** Succession costs are borne first by the outgoing custodian or its estate/insurer, then by the issuer; they are not deducted from holder claims or the Fund except where the Fund has paid a claim and is subrogated (Section 2.6). If the asset's condition or quantity is disputed at transfer, the overseer's verified inventory is provisionally authoritative, the disputed portion is segregated and independently inspected within 15 business days, and trading in the affected asset resumes only on the verified quantity; any shortfall is a claim against the outgoing custodian, its insurance, and then the Fund within its caps.
- **Lapsed insurance remedy.** Physical-loss and liability cover (Section 2.7) must be continuous. The custodian must evidence renewal 30 days before expiry; if cover lapses or is not evidenced, new issuance and trading in the affected asset are suspended automatically, the regulator may direct the issuer to procure replacement cover at the custodian's cost, and if cover is not restored within 15 business days succession is triggered. Holders are notified within 2 business days of any lapse.
- **Concentration cap at any custodian count.** The cap applies whenever more than one custodian operates, and is a condition of scaling beyond a single-asset pilot: with **2 custodians**, no custodian holds more than **40%** of total tokenized value in the jurisdiction; with **3 or more**, no more than **30%**. A single-custodian Phase A pilot is the stated exception (100% of one asset), priced into the risk add-on (Section 2.4) and disclosed. The regulator may approve a higher limit in writing only where: no additional licensed custodian is available despite a documented market test; the custodian meets enhanced capital, insurance, and audit conditions stated in the approval; the approval is time-limited to 12 months and published; and the risk add-on is raised accordingly. **Transition:** an existing custodian above a newly applicable cap has 12 months to transfer assets or for new issuance to rebalance shares; during transition it may not accept new assets that increase its share, and its share is reported quarterly. Grandfathering protects existing custody from forced immediate transfer; it does not permit growth above the cap.
- **Physical verification.** The overseer physically inspects the asset at least **quarterly** (monthly for fungible bulk and perishable or movable assets), verifying existence, quantity, quality against the issuance specification, segregation and marking, and storage conditions; one inspection per year is unannounced. Before issuance and annually thereafter: title and encumbrance search in the relevant register (land, warehouse receipts, liens, pledges), confirmation that the asset is unencumbered or that encumbrances are disclosed and subordinated as the terms state, and environmental compliance check proportionate to the asset (permits, contamination, decommissioning obligations). For **fungible bulk** (grain, metal, oil in common storage): tokens claim an undivided share of the identified bulk, the bulk is measured by a stated method (weighbridge, survey, meter) with a stated tolerance, withdrawals require overseer countersignature, and any shortfall beyond tolerance suspends issuance and triggers Section 2.6/insurance notification. Inspection reports go to the regulator; summaries to holders.

### 3.2 Valuation

- **When two appraisers are required.** At least two independent appraisers licensed or recognized by the national regulator are required for (a) every pilot asset, regardless of value — the pilot is where valuation credibility is established, and the Singapore simulation's two appraisers (Section 12.4) are therefore the rule, not best practice; and (b) any asset above the USD 10 million threshold (FX rule below). Below that threshold in the operational phase, one appraiser suffices unless the regulator requires two.
- **Discrepancy rule and weights.** A discrepancy is the absolute difference between appraisals divided by their **mean**; if it exceeds **5%**, a third appraiser is appointed. The final value is the weighted average of the two closest appraisals, weighted **60% to the appraisal closer to the third (or, absent a third, to the more recent)** and 40% to the other; where all three are within 5% of each other, the median is used. Weights, values, and the denominator are recorded; no appraisal may be discarded without a written reason.
- **Method, date, and NAV.** Each appraisal states its method (market comparison, income, replacement cost, or quoted price for standardized commodities, with adjustments itemized), valuation date (the date to which the value speaks, no more than 30 days before reliance), currency, and assumptions. **Net asset value (NAV) per token** = (appraised asset value + cash and receivables attributable to the asset − liabilities, accrued custody/insurance/tax, and accrued redemption obligations) ÷ tokens outstanding (Section 5.1 on outstanding vs. maximum supply). NAV is calculated by the registry or administrator from the appraisal, not by the appraiser, and published with its inputs.
- **Frequency; illiquid and high-volatility defined.** Valuation is repeated at least **annually** for illiquid assets and at least **every six months** for high-volatility assets, and quarterly where either the asset has no observable market price or NAV is used for redemption pricing more often than the appraisal cycle (in which case Section 6.1's stale-price rule applies between appraisals). *Illiquid* means no arm's-length sale of a comparable asset in the jurisdiction in the preceding 12 months, or expected sale period over 180 days. *High-volatility* means the asset's observable price or appraised value has moved more than 20% in any 6-month period in the preceding 3 years, or its class is designated volatile by the regulator.
- **Independence and fee payer.** An appraiser must have no financial interest in the issuer, custodian, platform, or asset, must not have valued the same asset for the issuer in a transaction capacity in the preceding 2 years, and is appointed from a regulator-recognized panel; rotation at least every 5 years. The issuer pays the fee, which must not be contingent on the value reached; the fee and payer are disclosed.
- **Stale-price and event-driven revaluation.** A valuation is stale after its frequency limit, or immediately on a material event: physical damage, loss of a major tenant/contract, environmental incident, market price movement over 15% for comparable assets, or custodian succession. A stale valuation may not be used for new issuance or redemption pricing; the regulator may suspend both until revaluation. Event-driven revaluation is commissioned within 10 business days of the event becoming known.
- **USD thresholds, FX, and cliffs.** USD thresholds in this Companion (USD 10 million; USD 500,000 in Section 3.3) are converted to host currency at the host central bank reference rate on the **issuance approval date**, recorded in the pilot file, and re-fixed annually on the anniversary. Crossing a threshold **by FX movement alone** does not trigger immediate reclassification: the asset keeps its current treatment for 12 months, during which the issuer prepares for the higher treatment, which then applies from the next valuation cycle. Crossing by real value change applies from the next cycle without the grace period. Host-currency equivalents are published to holders so the threshold is never a hidden cliff.

### 3.3 Micro-asset tokenization

Assets valued below USD 500,000 (FX rule, Section 3.2) may be tokenized under simplified rules, which simplify valuation method — not holder rights:

- **Sampling standard.** Statistical/sampling valuation must state the population, sampling frame, random selection method, and sample size sufficient for a **95% confidence level with a margin of error no greater than ±5% of total value**; the reported value is the **lower confidence bound**, not the point estimate, so sampling error is borne by the issuer, not holders. The sample is re-drawn at each valuation; the same items may not be presented repeatedly.
- **Title verification.** Sampling never substitutes for title: ownership and encumbrance of the whole pool are verified by register search or, where no register exists, by documented chain of title confirmed by local counsel before issuance.
- **Heterogeneity limit.** A micro-asset pool must be homogeneous: no single item may exceed 10% of pool value, and items must share class, location, and legal treatment; a heterogeneous pool is split or valued in full under Section 3.2.
- **Error correction.** If a later full count or audit shows value overstated beyond the margin of error, issuance is suspended, NAV is restated, the issuer makes good the shortfall in cash or additional assets within 30 days, and holders who redeemed at the overstated NAV are not clawed back except in fraud; holders who bought at the overstated NAV have a claim under Section 2.6 / against the issuer as the terms state.
- A minimum of 10,000 tokens must be issued for the asset, so holdings can be genuinely fractional. Token holders hold economic rights only; they have no voting or management rights in the underlying asset — but they retain information, redemption, complaint, and objection rights, including the Section 6.3 objection to suspension (holders of 10% may object) and standing to claim under Section 2.6. "Economic rights only" must never be drafted to remove those protections.

### 3.4 Disclosure and audit

- Full disclosure of the asset's legal status, liabilities, and environmental (ESG) obligations is required before issuance.
- Periodic financial and environmental audits of the custodied assets are required; the frequency is set by the national regulator, at least annually.

### 3.5 Risk-add-on inputs for the regulator

The inputs below feed the decision rule in Section 2.4; the band chosen for each input must be evidenced as follows, per asset and per pilot, in writing before issuance:

- **Asset class:** standardization and fungibility, depth of resale market, physical-damage susceptibility, environmental burden, and complexity of legal title (Section 3.1 verification reports).
- **Custodian concentration:** each custodian's share of total tokenized value against the Section 3.1 cap for the actual custodian count, including the single-custodian Phase A position.
- **Valuation uncertainty:** number of appraisers, discrepancy history against the 5% rule, valuation frequency and staleness (Section 3.2), and sampling confidence bounds for micro-assets (Section 3.3).
- **Operational history:** incidents, audit findings, compliance history, soft-failure test results (Section 15.7), and prior stress tests (Section 2.9) for the custodian, registry, and platform.

The regulator records each band, its evidence, the summed add-on, and the currency amount in the pilot file, and re-scores at least annually and on any material change — change of custodian, new asset class, incident, or failed test.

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
- **Event logging:** all registry operations are recorded in an immutable, append-only event log (see privacy/rectification rule in Section 4.4); log records are retained for at least **10 years** after the last token of the asset is redeemed, or longer where host law requires, in a form the regulator can read without the operator's proprietary software.
- **Availability: RPO/RTO.** The canonical recovery objectives (RPO, read-access RTO, full-processing RTO, and quarterly restore testing with results reported to the regulator) are those stated in Framework, Section 3.5; they are deliberately not restated here, so the two documents cannot diverge. Technical restoration within the RTO does not itself resume trading or settlement: independent reconciliation and regulator confirmation under Section 13.5 (Framework, Section 13.2) are also required. These are proposed pilot requirements; a registry that cannot meet the Framework objectives must say so before issuance, and the shortfall is priced into the risk add-on (Section 3.5) and disclosed.
- **Key management.** Mint/burn and administrative keys are generated in a documented **key ceremony** with at least two independent witnesses and a signed transcript; held in **HSMs** (or regulator-accepted equivalent) under **threshold control (at least 2-of-3)** so no single person or device can mint, burn, or alter records; rotated at least annually and on any personnel change in a key-holder role; recovery shares are sealed with separate custodians. Algorithms: current regulator-recognized standards (for example Ed25519 or ECDSA P-256 signatures, SHA-256 hashing, AES-256 encryption at rest, TLS 1.2+ in transit), with a post-quantum migration plan reviewed annually — "upgradeable" without a plan does not satisfy this requirement.
- **API requirements.** The supervisory and participant APIs require mutual authentication (mTLS or signed requests), per-client rate limits stated in the operating rules (supervisory access is not rate-limited below the regulator's stated need), idempotency keys on write operations, and full access logging (who, what, when) retained with the event log. API changes are versioned with at least 90 days' notice, except emergency security fixes, notified within 24 hours.
- **Backup and recovery:** encrypted backups in at least two geographically separate locations, replicated or log-shipped at the frequency Framework, Section 3.5 requires to meet its RPO, with tested restore procedures (see Availability above).
- **Data separation:** identity (KYC) data is separated from transaction data (Section 4.4).
- **Incident reporting:** security incidents are reported to the regulator **within 24 hours of detection** (initial notice), with a written report within **72 hours** and updates every 72 hours until closure; holder notification within 72 hours where holdings or personal data are affected, or as host breach law requires if sooner.
- **Vendor exit, export, and succession.** The operator must maintain: a complete export of registry state and event log in an open, documented format, producible within 5 business days; source-code and configuration escrow (or regulator-accepted equivalent) updated at each release; and a migration plan tested annually. On operator failure, insolvency, or loss of license, the regulator may direct transfer to a successor operator on the Section 3.1 succession timetable adapted to the registry (freeze, verified snapshot, transfer, completion report within 30 calendar days); the outgoing operator and its estate must cooperate, and export/escrow materials must be sufficient for the successor to operate without the outgoing operator's consent. The same exit/export duties apply, adapted, to platform operators.
- **Independent security review:** an independent security review (including penetration testing) is conducted before go-live, at least annually, and after any material change.

### 4.2 Market — anti-fraud protection system

The following ten-layer protection system applies to all licensed platforms and issuers. Layers 1–5 and 7–8 restate obligations already in the Framework; layers 6, 9, and 10 are operational recommendations of this Companion.

| Layer | Mechanism | Responsible party |
|---|---|---|
| 1 | Licensed custodian holds the physical asset or commodity | Independent licensed custodian |
| 2 | Independent valuation: two appraisers for pilot assets and assets above USD 10m, third on discrepancy above 5% of mean (Section 3.2) | Licensed appraisers |
| 3 | Mandatory physical-loss insurance at full asset value, plus separate custodian professional-indemnity/fidelity/crime (and cyber where available) insurance at the regulator-set limit | Licensed insurer; custodian arranges cover; regulator verifies certificate and exclusions |
| 4 | Periodic audit of inventory and asset condition | Independent auditor |
| 5 | Supervisory API giving the national regulator online access to registry data | Licensed registry |
| 6 | Volatility cap with stated reference price, halt, and reopening rules (Section 4.3), to prevent artificial bubbles and sudden collapses | Licensed platform |
| 7 | Damage Compensation Reserve Fund (Section 2) | Fund administrator |
| 8 | Strict KYC/AML identification of buyers and sellers | Licensed platform |
| 9 | Concentration cap: for fungible tokens, no single holder (aggregating related parties and accounts under common control) may hold more than 20% of an asset's outstanding tokens **at issuance or at any time thereafter**; the registry enforces the cap on every transfer, not only at issuance (not applicable to non-fungible tokens, each of which represents 100% of its asset) | Licensed registry |
| 10 | Full transparency: all transactions traceable on the registry (blockchain or DLT where used) | Licensed registry |

### 4.3 Market operations and market integrity

- Trading is permitted only on licensed platforms. AML/KYC is enforced automatically, and applicable taxes are applied at the time of the transaction (withholding fields, Section 4.4). The national regulator has access to a live supervisory dashboard. The government bears no obligation to provide liquidity.
- **Market abuse prohibited:** manipulation (including spoofing, layering, and marking the close), **wash trading** (trades with no change of beneficial ownership, including between accounts under common control), front-running, and **insider dealing** — trading while in possession of material non-public information about the asset, custodian, valuation, or a pending suspension, by issuers, custodians, appraisers, platform/registry staff, and their related parties. The platform must surveil for these, keep order and trade records for at least 10 years, report suspected abuse to the regulator within 24 hours, and publish its surveillance and enforcement summary quarterly. Sanctions follow host market-abuse law where it applies; where it does not reach these tokens, the Implementation Agreement must impose equivalent contractual prohibitions and penalties — absence of a statute is not permission (see the market-abuse column in Section 8.2).
- **Best execution:** where a platform routes or matches orders, it must take all reasonable steps to obtain the best available result for the client considering price, costs, speed, and likelihood of settlement, publish its execution policy, and report execution quality quarterly. A platform that is also a market maker or standby buyer must disclose that role and may not prefer its own orders.
- **Volatility cap, halts, reopening.** Trading in a token halts automatically if its price moves more than **15% from the reference price** (the previous business day's closing price, or NAV per token if no trade occurred) within one trading day, or more than **25% within 5 business days**. The halt lasts at least 60 minutes and until the platform publishes the cause if known; reopening is by a single-price auction or regulator-approved equivalent, with a further halt if the reopening price again breaches the cap. The regulator may impose, extend, or lift a halt. Halts, causes, and reopening prices are reported to the regulator same-day and summarized publicly. The cap is a disorder control, not a price guarantee: it delays, and does not prevent, a justified repricing.
- **Erroneous trades:** a trade executed at a price more than 20% from the reference price due to manifest error may be cancelled or adjusted by the platform under published rules within one business day, with notice to both parties and the regulator; completed settlement to a good-faith third party is not unwound.
- **Concentration after issuance:** the 20% holder cap (Section 4.2, layer 9) is enforced by the registry on every transfer, aggregating related parties and commonly controlled accounts (Section 4.4 anti-Sybil controls). A holder who crosses the cap without a transfer (for example, by redemption burn reducing outstanding supply) may not acquire more until below the cap and must file a reduction plan within 30 days if above 25%; forced sale is a regulator last resort under host law, not a platform power.

### 4.4 Verifiable-attestation identity model

This section was introduced in Version 2.3. It gives the operational identity model for the registry and market layers, consistent with the data-protection requirements of Framework Section 3.5.

- **Identity data is held only by the licensed KYC provider.** Personal identity data collected for AML/KYC purposes — names, identification documents, addresses, and verification records — is held only by the licensed KYC provider that performed the verification. It is not held by the platform, the registry, or the custodian as a matter of course.
- **The platform and the registry receive only an attestation.** The KYC provider issues a verifiable attestation to the platform and the registry stating only what is needed to permit or refuse a transaction: whether the person is eligible or not, the person's jurisdiction, and any applicable limits (for example, a purchase cap or a jurisdictional restriction). The attestation carries a reference that allows the KYC provider to re-identify the person if lawfully required, but the reference itself discloses no personal data.
- **No raw identity in transaction data.** Transaction data — registry entries, transfer records, settlement records, and the immutable event log (Section 4.1) — contains no raw identity data. A transaction is recorded against the attestation reference and the wallet or account identifier, not against the person's name or documents.
- **Regulator access only via lawful process.** The regulator does not have routine access to raw identity data. It may obtain identity data from the KYC provider only through lawful process under the law of the host jurisdiction — for example, a court order, a statutory information request, or an equivalent lawful authority — and only to the extent that process requires. The supervisory API (Section 4.2, layer 5) gives the regulator access to registry and transaction data, not to raw identity data.
- **No zero-knowledge claim is made.** This Companion does not claim that the attestation model uses zero-knowledge proofs or any other specific cryptographic technique. The model is an organizational and procedural separation — identity held by one licensed party, attestations passed to the others — and it must not be described to investors or regulators as zero-knowledge or as anonymous. The KYC provider's verification procedures, the attestation format, and the lawful-process route for regulator access are set out in the Implementation Agreement and confirmed with local counsel before issuance.

**Attestation lifecycle.** An attestation is not permanent: it carries an issue date and **expiry (maximum 12 months**, shorter for higher-risk categories), and expires automatically. It must be **revoked or refreshed** on: sanctions-list or adverse-media hit (lists re-screened against current lists at the canonical frequency stated in Framework, Section 3.3.2(c), with matches actioned within 24 hours); change of beneficial ownership or control of a corporate holder; change of tax residency; loss or expiry of identity documents; or regulator direction. The platform must check attestation validity and expiry at every transaction, not only at onboarding, and must refuse transactions on an expired or revoked attestation while preserving the holder's redemption and complaint rights.

**Anti-Sybil and duplicate accounts.** The KYC provider and platform must detect duplicate and commonly controlled accounts (document, device, payment-instrument, and behavioral signals proportionate to host privacy law), aggregate them for the concentration cap and purchase limits, and treat deliberate evasion as a compliance breach reportable to the regulator. One person, one beneficial holding for cap purposes, however many wallets or accounts are used.

**Tax fields.** The attestation carries, or the platform separately records under lawful basis, the holder's tax residency(ies), taxpayer identifier where host law requires collection, withholding rate or treaty claim, and reportable-account status, so that tax at transaction (Section 4.3) and redemption withholding (Section 6.1) can be applied and reported. Tax data is shared with tax authorities only as host law requires.

**KYC provider liability and breach.** The KYC provider is liable under its license and contract for negligent verification, wrongful attestation, and breach of identity data it holds; the Implementation Agreement states liability caps (which may not exclude liability for wilful misconduct or data breach), insurance, audit rights, and breach notification to the regulator and affected persons within host-law deadlines and in any event within 72 hours. Outsourcing verification does not outsource the platform's duty to refuse ineligible transactions.

**Privacy versus the immutable log.** The event log is append-only; it is not a reason to retain or expose personal data unlawfully. (a) **Rectification** is by appended correction entry referencing the original, which remains for audit but is marked superseded; displays and exports show the corrected value. (b) **Erasure**, where host law grants it and no overriding retention duty applies, is effected by deleting off-log personal data and **crypto-shredding** any on-log encrypted personal data (destroying the keys so the ciphertext is irrecoverable); the log retains only the non-personal transaction facts and hashes. (c) **Court/regulator correction orders** are implemented by appended entry within the ordered period, recorded as ordered corrections. (d) **Retention** follows Section 4.1 (10 years for transaction records); identity data is retained only for the period host AML/tax law requires, then deleted. (e) **Access** to identity data is role-based, individually authenticated, and access-logged; bulk export requires dual authorization. (f) **Data residency:** identity and registry data are stored in the host jurisdiction unless the regulator approves another location in writing after assessing lawful-access and sanctions exposure (Section 11.1). (g) **Breach responsibility** follows the holder of the data (KYC provider for identity, registry for transaction data, platform for its records), each with the notification duties above; contracts must not leave breach responsibility unassigned.

**Holder-key loss, death, and incapacity.** Loss of a private key or credentials must not mean loss of the holding where the registry is the authoritative record (Section 4.5): after identity re-verification by the KYC provider, a cooling-off period of at least 7 days with notice to the holder's registered contact channels, and dual authorization by platform and registry, credentials are reissued and old keys revoked; the recovery is logged. On **death**, tokens pass under host succession law; the registry records the successor on production of the host-law proof (grant of probate or equivalent), with attestation of the successor before any transfer or redemption. On **incapacity**, a lawfully appointed representative may act within the scope of the appointment, evidenced and recorded. No recovery, succession, or representation procedure may be used to bypass the concentration cap, sanctions screening, or a court order; disputed cases freeze transfer (not information rights) pending the Section 6.4 dispute route.

### 4.5 Token-native minimum and the honest value of tokenization

This section was introduced in Version 2.3. It states the token-native minimum (Framework, Section 3.6) and what tokenization does and does not add where a traditional centralized system is used.

The registry, whether built on DLT or on a traditional centralized system, must satisfy the following token-native minimum:

- **The registry is the authoritative record** of who holds which tokens and in what quantity; no separate paper or platform record overrides it.
- **Fractional transfer** is supported: a holding may be transferred in part, down to the smallest token unit defined at issuance.
- **Programmable transfer restrictions are enforced at the registry:** restrictions set in the issuance terms — for example, eligibility limits, jurisdictional limits, the initial purchase cap (Section 4.2, layer 9), and any lock-up — are enforced by the registry itself at the point of transfer, not left to the good faith of the parties.
- **An immutable audit log** records every issuance, transfer, redemption, and administrative change, and cannot be altered or deleted (Framework, Section 3.5).
- **A supervisory API** gives the national regulator online access to registry data (Section 4.2, layer 5).

**Honest statement of distinct value.** Where the registry is a traditional centralized system rather than a distributed ledger, this Companion states honestly that the distinct value of tokenization, compared with classic securitization, is fractional ownership, auditability, and registry discipline — the ability to hold and transfer small fractions of a specific asset, with every holding and transfer recorded in a single authoritative, auditable registry under transfer restrictions enforced at the registry. It is not settlement speed: the maximum settlement time of T+2 business days is a ceiling, not a speed advantage, and a traditional centralized registry settles no faster than the settlement system it is built on. Adopters must not claim that tokenization under this Framework delivers faster settlement, disintermediation, or any other benefit that the chosen registry technology does not in fact provide. T+2 is a ceiling that every registry must meet; it is suspended only during a disruption, under Section 13.5, and any suspension is disclosed.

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

**Holdout and squeeze-out.** Gradual ownership must state what happens when accumulation stalls below 100% or approaches it. (a) *No forced squeeze-out by default:* a majority holder, issuer, or occupant may not compel remaining holders to sell unless the Co-Ownership Deed, confirmed before issuance, expressly provides a squeeze-out at or above a stated threshold (proposed: 90%), at a price set by independent appraisal (Section 3.2) plus a stated premium (proposed: at least 5%), with at least 90 days' notice, a right to independent valuation review, and payment before title transfer. (b) *Holdout protection for the accumulator:* where a deed provides squeeze-out, a small holder may not block title transfer after lawful exercise and payment; where it does not, the accumulator's remedy is continued co-ownership, sale, or redemption — not compulsion. (c) *Sell-out right:* if a squeeze-out threshold is crossed, remaining holders may require purchase of their tokens on the same terms within 90 days. Squeeze-out and sell-out terms are disclosed before first purchase (Section 14.7); introducing them later requires holder approval as a fundamental change (Section 10.9).

**Taxes, registration, and timing on reaching 100%.** Title transfer on reaching 100% is a legal conveyance, not a registry keystroke: transfer taxes, registration fees, and notarial costs are allocated in the deed (proposed default: transferee bears transfer tax and registration; issuer bears deed discharge costs), the tax point and registration deadline are stated (proposed: application within 30 days of reaching 100% and electing title transfer; completion within host-law periods), and tokens are burned only on registration or on irrevocable escrow of the transfer documents, whichever the deed states. Until registration, the holder's protection is the deed and registry record; the gap risk is disclosed.

**Fixed supply versus a changing asset.** "Fixed supply" means a fixed **maximum** number of tokens authorized at issuance; **outstanding** supply falls as tokens are redeemed and burned, and all percentages (concentration cap, objection thresholds, NAV) are calculated on outstanding supply unless stated otherwise. Fixed maximum supply does not freeze asset value: depreciation, expenses, income, and capital expenditure change NAV per token (Section 3.2), not token count. Income is distributed or retained as the terms state (retained income raises NAV and must be audited); capex is funded from income, reserves stated in the terms, or new issuance only if the maximum was not reached and holders were told reissuance was possible. **Reissuance** of burned tokens is prohibited unless the issuance terms expressly reserved it with a stated cap and purpose; silent reissuance is dilution and a compliance breach. **Partial destruction or loss** of the asset reduces NAV for all holders pro rata, is met first by insurance (Section 2.7), and, if more than 25% of value is destroyed, triggers a holder vote (or regulator direction) on repair, partial redemption, or wind-down. **Partial redemption** by a holder is permitted down to the minimum holding stated in the terms; the redeemed tokens are burned and the holder's claim on the remainder is unchanged in proportion.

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

Whether to tokenize the land or the product of the land (for example, the oil rather than the parcel) is a decision for the issuing government or company in each case, recorded with its legal basis before issuance.

**NFT mechanism — required terms.** A single token representing 100% of an indivisible asset concentrates every question that FTs spread across holders; the issuance terms must therefore state, before sale: (a) **income** — its source (product sales, lease, concession fees), how it is measured and audited, distribution frequency, reserves deducted, and tax withholding; projected income is labeled projection, never yield promise; (b) **valuation** — method and frequency under Section 3.2 (two appraisers for pilot assets), and that a single-token market has no continuous price, so valuation, not trading, is the reference; (c) **buyer eligibility and transfer** — who may buy (KYC/attestation, sanctions, foreign-ownership or sector restrictions), transfer taxes and registration, and any pre-emption or government consent; (d) **title and control** — what legal title or rights the token carries, who operates the asset, the operator's appointment, fees, performance standards, and **replacement** for default or expiry, and which decisions require holder consent versus operator discretion; (e) **expenses** — operating, maintenance, insurance, and capex allocation, and what happens if income does not cover them (holder funding call only if expressly agreed; otherwise reserves, operator advance, or wind-down — never an implied government subsidy); (f) **environmental and decommissioning** obligations — permits, remediation, and end-of-life decommissioning, funded by a stated reserve or bond where host law requires or the asset class demands it, surviving transfer; (g) **license/concession transfer** — whether operating licenses transfer with the token or require fresh grant, and the consequence if transfer is refused; (h) **whole-asset redemption** — whether the holder may redeem the whole token for cash at NAV (Section 6.1, 45-day maximum), who the obligor and backstop are, and that physical delivery of an indivisible asset means title transfer, not removal. An NFT without these terms is a certificate in search of a contract and must not be issued.

### 5.3 Currency neutrality — worked examples

Under Framework Section 4.3, all payments, valuations, and transactions are conducted in the official currency of the host country; the US dollar serves only as a reference unit for international reporting. The following examples are illustrative; each is equivalent to approximately USD 2 million for reporting purposes, but no party transacts in dollars:

| Country | Asset | Local value | Tokens | Price per token |
|---|---|---|---|---|
| Iran | Copper warehouse | IRR 100,000,000,000 | 100,000 | IRR 1,000,000 |
| Japan | Aluminum warehouse | JPY 300,000,000 | 300,000 | JPY 1,000 |
| Germany | Gold warehouse | EUR 2,000,000 | 200,000 | EUR 10 |

Note on currency volatility — conditional pass-through, not immunity. The token is linked to the physical asset, not to the currency, so currency depreciation *tends* to raise the token's price in that currency; it does not guarantee unchanged real value. Pass-through is conditional on: the asset's price actually adjusting (a warehouse of exportable metal adjusts faster than a local residential unit whose rents are in depreciating currency); income, expenses, taxes, and debt being denominated as assumed (foreign-currency costs or debt can make depreciation destroy, not preserve, NAV); price controls, rent caps, or capital controls not blocking adjustment; and a buyer or redemption obligor actually paying the adjusted price (liquidity, Section 6.5). In high-inflation conditions valuation frequency rises (Sections 3.2, 11.3) precisely because stale NAV in a depreciating currency misprices redemption. Marketing must not state that tokenization protects against currency depreciation; the accurate statement is that the claim is on the asset and its cash flows, whose currency behavior depends on the asset. The maximum number of tokens remains fixed (Framework, Section 4.1; Section 5.1 on maximum vs. outstanding).

### 5.4 Optional physical delivery (FT only)

Where the token issuer agrees, a holder of 100% of an asset's fungible tokens may request physical delivery of the underlying asset instead of cash redemption. Conditions:

- The issuer must have agreed to physical delivery in the issuance terms; it is optional, not mandatory.
- The asset must be held in the custodian's warehouse and available for delivery.
- Storage, insurance, and delivery costs are borne by the requesting holder, as is transport.
- Warranty and after-sales service follow the issuer's own terms.

Physical delivery is practical for movable goods (a mobile phone, a console, gold). It is not applicable to immovable assets (real estate title is transferred under Section 5.1, not delivered) or to NFT assets.

Physical delivery requires, in addition: verification that the delivered goods match the issuance specification (quality, quantity, serial numbers where applicable) by the overseer at handover; transfer of risk and insurance at a stated point; tax and customs treatment stated in advance; and burning of the tokens only on confirmed receipt or irrevocable dispatch as the terms state. Delivery of part of a fungible bulk follows the bulk rules in Section 3.1 and must not degrade the remaining holders' share. A delivery right must not be offered for assets the custodian does not physically hold in deliverable form.

### 5.5 Individual-Initiated Tokenization Mechanism

New in Version 2.1. This section covers Framework Section 7.4, Item 15. An individual who owns an asset may initiate its tokenization for the purpose of generating long-term income from it.

- **Consent:** the owner's written consent is required; where the asset has co-owners or lienholders, their consent is required as well. Consent is recorded in the registry before issuance.
- **Valuation:** the asset is valued by independent appraisal under Section 3.2; micro-assets (below USD 500,000) may use the simplified valuation under Section 3.3.
- **Sale models:** under the gradual sale model, the owner sells tokens over time while retaining a share of the asset (Section 5.1); under the full sale model, the owner sells 100% of the tokens at once. Where the asset is residential or fractional, the gradual sale model requires a Co-Ownership Deed confirmed by local counsel before issuance (Section 5.1), and housing gradual ownership is restricted to Phase B / the operational phase.
- **Income distribution:** rental income or revenue from the asset is distributed to token holders in proportion to their holdings; the platform administers distribution and the registry records it.
- **Limits:** tokenization under this section proceeds only through a licensed platform; no public solicitation beyond the pilot rules is permitted, and the investor-education and disclosure requirements of Section 14 apply.

**Safeguards.** Individual-initiated tokenization is the highest fraud-risk route in this Companion, because the initiator is also the seller. In addition to the above: title and encumbrance are verified by register search and local counsel, not by the owner's assertion; valuation is by panel appraisers the owner does not select alone (Section 3.2); the owner retains a stated minimum share (proposed: at least 10%) for at least 12 months, or sale proceeds are escrowed against misrepresentation claims for that period; related-party purchases are disclosed and count toward the concentration cap; the owner may not act as custodian, appraiser, or platform for their own asset; and marketing by the owner is subject to the same disclosure and education rules as any issuance (Section 14), with personal solicitation outside the licensed platform prohibited. Long-term income is a purpose, not a promise: income depends on the asset and is stated as such.

---

## 6. Redemption Procedure (Detailed)

This section gives the detailed redemption procedure for Framework Section 5. Timelines are those of the Framework (a maximum of 10 business days for FTs and 45 days for NFTs); the shorter figures in earlier drafts are superseded.

**The timelines are maximums, conditional on a pre-agreed, pre-tested funding source.** The 10-business-day (FT) and 45-day (NFT) maximums apply only where the per-pilot redemption liquidity specification (Section 6.5) is complete — the redemption obligor is named, the funding source is identified and pre-agreed, and the liquidity buffer or standby facility has been tested before go-live. A pilot that has not completed and tested its liquidity specification may not begin trading, and its redemption timelines do not run. A guaranteed redemption right is not guaranteed liquidity (Section 6.5).

### 6.1 Standard redemption — NAV price procedure

Redemption is at **net asset value, never at par or issue price**. A token issued at SGD 10 redeems at its NAV per token on the valuation date, which may be more or less than SGD 10; any document suggesting redemption at issue price misstates the Framework.

1. The holder submits a fully digital redemption request; no direct contact with the physical asset is required. The request is timestamped by the registry (queue position, Section 6.2) and may be cancelled by the holder until the valuation date.
2. The registry verifies the holding, attestation validity, and that the request meets the **minimum redemption amount** stated in the terms (proposed: no minimum above one token for FTs, so small holders are not trapped; any higher minimum must be disclosed before purchase).
3. **Valuation date and price.** The price is NAV per token (formula, Section 3.2) on the next scheduled valuation date after the request, or, where valuations are less frequent than monthly, on a redemption valuation struck within 5 business days of the request using the latest appraisal adjusted for known income, expenses, damage, and market movement by the stated method. A stale valuation (Section 3.2) may not be used. The **record date** for accrued income is the valuation date: income accrued to that date is in NAV and is not paid again separately; income declared but unpaid to holders of record before the request is paid to the redeeming holder in addition.
4. **Deductions, stated in advance and itemized on payment:** redemption fee if any (proposed cap: 1% of NAV, disclosed before purchase; no fee where redemption follows a stop condition, suspension over 30 days, or operator default); taxes and withholding required by host law; FX conversion only where the holder elects payment in another currency, at the stated reference rate plus disclosed spread. No other deduction is permitted.
5. Payment is made to the holder's verified account within 10 business days (FT) / 45 days (NFT) of the request — subject to Section 6.2 gates and Section 6.3 suspension — and the redeemed tokens are burned on payment. Partial payment under a gate leaves the unpaid balance queued with its original timestamp (Section 6.2).

### 6.2 Anti-run mechanism — quantified

Queuing and temporary liquidity limits apply in a crisis, set by the national regulator, published in the issuance terms before trading, and applied without discretion as to persons:

- **Gate:** redemptions are paid in full up to **10% of outstanding supply per rolling 30 days** (proposed pilot requirement; the regulator sets the percentage per pilot by reference to the liquidity specification, Section 6.5, and may set it lower for illiquid assets, disclosing the figure). Requests above the gate are paid **pro rata** within the gate by amount requested, not first-come-first-served, so speed confers no advantage; the unpaid balance remains queued.
- **Queue:** every request carries its registry timestamp; queue position and aggregate queued amount are published daily during a gate period. A queued request may be cancelled before its valuation date; cancellation forfeits queue position. Partial payment does not reset the timestamp for the balance.
- **No related-party priority:** issuers, custodians, platforms, their insiders, and related parties queue on identical terms; any redemption by a related party during a gate or suspension period is disclosed within 2 business days. Preferential redemption is a compliance breach and, where host law applies, market abuse.
- **Maximum gate duration:** a gate may operate for at most **90 consecutive days**; thereafter either redemptions resume in full, the regulator suspends under Section 6.3 within the aggregate cap, or the pilot enters wind-down/stop-condition handling. A permanent gate is a suspension by another name and is prohibited.
- **Breach of maximums:** if the obligor misses a payment date outside a lawful gate/suspension, interest accrues under Section 2.6 item 6 rates, new issuance halts, the regulator is notified same-day, and failure beyond the cure period in Section 6.5 is a stop condition (Framework, Section 2.6, item 7). Breach consequences are automatic, not discretionary.

### 6.3 Temporary suspension

- The national regulator may suspend redemptions temporarily, for a maximum of 30 days, with reporting on days 7, 14, 21, and 30.
- Token holders who together hold at least 10% of an asset's tokens may object to the suspension and request independent arbitration, subject to the dispute-resolution forum specified in the Implementation Agreement (Framework, Section 9.1).
- After 30 days, either the suspension is lifted or the matter is referred to the forum specified in the Implementation Agreement (Framework, Section 9.1), such as the administrative court where the agreement so provides.
- **Suspension hierarchy and aggregate cap (consistent with the Framework).** Measures rank from least to most restrictive and a more restrictive measure may be used only when the lesser is insufficient, with reasons published: (1) volatility halt (Section 4.3, hours–days, trading only); (2) anti-run gate (Section 6.2, maximum 90 days, partial payment continues); (3) regulator suspension of redemptions (this section, maximum 30 days per order); (4) hardship extension (Section 11.5) and force majeure suspension (Section 13.1). **Aggregate cap:** redemption suspension under (3) and (4) together may not exceed **120 days in any rolling 12 months** for an asset, force majeure under Section 13.1 excepted only while performance is genuinely impossible or unlawful; beyond the cap, holders must be offered wind-down, transfer to a successor obligor, or the Section 6.4 forum — indefinite suspension is not an available state. Days under each measure are counted and published; relabeling a suspension does not reset the count.
- Redemption rights themselves are never extinguished by a suspension: even during a trading halt, investors' redemption rights remain legally in force and are executed under the continuity procedure (Framework, Sections 5 and 8.2).

### 6.4 Disputes

A dispute-resolution mechanism between the investor and the exchange or custodian is available, following the three levels set out in Framework Section 3.3: (1) regulatory complaint handling by the national regulator, within its statutory powers; (2) alternative dispute resolution under the mechanism specified in the Implementation Agreement; (3) judicial or arbitral resolution by the courts or arbitral tribunal specified under Framework Section 9.1. The national regulator is not the final forum for all disputes (Framework, Section 5). The issuance terms must state: complaint acknowledgment within 5 business days and a reasoned response within 30 days at level 1; ADR at level 2 to be commenced within 45 days of an unresolved complaint, with costs allocation stated and no fee that deters small claims; level 3 forum, governing law, and language; that holders may claim collectively or through a representative where host law permits; that no term waives a holder's right to complain to the regulator or to claim under Section 2.6; interim measures (queue position and NAV are preserved while a redemption dispute is pending, so delay does not change the price to the holder's detriment where the obligor caused the delay); and publication of anonymized dispute outcomes quarterly.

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

**Sizing the specification (proposed pilot requirements).** The buffer/standby facility must be sized to a stated test, not to a round number: it must cover redemption of at least **15% of outstanding supply at current NAV within the 10/45-day maximum**, assuming simultaneous requests (no netting against new purchases), the gate in Section 6.2 operating, and no asset sale. The **liquidity test** executes an actual test redemption of at least **1% of supply or the minimum redemption amount, whichever is larger**, end-to-end before go-live and quarterly thereafter, plus a paper exercise at the full 15% sizing; the test **fails** if payment is late, partial without a lawful gate, funded from an undisclosed source, or dependent on new issuance proceeds. **Backstop quality:** the backstop's obligation is unconditional or subject only to stated objective conditions; its creditworthiness is evidenced annually (audited financials, rating, or cash collateral/guarantee where unrated); collateral, if any, is segregated and valued with haircuts; its fee, expiry (no earlier than 12 months after last redemption), and replacement duty on downgrade, insolvency, or expiry without renewal are stated, with replacement within 30 days and new issuance suspended until replaced. **Drawdown order** is stated: obligor reserves first, buffer second, backstop third; each draw is reported to the regulator within 2 business days and replenishment follows the Section 2.8 pattern (contributor obligation, 90 days).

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
| Damage Compensation Reserve Fund | Fund administrator (holds/reports); independent claims assessor (decides); independent adequacy certifier (certifies); national regulator sets minimum and caps (Sections 2.5–2.6) |
| Standardization and updating | Adopters' Council (decides amendments); optional Foundation secretariat (administers only, no vote) (Section 10) |
| Investor education | Licensed platform (delivery) under regulator-approved content; national regulator (approval and oversight) |
| Soft-failure response | Response committee (Framework, Section 13.1); national regulator (escalation and emergency declaration) |
| Emergency continuity and Interim Trustee | Interim Trustee, appointed as set out in Section 13.3; national regulator (oversight and renewal) |
| Co-Ownership Deed (gradual ownership assets) | Issuer, with confirmation by licensed local counsel before issuance (Section 5.1) |
| Initial capitalization and funding adequacy | Issuer and licensed institutions (funding the Initial Capitalization Amount, Section 2.10); independent adequacy certifier (Funding Adequacy Certificate); national regulator (approval before the operational phase) |
| Independent stress testing | Independent tester appointed by the national regulator (Sections 2.9, 12.9); never the issuer |
| Disclosure statement and ongoing disclosure | Issuer (content and accuracy); platform (delivery and acknowledgment record); regulator (approval of form) (Section 14.7) |
| Appraisal / valuation | Panel appraisers (opinion); issuer (pays, non-contingent fee); registry/administrator (NAV calculation) (Section 3.2) |
| Insurance — physical loss and liability | Custodian (procures and evidences); licensed insurer (cover); overseer/regulator (verify continuity, Section 3.1) |
| Data protection | KYC provider (identity data); registry (transaction data); platform (its records); each as breach-responsible holder (Section 4.4) |
| Tax withholding and reporting | Platform (transaction tax); redemption obligor/administrator (redemption withholding); holder (own tax affairs) (Sections 4.4, 6.1) |
| Backstop and facility monitoring | Redemption obligor (maintain); administrator (draw/replenishment calls); regulator (creditworthiness review) (Sections 2.8, 6.5) |
| Claims assessment and adjudication | Independent claims assessor (decides); independent adjudicator (appeals); administrator (pays) (Sections 2.5–2.6) |
| Wind-down | Regulator (directs); Interim Trustee or administrator (executes); contributors (fund shortfalls per Sections 2.6, 2.8) |
| Escalation | Any detecting party (report within 24 hours); regulator (classify and direct); response committee (trust events) (Section 15) |

No executive, supervisory, or technical decision-making responsibility is transferred to the author. The author bears no executive, regulatory, financial, or advisory responsibility in any adoption process (Framework, Section 7.2).

**RACI reading and common-ownership limits.** The table names the **accountable** party for each domain (one per row); responsible performers, consulted parties, and informed parties are specified in the Implementation Agreement using the same rows, and no row may be left with two accountable parties or none. **Common ownership:** no person or group under common control may simultaneously be, for the same asset, custodian and overseer, custodian and appraiser, issuer and claims assessor/certifier, platform and KYC provider (unless the regulator approves operational separation in writing with separate staff, systems, and reporting lines), or registry operator and sole market maker/backstop. Common ownership across other roles must be disclosed to the regulator and holders, with conflicts managed under Section 14.6; undisclosed common control is a compliance breach. Escalation where the accountable party is itself the problem goes directly to the regulator, bypassing that party.

### 7.2 Government revenue model and the single fee-allocation waterfall

**The waterfall.** Every transaction fee charged under the Framework — whatever rate the adopter sets — is allocated once, by this single waterfall, percentages of the fee summing to 100%. No other allocation of the same fee may be presented elsewhere in an adoption's documents; Sections 2.3, 12.5, and 14.3 apply this table and do not restate different shares.

| Allocation | Share of transaction fee | Purpose |
|---|---|---|
| Platform / registry operations | 55% | Operating costs of licensed platform and registry |
| Government revenue | 20% | Host government, where national law provides |
| Compensation-fund levy | 15% | Damage Compensation Reserve Fund sub-fund (Section 2.3) |
| Education | 5% | Investor education and transparency reporting (Section 14.3) |
| Emergency reserve | 5% | Interim Trustee and emergency continuity costs (Section 13.3); wind-down residue (Section 2.6) |
| **Total** | **100%** | — |

An adopter may vary the percentages only by published regulation or Implementation Agreement term, provided the levy share stays at or above 10%, education at or above 3%, the shares still sum to 100%, and the variation and its effect on fund accumulation (Section 2.10 arithmetic) are disclosed before issuance. Issuance fees, custody fees, and appraisal fees are separate charges to the issuer and are not part of this waterfall; compliance fines go to the Fund (Section 2.3), not to general revenue, unless host law requires otherwise and that is disclosed.

**Government revenue, corrected.** Government revenue is the 20% share above, plus any issuance fees, digital taxes, or other charges national law provides. It is **dependent on both price and volume**: the fee is normally a percentage of transaction value, so revenue falls when token prices fall, when volume falls, and to zero when trading halts — it is not "based on volume, not price" and must not be budgeted as stable income. Figures must be stated **gross and net**: gross receipts, less the costs the government actually bears — supervision and regulator staffing, education oversight, transparency reporting, trustee/oversight appointments, and its share of any emergency costs not met by the emergency reserve. The Framework design requires no government funding of the Fund, redemptions, or backstop, but ordinary regulatory and administrative costs are real, remain a matter for national budgeting, and may exceed gross fee revenue in a small pilot; Section 12.8 shows this honestly for the simulation. No particular amount or sustainability of revenue is guaranteed. Each government sets its own fee rates within its law; raising the transaction fee to raise revenue also raises trading costs and may reduce volume, and that trade-off must be stated in any revenue projection.

The government assumes no price or liquidity risk (Framework, Section 1). No fee of any kind is payable to the author or to any company for use of this Framework; the Framework is free to use under CC BY 4.0 (Framework, Section 6).

---

## 8. Comparative Examples — Jurisdictional Adaptation

This section is the comparative-examples appendix (Framework, Section 7.4, Item 4; formerly Appendix A). The archive held this appendix as an outline only — the jurisdictions to be covered and the adaptation approach — so this section states the approach and the per-jurisdiction adaptation notes, and marks detailed legal checklists as future work for adopters and local counsel. The notes below were source-checked with sources accessed on 18 December 2026 and must still be confirmed with licensed local counsel before any activity begins; the check confirms cited instruments, and is not independent legal verification, nor a survey of each jurisdiction's custody, property, insolvency, tax, consumer, and market-abuse law (see the mapping table in Section 8.2, whose unsurveyed cells say so). **Review by 30 June 2027** (Preface).

### 8.1 Adaptation approach

The Framework is designed to require minimal changes to existing legislation (Framework, Section 1). Adaptation in each jurisdiction follows the same method:

1. Map the four layers onto existing institutions: licensed custodians, the national registry function, licensed trading platforms, and the national regulator (Framework, Section 3).
2. Classify the token under existing law: the token represents defined economic and contractual rights, not direct physical ownership. **Bankruptcy-remoteness is a host-law result, not a design assertion:** whether assets are off the platform's/custodian's balance sheet, whether segregation is effective against creditors, and whether holders have priority in insolvency depend on the legal form chosen (trust, custody, client-money, SPV, or other) and on host property and insolvency law, tested clause by clause under LEGAL-ALIGNMENT-ALGORITHM.md with local counsel (see also Framework, Section 4.4). Until that test is passed in writing, no adoption document may describe holdings as bankruptcy-remote or holders as having priority; it must state the intended structure and that its insolvency effect is unconfirmed.
3. Confirm the pilot's legal classification (authorization, registration, exemption, or other requirements) in the host jurisdiction before any activity begins (Framework, Section 2.2). The limited scale of a pilot does not by itself establish an exemption from applicable law.
4. Competition law: adoption must comply with applicable competition and antitrust law in each jurisdiction; no provision of the Framework is to be applied in a way that creates an unlawful restriction of competition.

The minimal-legislative-change design rests on a substance-over-form perimeter principle (Framework, Section 10.1): a token conferring rights amounting to a security or financial instrument does not escape existing securities regulation merely because DLT is used, but qualification and legal identity are case-by-case. Adaptation therefore begins by classifying each token under the law already in force. Three areas may nevertheless genuinely require new legislation in some jurisdictions (Framework, Section 10.2): (a) property rights in tokens — whether a token can be the object of property rights is not settled everywhere, and the UNIDROIT Principles on Digital Assets and Private Law are non-binding unless enacted domestically; (b) stablecoin issuance — public issuance/offering of regulated fiat-referenced stablecoins is generally restricted to authorized or permitted issuers, with instrument- and activity-specific perimeters, so any settlement stablecoin must be issued by, or routed through, an issuer authorized or permitted for that activity; and (c) DLT market infrastructure at scale — pilot/sandbox in the EU and UK, but Switzerland has a permanent DLT trading-facility license and Germany a permanent eWpG register regime (Framework, Section 10.2(c)). Adopters should isolate these three areas as points at which legislation or a permanent statutory route must be confirmed under local law. These three gating legislative areas apply at scale; a pilot operating within an existing sandbox or pilot regime does not by itself resolve them.

### 8.2 Jurisdictional notes

| Jurisdiction | Regulator | Adaptation note |
|---|---|---|
| Singapore | MAS (Monetary Authority of Singapore) | The Framework's pilot scenario (Framework, Section 12) is set in a Singapore free trade zone. The registry and market layers map onto MAS-supervised institutions; the pilot proceeds by consultation with MAS and legal assessment before issuance. Tokenized instruments that constitute capital markets products under the Securities and Futures Act 2001 are regulated under the SFA; MAS Project Guardian outputs — including the Guardian Tokenised Collateral Framework (19 Nov 2026, an industry/operational framework, not law) — inform collateral and custody design without creating legal perfection or priority. |
| Hong Kong | HKMA / SFC | The registry layer maps onto Hong Kong's licensed virtual-asset and securities framework; custody, trading-platform licensing, and investor-protection rules are to be confirmed with local counsel. Fiat-referenced stablecoin issuance within scope is licensed under the Stablecoins Ordinance, Cap. 656 (passed 21 May 2025; in force 1 Aug 2025; first issuer licenses 10 Apr 2026). Project Ensemble / EnsembleTX is a controlled pilot; from 2 Nov 2026 participating banks settle tokenized deposit transactions in tokenized central bank money on a 24x7 basis. |
| Japan | FSA (Financial Services Agency) | Electronically recorded transferable rights/security tokens are regulated under the Financial Instruments and Exchange Act (FIEA) since 1 May 2020; Act No. 64 of 2026 (enacted 15 Jul 2026, promulgated 23 Jul 2026) will move crypto-asset transaction regulation into the FIEA on commencement of its principal provisions, which were not yet in force on 18 Dec 2026. Token classification and exchange licensing are to be confirmed under Japan's existing digital-asset regime. **AML and tax treatment are not surveyed here in the authoritative Japanese texts** and no alignment with Japanese AML/KYC or tax-at-transaction practice is asserted; both require the LEGAL-ALIGNMENT-ALGORITHM.md test with Japanese counsel against the authoritative texts. |
| South Korea | FSC (Financial Services Commission) | Security tokens will be legally recognized as a digitized form of securities, with the distributed ledger recognized as a securities registry, from 4 Feb 2027 under the Electronic Registration Act and FSCMA amendments (passed 15 Jan 2026, promulgated 3 Feb 2026, staggered commencement). Custody and platform licensing, and the treatment of fractional ownership interests, are to be confirmed with local counsel. |
| European Union | ESMA / national authorities | Where a token **qualifies as a financial instrument** under MiFID II, MiFID II applies to it (and MiCA does not apply to that instrument); qualification is case-by-case, and a token that does not so qualify may fall under MiCA or neither regime. MiCA, Regulation (EU) 2023/1114, entered into force on 29 Jun 2023, applied to asset-referenced and e-money tokens from 30 Jun 2024 and otherwise from 30 Dec 2024 (CASP transitional outer expiry 1 Jul 2026); the classification of each token type must be determined per asset before issuance. DLT trading and settlement operate under the DLT Pilot Regime, Regulation (EU) 2022/858 (applicable since 23 Mar 2023); the reform package proposed 4 Dec 2025 and the key elements of the Council negotiating position agreed on 9 Oct 2026 are pending, not law. |
| United Kingdom | Bank of England / FCA | Property rights in digital assets are addressed by statute in **England and Wales and Northern Ireland only** (the Act does not extend to Scotland): the Property (Digital Assets etc) Act 2025 received Royal Assent on 2 December 2025 and came into force that day, confirming that a thing is not prevented from being the object of personal property rights merely because it is neither a thing in possession nor a thing in action. It creates no freestanding new category and settles no question of custody, priority, or insolvency treatment, which remain host-law questions. DLT issuance, trading, and settlement operate within the Digital Securities Sandbox (in force 8 Jan 2024; originally to cease to have effect 8 Jan 2029, extended to 8 Jan 2032 by SI 2026/1302, in force 31 Dec 2026). DIGIT is a planned pilot issuance, not yet issued as of 18 Dec 2026, with the first transaction expected by Q1 2027. |
| United States | SEC / CFTC / OCC | Tokenized securities remain ordinary securities under existing law. The GENIUS Act (enacted 18 Jul 2025, effective 18 Jan 2027) covers payment stablecoins as statutorily defined only (OCC final rule for OCC-jurisdiction entities issued 21 Oct 2026). The SEC/CFTC Joint Interpretation (17 Mar 2026) sets out a five-part crypto-asset taxonomy; the proposed Regulation Crypto Assets (issued 18 Aug 2026) is not final. The CLARITY Act (H.R. 3633) is not law: on 15 Sep 2026 the Senate did not invoke cloture on the motion to proceed (49–50). |
| United Arab Emirates | DLD / VARA / CMA / DFSA | An earlier simulation was set in the Jebel Ali Free Zone; it was superseded by the Singapore scenario for geopolitical neutrality. The UAE remains a candidate jurisdiction. The DLD Real Estate Tokenisation Project is a government-run controlled pilot (Phase II secondary-market resale from 20 Feb 2026); VARA's Guidance on the Virtual Asset Issuance Rulebook including ARVA requirements (9 Apr 2026, indicative guidance) and the federal CMA Resolution No. (04/Chairman) of 2026 (issued 13 Feb 2026, in force 28 Feb 2026; Virtual Assets Framework announced 13 Apr 2026) govern asset-referenced virtual assets and federal licensing within their stated scopes. Tokenized RWAs are within CMA scope only where they represent securities or a regulated virtual-asset activity. Free-zone and federal rules are to be confirmed with local counsel. |
| Switzerland | FINMA | Permanent DLT trading-facility license under FinMIA Art. 73a ff., in force 1 Aug 2021; FINMA announced the first license (BX Digital AG, small facility, no custody) on 18 Mar 2025. Local counsel must confirm asset eligibility, participant, custody, clearing, and settlement conditions. |
| Germany | BaFin | Permanent eWpG electronic/crypto-securities register regime in force 10 Jun 2021; keeping a crypto-securities register is, as a rule, BaFin-authorized. Registration is distinct from trading-venue authorization. |
| International | UNIDROIT / IOSCO / BIS | The UNIDROIT Principles on Digital Assets and Private Law (adopted by the UNIDROIT Governing Council on 10 May 2023) are legislative guidance/soft law — the Framework's natural private-law anchor for token property rights, requiring domestic enactment. IOSCO's tokenization reports (Nov 2025; 18 Nov 2026), published by IOSCO as an organization, are non-binding guidance; statements in speeches or keynotes by individual office-holders are not IOSCO positions and are not relied on here. BIS Project Promissa (final report 23 Apr 2025) is a proof of concept, and SNB Project Helvetia is a pilot to run until at least Jun 2028 without a permanent wCBDC commitment; neither is a rule. |

**Comparative adaptation mapping.** The table below maps, per jurisdiction, the six legal questions every adoption must answer. A cell states a position only where this Companion has a primary source for it; otherwise it says **"Not surveyed — algorithm test required"**, meaning the adopter must answer it under LEGAL-ALIGNMENT-ALGORITHM.md with local counsel before issuance. An unsurveyed cell is an honest gap, not an implied "no problem".

| Jurisdiction | Custody | Property in tokens | Insolvency / priority | Tax | Consumer protection | Market abuse |
|---|---|---|---|---|---|---|
| Singapore | SFA licensing where capital markets product; custody specifics not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | SFA market-conduct provisions where applicable; reach to a given token not surveyed — algorithm test required |
| Hong Kong | VATP/securities licensing framework; specifics not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | SFO market misconduct where applicable; reach not surveyed — algorithm test required |
| Japan | FIEA security-token regime; custody specifics not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed (authoritative texts) — algorithm test required | Not surveyed — algorithm test required | FIEA where applicable; reach not surveyed — algorithm test required |
| South Korea | Security-token regime from 4 Feb 2027; custody specifics not surveyed — algorithm test required | Digitized securities recognized from 4 Feb 2027; detail not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | FSCMA where applicable; reach not surveyed — algorithm test required |
| European Union | MiFID II / CSDR where financial instrument; otherwise national law — algorithm test required per member state | Member-state law; UNIDROIT Principles not enacted EU-wide — algorithm test required | Member-state insolvency law — algorithm test required | Member-state law — algorithm test required | MiFID/consumer law where applicable; otherwise national — algorithm test required | Market Abuse Regulation where financial instrument; otherwise algorithm test required |
| United Kingdom | FCA/BoE regimes incl. Digital Securities Sandbox; specifics not surveyed — algorithm test required | Property (Digital Assets etc) Act 2025 (England & Wales, NI only) | Not surveyed — algorithm test required | Not surveyed — algorithm test required | FCA consumer rules where applicable; reach not surveyed — algorithm test required | UK MAR where applicable; reach not surveyed — algorithm test required |
| United States | Federal/state custody rules by asset and intermediary; not surveyed — algorithm test required | State property/UCC law varies — algorithm test required | Bankruptcy Code and state law — algorithm test required | Federal/state tax — algorithm test required | Federal/state consumer law — algorithm test required | Securities/commodities antifraud where applicable; reach per token — algorithm test required |
| UAE | VARA/DFSA/CMA licensing by zone and activity; specifics not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Zone/federal rules where applicable — algorithm test required |
| Switzerland | FinMIA DLT facility; custody conditions per license — algorithm test required | DLT rights under Swiss law; detail not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | FinMIA market conduct where applicable — algorithm test required |
| Germany | eWpG register; BaFin-authorized register keeping | eWpG electronic securities; detail not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | Not surveyed — algorithm test required | MAR where financial instrument — algorithm test required |

**Singapore free-trade-zone analysis (simulation, Section 12).** Locating stored goods in a Singapore free trade zone (FTZ) affects **customs and goods-and-services-tax treatment of the goods** while they remain in the zone; it does **not** exempt token issuance, trading, custody, or advice from the Securities and Futures Act 2001, MAS licensing, AML/CFT law, or Singapore property, insolvency, and tax law generally. Whether the tokens are capital markets products, whether the warehouse/storage rights structure gives holders an effective proprietary or merely contractual claim, how FTZ status interacts with title documents and warehouse receipts, and what happens on removal of goods from the zone (duty/tax point, delivery under Section 5.4) are questions for Singapore counsel under the algorithm test. The simulation assumes consultation with MAS and a legal assessment before issuance; FTZ location is a logistics fact, not a regulatory shortcut, and must never be presented as one.

### 8.3 Per-jurisdiction statute and license references

The table below collects the key statute or instrument and the license or registration position for each jurisdiction surveyed, drawn from the source check (accessed 18 December 2026; review by 30 June 2027) and the notes in Section 8.2. It is a reference list, not a legal checklist: it states which statute or instrument governs each layer's licensing question, so that adopters and local counsel start from the correct instrument.

| Jurisdiction | Key statute/instrument | License/registration note |
|---|---|---|
| Singapore | Securities and Futures Act (the operative statute for tokenized capital markets products) | Carrying on a regulated activity (for example dealing in, or providing custody of, capital markets products) requires a Capital Markets Services licence under the Act unless an exemption applies — the licence attaches to the activity, not to the token; MAS said on 19 Nov 2026 that it is updating its Guide on Tokenisation of Capital Markets Products to clarify regulatory and risk-management requirements. The Guardian Tokenised Collateral Framework (19 Nov 2026) is an industry/operational framework, not law. |
| Hong Kong | Stablecoins Ordinance, Cap. 656 (passed 21 May 2025; in force 1 Aug 2025); SFC circulars on tokenized securities-related activities and tokenization of SFC-authorized investment products (2 Nov 2023, latter revised 20 Apr 2026) | Fiat-referenced stablecoin issuers within scope require an HKMA license (first licenses 10 Apr 2026); secondary trading of tokenized SFC-authorized investment products on SFC-licensed virtual asset trading platforms was **approved** under the Apr 2026 framework (approved, not merely piloted), with first approved secondary trading reported in Oct 2026. |
| Japan | Financial Instruments and Exchange Act (FIEA); Act No. 64 of 2026 amending the FIEA and Payment Services Act (enacted 15 Jul 2026, promulgated 23 Jul 2026) | Electronically recorded transferable rights/security tokens are regulated under the FIEA since 1 May 2020; crypto-asset transaction regulation moves from the Payment Services Act into the FIEA only on commencement of Act No. 64 principal provisions, not yet in force on 18 Dec 2026. |
| South Korea | Electronic Registration Act (Act No. 21318) and FSCMA (Act No. 21324) amendments (promulgated 3 Feb 2026; main security-token provisions effective 4 Feb 2027) | Security tokens legally recognized as a digitized form of securities from 4 Feb 2027; draft subordinate rules were proposed 1 Oct 2026 (comment period 2 Oct–11 Nov 2026) and final text must be confirmed. |
| European Union | MiFID II (tokens that qualify as financial instruments); MiCA, Regulation (EU) 2023/1114 (in force 29 Jun 2023; applied 30 Jun 2024 for Titles III–IV and otherwise 30 Dec 2024; CASP transitional outer expiry 1 Jul 2026); DLT Pilot Regime, Regulation (EU) 2022/858 (applicable since 23 Mar 2023) | Tokenized securities fall under MiFID II, not MiCA; CASPs require authorisation under MiCA; DLT trading and settlement operate under the DLT Pilot Regime. The reform package proposed 4 Dec 2025 and the key elements of the Council negotiating position agreed on 9 Oct 2026 are pending, not law. |
| United Kingdom | Property (Digital Assets etc) Act 2025 (Royal Assent 2 Dec 2025); Digital Securities Sandbox (SI 2023/1398, in force 8 Jan 2024; extended to 8 Jan 2032 by SI 2026/1302, in force 31 Dec 2026) | Property (Digital Assets etc) Act 2025 (Royal Assent 2 Dec 2025; England and Wales and Northern Ireland only; confirms digital things can be objects of personal property rights, creating no new category); DLT issuance, trading, and settlement operate within the Sandbox; the full cryptoasset regime is expected to commence on 25 Oct 2027. |
| United States | Existing federal securities law (tokenized securities remain ordinary securities); GENIUS Act (enacted 18 Jul 2025, effective 18 Jan 2027) | From 18 Jan 2027, payment stablecoin issuance is limited to permitted issuers under the GENIUS Act (OCC final rule for OCC-jurisdiction entities issued 21 Oct 2026); the proposed Regulation Crypto Assets (issued 18 Aug 2026) is not final; the CLARITY Act (H.R. 3633) is not law. |
| United Arab Emirates | CMA Resolution No. (04/Chairman) of 2026 (issued 13 Feb 2026, in force 28 Feb 2026) and Virtual Assets Framework (announced 13 Apr 2026); VARA Virtual Asset Issuance Rulebook and Guidance incl. ARVA requirements (9 Apr 2026); DFSA updated Crypto Token rules (in force 12 Jan 2026) | Federal framework with eight regulated virtual-asset activities; ARVAs under VARA issuance framework in Dubai (ex-DIFC); DIFC Crypto Token regime under DFSA, whose Tokenisation Regulatory Sandbox was launched in **March 2025** (a sandbox, not a permanent licensing route). Tokenized RWAs are within CMA scope only where they represent securities or a regulated virtual-asset activity. |
| Switzerland | FinMIA Art. 73a ff. (DLT trading facilities, in force 1 Aug 2021) | FINMA license required to operate a DLT trading facility; first license announced 18 Mar 2025 (BX Digital AG, small facility). |
| Germany | Electronic Securities Act (eWpG, in force 10 Jun 2021) | Keeping a crypto-securities register is, as a rule, a BaFin-authorized financial service under the KWG; eWpG registration is not by itself trading-venue authorization. |
| International | UNIDROIT Principles on Digital Assets and Private Law (adopted 10 May 2023, soft law) | No licensing function: the Principles are the Framework's private-law anchor for token property rights and require domestic enactment. |

Detailed legal checklists for each jurisdiction — the specific filings and tax treatments for each layer — were outlined but never written in the archive. They are future work for adopters, to be prepared with licensed local counsel in each jurisdiction under LEGAL-ALIGNMENT-ALGORITHM.md and contributed back to the community.

**Primary sources.** Official entry points for the instruments above, accessed 18 December 2026 (https, no tracking parameters; cite the specific instrument, not the homepage, in adoption documents): MAS, https://www.mas.gov.sg ; HKMA, https://www.hkma.gov.hk ; Hong Kong SFC, https://www.sfc.hk ; Japan FSA, https://www.fsa.go.jp ; Korea FSC, https://www.fsc.go.kr ; ESMA, https://www.esma.europa.eu ; EUR-Lex (EU law), https://eur-lex.europa.eu ; Bank of England, https://www.bankofengland.co.uk ; FCA, https://www.fca.org.uk ; UK legislation, https://www.legislation.gov.uk ; SEC, https://www.sec.gov ; CFTC, https://www.cftc.gov ; OCC, https://www.occ.gov ; VARA, https://www.vara.ae ; DFSA, https://www.dfsa.ae ; FINMA, https://www.finma.ch ; BaFin, https://www.bafin.de ; UNIDROIT, https://www.unidroit.org ; IOSCO, https://www.iosco.org ; BIS, https://www.bis.org . Where an official English text is not the authoritative text, the authoritative-language instrument governs and the English page is a finding aid only.

### 8.4 Regulatory Change Log — template

Each pilot maintains the regulatory change log required by Framework Section 10.4, recording changes in the law or rules that affect the pilot, with their official source and their impact on the pilot. **The log binds this Companion as it binds the Framework:** a change affecting a Companion procedure (fund, redemption, registry, education, simulation assumptions) is logged with the affected Companion section, the interim holder-protective treatment under the Preface precedence rule, and the errata or version change that resolves it. Companion sections are reviewed against the log at least quarterly and in full by 30 June 2027.

| Date | Law or rule changed | Official source (https, accessed date) | Framework/Companion section affected | Impact and interim treatment |
|---|---|---|---|
| [date] | [law or rule changed] | [official source; accessed date] | [section] | [impact; interim treatment; resolving errata] |

---

## 9. Implementation Roadmap — Phases 0–5

This section is the implementation roadmap for a first adoption (Framework, Section 7.4, Item 5; formerly Appendix B). The archive named six phases (0–5) and their end state — adoption in up to ten countries — without detailing each phase. The phases below are developed from the Framework's own pilot timeline (Framework, Section 12) and adoption definitions. Phase budgets are set by each adopter; the Framework imposes no license cost.

| Phase | Objective | Key activities | Exit criteria |
|---|---|---|---|
| 0 — Conceptual design and legal assessment | Establish that the Framework can operate in the host jurisdiction | Legal assessment; consultation with the national regulator; submission of the proposal for initial feedback; finalization of agreements with the primary asset owner | Written legal assessment complete; regulator feedback received; primary asset owner committed |
| 1 — Pilot preparation | Put the pilot's institutions and reserves in place | Opening of the pilot escrow account at the risk-based figure set by the regulator in writing (Framework, Section 3.1; Section 2.4) — the 0.5% pilot floor plus the regulator-set risk add-on, never the floor alone; registration of the Phase A asset; appointment of custodians, appraisers, registry, platform, licensed KYC provider, and designated liquidity backstop; completion and testing of the redemption liquidity specification, including the liquidity test before go-live (Section 6.5); approval of the investor education program and transparency reporting templates (Section 14) | Escrow funded at the risk-based figure set in writing; Phase A asset registered; all licensed parties appointed; liquidity backstop named and liquidity test passed; education program approved; Funding Adequacy Certificate for the operational phase prepared in draft (Section 2.10) — the operational phase itself does not begin until the Certificate is signed by the independent adequacy certifier and approved by the regulator |
| 2 — Issuance and limited trading | Test issuance and the secondary-market mechanism (Phase A — single asset) | Token issuance for the Phase A asset; commencement of limited trading; reporting to the regulator; at least one standard buy-and-sell transaction between two independent parties for the Phase A asset; at least one test redemption request, executed under the redemption walkthrough in Section 6.5 | Tokens issued and trading; test redemption submitted and completed within the applicable maximum; Phase A assessed against the Phase A gate criteria (Framework, Section 2.5). Phase A excludes housing gradual ownership (Section 5.1). |
| 3 — Continued operation | Complete the adoption test (Phase B — controlled multi-asset validation) | Entry to Phase B on Phase A success + separate regulator approval; tokenization by 2–3 additional factories/companies; secondary-market evaluation with multiple assets and parties; completion of at least one full, successful redemption cycle (Framework, Section 5), executed under the redemption liquidity specification (Section 6.5); soft-failure simulation exercise conducted and reported (Section 15.7); independent evaluation of the pilot's final report (Framework, Section 2.7). Housing gradual ownership may begin in Phase B only, where a Co-Ownership Deed has been confirmed by local counsel before issuance (Section 5.1). | Successful Adoption achieved: at least 12 months of activity without mandatory suspension (except in cases of force majeure under Framework, Section 8.1), together with one full redemption cycle, the meeting of the pilot success criteria (Framework, Section 2.5), and confirmation by the independent pilot evaluator (Framework, Section 2.7) |
| 4 — Operational phase | Expand beyond the pilot | Additional asset classes; larger participant group; a second jurisdiction; transition from pilot escrow to the full compensation fund (Section 2), maintained at the risk-based minimum with annual independent stress testing (Sections 2.4, 2.9), subject to the Funding Adequacy Certificate approved by the regulator before the operational phase begins (Section 2.10) | Operational phase running in the first jurisdiction; second jurisdiction in Phase 0–1 |
| 5 — Multi-jurisdiction adoption | Reach scale | Adoption in additional jurisdictions, up to ten countries; Adopters' Council operating (one seat/one vote per adopter); optional Foundation secretariat established if adopters judge it useful (Section 10) | Framework operating in multiple jurisdictions under the Adopters' Council, with secretariat support where established |

**One timeline.** The roadmap has a single timeline, and Section 12 uses the same one: **Phase 0, months 1–2** (legal assessment, regulator consultation); **Phase 1, months 3–4** (appointments, escrow, liquidity specification and test, education approval); **Phase 2, months 5–6** (issuance at the start of month 5, limited trading — together with Phase 1 this is the pilot's Phase A, months 1–6 in Section 12's counting from project start); **Phase 3, months 7–12** (Phase B, controlled multi-asset validation, full redemption cycle, evaluation). Application-to-issuance is therefore about **four months**, and Phases 0–2 about **six months**; the two figures describe different intervals and neither may be quoted as the other. Assumptions: a single non-residential asset, licensed institutions already existing in the jurisdiction, no new primary legislation required, regulator response within the phase windows, and contributors able to prepay capitalization (Section 2.10). If any assumption fails — new legislation, institution-building (Section 11), contested classification — the timeline extends by the time that item actually takes, stated in the pilot plan; a compressed timeline achieved by skipping the legal assessment, liquidity test, or funding certificate is not the same roadmap done faster, it is a different and impermissible one.

### 9.1 Phase Budget Template

The template below lists the cost categories of a pilot, the default payer for each, and who owns overruns. It contains no prices — each adopter budgets its own pilot from binding quotes — but no line may be left payer-less: "as the Agreement provides" without naming the payer in the actual Agreement does not satisfy this template. **Affordability rule:** before Phase 2, the pilot file must show, line by line, that committed funding covers 12 months of budgeted costs at the low sensitivity case for fee income (Section 12.5), with a contingency of at least 15% on operating lines; a pilot affordable only at base-case volume is not affordable.

| Cost category | Payer (default; Agreement may vary expressly) | Affordability test and overrun ownership |
|---|---|---|
| Legal assessment and local counsel | Issuer, unless the adopting government commissions its own assessment | Fixed-fee or capped engagement before Phase 0 ends; overruns borne by the commissioning party, never holders |
| Custodian fees | Token issuer | Quoted % of asset value (archive range 0.1–0.5%/yr, Section 11.1) tested against asset income; fee increases above the quoted rate borne by issuer |
| Independent valuation/appraisal | Token issuer (non-contingent fee, Section 3.2) | Panel fee schedule agreed pre-issuance; third-appraiser cost borne by issuer |
| Registry setup and operation | Platform/registry operator, recovered through the 55% operations share of fees (Section 7.2); setup shortfall borne by operator/issuer as Agreement states | Operator demonstrates 12 months' operating runway before go-live; overruns are operator's, not holders' |
| Platform operation | Platform operator, through the 55% operations share | As registry row; no fee increase to holders without 90 days' notice and regulator approval |
| Insurance — physical loss at full asset value | Custodian arranges; premium borne by issuer (disclosed in NAV inputs) | Binding quote before issuance; premium increases borne by issuer, disclosed to holders |
| Insurance — custodian liability (professional indemnity, fidelity/crime, cyber where available) | Custodian arranges and bears premium as cost of its license (Section 2.7) | Limit and premium evidenced before issuance and annually; lapse triggers Section 3.1 remedy; premium is budgeted, not assumed |
| Investor education program | 5% education share of transaction fees (Section 7.2); shortfall in a small pilot borne by platform/government as Agreement states | Delivery cost per investor budgeted; adequacy tested in Section 14.3; basic program free to investor |
| Damage Compensation Reserve Fund | Contributors prepaid (Section 2.10); 15% levy thereafter (Sections 2.3, 7.2) | Funding Adequacy Certificate is the affordability test; replenishment overruns are contributors' (Section 2.8) |
| Liquidity buffer / standby facility and backstop | Redemption obligor (fee and collateral costs) | Facility fee quoted and included in pilot economics before go-live; not a government obligation (Section 6.5) |
| Independent security review | Registry/platform operator for its systems | Fixed scope/fee pre-go-live; remediation costs operator's |
| Independent pilot evaluation | Adopting government or contributors as Agreement states; evaluator appointed by regulator (Framework, Section 2.7) | Budgeted before Phase 2; evaluator's fee never contingent on outcome |
| Transparency reporting and audit | Regulator/platform from education and operations shares respectively | Annual independent review commissioned by regulator (Section 14.4); costs disclosed gross/net (Section 7.2) |

Timing is the single timeline stated above (Phase 0 months 1–2, Phase 1 months 3–4, Phase 2 months 5–6, Phase 3 months 7–12; application-to-issuance about four months). Phases 4–5 depend on the pilot's assessed results and on each government's separate decision to expand (Framework, Section 2.4).

---

## 10. Governance Memorandum

This section is the governance memorandum (Framework, Section 7.4, Item 6; formerly Appendix C). It states **one** governance model, the same model as the Framework (Framework, Section 7.3). Earlier editions offered alternatives — a board that could amend the standard, voting conditional on contribution — which contradicted each other and the Framework; those alternatives are withdrawn. What remains optional is only whether adopters establish the administrative Foundation; the decision-making model itself is single and fixed.

**The model in one paragraph.** Adopting governments form the **Adopters' Council**: each adopting government holds **one seat and one vote**, regardless of size, asset volume, or financial contribution. The Council alone decides amendments to the standard. An optional **Foundation** may be established as **secretariat and administrator only** — it keeps records, publishes versions and the transparency ledger, administers funds entrusted to it, and services the Council; its board has **5–7 members** and it has **no power over adopters**, no vote on amendments, and no authority to interpret the standard bindingly. **Contribution does not buy voting rights:** funding the Foundation is an operational contribution only, and a government that contributes nothing retains its seat and vote in full.

### 10.1 Establishment

- The Council exists as soon as there is one adopting government; it is not a separate legal entity unless adopters create one. The Foundation, if established, is a non-profit entity in a jurisdiction the Council chooses, with a constitution limiting it to secretariat/administrator functions.
- Establishment process: the Council adopts the Foundation constitution by the amendment threshold in Section 10.9, appoints the first board, and records both in the transparency ledger (Section 13.4). No third-party institution selects or vetoes the Foundation; advisers may be consulted, decision rests with adopters.
- Before any adoption, no governance body exists and none may claim authority over the standard: the canonical version is the author's release (Section 10.9), proposals are public suggestions, and the author holds no seat, vote, or veto in any future Council or Foundation (Framework, Section 7.2).

### 10.2 Council and Foundation board

- **Council:** one seat, one vote per adopting government. A government that withdraws from adoption loses its seat on the withdrawal date recorded in the ledger; its past votes stand.
- **Foundation board:** 5–7 members appointed by the Council for fixed terms (proposed: 3 years, renewable once), chosen for administrative, legal, technical, and audit competence. Board members act for the Foundation's secretariat functions only; a board resolution purporting to amend the standard, bind an adopter, or direct a regulator is void under the constitution and must be reported to the Council.
- Independence and conflicts: board members and Council delegates disclose financial and contractual relationships with licensed custodians, registries, platforms, and issuers before taking their seat and when they change; a conflicted person withdraws from the affected decision, minuted. No board member may simultaneously hold a paid role with an operator whose adoption the Foundation services.

### 10.3 Funding

Funding pays for operations only and purchases no vote, seat, agenda priority, or veto. Two equivalent options are available to each adopting government, and equivalence is arithmetic, not rhetorical:

- **Option A — fee-based:** contribute **0.2% of transaction fees collected** in its jurisdiction (i.e., 1% of the 20% government-revenue share in Section 7.2, stated so the base is unambiguous).
- **Option B — fixed annual contribution:** a fixed sum set by the Council annually. The Council sets Option B each year at the **median Option A contribution of the preceding year**, so the two options are equivalent in expected amount by construction; a government may switch options annually. (The former indicative USD 5,000 figure is retired: unindexed, it bore no relation to Option A.)
- **Minimum operating budget:** the Foundation may not be established, and if established must scale to care-and-maintenance (preserving versions and ledger, answering correspondence), unless committed contributions cover a minimum operating budget stated in currency in its constitution — secretariat staff, audit, legal, hosting, and ledger operation — proposed floor **USD 120,000 per year** (2026 prices, indexed annually), evidenced by commitments for the first two years. A Foundation funded below its floor that nonetheless purports to act is a governance failure, not a saving.
- Annual audited financial report to the Council and public summary in the transparency ledger. If contributions cease, the Foundation winds down under its constitution; the Council and the standard continue unaffected.

### 10.4 Contribution and voting — no pay-to-vote

For the avoidance of doubt, and replacing the former Section 10.4 in full: **voting rights in the Council are not conditional on contribution** under Option A, Option B, or any other arrangement. A non-contributing adopting government votes; a contributing non-adopter does not. Observers (non-adopting governments, regulators, experts) may be invited without a vote. Any constitution, side agreement, or practice linking contribution to voting weight is inconsistent with this model and must not be adopted.

### 10.5 Budget structure

The Foundation's operating budget (secretariat functions only) is allocated:

| Allocation | Share |
|---|---|
| Secretariat, records, version publication, transparency ledger | 45% |
| Technical and legal support to the Council (non-deciding) | 25% |
| Education and promotion of the standard | 10% |
| Audit, compliance, and insurance | 10% |
| Contingency reserve — general | 5% |
| Contingency reserve — legal-defense (ring-fenced) | 5% |
| **Total** | **100%** |

The legal-defense reserve is funded **within** the 100% (the former 105% presentation is corrected); a separate legal-defense levy, if ever wanted, must be stated as an additional contribution on top of the operating budget, never folded into a table that still claims to total 100%. The Foundation budget does not fund pilots, compensation funds, redemptions, or regulators.

### 10.6 Mechanism for submitting development proposals

Any adopting government, implementation partner, or member of the public may submit written proposals to improve the Framework (Framework, Section 7.4, Item 11):

1. **Submission** in standard format to the Foundation secretariat, or, where none exists, through the public channel the Council designates; every proposal is logged with date and proposer.
2. **Review:** the secretariat obtains technical/legal review and circulates it to the Council within **90 days**; the Council decides by the Section 10.9 thresholds. The secretariat recommends; it does not decide.
3. **Rejection** requires documented reasons, published with the proposal log. A proposer may resubmit with new evidence; there is no appeal to the Foundation against the Council.
4. **Worked example:** a proposal for a cross-border token marketplace (buyer pays in local currency, issuer receives in local currency, conversion by the licensed platform) would be reviewed for securities, payments, tax, and sanctions implications in each affected jurisdiction before any Council vote, and adopted, if at all, as an amendment with an implementation note — not by secretariat practice.

### 10.7 Long-term governance transition

After 15 years from first successful implementation, or adoption in ten jurisdictions, the Council may by the fundamental-change threshold (Section 10.9) transition to a more decentralized structure. Transition does not affect the open license, attribution (Framework, Section 6), canonical-version identification, or any adopter's obligations under its Implementation Agreements. The standard must not remain under the control of a single body indefinitely — and under this model it never is: the Council is the adopters themselves.

### 10.8 Accountability — gross misconduct, measurably defined

Accountability applies to the Foundation and its board (the Council is accountable through its member governments). **Gross misconduct** is limited to:

- (a) **Unauthorized change:** publishing, certifying, or representing as canonical any text that is not the Council-adopted or author-released version identified by hash (Section 10.9), or altering the transparency ledger record. (The former "reduces economic value by more than 30%" test is retained only as an aggravating measure, below, because value causation is rarely provable; the act, not its market effect, is the misconduct.)
- (b) **Confidentiality:** deliberately disclosing an adopting government's confidential information without authorization.
- (c) **Bribery:** giving or receiving a bribe **aggregating more than USD 100,000 in any rolling 12 months** from or to a single source or connected sources (aggregation prevents splitting), proven in court or arbitration, or admitted. Below-threshold bribery is still a serious breach and grounds for removal; the threshold grades the label, not the permissibility.
- (d) **Dissolution without replacement:** deliberately dissolving the Foundation, or allowing its records/ledger to be lost, without a Council-approved successor arrangement within six months.
- **Value-harm aggravation:** where misconduct under (a)–(d) is shown, by independent expert evidence, to have caused a decline of more than **30%** in the aggregate market value of tokens issued under the standard, measured against the 30-day average before the act and controlling for general market movement stated in the expert's method, that causation finding aggravates sanction and compensation. The 30% figure is a causation test to be proved, not presumed from a price fall.
- **Equivalent misconduct** of comparable severity (for example, systematic financial misconduct) may be referred to the review panel, which decides whether it amounts to gross misconduct, giving reasons; the category prevents evasion of the list and is not a general extension.
- **Minor breaches** are addressed by written warning and a 90-day remedy period.
- **Review panel and enforceability:** disputes go to a three-member panel (one Council appointee, one Foundation appointee, one independent chair agreed by both or, failing agreement in 30 days, appointed by the appointing authority named in the constitution). The panel's decision binds the Foundation and board members **because the constitution and appointment contracts say so**; it does not bind sovereign adopters beyond what their Implementation Agreements consent to (Section 10.9), and enforcement against assets or persons follows the law of the Foundation's seat. Panel decisions, with reasons, are published subject to confidentiality redactions.

### 10.9 Voting, quorum, amendments, canonical version, disputes, deadlock

**Quorum.** A Council meeting or written vote is quorate only if **more than half of adopting governments participate and at least 3 adopting governments participate**. Arithmetic: with 3 adopters, quorum is 3 (more than half is 2, but the minimum-3 rule raises it); with 4, quorum is 3; with 5, quorum is 3; with 6, quorum is 4; with 7, quorum is 4. **Until there are at least 3 adopting governments, the Council cannot amend the standard at all** — a single adopter, or two, cannot amend alone; in that period only the author may issue errata, publicly logged with reasons and hash (below), and adopters record local adaptations in their Implementation Agreements without presenting them as amendments to the standard.

**Amendments.** An ordinary amendment requires **two-thirds of votes cast at a quorate vote, with at least 3 affirmative votes**. A **fundamental change** — any change to: holder rights or redemption; the compensation-fund or no-government-guarantee principles; the governance model in this section; the license/attribution terms; the precedence rule; or the definition of fundamental change itself — requires the same two-thirds with at least 3 affirmative votes **and** publication of the adopted text at least **90 days before it takes effect**, with a statement of effect on existing holders; fundamental changes do not apply retroactively to tokens already issued except where holders consent or host law requires and compensation is provided. Routine secretariat decisions require a simple majority at a quorate vote. Abstentions count toward quorum, not toward the two-thirds denominator, which is votes cast for or against; the at-least-3-affirmative rule applies regardless.

**Canonical version and forks.** The canonical version of the Framework and of this Companion is the **author's release**, identified by version number, date, and **SHA-256 hash recorded in the transparency ledger** (Section 13.4); after amendments begin, each Council-adopted version is likewise identified by hash in the ledger, with the author-release lineage stated. A text whose hash does not match the ledger is not canonical, however it is labeled. **Forks must rename:** any modified version must carry a different name, be marked as modified with changes described, and must not present itself as the original or imply the author's or Council's endorsement (Framework, Section 6.6; Preface).

**Disputes.** Disputes between adopting governments, or between a government and the Foundation, follow: (1) **negotiation** between the parties for up to 60 days; (2) **mediation** by a mediator agreed by the parties, up to 90 days; (3) a **binding three-member panel** (constituted as in Section 10.8) **only where the parties have consented to binding panel jurisdiction in their Implementation Agreement** or a subsequent written agreement. Without that consent, the panel may give a non-binding opinion and the parties' recourse is as their agreements and applicable law provide. This Companion prescribes no governing law or forum of its own (Framework, Section 9.1).

**Deadlock.** If a proposal fails to reach its threshold twice, at least 90 days apart, it is recorded as not adopted and may not be re-tabled for 12 months except with material new evidence. Deadlock leaves the existing canonical version in force; it does not empower the Foundation, the secretariat, or any single adopter to act in the Council's place. Where deadlock concerns a safety-critical correction (fraud, holder-loss, legal invalidity), the Council may adopt a time-limited interim measure by simple majority at a quorate vote, expiring in 180 days unless confirmed by the ordinary amendment threshold, and published immediately with reasons.

---

## 11. Special Circumstances Guide

This section is the special-circumstances guide (Framework, Section 7.4, Item 7; formerly Appendix D). It addresses adoption in jurisdictions where the Framework's standard institutions are weak or absent.

### 11.1 Jurisdictions without licensed custodians or appraisers

In countries where no licensed custodian or independent appraiser exists to domestic standards, international custodians may be used — for example, trust companies registered in Switzerland, Singapore, or Dubai — acting remotely under contract, for example holding gold in a foreign vault. The cost is typically 0.1% to 0.5% of asset value per year, borne by the issuer; it is a commercial custody charge, not a payment for the Framework. Remote custody is permitted only where the following are answered in writing before issuance, with counsel in both jurisdictions:

- **Title and enforcement:** which law governs title to the asset and the holders' claim; whether a host-court or regulator order (freeze, transfer to successor, delivery) is enforceable against the foreign custodian and the asset where it sits, and by what mechanism (contractual submission to jurisdiction, local court recognition, or security interest perfected where the asset is). A contract clause alone, untested against the custodian's home insolvency law, does not establish enforceability.
- **Seizure and sovereign risk:** exposure of the asset to seizure, freezing, or sanctions measures in the custodian's jurisdiction, and the consequence for holders if the two jurisdictions' orders conflict; disclosed as a specific risk, not boilerplate.
- **Data sovereignty:** where registry and identity data sit (Section 4.4), which authorities can compel access in each jurisdiction, and whether host data law permits the arrangement.
- **Sanctions/AML conflicts:** the custodian and registry must be able to comply with both jurisdictions' sanctions and AML duties; where duties conflict so that compliance with one breaches the other, the asset must not be structured that way — the conflict is resolved by restructuring or not proceeding, never by instructing a party to break a law (Section 11.4).
- **Inspection rights:** the overseer and regulator (or their appointed local agent) have physical inspection and audit rights at the foreign site on the Section 3.1 frequency, including unannounced inspection; a custodian that will not grant them is not eligible, however reputable.
- **Recourse on foreign-provider failure:** successor arrangements (Section 3.1) that work across the border, insurance payable to holders/administrator in an accessible jurisdiction, standby facility and Fund accounts outside the failed provider's control, and a stated wind-down route that returns value to holders without the failed provider's cooperation. If recourse depends on the provider's goodwill, it is not recourse and the pilot must not proceed on that basis.

### 11.2 Weak financial institutions

Where domestic financial institutions cannot support a registry or a market layer, the registry function may be operated by an authorized international consortium under the supervision of the national regulator, and trading may take place on a licensed platform in another adopting jurisdiction, subject to host approval and applicable law in both jurisdictions, and to the Section 11.1 conditions (enforcement, data sovereignty, inspection, recourse) applied to the consortium/platform. **Qualification:** weak institutions are a reason for smaller pilots, simpler assets, higher risk add-ons, and longer timelines (Section 9) — not for waiving custody verification, valuation independence, the Fund minimum, or holder rights. If no institution, domestic or foreign, can meet those requirements enforceably, the correct conclusion is that the pilot cannot yet proceed; this guide does not lower the floor to fit the institutions available.

### 11.3 High-inflation economies

In high-inflation economies, valuation frequency is increased (at least quarterly; monthly NAV adjustment by the stated method where redemption is priced from NAV), fee and threshold amounts are indexed or re-fixed on the Section 3.2 FX cycle, and education materials state the conditional pass-through position in Section 5.3 in plain language. **Qualification:** tokenization does not hedge inflation. Whether holders preserve real value depends on the asset's cash flows, price controls, tax, and liquidity (Section 5.3); in high inflation, stale valuations transfer wealth between redeeming and remaining holders, which is why frequency and the stale-price rule (Section 3.2) matter more, not less. Fixed maximum supply (Section 5.1) prevents dilution; it does not create real value.

### 11.4 Sanctioned jurisdictions

Sanctions are a matter of **lawful compliance only**. Nothing in this Companion provides, suggests, or facilitates any workaround, evasion, or circumvention of sanctions, export controls, or AML law, and no provision may be read as doing so. Where sanctions make performance impossible or unlawful, the force majeure protocol applies (Framework, Section 8.1; Section 13.1): affected obligations are suspended as that section provides, holder rights are preserved to the extent the law permits, licenses or authorizations are sought from the competent authorities where a lawful route exists, and after the Section 13.1 period the parties may withdraw as there stated. Parties must screen under Section 4.4, take sanctions counsel in each affected jurisdiction, and record the compliance basis in the pilot file. Earlier editions' sanctions provisions concerned a personal royalty that no longer exists; they are deleted, not adapted.

### 11.5 Graduated Hardship Extension for Fixed Terms Under Special Circumstances

New in Version 2.1. This section covers Framework Section 7.4, Item 14. It is a suggested protocol; adopters may adapt it. Where hardship arises under special circumstances (sanctions, natural disaster, weak institutions — Sections 11.1–11.4), fixed terms such as redemption timelines, reporting deadlines, and escrow terms may be extended in graduated steps:

1. **Short extension:** the national regulator may extend a term by up to 30 days on documented evidence of hardship.
2. **Longer extension:** a longer extension requires agreement of the parties, with the regulator's approval, and counts toward the aggregate suspension cap in Section 6.3 where it delays redemption payment.
3. **Persistent hardship:** if hardship persists, the suspension hierarchy applies in order (Section 6.3): gate, regulator suspension within the 120-day aggregate cap, then force majeure (Framework, Section 8.1; Section 13.1) only while performance is genuinely impossible or unlawful. Hardship is not a parallel track that evades the cap by relabeling; days are counted once, in total, and published.

The decision-maker is the national regulator, acting on documented evidence. Extensions never extinguish redemption rights; the extended terms and new deadlines are published to token holders.

**Hardship extensions on fractional residential assets.** Where a hardship extension affects a fractional residential asset held under gradual ownership, the extension is read together with the Co-Ownership Deed for that asset (Section 5.1): the deed's provisions on maintenance and service charges, tax, use and occupation, death and inheritance, bankruptcy, co-owner disputes, and exit continue to apply during the extension, and any change to a payment or occupation term during hardship requires the agreement of the parties and the regulator's approval under step 2 above. An extension does not transfer any holder's share, does not dilute any holding, and does not suspend the deed.

---

## 12. Full Simulation — Singapore

This section is the full simulation (Framework, Section 7.4, Item 8; formerly Appendix E). It expands the simulation in Framework Section 12. An earlier variant set in the Jebel Ali Free Zone (Dubai) was superseded by the Singapore scenario for geopolitical neutrality.

**Status of every figure.** The scenario is purely hypothetical. It does not represent the endorsement, cooperation, or official participation of the Monetary Authority of Singapore (MAS) or the Government of Singapore. **Every named institution in this section is fictional**, including the issuer, custodian, overseer, registry, exchange, KYC provider, escrow trustee, appraisers, and backstop provider; none is registered with, licensed by, or supervised by MAS, and no such claim is made. MAS appears only in its real role as the regulator that would have to be consulted. All volumes, prices, and costs are **arithmetic on stated assumptions**, labeled illustrative, with sensitivity ranges; none is observed, forecast, or guaranteed (Section 12.9).

**Timeline (the Section 9 timeline).** Phase 0 months 1–2, Phase 1 months 3–4, issuance at the start of month 5, Phase A limited trading months 5–6, Phase B (2–3 additional assets, gated on Phase A success and separate MAS approval) months 7–12. Application-to-issuance is about four months; Phases 0–2 about six months. Fee figures below are **annualized run-rates** (250 trading days at the assumed daily volume), not amounts earned within the six-month Phase A window.

### 12.1 The asset — what tokens claim, and what they do not

| Item | Detail |
|---|---|
| Asset | 500 tonnes of stored aluminum ingots, identified bulk in a named warehouse bay |
| Assessed value | SGD 2,000,000 (approximately USD 1.5 million) — the aluminum, not the building |
| Owner / issuer | "Asia Metals Pte. Ltd." (fictional) |
| Location | Warehouse in a Singapore free trade zone (FTZ consequences: Section 8.2 — customs/tax treatment of goods only, no securities-law exemption) |
| Token claim | Each token is an undivided fractional claim on the stored aluminum **plus** the benefit of the storage contract rights stated in the issuance terms, less accrued storage, insurance, and other NAV deductions (Section 3.2) |
| Expressly excluded | The warehouse building and land (owned/leased separately; holders have no claim on them), the issuer's other inventory and business, and any promise of aluminum price appreciation |

The earlier description ("aluminum storage warehouse" as the asset, custodian holding "the warehouse title deed") conflated the metal with the building; it is corrected here. Custody is of the metal as fungible bulk under Section 3.1 (identified bay, weighbridge/survey measurement with stated tolerance, overseer-countersigned withdrawals); title/encumbrance search covers the metal and storage rights. Aluminum does not depreciate like plant, but storage and insurance accrue daily, quality/quantity can deteriorate or fall short, and the metal price moves — all reflected in NAV, not in token count (Section 5.1).

### 12.2 Token structure (FT)

| Item | Detail |
|---|---|
| Maximum / initial outstanding tokens | 200,000 (maximum fixed; outstanding falls on redemption burn) |
| Issue price | SGD 10 per token (issue price only; redemption is at NAV, Section 6.1) |
| Minimum investment | 100 tokens (SGD 1,000 at issue) |
| Pilot participants | Maximum **200 approved Pilot Participants** (Framework, Section 2.2), each KYC-attested (Section 4.4); no public offer |
| Concentration cap | No holder (with related parties) above 20% of outstanding at any time (Section 4.2) |

### 12.3 Institutions — all fictional

| Role | Institution |
|---|---|
| Primary custodian (metal and storage) | "Harbor Metals Custody Pte. Ltd." (fictional; not MAS-registered or licensed) |
| Independent Custody Oversight | "Meridian Custody Singapore" (fictional) |
| Escrow trustee (pilot escrow / Fund sub-fund) | "Straits Escrow Trustees Pte. Ltd." (fictional; **not** registered with MAS — any earlier statement to that effect is withdrawn) |
| Registry and issuance | "Singapore Digital Asset Registry Pte. Ltd." (fictional) |
| Secondary market | "RWA Exchange Singapore Pte. Ltd." (fictional) |
| Licensed KYC provider | "VerifySG Pte. Ltd." (fictional); holds identity data, issues attestations only (Section 4.4) |
| Appraisers | Two panel appraisers (fictional firms), Section 12.4 |
| Liquidity backstop | Standby facility provider named in issuance terms (fictional bank/facility; not the government), Section 6.5 |
| National regulator | Monetary Authority of Singapore (MAS) — real regulator; consultation and legal assessment assumed, no endorsement implied |

### 12.4 Issuance process

1. The fictional issuer applies to the fictional registry; Singapore counsel runs the LEGAL-ALIGNMENT-ALGORITHM.md test (SFA classification, property/insolvency form, FTZ interaction, tax) before any offer.
2. Two independent appraisers (required for every pilot asset, Section 3.2) value the metal at SGD 1,980,000 and SGD 2,020,000: discrepancy = 40,000 ÷ mean 2,000,000 = **2%**, below the 5% third-appraiser trigger; final value SGD 2,000,000 by the Section 3.2 weighting (60% to the more recent appraisal gives SGD 2,004,000 if the higher is more recent — the file must record which; the simulation uses SGD 2,000,000 round for arithmetic and says so).
3. Custodian confirms identified bulk, measurement, segregation, and insurance (physical loss at full value; liability cover, Section 2.7); overseer verifies.
4. MAS (in the simulation) sets the Fund minimum by the Section 2.4 rule: **SGD 45,000** (2.25%), prepaid into the segregated sub-fund before trading, with standby contribution facility ≥ SGD 45,000 (Section 2.8) and Funding Adequacy Certificate approved (Section 2.10). Redemption liquidity specification sized at 15% of supply = **SGD 300,000** facility/buffer (Section 6.5), test redemption passed before trading.
5. Registry issues 200,000 tokens to approved participants who have completed education (Section 14) and acknowledged the disclosure statement (Section 14.7).

### 12.5 Secondary-market arithmetic and sensitivity (annualized)

Assumptions, stated so they can be challenged: price held at SGD 10 for fee arithmetic only (actual price moves with aluminum and NAV); transaction fee **0.20% of transaction value**; 250 trading days; bid–offer spread assumed 1–2%, order-book depth assumed sufficient for the stated volume without price impact above the Section 4.3 volatility cap, daily price volatility assumed within ±3% on normal days — **none of these market-quality figures is observed**; a 200-participant pilot may show wider spreads, no depth, and days with no trades, which is why the low case matters. Concentration assumption: largest holder at the 20% cap; volume is not assumed to come from related-party or wash trading, which are prohibited (Section 4.3).

| Case | Daily volume | Daily value at SGD 10 | Daily fee (0.20%) | Annualized fees (250 days) |
|---|---|---|---|---|
| Low (1% of supply/day) | 2,000 tokens | SGD 20,000 | SGD 40 | **SGD 10,000** |
| Base (5%/day) | 10,000 tokens | SGD 100,000 | SGD 200 | **SGD 50,000** |
| High (10%/day) | 20,000 tokens | SGD 200,000 | SGD 400 | **SGD 100,000** |

Price sensitivity is linear in the fee: at SGD 8 the base case yields SGD 40,000; at SGD 12, SGD 60,000. Volume and price falling together (the correlated case, Section 1.1) is the planning case for affordability (Section 9.1), not the base case.

**Waterfall applied (Section 7.2), base case SGD 50,000:** platform/registry operations 55% = SGD 27,500; government revenue 20% = SGD 10,000; compensation-fund levy 15% = **SGD 7,500**; education 5% = SGD 2,500; emergency reserve 5% = SGD 2,500. Low case levy: SGD 1,500/yr — which is why capitalization is prepaid and replenishment is contributor-assured (Sections 2.8, 2.10), never levy-dependent.

### 12.6 Redemption walkthrough — at NAV, not par

A holder of 1,000 tokens requests redemption. NAV per token on the valuation date is, illustratively, **SGD 9.40** (metal value down, accrued storage/insurance deducted — not SGD 10 issue price). Gross: SGD 9,400. Less redemption fee at the disclosed rate (illustratively 0.5% = SGD 47) and any required withholding: net paid within 10 business days from obligor reserves/buffer/backstop in the Section 6.5 drawdown order; 1,000 tokens burned; outstanding supply falls to 199,000. If requests in 30 days exceed the 10% gate, payment is pro rata with the balance queued at its original timestamp (Section 6.2). Failure to pay outside a lawful gate/suspension: interest, issuance halt, regulator notice, stop condition (Sections 6.2, 6.5). A test redemption (≥1% of supply) is executed before go-live and quarterly.

### 12.7 Full cost table — payer and payee (illustrative assumptions)

All amounts are illustrative assumptions for arithmetic, to be replaced by binding quotes (Section 12.9); none is a market quote.

| Cost | Illustrative amount | Payer → Payee |
|---|---|---|
| Custody and storage | 0.30% of value/yr = SGD 6,000/yr | Issuer → fictional custodian |
| Physical-loss insurance (full value) | 0.15%/yr = SGD 3,000/yr | Issuer → licensed insurer |
| Custodian liability insurance (PI/fidelity/crime, cyber if available) | SGD 4,000/yr premium at regulator-set limit | Custodian → licensed insurer |
| Valuation (two appraisers) | SGD 8,000 initial; SGD 4,000/yr refresh | Issuer → appraisers (non-contingent) |
| Registry/platform setup and operation | Setup SGD 25,000; operation from 55% fee share (base SGD 27,500/yr) | Issuer/operator → fictional registry/platform; traders via fees |
| KYC/attestation | SGD 30 × 200 participants = SGD 6,000 initial | Platform/issuer → fictional KYC provider |
| Investor education | From 5% share (base SGD 2,500/yr); shortfall per Section 14.3 | Fee share → education provider/platform |
| Audit, custody oversight, stress test | SGD 10,000/yr combined | Issuer/contributors → auditor, overseer, tester |
| Liquidity facility (SGD 300,000) fee | 1.00%/yr = SGD 3,000/yr | Redemption obligor → fictional facility provider |
| Standby contribution facility (SGD 45,000) fee | 1.00%/yr = SGD 450/yr | Contributors → facility provider |
| Fund capitalization | SGD 45,000 prepaid (not a fee; held in sub-fund) | Contributors → segregated sub-fund |
| Issuance fee (0.5%, illustrative) | SGD 10,000 one-off | Issuer → registry/platform/government as terms state |
| Annual maintenance fee (0.1%, illustrative) | SGD 2,000/yr | Issuer → as terms state |
| Tax (transaction/redemption withholding, issuer taxes) | As host law requires; amount not assumed | Holders/issuer → tax authority via withholding agent |
| Regulator/supervision cost | Not assumed; borne in government budget, netted in Section 12.8 | Government → its own supervision function |

The 0.5% issuance fee, 0.5% Fund floor, 0.1% maintenance fee, and 15% levy share are four different things and must not be conflated. No fee is payable to the author; the Framework is CC BY 4.0 (Framework, Section 6).

### 12.8 Summary and five-year projection

- Government gross revenue in the base case is the 20% share: **SGD 10,000/yr annualized**, price- and volume-dependent (Section 7.2), before supervision, education-oversight, and reporting costs, which in a pilot of this size may exceed it. "Revenue with no upfront expenditure" is withdrawn as a summary: the accurate statement is no government funding of Fund/redemptions/backstop, with real regulatory costs budgeted separately.
- Small investors can participate from SGD 1,000 at issue, among at most 200 approved pilot participants — a controlled pilot, not a public market.
- Application-to-issuance about four months, Phases 0–2 about six months, on the Section 9 assumptions.

**Illustrative five-year projection (Phase A asset only, base case with attrition).** Assumptions: Year 1 annualized fees SGD 50,000; thereafter fees decline **8% per year** net (participant attrition and redemption burn of about 5% of supply per year, partly offset by price movement — stated as a single net assumption, not a forecast); fee rate and waterfall unchanged; no Phase B assets; nominal SGD, with present value at a **5% discount rate**. Redemption burn reduces outstanding supply and therefore future fee base and NAV denominator; storage/insurance accrual reduces NAV unless metal price offsets it; no depreciation of the metal itself is assumed, and quality shortfall would reduce NAV directly.

| Year | Transaction fees (SGD) | Government 20% (SGD) | Fund levy 15% (SGD) | Cumulative fees (SGD) |
|---|---|---|---|---|
| 1 | 50,000 | 10,000 | 7,500 | 50,000 |
| 2 | 46,000 | 9,200 | 6,900 | 96,000 |
| 3 | 42,320 | 8,464 | 6,348 | 138,320 |
| 4 | 38,934 | 7,787 | 5,840 | 177,254 |
| 5 | 35,820 | 7,164 | 5,373 | 213,074 |

Present value of the five years' fees at 5%: approximately **SGD 186,000**. In the low case (SGD 10,000 Year 1, same attrition), five-year fees total about SGD 42,600 and the government share about SGD 8,500 over five years — figures that must appear beside any base-case presentation. **These projections are not guaranteed revenue**, not a forecast, and not a basis for investment or budget decisions; actual income may be zero if the pilot does not proceed or volume does not materialize. The pilot's final report is reviewed by an independent evaluator appointed by the regulator (Framework, Section 2.7); Successful Adoption requires the evaluator's confirmation.

### 12.9 Singapore Pilot Financial Validation — requirements and independent stress testing

Before the financial case is relied on for any decision — including entry to the operational phase (Section 2.10) — each item must be evidenced in writing and confirmed by the independent pilot evaluator (Framework, Section 2.7). No validation is recorded as performed, because none has been.

| # | Validation item | What must be evidenced |
|---|---|---|
| 1 | Real custody/storage costs | Binding quotes for the metal, storage contract terms, measurement tolerance |
| 2 | Real insurance costs | Physical-loss premium at full value **and custodian liability-insurance premium, limit, exclusions** (Section 2.7), from licensed insurers |
| 3 | Licensing and legal costs | SFA classification opinion, licensing/registration fees, FTZ/tax analysis (Section 8.2) |
| 4 | Real investor demand | Approved participants and subscriptions actually received (max 200), not public-market demand |
| 5 | Trading volume and market quality | Actual volume, spread, depth, volatility, concentration against Section 12.5 assumptions |
| 6 | Liquidity and standby facility costs | Facility fees, collateral, provider creditworthiness (Sections 2.8, 6.5) |
| 7 | Redemption-obligor/backstop default probability | Assessed under Section 1.1 with data, confidence, verifier recorded |
| 8 | Full cost verification | Every Section 12.7 line replaced by a binding quote with payer/payee confirmed |
| 9 | Stress-test design applied | Section 2.9 shocks, correlations, haircuts, pass/fail, and reverse-stress breaking point run on Singapore figures |

**Independent stress testing** follows Section 2.9 in full: commissioned by the regulator, performed by a party independent of issuer, custodian, registry, and platform — never the issuer — covering custodian default, simultaneous disruption, valuation failure, redemption surge at 25% of supply, and facility-provider failure, combined as correlated scenarios. Where it shows the minimum, buffer, or facility inadequate, the regulator raises the add-on or facility and new issuance waits. **No guaranteed revenue:** until items 1–9 are evidenced from actual records, Section 12.8 is illustrative arithmetic, not a financial case.

---

## 13. Extended Protocols

### 13.1 Force majeure — extended version

This section extends Framework Section 8.1 (Framework, Section 7.4, Item 9). It is construed narrowly: force majeure excuses performance that is genuinely impossible or unlawful; it does not excuse performance that is merely more expensive, less profitable, or reputationally difficult.

**Triggering events (exhaustive).** (a) War or armed conflict directly affecting the asset, custodian, or registry location; (b) sanctions or other law that makes the specific obligation unlawful (Section 11.4 — lawful compliance only, no workaround); (c) natural disaster destroying or making inaccessible the asset or critical infrastructure; (d) epidemic/pandemic measures by competent authority preventing operation; (e) widespread infrastructure failure (power, telecommunications) beyond the operator's control lasting over 72 hours; (f) a legal/regulatory change rendering a material obligation impossible or unlawful. Market falls, liquidity shortage, counterparty default, cyber incidents within the operator's security duties, and foreseeable seasonal events are **not** force majeure.

**Notice and evidence.** The affected party notifies the regulator, counterparties, and holders **within 72 hours** of becoming aware, stating the event, obligations affected, expected duration, and mitigation underway, with evidence proportionate to the event (authority order, disaster declaration, provider outage report). Late notice does not create rights for the period before notice except where notice itself was impossible, proved by the party.

**Partial performance and mitigation.** Unaffected obligations continue. The affected party must mitigate: alternative premises/providers, successor arrangements (Sections 3.1, 4.1), manual procedures within Section 13.5, and license applications where sanctions law provides a lawful route. Suspension covers only the obligations actually prevented, for only as long as prevented.

**Suspension, hierarchy, aggregate cap.** Executive obligations actually prevented are suspended for up to **12 months**; no party is liable for delay/non-performance of those obligations during lawful suspension. Redemption suspension under this section counts toward the Section 6.3 hierarchy and is excepted from the 120-day aggregate cap **only while payment is genuinely impossible or unlawful**, reviewed by the regulator at least every 30 days with published reasons; when impossibility ends, the cap and normal timelines resume and queued redemptions are paid in order with Section 6.2 interest rules applying from resumption. After 12 months, parties may withdraw without penalty as the Implementation Agreement provides, with holder claims and asset protection surviving withdrawal.

**Rights during suspension; resumption.** Redemption rights remain legally in force and are executed under the continuity procedure to the extent law and asset safety permit (Framework, Section 8.2). On the event ending, parties notify each other within 72 hours, verify registry/custody integrity, and resume in phases beginning with registry integrity and redemption processing; a post-event report is published within 30 days.

### 13.2 Severability — extended version

This section extends Framework Section 9 (Framework, Section 7.4, Item 10).

1. **Effect of invalidity.** Should any provision of the Framework or this Companion be invalidated by a competent authority, the remaining provisions continue in full force.
2. **Replacement process.** Any party may propose a replacement provision. The implementing parties must, within 90 days and in good faith, agree a replacement that most closely achieves the original intent.
3. **Coordination.** The Foundation secretariat, where one exists, coordinates the proposal; the decision rests with the implementing parties and, for a change to the standard itself, with the Adopters' Council under Section 10.9 thresholds (fundamental-change procedure if the replacement touches a fundamental matter). No secretariat or single adopter may impose a replacement.
4. **Interim effect.** Until a replacement is agreed, the parties apply the remaining provisions and, where the invalidated provision is operationally necessary, the closest lawful equivalent under the law of the host jurisdiction.
5. **Holder protection and logging.** A replacement may not reduce holder rights in tokens already issued without holder consent or host-law authority with compensation; the invalidity, interim treatment, and replacement are recorded in the regulatory change log (Section 8.4) and transparency ledger, applying the Preface precedence rule (more holder-protective provision applies) in the interim. If the invalid provision is core to the asset's legal structure, new issuance suspends until replacement.

### 13.3 Emergency continuity protocol — extended version

This section extends Framework Section 8.2 (Framework, Section 7.4, Item 12). The graduated soft-failure handling that precedes an emergency is set out in Section 15; this section applies once the emergency is declared.

1. **Trading halt.** On activation of Investor Protection mode, new trading is suspended for a maximum of 72 hours. Public announcements are issued through official channels, stating the reason for the halt, its expected duration, and the status of redemption rights.
2. **Interim administration — the Interim Trustee.** The Interim Trustee is appointed as set out in Framework Section 8.2: the Interim Trustee is appointed by the national regulator, from a person or institution named in advance in the Implementation Agreement, or, if no such person is available, by the adopting governments in consultation with one another. The Trustee's role is a limited, temporary operational duty: it protects investor rights over a short window and does not transfer the price or liquidity risk of the tokenized assets to the host government. In full, the Interim Trustee is defined as follows (proposed terms for the Implementation Agreement; adopters may adapt them):
   - **Appointment:** the Trustee is appointed by the national regulator on declaration of Investor Protection mode, recorded in writing with the Trustee's name, the date of appointment, and the mandate below. If the appointed Trustee is a public authority, the appointment names the responsible office and accountable officer within that authority. The Trustee is never the host government merely because that government has the largest asset volume; appointment is by the national regulator under Framework Section 8.2.
   - **Mandate:** preserve the registry and its records; appoint a successor custodian where the custodian has failed; execute redemptions in the published queue order under Section 6.5, using the funding source and the liquidity backstop named in the issuance terms; and communicate with token holders and the regulator as set out in Section 15.4.
   - **Limits:** the Trustee may not authorize new issuance; may not transfer price or liquidity risk to the government; may not alter any holder's proportional claim on the underlying asset; and may not dispose of a tokenized asset except as the continuity procedure and applicable law require for the execution of redemptions.
   - **Funding:** the Trustee's costs are met first from the **emergency reserve** (5% fee share, Section 7.2), then from transaction fees during the emergency, capped at an amount stated in the appointment (proposed cap: the greater of the emergency-reserve balance and 1% of tokenized asset value, stated in currency) and accounted for in full. The compensation Fund is **not** a Trustee operating budget — it pays holder claims under Section 2.6 — and the Trustee may not draw on government funds beyond the stated cap. If the cap is exhausted, the regulator must raise it expressly, fund wind-down, or end the mandate; silent overspend is prohibited.
   - **Liability:** the Trustee acts in good faith within its mandate and is not liable for loss arising from acts performed in good faith under this protocol; liability is retained for wilful misconduct and gross negligence (see item 6 below).
   - **Expiry and maximum tenure:** the Trustee's mandate expires 90 days after appointment, renewable once by the national regulator for up to 90 further days; **maximum tenure 180 days** in total for one emergency. Renewal requires a written regulator decision stating reasons. On expiry the Trustee hands over to the successor arrangements the regulator designates (successor operator, wind-down administrator, or resumed normal operation).
   - **Trigger precision:** appointment follows a declared Investor Protection mode on a stated trigger — custodian/registry/platform failure, loss of redemption capability, or Section 13.5 recovery exceeding 7 business days — recorded in writing; soft failure alone (Section 15) does not trigger trusteeship.
   - **Successor failure:** if the named Trustee is unavailable, conflicted, or fails in office, the regulator appoints a replacement from the pre-named panel in the Implementation Agreement within 5 business days, with the same mandate, cap (less amounts already spent), and remaining tenure; records, log custody, and queue position transfer intact and are verified by the overseer/auditor. Failure of every panel member escalates to the adopting governments jointly, and trading/issuance remain halted meanwhile — absence of a trustee never authorizes the failed operator to resume.
   - **Public report:** on expiry or on the end of the emergency, whichever is earlier, the Trustee publishes a public report covering what it did, what it spent, the state of the registry and custody, redemptions executed, and any matters outstanding.
3. **Asset-value preservation.** During the emergency, each token continues to represent the same proportional claim on the underlying asset; no new tokens are issued and no holder's share is diluted. Redemption is executed at NAV under Section 6.1 using the latest non-stale valuation; if that valuation is stale or the emergency itself affects value, a single emergency appraisal by an independent appraiser appointed by the regulator is completed within the period the regulator sets, and redemption pricing waits for it within the Section 6.3 hierarchy. No new tokens are issued and no holder's share is diluted.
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

**Authentication and integrity.** The ledger is operated by the Foundation secretariat where one exists, otherwise by a registrar the adopting governments designate; the operator is named in the ledger itself. An adoption entry is accepted only on verification of the registrant: official government channel or instrument of adoption, signatory authority checked against a published source, and the adopted version's **SHA-256 hash** matching a canonical release (Section 10.9). Unverifiable or false adoption claims are refused or, if entered in error, corrected by appended correction entry (never silent deletion) with notice to the purported adopter; impersonation is reported to the affected government. **Update compulsion:** adopters must register adoption, version change, suspension, and withdrawal within 30 days as a term of their Implementation Agreements; the operator must publish entries and corrections within 10 business days of verification and may not delay an entry for reputational reasons. The ledger's own records are hash-chained or equivalently tamper-evident, backed up, and exportable in open format; if the operator fails, the Council/designating governments appoint a successor and the export is the continuity record.

### 13.5 Registry disruption — extended version (Framework, Section 13.2)

This section was introduced in Version 2.3 and completed in Version 2.4. It extends Framework Section 13.2 (registry infrastructure disruption) and replaces the former 7-day paper-trading rule. Under the former rule, a disruption lasting more than 24 hours activated a manual backup mode in which transactions were recorded temporarily on paper or through an offline system and trading continued. That rule is replaced in full by the rule below. The soft-failure operations in Section 15.3 mirror this section.

1. **First 24 hours.** From detection, before any threshold: the registry notifies the regulator **within 4 hours**, halts mint/burn and administrative changes, preserves logs and snapshots, and publishes a holder notice within 24 hours stating what is affected and that holdings records are preserved. Trading may continue only if the registry can prove record integrity; otherwise the platform halts trading in affected tokens. Redemption requests are received and timestamped into the offline log (item 3) from hour zero, so queue position never depends on when the protocol formally triggers. A disruption lasting more than **24 hours** triggers the full protocol below; the registry reports to the regulator immediately on triggering.
2. **Halt new trades and new issuance.** On triggering, new trades are halted and no new issuance takes place until resumption under item 6 below. The halt is announced through official channels and on each affected platform, stating the reason, the expected duration, and the status of redemption rights.
3. **Offline log only.** During the disruption, intake is recorded only in a sequentially numbered, dual-signed offline log. Each entry is numbered in sequence without gaps, signed by two authorized persons, and time-stamped. No other record of intake is kept, and no entry is made outside the log.
4. **No settlement, no transfer of title, no redemption payment until reconciliation.** Until the registry is reconciled under item 5 below, there is no settlement of trades, no transfer of title to any token or underlying asset, and no redemption payment. Redemption rights remain legally in force throughout (Framework, Sections 5 and 8.2), but their execution waits for reconciliation; the 10/45-day maximums (Section 6) run from reconciliation where the disruption prevented execution, and the delay and the revised dates are disclosed to holders.
5. **Independent verification before resumption.** Before trading resumes, the offline log is independently verified against the registry: an independent party appointed by the regulator checks every entry in the log against the registry record, confirms that no entry is missing, duplicated, or inconsistent, and reports in writing to the regulator. Resumption requires that verification and the regulator's confirmation that the registry, custody, and market functions are operating normally.
6. **Maximum recovery and handover.** The maximum recovery period is 7 business days from the onset of the disruption. If the registry is not restored and reconciled within 7 business days, the matter is handed over to the emergency protocol (Framework, Section 8.2; Section 13.3 of this Companion): the regulator declares Investor Protection mode and the Interim Trustee is appointed.
7. **T+2 suspended and disclosed.** The T+2 settlement ceiling (Framework, Section 3.2; Section 4.5) is suspended during the disruption. The suspension, its reason, and its expected duration are disclosed to token holders and the regulator at the outset and in each update under Section 15.4.
8. **Double-spending prevention.** No token, holding, or entitlement may be recorded, transferred, or paid twice. The sequential numbering and dual signing of the offline log, together with the independent verification against the registry before resumption (item 5), are the double-spending controls: an entry that is not in the log has no effect; an entry that appears twice is treated as a single entry and the duplicate is void; and no settlement, title transfer, or redemption payment is made on the basis of any record other than the verified registry after reconciliation.
9. **Cryptographic offline recovery protocol.** The offline log in item 3 is kept under the following cryptographic protocol, the operational implementation of the shared halt-and-offline-log protocol of Framework Section 13.2 (halt; offline log only; no settlement, title transfer, or redemption payment until reconciliation; independent verification; 7-day maximum recovery). It is stated once here; Sections 15.3 and 15.5 cross-reference this item:
    - **Unique transaction identifier.** Every entry carries a unique transaction identifier, assigned once at intake and never reused: registry code, date of intake, and sequence number (for example, `SG-REG-20261201-0007`). It is the entry's identity in verification, reconciliation, and Trustee action under item 11.
    - **Hash chain linking records.** Each entry records the **SHA-256** hash of the previous entry, forming a single hash chain; the first entry records the SHA-256 hash of the last verified registry state before the disruption. Any later insertion, deletion, or alteration breaks the chain and is detectable at verification, when the verifier recomputes it. Hash algorithm and encoding are stated in the operating rules before any disruption; changing them mid-incident invalidates the chain.
    - **Verifiable digital signature.** Each entry is signed by two authorized persons (item 3), each with a verifiable digital signature made with a key whose public counterpart is registered with the regulator before the disruption. An unverifiable signature, or an entry with only one signature, is invalid and has no effect.
    - **Auditable time and order; timestamp provider and clock disputes.** Each entry carries a timestamp from a stated trusted time source (RFC 3161 timestamp authority or regulator-recognized equivalent named in the operating rules; fallback: dual-signed local clock readings from two independent devices, recorded with their drift). Order is sequence order; timestamps evidence intake time, sequence decides priority. Clock disputes are resolved by the verifier against the timestamp authority record and sequence continuity; an entry whose timestamp is proved false is treated by its sequence position and the falsification is investigated as a compliance breach — holders do not lose queue position for operator clock failure.
    - **Signer failure or compromise.** If a signer's key is lost, unavailable, or suspected compromised, signing switches to the pre-registered alternate signers (at least four registered, any two to sign); entries signed with a compromised key after the compromise time are quarantined for individual verification, not automatically void, and re-signed by two uncompromised signers where the underlying intake is proved. Key compromise is reported to the regulator within 4 hours of suspicion.
    - **Multi-channel intake and batch equity.** Intake channels (platform, registry office, regulator-designated channel) feed one sequence; channels may not run parallel sequences. Entries are batched for processing in sequence order only; no channel, batch, or related party receives priority. Intake receipts showing identifier and sequence number are issued to the requester at intake by the channel used.
    - **Duplicate/hash-failure remedy and appeal.** A duplicate identifier is rejected and logged (below); the requester may appeal to the regulator within 10 business days with the intake receipt, and a proved genuine request wrongly rejected takes the queue position of its proved intake time. A hash-chain failure quarantines entries from the break point; the verifier reconstructs from the two log copies (item 10) and intake receipts, entries proved genuine are migrated in sequence order, unprovable entries are referred to the regulator with holder notice and appeal as above. Operator error in the log is never, without more, a holder's loss.
    - **Two-copy divergence.** The two log copies (item 10) are compared at least daily during the disruption; divergence halts further intake except redemption requests (which continue to be receipted), the copies are preserved unaltered, and the verifier determines the authoritative entries by hash chain, signatures, timestamps, and receipts. Neither copy-holder may "correct" a copy to match the other.
    - **Duplicate control.** Before acceptance, the intake officer checks the identifier against every identifier already in the log; a duplicate is rejected, and the rejection is logged with the identifier and time. At verification the verifier checks for duplicate identifiers and hashes; a duplicate is treated as a single entry and the duplicate is void (item 8).
    - **Independent recovery and reconciliation.** Recovery is performed by a party independent of the registry operator and of the parties that kept the log, appointed by the regulator. That party recomputes the hash chain, verifies every signature against the registered keys, checks every identifier for duplication, and reconciles every entry against the registry in sequence order. Only entries passing all four checks are migrated into the registry; a failing entry is set aside, logged with its identifier and reason, and referred to the regulator. Resumption requires that party's written report that the chain is intact, every signature verifies, no duplicate survives, and every surviving entry is reconciled, plus the regulator's confirmation that registry, custody, and market functions operate normally (item 5).
10. **Custody of the log.** The offline log, with its hash chain and signatures, is kept in at least two separate physical locations under two different authorized persons. It is preserved as an audit record after reconciliation, available to the regulator and the independent pilot evaluator (Framework, Section 2.7).
11. **What the Interim Trustee does if recovery exceeds 7 days — including overdue payments.** If the registry is not restored and reconciled within 7 business days, the matter passes to the emergency protocol (item 6; Framework, Section 8.2; Section 13.3) and the Interim Trustee is appointed. The Trustee must: (a) take custody of the offline log and its hash chain and preserve it; (b) commission the independent recovery and reconciliation in item 9, and authorize no settlement, title transfer, or redemption payment until reconciliation is complete and the regulator confirms resumption; (c) list every redemption that fell due during the disruption and remains unpaid — **overdue payments** — by unique transaction identifier and in published queue order (Section 6.5), with amount, original due date, and revised date; (d) pay those overdue payments first, in published queue order, from the funding source and backstop named in the issuance terms, once reconciliation is complete — before any new redemption request, with no new issuance until they are paid or the regulator directs otherwise; (e) where the funding source or backstop cannot pay, apply the payment-failure cure and escalation procedure (Section 6.5) and report immediately to the regulator — the failure is a stop condition (Framework, Section 2.6, item 7), and the Trustee must not pay from government funds or from the Damage Compensation Reserve Fund, which is not a redemption funding source (Section 2.6); and (f) publish the overdue-payments list, revised dates, and recovery state in the Trustee's public report (Section 13.3, item 2), and notify each affected holder individually. No penalty interest is payable unless the issuance terms so provide.

---

## 14. Education and Public Trust — Operations

This section gives the operational detail for the education and public trust layer (Framework, Section 3.4). The archive held no operational detail for this layer, so this section is developed from the Framework's own provisions: a mandatory investor education program, funded through transaction fees, with periodic transparency reporting.

### 14.1 Who delivers the program

- The program is delivered by each licensed platform to its own investors, as a condition of its license. The national regulator approves the curriculum and the delivery materials before the platform begins operating.
- Where a jurisdiction has an independent investor-education body (for example, a financial-literacy agency or a consumer-protection authority), the regulator may assign delivery to that body instead; the platform remains responsible for confirming that each investor has completed the program before the investor's first purchase.
- Delivery may be digital (online modules, in-platform guidance) or in person, in the language or languages of the host jurisdiction. Completion is recorded in the platform's records and is available to the regulator on request.
- No investor may complete a first purchase until the program is completed; completion is a precondition of trading, not a recommendation.

**Effectiveness, not attendance.** Completion means passing an assessment, not viewing materials: a regulator-approved test of the Section 14.2 content with a **pass mark of at least 80%**, including mandatory correct answers on redemption-at-NAV, no government guarantee, Fund caps, and illiquidity (a candidate who misses a mandatory question fails regardless of total score). Retakes are permitted after re-study, with different question sets; unlimited same-day retakes that reduce the test to guessing are prohibited (proposed: maximum 3 attempts per 7 days). Materials and assessment are provided in the host jurisdiction's official language(s) and in accessible formats (screen-reader compatible, large print on request, plain-language summary); assistance for disability or low literacy is provided without another person answering for the investor. **Refresher:** completion expires after **24 months**, on a fundamental change (Section 10.9), or before first purchase of a new asset class; refresher is a short assessed update, not full repetition. **Records:** completion, score band, language, and date are recorded per investor and available to the regulator; platforms report pass rates and common failure topics quarterly, and the regulator must revise content where failure patterns show misunderstanding — effectiveness is measured by comprehension outcomes and complaint patterns, not enrollment counts.
**Gifts, inheritance, corporate holders.** A recipient by gift or inheritance who has not completed education may hold and redeem, but may not purchase more until completion; the platform must offer the program promptly and may not force a sale for non-completion alone. For corporate/institutional holders, the natural persons who decide purchases complete the program (or evidence equivalent regulated status the regulator recognizes); the entity's attestation records who completed it.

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

- The program is funded by the **5% education share of every transaction fee** under the single waterfall (Section 7.2), ring-fenced for education and transparency reporting; the basic program is free to the investor. **Adequacy test:** in a small pilot 5% may be trivial (Singapore low case: SGD 500/yr, Section 12.5) and plainly insufficient for assessed, multilingual, accessible delivery; the pilot budget (Section 9.1) must therefore state delivery cost per investor and committed top-up funding (platform as license condition, government program, or contributors) so total education funding covers budgeted cost at low-case volume. An education duty funded only by a percentage that yields almost nothing is not funded.
- **Conflict management:** a platform delivering education about assets it sells has a conflict; content and assessment are regulator-approved and neutral (Section 14.2), delivery staff incentives must not depend on purchases by those they educate, completion data may not be used for marketing targeting, and the regulator audits materials and pass-rate patterns for steering. Independent delivery (Section 14.1) is preferred where available.
- Funding is ring-fenced for education and transparency reporting. It is not a payment for use of the Framework: no fee of any kind is payable to the author or to any company for use of this Framework; the Framework is free to use under CC BY 4.0 (Framework, Section 6).
- The Foundation's own education allocation (Section 10.5, 10% of its secretariat budget), where a Foundation exists, is separate: it funds education about the standard at the community level, not the investor-education program in any one jurisdiction.

### 14.4 Transparency reporting

- The regulator, or the body it designates, publishes a transparency report at least quarterly, covering: assets tokenized and their valuations; tokens issued, traded, and redeemed; transaction volumes and fees collected; the balance of, and any payouts from, the compensation fund (Section 2), including the annual public report on the Fund (Section 2.5) and the results of the annual stress test (Section 2.9); incidents, suspensions, and soft-failure events (Section 15) and their outcomes; and the education program's completion figures.
- Each licensed platform publishes the same figures for its own activity, in the same reporting periods, so that investors can compare platforms.
- Reports are published in the language or languages of the host jurisdiction and in a machine-readable form where the registry permits it. An annual independent review of the reports' accuracy is commissioned by the regulator.
- During the pilot, reporting follows the pilot's periodic reporting; the soft-failure test results form part of it (Framework, Section 13.3).

- Reports state figures **gross and net** where money is concerned (fees by waterfall share, government revenue net of stated costs, Fund balance by sub-fund), name every suspension/gate/halt day used against the Section 6.3 caps, publish concentration shares against caps, backstop/facility expiry dates, insurance expiry dates, and education pass rates. A report that omits an adverse figure within its scope is a compliance breach, not an editorial choice. Corrections are appended with reasons; prior figures are not silently restated.

### 14.5 Four-layer operational criteria

The four layers of Framework Section 3 must each satisfy the following criteria in operation. The education program (Sections 14.1–14.2) explains these criteria to investors, and the transparency reporting (Section 14.4) measures and publishes performance against them.

| Layer | Operational criteria |
|---|---|
| Asset layer (Framework, Section 3.1; Section 3) | A licensed primary custodian subject to Independent Custody Oversight; independent valuation at the required frequency, with a third appraiser on a discrepancy above 5%; valid physical-loss insurance at full asset value **and custodian liability insurance at the regulator-set limit, both continuous with expiry evidenced 30 days ahead (Sections 2.7, 3.1)**; full disclosure of legal status, liabilities, and ESG obligations before issuance; periodic financial and environmental audits. |
| Registry layer (Framework, Section 3.2; Section 4.1) | Supervision by the national authority; settlement within T+2 business days (suspended only during a disruption, under Section 13.5, and disclosed); audit reporting on the basis of ISO 27001 or equivalent; encrypted storage with a post-quantum upgrade path; dual confirmation for minting and burning; secure supervisory API for the regulator; the token-native minimum in Section 4.5. |
| Market layer (Framework, Section 3.3; Sections 4.2–4.3) | Trading only on licensed platforms; automated AML/KYC and tax at transaction; the ten-layer anti-fraud system in operation; a live supervisory dashboard for the regulator; an internal dispute-resolution mechanism on each platform, with complaints handled at the three levels set out in Framework Section 3.3; no government obligation to provide liquidity. |
| Education and public trust layer (Framework, Section 3.4; this section) | Mandatory investor education completed before first purchase; regulator-approved, neutral content, reviewed at least annually; funding from transaction fees, with the basic program free to investors; quarterly transparency reporting and an annual independent review; a published complaints channel, with disputes handled at the three levels set out in Framework Section 3.3. |

Failure of any layer to meet its criteria is a soft-failure trigger (Section 15.2) and is reported in the next transparency report.

### 14.6 Separation of powers in operations

Responsibilities are separated among the custodian, registrar, market, regulator, Adopters' Council, and Foundation secretariat (Framework, Section 1; Section 7.1). The following incompatibilities apply in operation; no single party may hold two roles listed as incompatible for the same asset or adoption:

- **Custody and appraisal:** a custodian may not appraise assets it custodies; appraisers must be independent of the custodian and of the issuer (Section 3.2).
- **Custody and registry record-keeping:** the custodian of an asset must not control the registry entries for that asset; minting and burning require dual confirmation by two authorized parties (Section 4.1).
- **Registry and market operation:** where the same licensed entity operates both the registry function and a trading platform, the two functions must be operationally separated — separate staff, separate accounts, and separate reporting lines — under an arrangement approved in writing by the regulator.
- **Platform operation and education content:** a platform that delivers the education program (Section 14.1) may use only regulator-approved content; education materials must not promote the platform's own products, and the regulator reviews the materials at least annually (Section 14.2).
- **Supervision and operation:** the national regulator supervises; it does not operate custody, registry, or market functions, and does not hold tokenized assets.
- **Standard-setting and operation:** the Adopters' Council decides amendments; the Foundation secretariat, where one exists, only administers. Neither operates custody, registry, or market functions, supervises adoptions, or holds tokenized assets (Section 10).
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
9. the fee waterfall (Section 7.2) and every fee the investor bears, with worked cost on a stated investment amount;
10. concentration caps, related-party holdings, and common-ownership disclosures (Sections 4.2, 7.1);
11. insurance: physical-loss and liability cover, limits, material exclusions, expiry dates;
12. governance and version: canonical version and hash, how amendments and fundamental changes are made (Section 10.9), and that contribution buys no vote;
13. tax treatment summary and withholding, with a statement that it is not tax advice;
14. wind-down and succession: what happens on custodian/operator failure, Interim Trustee, and asset wind-down distribution (Sections 2.6, 3.1, 13.3);
15. acknowledgment: the investor acknowledges receipt before first purchase, recorded by the platform; acknowledgment does not waive any right or complaint route.

---

## 15. Soft Failure — Operations

This section gives the operational detail for the soft failure protocol (Framework, Section 13). The archive held no operational detail for soft-failure handling, so this section is developed from the Framework's own provisions. A soft failure is a degradation that can be corrected while the system keeps operating; it is distinct from a hard failure, which activates the emergency continuity protocol (Section 13.3; Framework, Section 8.2). Throughout any soft failure, investors' redemption rights remain legally in force (Framework, Sections 5 and 8.2).

### 15.1 Scope and principles

Soft failure covers: loss of public trust (Framework, Section 13.1); technical disruption of the registry (Framework, Section 13.2); and operational degradation in any layer, where a layer fails its operational criteria (Section 14.5).

- **Degrade gracefully:** respond slowly and predictably, without a sudden shock to stakeholders (Framework, Section 13). Correct before escalating.
- **Communicate early and factually** (Section 15.4).
- **Never suspend redemption rights as a soft-failure measure:** suspension of redemptions is a regulator power under Section 6.3, not a soft-failure tool.

### 15.2 Triggers

| Trigger | Threshold / baseline (proposed pilot requirements) | Detection | Owner |
|---|---|---|---|
| Negative news or influential rumors | Verified false claim reaching holders **and** complaint volume >3× 30-day baseline, or redemption requests >2× baseline | Media/social monitoring; complaint surge | Response committee |
| Redemption surge | Requests >5% of outstanding in 7 days or >2× 90-day daily baseline for 3 consecutive days | Registry/platform monitoring | National regulator |
| Registry disruption | Unavailability >1 hour, any data discrepancy, or RPO/RTO breach (Framework, Section 3.5; Section 4.1) | Registry monitoring | Licensed registry → regulator |
| Custodian delay/failure short of default | Missed inspection/report, insurance evidence late, settlement of custody instruction >2 business days late | Custody reporting; audit | National regulator |
| Layer fails operational criteria (Section 14.5) | Any criterion unmet at reporting date | Transparency reporting; audit | National regulator |
| Fund below minimum / replenishment late | Balance < minimum on any day; replenishment incomplete at day 60 (warning) / day 90 (trigger) (Section 2.8) | Fund reporting | Administrator → regulator |
| Liquidity test / payment failure | Any failed test (Section 6.5) or payment 1 business day late outside lawful gate/suspension | Monitoring; obligor report | Obligor; regulator |
| Market disorder | Volatility halt, spread >5% for 3 days, or no trades for 10 business days in a token marketed as tradable | Platform surveillance | Platform → regulator |

Baselines are set in the pilot plan from the first quarter's data (before that, the absolute thresholds apply) and may be tightened, not loosened, without regulator approval. A trigger is a duty to classify and respond, not a finding of fault.

Any party that detects a trigger must report it to the national regulator within 24 hours. The regulator classifies the event and assigns a response level (Section 15.3).

### 15.3 Graduated response steps

- **Level 1 — Monitor:** the trigger is logged; the responsible party investigates and reports to the regulator within 5 business days; no public action unless the regulator requires it. Applies where the trigger is minor and no investor impact is detected.
- **Level 2 — Respond:** the three-member response committee (host government representative, Implementation Partner representative, communications specialist), chaired by an **independent chair** named in advance in the pilot plan — a person with no financial interest in the issuer, custodian, platform, or registry, who controls the record, evidence preservation, and public statements — convenes within 48 hours and issues a clarifying public statement through official channels within 72 hours (Framework, Section 13.1). Marketing and promotional activity may be paused for up to 30 days, without suspending trading or investors' redemption rights. Applies where public trust is affected or the trigger persists beyond Level 1.
- **Level 3 — Operate under the disruption protocol:** for registry disruption lasting more than 24 hours, the disruption protocol in Section 13.5 applies in full and replaces the former manual paper-trading mode: new trades are halted and no new issuance takes place; intake is recorded only in a sequentially numbered, dual-signed offline log; there is no settlement, no transfer of title, and no redemption payment until reconciliation; the offline log is independently verified against the registry before resumption under the cryptographic protocol in Section 13.5, item 9, stated once there and not restated here; the maximum recovery period is seven business days, after which the matter is handed over to the emergency protocol (Framework, Section 8.2; Section 13.3), with the Interim Trustee's duties on overdue payments set out in Section 13.5, item 11; T+2 is suspended during the disruption and disclosed; and double-spending is prevented by the sequential numbering, dual signing, hash chain, and independent verification (Section 13.5, items 8–9). Redemption rights remain legally in force throughout and are executed under the continuity procedure once reconciliation is complete. Applies where a technical or operational failure prevents normal operation.
- **Escalation:** an event moves from Level 1 to Level 2 if it is not resolved within 5 business days or if investor impact appears; from Level 2 to Level 3 if the registry or another core function cannot operate normally. De-escalation follows the recovery criteria (Section 15.5).

### 15.4 Communication duties

- The response committee (Level 2) or the regulator (Levels 1 and 3) is responsible for communication; no other party issues public statements about the event without the regulator's agreement.
- An initial notice is issued within 24 hours of a Level 2 declaration, through official channels and on each affected platform, stating: what happened; what it means for token holders; what is being done; and when the next update will follow.
- Updates follow at least every 72 hours while the event continues, and a closing notice is issued when the event is resolved. All notices are factual; they do not speculate about causes that have not been established.
- The event and its handling are recorded in the next quarterly transparency report (Section 14.4).

- **Simultaneous disclosure:** material information is disclosed to all holders and the public at the same time through official channels; no selective briefing of large holders, related parties, or media before holders. Related-party trading/redemption during an undisclosed soft-failure event is prohibited and investigated as market abuse (Section 4.3).
- **False-statement correction:** if an earlier official statement proves false or materially incomplete, a correction is published through the same channels within **24 hours** of discovery, identifying the original statement, the correction, and the cause; silent editing of published statements is prohibited, and the correction is included in the next transparency report.
- **Evidence preservation:** on Level 2 or above, the independent chair issues a preservation direction: registry/platform logs, communications, valuation and custody records, and decision notes are preserved unaltered, access-logged, and made available to the regulator and any independent investigation; destruction or alteration after direction is a serious compliance breach.
- **Independent investigation:** Level 3 events, any event involving suspected fraud or holder loss, and any event where the operator's own conduct is in question are investigated by a party independent of the operators (Section 2.9 independence criteria), reporting to the regulator, with a published summary. The response committee communicates; it does not investigate itself.

### 15.5 Recovery criteria

- **Trust-layer events:** the false claim has been corrected through official channels (with Section 15.4 correction rule applied to any official error); complaint volume at or below 1.5× baseline and redemption requests within the Section 15.2 baseline band for at least **10 consecutive business days**; spread back within its normal band; the independent chair declares the event closed with reasons published.
- **Technical events:** the registry is restored and its records reconciled with the offline log under the cryptographic protocol in Section 13.5, item 9; all offline-log entries have been independently verified against the registry and migrated; the regulator confirms normal operation. The maximum recovery period is seven business days (Framework, Section 13.2; Section 13.5); failure to recover within that period is a handover trigger (Section 15.6).
- **Operational events:** the layer again meets its operational criteria (Section 14.5) for **two consecutive reporting periods**, confirmed by the regulator; the Fund is restored to at least its minimum and the standby facility is in force; liquidity test re-passed where relevant. One good day does not close an operational event.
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

**Dynamic assets — inventory and receivables.** Company assets turn over; the sovereign layer's static-asset assumptions do not transfer automatically. Tokenizing inventory or receivables requires, in addition:

- **Turnover and eligibility:** only inventory/receivables meeting stated eligibility criteria (age, quality, debtor credit, concentration per debtor — proposed: no debtor above 10% of pool value) count toward NAV; ineligible or aged items are excluded by formula, not discretion. The pool is re-measured at least monthly (weekly for fast-turnover inventory), and issuance/redemption pricing uses the latest measurement under the stale-price rule (Section 3.2).
- **Collection and default:** who collects receivables, into which segregated account, with what set-off rights of debtors disclosed; default and dilution (returns, disputes, credit notes) are reserved against NAV by a stated percentage based on the company's history, trued up quarterly; a default spike beyond the reserve suspends issuance.
- **Double-pledge prevention:** the same inventory/receivable must not secure both tokens and bank finance. Before issuance and quarterly: search of pledge/receivables registers where they exist, negative-pledge undertaking from the company, overseer verification that tokenized inventory is marked/segregated or, for fungible stock, bulk-controlled under Section 3.1, and disclosure of all existing security. Discovery of a double pledge is a stop condition and a Section 2.6 claim event.
- **Set-off and commingling:** collection accounts are segregated from the company's operating accounts; the company's own creditors' set-off exposure is assessed by counsel and disclosed; token-holder claim ranking versus the company's lenders is stated in plain language (Section 8.1 — host-law result, not assertion).
- **Audit frequency:** independent audit of the pool at least quarterly in the first year, then as the regulator sets by reference to turnover and findings; unannounced stock counts for inventory.
- **What may and may not scale down:** amounts scale (fund minimum, buffer, fees by formula); protections do not. Custody oversight, independent valuation/measurement, disclosure, education, concentration cap, redemption specification, claims procedure, and market-abuse rules apply in full. A company layer that scales down holder protection because the issuer is small has the logic backwards: small issuers fail more often.
- **Micro-asset cross-reference:** company pools below the USD 500,000 threshold use Section 3.3 (sampling confidence bound, title verification, heterogeneity limit, error correction, holder standing); dynamic pools must meet both this section and Section 3.3 where both apply.

### 16.4 Reconciliation with pilot findings

This layer is informed by pilot-phase reporting: adopters must reconcile it with the actual findings of the pilot's final report and the independent evaluator's conclusions (Framework, Section 2.7) before operating it at scale. Where pilot findings contradict a provision of this layer, the pilot findings prevail until the layer is revised.
---

## Appendix: Version History

This history is bounded by what the archive and prior editions record; where an edition's content cannot be verified from those records, it is not reconstructed here. Versions are listed in order, without duplication. Version 2.4 is the version submitted to ESMA and the Bank of England on 1 December 2026; later versions do not alter that record.

- **Versions 1.19–1.22 (archive).** Operational appendices and reserved-clauses lists; Version 1.22 contained personal provisions (royalty, veto, logo licensing, staged identity disclosure) that were removed in Version 2.0 and have not been reintroduced in any later version.
- **Version 2.1 (24 November 2026).** Mirrored Framework v2.1 (custody-role rename, phased pilot, dispute-resolution distinction, redemption specification, data protection, disclosure outline, independent evaluation, regulatory change log); added per-jurisdiction references (Section 8.3), phase budget template (Section 9.1), emergency valuation and trustee liability text (Section 13.3), tail-risk model (Section 2.7), illustrative five-year projection (Section 12.8); Sections 5.5, 11.5, and 16 new.
- **Version 2.2 (24 November 2026).** Mirrored Framework v2.2 corrections (Phase A gate criteria, governance matrix, attribution, stated basis for the 0.5% ratio).
- **Version 2.3 (1 December 2026).** Risk-based Fund minimum (0.5% floor plus add-on) replacing the flat rate; EU deposit-guarantee analogy deleted; caps, 90-day replenishment, stress test, annual Fund reporting; no ultimate backstop; redemption timelines as conditional maximums with mandatory liquidity specification; halt-and-offline-log disruption rule; Interim Trustee defined; attestation identity model and token-native minimum added.
- **Version 2.4 (1 December 2026) — submitted version.** Risk scoring methodology and worked example (Section 1); Initial Capitalization Mechanism and independent stress test (Sections 2.9–2.10); governance voting/dispute rules and reconciled budget (Section 10); Singapore financial-validation list (Section 12.9); cryptographic offline-recovery protocol (Section 13.5).
- **Version 2.4.1 (4 December 2026, errata).** Custodian liability-insurance requirements, revenue qualification, Interim Trustee appointment clarification, official-name/attribution alignment, regulatory source-check updates, version history moved to this Appendix.
- **Version 2.5 (18 December 2026).** Substantive revision: Preface precedence rule, spelling convention, evidence grading, review-by date; full Detailed Risk Matrix with corrected liquidity residual (Section 1); risk add-on decision rule, segregated sub-funds, separated fund roles, complete claims procedure, assured replenishment, specified stress design, corrected capitalization arithmetic (Section 2); custodian succession/concentration/verification, complete valuation, micro-asset standard (Section 3); quantified registry requirements, market-integrity rules, attestation lifecycle, privacy/erasure, key-loss recovery (Section 4); holdout/squeeze-out, supply/NAV mechanics, complete NFT terms, conditional currency pass-through (Section 5); NAV redemption procedure, quantified anti-run gate, suspension hierarchy and aggregate cap, sized liquidity specification (Section 6); complete RACI and single fee-allocation waterfall with corrected government-revenue model (Section 7); legal regressions corrected, adaptation mapping with unsurveyed cells, Singapore FTZ analysis, primary citations (Section 8); single roadmap timeline and payer-assigned budget (Section 9); single governance model — Adopters' Council, secretariat-only Foundation, no pay-to-vote, quorum/amendment/canonical-version/fork/deadlock rules (Section 10); remote-custody enforcement conditions, qualified weak-institution/high-inflation guidance, lawful-compliance sanctions, dynamic company assets (Sections 11, 16); Singapore simulation rebuilt with defined asset claim, fictional institutions, sensitivity, full costs, discounted five-year projection, NAV redemption (Section 12); narrowed force majeure, severability, Interim Trustee limits, authenticated transparency ledger, completed offline protocol (Section 13); assessed education, funding adequacy, expanded disclosure (Section 14); quantified soft-failure triggers, independent chair/investigation, measurable recovery (Section 15). American spelling throughout except official names and quotations.

---

## Concluding Note

This Companion, Version 2.5, is published as an open, non-binding proposal together with the Framework, Version 2.5, and LEGAL-ALIGNMENT-ALGORITHM.md, under CC BY 4.0 with attribution as the sole condition of use and no personal privilege for the author. It has not been live-tested, is not law, and is not endorsed by any government, central bank, or regulator. It is offered to governments, regulators, companies, and the public to be tested, adapted, and improved; feedback and corrections are welcome through the proposal mechanism in Section 10.6. Regulatory references should be reviewed by 30 June 2027. Future development belongs to the adopters, under the single governance model in Section 10; the canonical version is the author's release identified by SHA-256 hash in the transparency ledger, and forks must rename.

End of Document — Operational Companion, Version 2.5, Public Release Edition, 18 December 2026

*RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan — Operational Companion, Version 2.5 · CC BY 4.0 · 18 December 2026*
