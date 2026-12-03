# RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan

**Version 2.4.1 — Public Release Edition (Errata)**
**Author role: Founder and Principal Architect — Amirhossein Gorbaniyan**
**Date: 4 December 2026**

**License:** This document is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). You are free to share and adapt this Framework, including for commercial purposes, provided you give appropriate credit to the author. To view a copy of this license, visit https://creativecommons.org/licenses/by/4.0/.

---

## Preface: Purpose and Status of This Document

This document sets out an open, non-binding framework addressed to governments, central banks, financial regulatory authorities, and any other interested party. Its purpose is to facilitate the implementation of a secure, transparent, and trustworthy framework for the tokenization of Real-World Assets ("RWA"), while requiring minimal changes to existing legislation **for the pilot** — that is, minimal legislative change for a controlled pilot conducted under existing securities law or within a regulatory sandbox, not for operational scale (see Sections 1, 10, and 11).

**Errata status.** Version 2.4.1 (4 December 2026) is a transparent correction release. It supersedes Version 2.4 for future use. Version 2.4 remains the version submitted to the European Securities and Markets Authority (ESMA) and the Bank of England on 1 December 2026; this edition does not alter that submitted record. The corrections in this edition are listed in the accompanying changelog. Detailed version history is in the Appendix.

This Framework is a public standard, free for anyone to use, reproduce, and adapt under the terms of the Creative Commons Attribution 4.0 International License (CC BY 4.0). No fee is payable, no approval is required, and no permission need be sought from the author for any use of this Framework. The sole condition of use is attribution to the official document name, "RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan" (see Section 6). Under CC BY 4.0, this attribution requirement applies to every reuse and derivative, and it is the mechanism by which the author's name remains attached to this Framework permanently, unless the author himself requests its removal from a particular version under Section 6.6. Section 6.6 states the conditions that protect the author's name against misuse of modified versions.

No royalty, no veto, no logo licensing, and no staged identity disclosure apply under this Framework, and none is reintroduced by this edition.

This Framework is published together with an Operational Companion, Version 2.4.1, which sets out the operational detail supporting implementation for the provisions listed in Section 7.4.

The regulatory survey in Section 10 was source-audited on 4 December 2026. Rows that could not be verified from an official source were corrected, downgraded, or removed. That audit is a source check, not independent legal verification, and local law must still be confirmed with licensed local counsel.

This Framework is a technical-legal proposal, not a law. It has never been tested in a live environment and is not endorsed by any government, central bank, or regulator. Its provisions are non-binding until they are incorporated, by reference or in substance, into a duly executed Implementation Agreement between the parties concerned. Adopting governments remain responsible for aligning the Framework with their own legislation, with the support of licensed local counsel (see Section 7.2).

**Clarification on Binding Language:** certain provisions of this document are drafted using mandatory language (e.g., "shall," "is required to") to reflect the terms the parties intend to adopt. Notwithstanding such language, no provision of this document creates a legally enforceable obligation on any party unless and until it is incorporated into a duly executed Implementation Agreement. Prior to the execution of an Implementation Agreement, this document represents the author's proposed terms only.

---

## Key Definitions

- **Foundation:** an independent, non-profit legal entity that adopting governments may, at their discretion, establish in the future to steward the Framework as a community-governed standard (see Section 7.3). Its precise legal form (e.g., foundation, trust, or non-profit company) would be determined at the time of establishment, based on independent legal advice in the chosen jurisdiction.
- **Neutral Jurisdiction:** a jurisdiction for the Foundation's establishment that is not the domicile of the author and is not exclusively tied to any single adopting government, selected to preserve the Foundation's political and administrative independence.
- **Implementation Partner:** a licensed professional entity (such as a law firm) engaged by an adopting government to support the legal, regulatory, or technical execution of this Framework, under a separate written agreement.
- **Implementation Agreement:** a separate written agreement between an adopting government and the relevant parties giving effect to this Framework within that government's jurisdiction.
- **Pilot Participants:** only the identified and approved companies and parties taking part within the scope of a pilot. Wherever this document uses the term "investors" in connection with a pilot, it refers to Pilot Participants, not to the general public.
- **Controlled Secondary Transactions:** limited buying and selling between independent, approved parties; not a market with public access.
- **Future Operational Phase:** a separate phase that may follow a successful pilot, decided by the adopting government only after the pilot results have been assessed and a legal review completed.
- **Successful Adoption:** in a given country, the completion of at least 12 months of activity without mandatory suspension (except in cases of force majeure under Section 8.1), together with the completion of at least one full, successful redemption cycle (pursuant to Section 5), the meeting of the pilot success criteria (Section 2.5), and confirmation by the independent pilot evaluator (Section 2.7) that the pilot's final report fairly presents its results, in that country.
- **Redemption Obligor:** the party named in the issuance terms as obliged to pay on redemption (see Section 5).
- **Liquidity Backstop:** the party or facility named in the issuance terms as the designated source of redemption funding of last resort within the pilot's own arrangements (see Section 5.1). The Liquidity Backstop is never the government.
- **Co-Ownership Deed:** the per-asset deed required by Section 4.1 for any residential or fractional asset, confirmed by local counsel before issuance.

---

## Table of Contents

1. Executive Summary
2. Recommended Pilot Scope, Boundaries and Risk Containment
3. Four-Layer Architecture
4. Token Legal Model
5. Redemption Mechanism
6. Attribution and License
7. Governance
8. Force Majeure and Emergency Continuity Protocol
9. Severability
10. Institutional Adoptability and Global Alignment
11. Benefits of Adoption for Governments
12. Implementation Simulation — Singapore (Proof of Concept)
13. Soft Failure Protocol
- Appendix: Version History
- Concluding Note

---

## 1. Executive Summary

This Framework is a neutral, non-political, sovereignty-centered standard for the tokenization of real-world assets (real estate, gold, commodities, industrial equipment, and the like), designed around four core objectives:

1. Preserving legal security and investor protection
2. Minimizing changes to national legislation **for the pilot**, conducted under existing securities law or within a regulatory sandbox (see Section 10)
3. Enabling governments to derive activity-based revenue, where national law provides for it, without assuming price or liquidity risk
4. Enabling extensibility and alignment with international standards

### Key Features

- The government assumes no price or liquidity risk. This Framework does not claim to eliminate risk altogether; rather, it minimizes and distributes remaining operational and regulatory risks through defined mechanisms (Section 8). The government does not fund redemptions (Section 5.1) and does not guarantee the Damage Compensation Reserve Fund (Section 3.1).
- Government revenue, where national law provides for it, may be derived from issuance fees, transaction fees, digital taxes, and compliance fines (see Operational Companion, Section 7.2). The amount depends on activity volume, fee rates, and national law; no particular amount or sustainability of revenue is guaranteed.
- Responsibilities are separated among the custodian, registrar, market, regulator, and any future community governance body.
- The Framework is free to use under CC BY 4.0: no license fee, no royalty, and no approval is required for adoption.
- Local currency: each country conducts transactions in its own official currency.
- Two token types: Fungible and Non-Fungible.
- Emergency Continuity Protocol: even under a worst-case scenario, investor rights remain legally preserved and market continuity is pursued through the defined continuity procedures (subject to applicable law and asset safety).
- **Scope of the "minimal legislative change" claim:** the claim in objective 2 above applies to the pilot only. A pilot can, in most jurisdictions surveyed, proceed by classifying each token under the securities law already in force, or within a sandbox. Operational scale requires each gating item in Section 10.2 (token property rights, stablecoin issuance, and DLT market infrastructure at scale) to be resolved under host law; where a permanent statutory route already exists, that item is not gating in that jurisdiction. Nothing here claims that a full-scale tokenized market can operate without new legislation.

---

## 2. Recommended Pilot Scope, Boundaries and Risk Containment

### 2.1 Purpose and Recommended Scope

This Framework is designed to be introduced through a controlled, limited-scale pilot that tests the legal, technical, operational, and commercial mechanisms of Real-World Asset (RWA) tokenization. A limited pilot is the recommended deployment path; it is a recommendation for adopters, not a restriction on the distribution of this document, which is public.

The initial pilot is intended to use one asset of limited, controlled scale as its primary test case (example: a 500-tonne aluminum warehouse), together with a small number of participating companies. Its purpose is to evaluate asset verification, token issuance, the legal rights associated with tokens, controlled transfers, Controlled Secondary Transactions, settlement, and redemption. This single-asset stage is Phase A of the pilot (see Section 12); a second stage, Phase B, adds two to three independent assets under controlled conditions, gated on Phase A success against the Phase A gate criteria in Section 2.5 and separate regulator approval.

### 2.2 Limited Participation in the Pilot

The initial pilot is not intended to constitute a public offering or a public-market launch. Participation is intended to remain limited to Pilot Participants under the applicable legal and regulatory arrangements.

No broad public solicitation, unrestricted public distribution, or mass-market investor onboarding is contemplated as part of this initial testing phase. This limitation applies to the pilot deployment only; the Framework document itself is public and freely available.

The legal classification of the proposed transactions, and any applicable authorization, registration, exemption, or other requirements, must be assessed and confirmed in the host jurisdiction before the relevant activities begin. The pilot's limited scale does not, by itself, establish an exemption from applicable law.

### 2.3 Risk Containment and Controlled Testing

The pilot is deliberately limited in scope so that technical, legal, operational, or commercial failures can be identified before any broader deployment is considered. Asset volume, participant group, transaction activity, and operational exposure should be restricted to levels agreed by the pilot parties and permitted by applicable law.

The pilot is an evidence-gathering and validation exercise. It is not, by itself, evidence that the Framework is ready for public distribution, large-scale deployment, or adoption across multiple jurisdictions.

### 2.4 Expansion Requires a Separate Decision

Any expansion beyond the initial pilot — including additional asset classes, a larger participant group, public distribution, or deployment in another jurisdiction — requires a separate assessment of the pilot results, legal requirements, operational readiness, and risk controls.

No such expansion should be presumed or automatically authorized by the successful completion of the initial pilot.

Phase B of the pilot (Section 12) is not an expansion under this section: it is a gated stage of the pilot itself, requiring Phase A success against the Phase A gate criteria in Section 2.5 and separate regulator approval.

### 2.5 Pilot Success Criteria

The pilot is assessed against the following eight measurable criteria. A criterion is met only when its threshold is satisfied and its measurement method has been applied and recorded in the pilot's periodic reporting. The independent evaluator (Section 2.7) confirms the assessment in the final report.

| # | Criterion | Threshold | Measurement method |
|---|-----------|-----------|--------------------|
| 1 | Asset verification | 100% of pilot assets independently verified | Independent appraiser and custody verification records for each asset, checked at each reporting point |
| 2 | Legal recognition | Token legal rights confirmed under host law for each asset | Written legal assessment on file confirming the token's legal status and the applicable rights model (Section 4.4) |
| 3 | Registry accuracy | 100% — no unresolved discrepancy between the registry record and the tokenized assets | Reconciliation of the registry against custody records and issuance terms at each reporting point; every discrepancy logged and resolved before the next reporting point |
| 4 | Settlement | All trades settled within T+2 business days | Registry settlement records reviewed at each reporting point; any trade exceeding T+2 business days logged with its cause |
| 5 | Redemption | At least one full, successful redemption cycle completed within the timelines in Section 5 | Completion of a redemption from request to payment within 10 business days for FTs and 45 days for NFTs, recorded in the pilot's reporting |
| 6 | Custody | No unresolved custody discrepancy | Custody records reconciled against the registry at each reporting point; every discrepancy logged and resolved before the next reporting point |
| 7 | Compliance | All required legal controls completed | Compliance checklist (AML/KYC, licensing, disclosure) signed off by the responsible licensed parties and confirmed by the regulator |
| 8 | Incident management | 100% of incidents logged; every incident resolved or under a documented response | Incident log reviewed at each reporting point; open incidents carried with an assigned owner and response deadline |

**The criteria apply at two gates, which are distinct:**

- **Phase A gate (entry to Phase B):** all eight criteria apply in full, **except** Redemption (criterion 5), which applies in its Phase A form: at least one **test redemption** completed within the timelines in Section 5. A test redemption is a redemption of a limited, pre-agreed amount, executed through the full procedure — request, verification, funding, payment, and token burn — to prove that the funding source in Section 5.1 works.
- **Pilot-completion gate (end of Phase B):** all eight criteria apply in full, **including** criterion 5 in its full form: at least one **full redemption cycle** completed within the timelines in Section 5 (see Section 12).

A criterion that is met only in test form at the Phase A gate is not treated as met in full until the pilot-completion gate.

### 2.6 Pilot Stop Conditions

The pilot is halted, suspended, or terminated if any of the following occurs:

1. Title defect: ownership or legal rights of the asset cannot be proven, or an undisclosed encumbrance or ownership claim on the asset is discovered.
2. Loss of essential insurance: the insurance coverage required by Section 3.1 lapses or is withdrawn and is not replaced.
3. Registry integrity failure: an unresolved mismatch between the physical asset and the registry record, or registry disruption that cannot be restored within the seven-business-day recovery period in Section 13.2.
4. Compliance failure: a serious breach of AML/KYC controls, or material fraud affecting the pilot's assets, registry, or participants.
5. Custodian failure with no successor: the primary custodian defaults or becomes unable to perform, and no successor custodian is appointed under the succession procedure in Section 3.1.
6. Security incident: a security incident affecting the ownership or transfer of tokens.
7. Loss of redemption capability: the pilot can no longer execute redemptions in accordance with Section 5. This includes failure of the funding source specified under Section 5.1: if the funding source cannot pay, the redemption timeline does not create a payment guarantee, and the failure is a stop condition under this item.
8. Legal or regulatory change: a change in law or regulation renders continued operation of the pilot unlawful in the host jurisdiction.
9. Persistent failure against the success criteria: the pilot persistently fails to meet the criteria in Section 2.5, as recorded in the pilot's periodic reporting.
10. Regulator order: the national regulator orders the pilot to halt, suspend, or terminate.

Three responses are distinguished, in escalating order: (a) Halt new trading: new trades are suspended while redemption rights, reporting, and other operations continue. (b) Suspend pilot operations: operations are suspended pending correction, with participants' rights preserved. (c) Terminate the pilot: the pilot is closed under an exit plan — redemption of all outstanding tokens, return of escrow balances, and final reporting.

The escalation logic is: degrade (the soft-failure responses in Section 13) → suspend → terminate, consistent with the Emergency Continuity Protocol in Section 8.2. The national regulator decides which response applies, acting within its statutory powers; termination under (c) requires an approved exit plan before it takes effect.

### 2.7 Independent Pilot Evaluation

The pilot's final report must be reviewed by an independent evaluator appointed by the national regulator, not by the pilot's implementer. The evaluator assesses whether the final report fairly presents the pilot's results against the criteria in Section 2.5. Successful Adoption (see Key Definitions) requires the evaluator's confirmation. The evaluator's appointment, scope, and independence from the implementer and participants are set out in the Implementation Agreement.

---

## 3. Four-Layer Architecture

### 3.1 Off-Chain Asset Layer

- Assets are held by a licensed primary custodian (the direct physical custodian of the asset), subject to Independent Custody Oversight — independent verification and oversight of the primary custodian's actions, performed by a party independent of the primary custodian; the precise division of responsibilities is set out in each pilot's custody agreement.
- Custodian succession: if the primary custodian becomes insolvent, loses its licence, or is otherwise unable to perform, the national regulator appoints a successor custodian; the outgoing custodian transfers custody in an orderly manner under the regulator's supervision, and the Independent Custody Oversight verifies the transfer and the condition of the asset. The succession procedure is set out in each pilot's custody agreement (see Operational Companion, Section 3.1).
- Independent valuation: for assets exceeding USD 10 million, at least two independent appraisers are required. A discrepancy exceeding 5% triggers a third appraiser, with the final value set as the weighted average of the two closest appraisals.
- Full disclosure of legal status, liabilities, and environmental obligations.
- **Damage Compensation Reserve Fund (pilot-specific): risk-based minimum.** The parties are required to open an escrow account, held with a third party and supervised by the regulatory authority, to compensate for losses arising from custodian default or operational disruption — not ordinary market price fluctuations, nor the physical loss of the asset, both of which are addressed separately below. The fund is governed by the following rules:
  - **The 0.5% flat rate is retired as the sole rule.** Version 2.2 set the pilot escrow at 0.5% of the value of the tokenized assets. That figure is retained only as a **pilot floor**: the fund must hold at least 0.5% of the value of the tokenized assets at all times. It is not, by itself, a sufficient reserve for every asset.
  - **Risk-based add-on — standard PROPOSED formula.** On top of the 0.5% floor, the regulator sets a **risk add-on** for each pilot, in writing, before issuance: Required reserve = Floor + Custodian-Concentration Add-on + Correlated-Loss Add-on, where **Floor** = 0.5% × asset value; **Custodian-Concentration Add-on** = C × the value held by the largest single custodian, C a coefficient set by the regulator, highest where one custodian holds 100% of a pilot asset's value (Phase A); **Correlated-Loss Add-on** = S × asset value, S a simultaneous-events coefficient set by the regulator, covering losses from two or more events together (custodian default with valuation failure; disruption with a redemption surge), sized from the annual stress-test scenarios. This methodology is **PROPOSED**, not a rule of law and not an empirical finding. C and S are proposed pilot parameters, not derived from loss data: none exists in the public record for pilots of this kind. The regulator sets them in writing before issuance.
    - **Worked example — Singapore pilot asset.** On the Section 12 asset (SGD 2,000,000, ~USD 1.5m), with illustrative proposed parameters only: Floor = SGD 10,000 (~USD 7,500); Concentration Add-on at illustrative C = 1.0% on one custodian holding 100% = SGD 20,000; Correlated-Loss Add-on at illustrative S = 0.5% = SGD 10,000; **required reserve (illustrative) = SGD 40,000 (2.0% of asset value)**. C = 1.0% and S = 0.5% are illustrative only — not law, not a recommendation, not a benchmark. The regulator sets the actual C and S in writing. The floor alone — USD 7,500 on a USD 1.5 million asset — is trivial against one custodian default, disruption, or valuation error. Even the illustrative SGD 40,000 reserve would not cover a total loss of the SGD 2,000,000 asset: the Fund is first-loss operational compensation capped at its balance, not a guarantee of principal, and any uncompensated loss is borne under the priority rules in Section 4.4 with no government backstop.
  - **Risk-add-on inputs.** The regulator sets C and S on: (i) asset class and valuation uncertainty; (ii) custodian concentration; (iii) valuation uncertainty, including appraisal spread; (iv) operational history of custodian, platform, and registry. It states the resulting total — floor plus add-on — and its reasons, in writing, before issuance. The figure is set per pilot.
  - **The EU Deposit Guarantee Directive analogy is deleted.** Version 2.2 justified the 0.5% figure by reference to Directive 2014/49/EU (the EU Deposit Guarantee Schemes Directive), Article 10. That analogy is withdrawn: it is not comparable. Bank deposits are standardised monetary claims against a bank, held in a diversified, supervised banking system; a tokenized real-world asset is a claim linked to a specific physical asset, exposed to custody risk, valuation risk, and legal risk that have no counterpart in a deposit guarantee scheme. The Directive is not cited as a benchmark or justification for any figure in this Framework, and it does not govern this Framework.
  - **Per-claim cap and aggregate cap.** Each pilot's fund rules must state, before issuance: a per-claim cap (the maximum payable on any single claim) and an aggregate cap (the maximum payable in total for the pilot). Claims are paid only up to the loss actually suffered and only up to the balance available in the fund.
  - **Replenishment.** If the fund is drawn upon, it must be replenished to its required level within **90 days** of the draw. This 90-day period is a **proposed pilot requirement set by the national regulator** in the pilot's fund rules, not a rule of law; the regulator states it in writing before issuance and may set a shorter period.
  - **Annual stress test.** The fund is stress-tested at least annually against the loss scenarios for the asset classes in operation, and the results are reported to the national regulator.
  - **Annual public reporting.** The balance of the fund, the claims paid, and the stress-test outcome are reported publicly at least annually.
  - **Ultimate backstop: none.** The fund is capped at its balance. The government does not guarantee the fund, and no emergency national injection or international insurance is promised by this Framework. Physical loss is covered by the custodian's insurance at full asset value (see below), not by the fund. Custodian default beyond the fund's balance is a loss borne under the insolvency and priority rules in Section 4.4, not by any public guarantee.
  - This ratio is subject to revision during the operational phase, based on the risk assessment of each asset and the determination of the national regulator.
- **Physical Asset Insurance:** the custodian is required, separately and independently from the Damage Compensation Reserve Fund above, to obtain adequate and valid insurance coverage (against fire, natural disaster, and other risks of physical loss) for the tokenized asset, from a licensed insurance provider. The coverage is at **full asset value**. The cost of this insurance is funded from operational fees, not from the reserve fund described above.
- **Custodian liability insurance:** separately from physical-loss insurance and from the Damage Compensation Reserve Fund, the custodian is required to maintain professional-indemnity, fidelity/crime, and, where available on commercially reasonable terms, cyber insurance with a licensed insurer. The national regulator sets the minimum limit in writing before issuance by reference to custodied value and operational risk. Material exclusions, deductibles, aggregate limits, and claims-made conditions must be disclosed to the regulator and summarised for token holders before issuance; the insurance certificate and continued cover must be verified at least annually and on any material change. This insurance does not substitute for asset segregation, bankruptcy-remoteness, Independent Custody Oversight, or the Fund, and no policy limit may be presented as a guarantee of principal.

### 3.2 Sovereign Registry Layer

- Supervised by the national authority.
- Free choice of technology (permissioned DLT, blockchain, or a traditional system).
- Maximum settlement time of T+2 business days. T+2 is a ceiling, not a promise of speed: near-instant settlement applies only where the host regime permits it.
- Secure API for regulatory access.

### 3.3 Regulated Market Layer

- Trading permitted only on licensed platforms.
- Automated enforcement of AML/KYC and applicable taxes.
- Dispute resolution: the exchange and the custodian are required to maintain an internal dispute-resolution mechanism. Complaints are handled at three levels: (1) regulatory complaint handling — complaints about a licensed party are handled by the national regulator under its own procedures, within its statutory powers; (2) alternative dispute resolution — disputes between participants are resolved by the mechanism specified in the Implementation Agreement; (3) judicial or arbitral resolution — disputes over property or contractual rights are decided by the courts or arbitral tribunal specified under Section 9.1. The national regulator is not the final forum for all disputes.
- The government bears no obligation to provide liquidity.
- **Identity and AML/KYC — verifiable-attestation model.** Identity data is held **only** by the licensed KYC provider that collected it. The platform and the registry receive only a **verifiable attestation** — stating eligibility, jurisdiction, and any applicable limits — and no raw identity data. No raw identity data is included in transaction data. The regulator obtains identity data only through lawful process under host law. This Framework does **not** claim zero-knowledge proofs or any other privacy-enhancing cryptography unless actually implemented and independently verified in the pilot concerned; any stronger claim must be evidenced, not asserted.

### 3.4 Education and Public Trust Layer

- Mandatory investor education program.
- Funded through transaction fees.
- Periodic transparency reporting.

**Pilot Disclosure Statement:** before an investor's first purchase, the platform must provide a Pilot Disclosure Statement covering, at minimum: the risks of the pilot; the investor's rights; the limits of redemption (Section 5 and Section 5.1); the costs and fees; and the exit conditions (including the stop conditions in Section 2.6). The investor must acknowledge receipt of the statement before the first purchase. A contents outline is set out in the Operational Companion, Section 14.7.

### 3.5 Data Protection and Cybersecurity

The registry, the platform, and the national regulator must each meet the following minimum requirements for the data and systems under their control:

- Role-based access control (RBAC): access granted only to named roles, limited to the functions each role requires.
- Immutable event logging: all material registry and platform events (issuance, transfer, redemption, access, administrative changes) recorded in a log that cannot be altered or deleted.
- Key management: cryptographic keys generated, stored, backed up, and rotated under documented procedures, with access limited to authorized personnel.
- Backup and recovery: registry and platform data backed up regularly and restorable within the recovery period in Section 13.2.
- Separation of identity data from transaction data: personal identity data collected for AML/KYC stored separately from transaction data, accessible only to personnel who require it, through the verifiable-attestation model in Section 3.3 (identity data held only by the licensed KYC provider; the platform and registry hold only attestations).
- Security incident reporting: any security incident affecting the registry or the platform reported to the national regulator without undue delay, with the measures taken in response.
- Independent security review before go-live: before the pilot begins trading, the registry and platform systems undergo an independent security review; findings are reported to the national regulator.

The licensed registry is responsible for the registry's controls, the licensed platform for its own systems and for the identity data it holds; the national regulator receives incident reports and the pre-go-live security review, and may require remediation before trading begins. This section sets minimum requirements only; it does not prescribe cryptographic algorithms or a full technical architecture. Operational detail is set out in the Operational Companion, Section 4.1.

### 3.5.1 Pre-Go-Live Cybersecurity Checklist (regulator-verified)

Before the pilot begins trading, the national regulator verifies each item below for the registry and for the platform, and records the result in writing. Trading does not begin until every item is verified or a written remediation plan with a deadline is accepted. The checklist is a proposed procedure, not a standard.

| # | Control | What the regulator verifies |
|---|---|---|
| 1 | **Key management** | Documented procedures for key generation, storage, backup, rotation, and recovery; no single person can generate, export, or destroy a registry signing key. |
| 2 | **Access control** | Role-based access with least privilege; administrative access separated from operational access; no dormant accounts or shared credentials. |
| 3 | **Immutable event logging** | All material events in a log that cannot be altered or deleted; retention period stated in writing. |
| 4 | **Incident response** | Written plan naming the response owner, notification route, and maximum notification time; one tabletop exercise before go-live. |
| 5 | **Audit and independent review** | Independent security review completed before go-live, findings reported, critical findings remediated; audit reporting on ISO 27001 or equivalent; periodic re-review scheduled. |
| 6 | **Backup and recovery** | Regular backups; a restore tested and completable within the Section 13.2 recovery period. |
| 7 | **Third-party risk** | Every third party with system access or holding data named in writing; contracts state security and notification duties and the operator's audit right; only the licensed KYC provider holds raw identity data. |
| 8 | **Data separation** | Identity data stored separately from transaction data, accessible only to personnel who require it (Section 3.3); no raw identity data in transaction data, the event log, or the supervisory API. |
| 9 | **Dual confirmation; encrypted storage** | Minting and burning each require confirmation by two authorized parties; records stored encrypted, with a documented post-quantum upgrade path (Operational Companion, Section 4.1). |

No item prescribes a product, algorithm, or vendor. A stronger control must be evidenced by the independent security review, not asserted. Any other standard must be named in writing by the regulator as a proposed requirement, with the reason.

### 3.6 Token-Native Minimum

Where this Framework's tokenization is implemented on a token-native system, the registry must provide, as a minimum:

1. **The registry as authoritative record:** the registry is the single authoritative record of who holds which tokens, and of the rights attached to them; no parallel record kept by a platform or custodian overrides it.
2. **Fractional transfer:** tokens representing a fraction of an asset can be transferred in that fraction, without requiring the whole asset to change hands.
3. **Programmable transfer restrictions enforced at the registry:** transfer restrictions (for example, eligibility, jurisdiction, or holding limits) are enforced by the registry itself at the point of transfer, not merely by platform policy after the event.
4. **Immutable audit log:** every issuance, transfer, redemption, and administrative change is recorded in an audit log that cannot be altered or deleted.
5. **Supervisory API:** the national regulator has live access to registry data through a secure supervisory API.

**Honest statement of distinct value.** Where a traditional centralised system is used instead of a token-native one, the distinct value of tokenization under this Framework, as compared with classic securitisation, is **fractional ownership, auditability, and registry discipline** — the ability to hold and transfer small fractions of a specific asset, with a complete, immutable audit trail and a single authoritative registry. It is **not** settlement speed: T+2 is a ceiling in either case, and near-instant settlement is available only where the host regime permits it. No claim is made that tokenization on a traditional system settles faster than classic securitisation.

---

## 4. Token Legal Model

### 4.1 Fungible Token (FT)

| Feature | Description |
|---|---|
| Suitability | Standardized, transferable, and divisible assets |
| Example | Gold, warehoused commodities, divisible real estate |
| Gradual purchase | Permitted (e.g., 1,000 tokens = 100% ownership of an asset) |
| Redemption | Cash or physical delivery (optional) |
| Currency | The official currency of the issuing country |

**"Gradual Ownership" Model:** once an investor reaches 100% token ownership, they may obtain formal title to the asset or sell their tokens. Note — Legal Mechanism: the transfer of formal title upon reaching 100% of the tokens is a design intent, not an automatic effect of holding tokens; it requires a legal mechanism recognized under the law of the host jurisdiction (for example, a contractual or trust-based entitlement, registration, or delivery against a warehouse receipt, depending on the asset type), to be defined and confirmed with local counsel before the relevant activities begin.

**Note — Fixed Token Supply:** the total number of tokens issued for a given asset is set at issuance and remains fixed thereafter; it does not vary with price fluctuations, including inflation. Under inflationary conditions, the value of each token — not its quantity — rises in line with the updated valuation of the underlying asset, and an investor who purchased tokens prior to a price increase benefits from that appreciation. The issuer is not permitted to increase the token count for a given asset in order to "hold constant" the nominal price per token, as doing so would unfairly dilute the ownership share of existing holders (dilution). The sole permitted exception is a Token Split applied equally to all existing holders (analogous to a stock split), under which no holder's proportional ownership changes. The issuance of additional tokens for sale to new investors, beyond 100% of the value of the underlying asset, is prohibited under all circumstances; any new asset (such as an additional unit from the same producer) must be tokenized independently, as an entirely separate and distinct token pool.

**Co-Ownership Deed (mandatory for residential and fractional assets).** For any residential asset, and for any asset tokenized on a fractional basis, a per-asset **Co-Ownership Deed** must be executed and confirmed by local counsel **before issuance**. The deed must cover, at minimum: (a) maintenance and service charges, and who bears them; (b) tax on each transfer of tokens; (c) use and occupation rights, including who may occupy the asset and on what terms; (d) holder death and inheritance, including how tokens pass on death; (e) holder bankruptcy and intermediary bankruptcy, including the treatment of the holder's tokens; (f) co-owner disputes, including the forum and procedure for resolving them; and (g) exit, including how a holder sells or redeems out of the co-ownership. No residential or fractional asset may be issued without a Co-Ownership Deed on file.

**Limits, stated honestly.** Gradual ownership of housing does not remove the practical difficulties of shared ownership: maintenance and service charges continue to fall due, tax arises on each transfer, occupation rights must be agreed among co-owners, and a holder's death, bankruptcy, or dispute with co-owners can delay or complicate exit. The Co-Ownership Deed addresses these matters in writing; it does not eliminate them.

**Housing gradual ownership — phasing.** Gradual ownership of housing is restricted to **Phase B and the operational phase only**. It is **not** permitted in Phase A. Phase A tests the mechanism on a non-residential asset (see Section 12); housing is introduced only after Phase A has succeeded against the Phase A gate criteria in Section 2.5.

**Social Benefit of Gradual Ownership:** this model matters most for assets typically beyond the financial reach of low-income individuals, such as residential units. An adopting government may delegate the selection and designation of eligible assets (such as residential units within a defined area) to a relevant implementing body (such as the municipality of that area), operating under the supervision of the national authority in Section 3.2. An individual with limited income may then, over time, acquire a growing share of that property through the gradual purchase of tokens, ultimately obtaining formal ownership upon reaching 100% of that unit's tokens — an opportunity effectively unavailable through traditional property purchase, which typically requires large loans or a lump-sum down payment. This benefit is subject to the Co-Ownership Deed and phasing requirements above, and to confirmation under local law.

### 4.2 Non-Fungible Token (NFT)

| Feature | Description |
|---|---|
| Suitability | Unique, physically indivisible assets (the underlying asset cannot be split into smaller parts; this does not restrict the NFT itself, which remains fully transferable as a whole — it can still be bought, sold, or redeemed in its entirety) |
| Example | Land, factories, large-scale infrastructure |
| Gradual purchase | Not applicable — each token = 100% of the asset |
| Redemption | Primarily cash, or through dividend distribution |

### 4.3 Principle of Currency Neutrality

All payments and valuations are conducted in the official currency of the host country. The US dollar (USD) serves solely as a reference unit for international reporting.

### 4.4 Legal Rights and Asset-Linkage Model

For each tokenized asset, the legal relationship between the token and the asset is defined by a five-party model:

1. Legal owner: the party holding legal title to the underlying asset under the law of the host jurisdiction.
2. Token holder: the party holding the tokens, whose rights are those specified in the issuance terms and in this Framework.
3. Issuer: the party issuing the tokens, responsible for the issuance terms and for the accuracy of the asset information disclosed at issuance.
4. Custodian: the licensed primary custodian holding the asset, subject to Independent Custody Oversight (Section 3.1).
5. Insolvency protection: the arrangements protecting token holders if the issuer or the custodian becomes insolvent, including the priority of token holders' claims and the bankruptcy-remoteness of the tokenized asset, consistent with the Operational Companion, Section 8.1, item 2.

The token holder's right is one of three kinds, and each pilot must state which kind applies to each asset:

- **Direct ownership share:** the token represents a share in the ownership of the asset itself;
- **Contractual right:** the token represents a contractual entitlement against the issuer or another identified party, exercisable in accordance with the issuance terms; or
- **Financial claim:** the token represents a financial claim, such as a claim to the proceeds of the asset or to distributions derived from it.

This classification must be confirmed in the host jurisdiction and is not a universal legal classification: whether a token can carry a direct ownership share, a contractual right, or a financial claim depends on the law of the host jurisdiction, and the classification must be confirmed with licensed local counsel before issuance. This model is consistent with the UNIDROIT Principles on Digital Assets and Private Law (2023) and with the honest scoping of property rights in Section 10.2.

### 4.4.1 Bankruptcy-Remoteness Model

Whether a tokenized asset is truly remote from a bankrupt estate depends entirely on host law and on the holding structure used; no structure achieves remoteness in every jurisdiction. For each pilot asset, the holding structure, priority order, and succession procedure below must be stated in the issuance terms and confirmed by licensed local counsel before issuance; otherwise the asset must not be issued.

**In whose name the asset is held.** The issuance terms must name, for each asset, exactly one of the following holding structures, as host law permits:

- **Segregated custody:** the asset is held by the licensed primary custodian in a segregated account, in the custodian's name as bailee or agent for the token holders, recorded separately from the custodian's own assets and any other client's. Segregation must be effective under host law — the account must not form part of the custodian's estate on insolvency — confirmed by local counsel; bookkeeping separation that host law disregards is not sufficient.
- **Special-purpose vehicle (SPV):** the asset is held by a dedicated SPV incorporated for that asset alone, holding no other asset and carrying on no other business, restricted to holding the asset and performing the issuance terms.
- **Trust:** the asset is held by a licensed trustee on trust for the token holders, under a trust deed governed by host law (or by a law the host jurisdiction recognises for trusts), identifying trustee, beneficiaries, and trust property.

**Priority order on issuer insolvency.** On issuer insolvency, claims against the asset are paid in this proposed order, subject to the mandatory insolvency rules of the host jurisdiction, which prevail where they conflict: (1) secured creditors with a perfected security interest over the asset, disclosed at issuance — an undisclosed encumbrance is a stop condition (Section 2.6, item 1); (2) token holders, in proportion to their holdings; (3) the issuer's general unsecured creditors, from any value remaining. This is a proposed default order, not a statement of law. Local counsel must confirm before issuance whether host law gives effect to it. Where host law does not let token holders rank ahead of general creditors, the issuance terms and the Pilot Disclosure Statement (Section 3.4) must say so.

**Is the asset truly remote from the bankrupt estate?** Only where host law and the holding structure together make it so, and only to the extent local counsel confirms. For each pilot asset, a written local-counsel opinion must state: (a) the holding structure; (b) whether the asset forms part of the issuer's estate, the custodian's estate, or neither, on the insolvency of each; (c) the priority order host law actually produces; (d) any filing, registration, or perfection step required, and whether it has been completed. The opinion is filed in the pilot record before issuance. No material may call an asset "bankruptcy-remote" or "bankruptcy-proof" unless that opinion supports it.

**Custodian-succession transfer procedure on custodian insolvency.** If the primary custodian becomes insolvent, loses its licence, or cannot perform, the regulator supervises this procedure (see also Section 3.1 and Operational Companion, Section 3.1): (1) the regulator appoints a successor custodian named in advance in the custody agreement, or, if none is available, a licensed custodian it selects, recorded in writing; (2) the outgoing custodian's dealings are frozen except as the regulator directs, and the successor, with the Independent Custody Oversight, inventories the asset and verifies its condition and title documents; (3) title (or the custodial interest), custody records, insurance policies, and registry references are transferred to the successor; for a trust or SPV, the trustee or directors are replaced or the trust property transferred as host law requires; (4) insurance at full asset value and the escrow arrangements continue without interruption; (5) the Independent Custody Oversight verifies the transfer, the registry record is updated, and trading resumes only after the regulator confirms completion; (6) if no successor can be appointed, that is a stop condition (Section 2.6, item 5). Custodian insolvency does not extinguish token holders' rights: they survive it.

## 5. Redemption Mechanism

- The redemption request is fully digital.
- Transparent timeline: a maximum of 10 business days for FTs and 45 days for NFTs. These timelines are **maximums, conditional** on the funding source specified under Section 5.1 being available and having been pre-tested. They are not a promise that funds will be available, and they do not create a payment guarantee.
- Anti-run mechanism: queuing and temporary liquidity limits during a crisis.
- Temporary suspension by the regulator, subject to regular reporting.
- Preservation of redemption rights under emergency conditions: even during a trading halt (Section 8.2), investors' redemption rights remain legally in force; their execution follows the defined continuity procedure, subject to applicable law and asset safety. This is not a guarantee of market price or liquidity. The redemption right is listed in Section 8.1 among the rights that can never be suspended; only the execution of a payment may be delayed, and only under the procedures named there.
- A dispute-resolution mechanism between the investor and the exchange or custodian is available, following the three levels in Section 3.3.

**Per-pilot redemption specification (mandatory).** Each pilot must specify the following before issuance; the pilot may not begin trading until the specification is complete:

| Item | Each pilot must specify |
|---|---|
| Redemption Obligor | The party obliged to pay on redemption (for example, the issuer or a designated redemption agent), named in the issuance terms |
| Funding Source | The source of redemption funds (for example, sale of the asset, issuer reserves, or a redemption facility), identified in advance — see Section 5.1 |
| Liquidity Buffer / Standby Facility | The buffer or facility named under Section 5.1, with its amount or formula stated — never "to be decided" |
| Liquidity Backstop | The designated backstop role named under Section 5.1 (redemption facility, standby buyer, or liquidator), named in the issuance terms — never the government |
| Redemption Queue | The order and priority of redemption requests when demand exceeds available liquidity |
| Payment Failure | What happens if the obligor fails to pay on time: notice, cure period, escalation, and interaction with the compensation fund — see Section 5.1 |
| Physical Delivery | Whether physical delivery is offered, for which assets, and on what terms (see Section 4.1 and Operational Companion, Section 5.4) |
| Dispute Process | How redemption disputes are handled (see Section 3.3) |

A guaranteed redemption right is not guaranteed liquidity: the right to redeem is legally in force at all times, but payment depends on the funding source and on available liquidity; the anti-run mechanism and the redemption queue manage the timing of payment, not the existence of the right. Nothing in this section obliges the government to fund redemptions.

### 5.1 Redemption Liquidity Requirement

The timelines in Section 5 (10 business days for FTs, 45 days for NFTs) are maximums that apply **only** where the following conditions are met. Each pilot must satisfy all of them before issuance, and the pilot may not begin trading until they are satisfied:

1. **Redemption obligor named.** The party obliged to pay on redemption is named in the issuance terms.
2. **Funding source pre-agreed and pre-tested.** The source of redemption funds is agreed in writing before issuance and tested before go-live — that is, a test redemption is executed through the full procedure, from request to payment, using the actual funding source, and recorded. The funding source is re-tested at each reporting point.
3. **Liquidity buffer or standby facility named, with amount or formula.** Each pilot must name a liquidity buffer or standby facility, and state its amount or the formula by which its amount is determined. The amount or formula must be stated in the issuance terms. It must never be left as "to be decided".
4. **Liquidity test before go-live and at each reporting point.** Liquidity is tested before go-live and again at each reporting point, against the redemption demand the pilot could reasonably face, and the results are recorded in the pilot's reporting.
5. **Redemption queue published.** The order and priority of redemption requests when demand exceeds available liquidity is published before issuance, and is applied as published.
6. **Payment-failure cure and escalation.** If the obligor fails to pay on time, the following apply in order: (a) notice to the affected holder without undue delay; (b) a cure period stated in the issuance terms; (c) escalation to the national regulator if the cure period expires without payment; and (d) interaction with the Damage Compensation Reserve Fund under Section 3.1, within that fund's caps.
7. **Designated liquidity backstop.** Each pilot must name a designated liquidity backstop in the issuance terms — a redemption facility, a standby buyer, or a liquidator — that stands behind the funding source. **It is never the government.** The government does not fund redemptions, under any circumstances.
8. **Failure of the funding source is a stop condition.** If the funding source cannot pay, the redemption timeline does **not** create a payment guarantee. The failure is a stop condition under Section 2.6, item 7 (loss of redemption capability), and the pilot is halted, suspended, or terminated in accordance with that section. The holder's right to redeem remains legally in force; what has failed is the funding, not the right.

**Right versus liquidity, restated.** The distinction is fundamental to this Framework: the *right* to redeem is a legal right that remains in force at all times; *liquidity* — the availability of funds to pay on redemption at a given moment — is a separate, practical matter that depends on the funding source, the buffer, and the backstop named above. A pilot that promises the timeline without the funding behind it promises what it cannot deliver. Section 5.1 exists to prevent that.

---

## 6. Attribution and License

### 6.1 License

This Framework is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). Under this license, anyone is free to:

- **Share** — copy and redistribute this Framework in any medium or format; and
- **Adapt** — remix, transform, and build upon this Framework for any purpose, including commercial purposes.

No fee is payable for any use, and no permission or approval need be sought from the author. To view a copy of the license, visit https://creativecommons.org/licenses/by/4.0/.

### 6.2 Attribution

Every use, reproduction, distribution, and adaptation of this Framework must give appropriate credit to the author as follows:

> RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan

Attribution must include the author's name, a link to this Framework, and a link to the CC BY 4.0 license, and must indicate if changes were made. Under CC BY 4.0, this requirement applies to every reuse and derivative, and it is the mechanism by which the author's name remains attached permanently, unless the author himself requests its removal from a particular version under Section 6.6. Attribution may not suggest that the author endorses any particular use or adopter.

### 6.3 Name

The official name of this Framework is "RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan". That exact form is used in the title, the attribution form in Section 6.2, and the document footer. "Founder and Principal Architect" is the author's role description only; it is not part of the official document name. Adaptations and derivatives must not present themselves as the original Framework, and must not use the author's name in a way that implies endorsement.

### 6.4 Identity of the Author

The author's identity is public from the date of this release. No staged or delayed disclosure mechanism applies.

### 6.5 No Additional Restrictions

No adopter, distributor, or other party may impose additional legal terms or technological measures that restrict others from exercising the rights granted under CC BY 4.0.

### 6.6 Modified Versions, Endorsement, and Misuse

CC BY 4.0 permits adaptation, including for commercial purposes, and the author cannot revoke the license for copies already shared under it. The following conditions protect the integrity of this Framework and the author's name:

- **Modified versions must be marked as modified.** Any adaptation or derivative must state clearly that it has been modified, describe the nature of the changes, and must not present itself as the original Framework (see Section 6.3).
- **No endorsement.** Nothing in this license permits any person to state or imply that the author endorses, sponsors, or approves any particular use, adopter, product, or service.
- **Removal of attribution.** At the author's request, any person sharing this Framework or an adaptation of it must remove the attribution information required by Section 6.2, to the extent reasonably practicable (CC BY 4.0, Section 3(a)(3)). The author may make such a request where, in his judgment, the attribution associates his name with a use he considers a misuse of this Framework, including any fraudulent or deceptive use.
- **No responsibility for modified versions.** The author bears no responsibility for any adaptation, derivative, or other modified version of this Framework, or for any use made of such a version by any party. The canonical version of this Framework is the version published by the author; any other version speaks for its own publisher alone.
- **Unlawful use.** Nothing in this license authorizes any unlawful use of this Framework, including fraud. This license grants copyright permissions only; it does not authorize, excuse, or shield any unlawful act.

The removal right in this section is the sole exception to the permanent attribution stated in the Preface, Section 6.2, and the Concluding Note.

---

## 7. Governance

### 7.1 Governance of Adoption

- Copyright in this document is held by the author; the document is licensed to the public under CC BY 4.0 (Section 6).
- Technical and regulatory governance of each adoption rests entirely with the adopting government.
- Amendments to the Framework as implemented within a jurisdiction are decided solely by the adopting government and its Implementation Partners.
- Executive responsibility rests entirely with the custodians, registrars, markets, and independent regulators.

### 7.2 Role and Responsibility of the Author

1. Amirhossein Gorbaniyan is solely the "conceptual designer" of this Framework.
2. He bears no executive, regulatory, financial, or advisory responsibility in any adoption process.
3. Any technical assistance shall be provided solely under a "separate written agreement," on a temporary basis and in exchange for a defined professional fee.

**Note — Scope of Responsibility (As-Is):** this Framework is provided as a conceptual standard "as-is." Responsibility for the originality and internal consistency of Version 2.4.1 as published rests with the author. Ultimate responsibility for review, alignment with local law, obtaining licenses, and operational implementation rests entirely with the adopting government and its licensed Implementation Partners. The author makes no warranties regarding suitability for any particular jurisdiction or purpose, and bears no liability for decisions taken by adopters.

### 7.3 Future Community Governance (Optional)

Adopting governments may, at their discretion and by mutual agreement, establish an independent Foundation or similar body to steward the Framework as a community-governed standard. Any such body:

- would be established in a Neutral Jurisdiction and funded solely by the contributions of its members, each in its own official currency;
- would decide its own governance, membership, and funding arrangements;
- would have no obligation of any kind to the author beyond the attribution requirement in Section 6.

The establishment of such a body is optional. The Framework's availability and usability do not depend on it. Future governance of the standard is a matter for its adopters to decide.

**Status of this section — suggested, not mandatory.** The Foundation is a suggested clause, not a mandatory one: each adopting government decides for itself whether to implement it. There is no membership threshold for establishing a Foundation — no minimum number of adopting governments is required, and adopters may establish one whenever they judge it useful, or never. Every provision concerning the Foundation, in this Framework and in the Operational Companion, is a proposal: adopting governments may change any of these clauses freely when establishing a Foundation, or adopt a different governance arrangement entirely. If no Foundation is ever established, everything remains as it is — the Framework continues to operate unchanged, governed by its adopters under Section 7.1.

### 7.3.1 Long-Term Governance of the Standard (with or without a Foundation)

The rules below govern the long-term development of this Framework as a standard, with or without a Foundation: if one exists, it administers them; if none exists, the adopting governments administer them jointly.

- **Member selection.** Each adopting government appoints one representative to the governing council; Implementation Partners and independent experts may be non-voting advisers. Where a Foundation exists, its board is constituted as in the Operational Companion, Section 10.2.
- **Independence.** A member must have no financial interest in any tokenized asset, custodian, registry, or platform under the Framework, and must disclose any such interest on appointment and whenever it arises. A member employed by, or under contract to, an operator under the Framework may not vote on any matter affecting that party. The council may remove a member for breach.
- **Quorum and decisions.** The council may decide only when at least half its members are present, including at least half of the government representatives. Ordinary decisions are by simple majority of those present. A change to the standard requires at least two-thirds of the council, including a majority of the government representatives. Fundamental changes require a two-thirds vote and publication 90 days before taking effect.
- **Conflicts of interest.** A member with a conflict on a matter before the council must disclose it before discussion and must not vote; disclosure and abstention are recorded. A member discovering a conflict between its roles must disclose it and withdraw from the conflicting role until the council decides otherwise.
- **Official version publication.** There is one canonical version of the Framework at any time — the version published by the author, or, where adopters have agreed a successor arrangement, the version published through the channel they have designated in writing. A new version takes effect only when published through that channel, with a version number, a date, and a change log. A version published elsewhere is a derivative, marked as modified under Section 6.6.
- **Inter-state dispute resolution.** A dispute between adopting governments about the standard or its governance is resolved in three stages: (a) negotiation; (b) a three-member review panel (one representative of the adopting governments, one of the governance body where one exists, and one independent expert agreed by both sides), whose opinion is binding (Operational Companion, Section 10.8); (c) where the Implementation Agreement so provides, arbitration or proceedings in the forum under Section 9.1. A dispute about the standard does not suspend any pilot or any right listed in Section 8.1.
- **Anti-forking rule.** The standard is maintained as a single canonical version. An adopting government may adapt the Framework for its own jurisdiction (Section 7.1) and publish its adaptation, but must mark it as modified, describe the changes, and must not present it as the Framework or as a new official version (Sections 6.3 and 6.6). No party may publish a competing document under the name "RWA Tokenization Framework" or under the author's name. Where adaptations diverge, the council records the divergence and states which reading the canonical version adopts.

The transition in the Operational Companion, Section 10.7 remains suggested.

### 7.4 Operational Detail and Suggested Future Provisions

All sixteen items below are developed in the Operational Companion, **Version 2.4.1**, published together with this Framework (see the coverage map in the Companion's preface, which states the Companion section covering each item). Items 1–13 are developed as before; item 14 is developed in Companion Section 11.5, item 15 in Companion Section 5.5, and item 16 in Companion Section 16.

| No. | Provision |
|---|---|
| 1 | Damage Compensation Reserve Fund (full version) |
| 2 | Detailed Risk Matrix |
| 3 | Long-Term Governance Transition |
| 4 | Full Comparative Examples |
| 5 | Full Implementation Roadmap |
| 6 | Full Governance Memorandum |
| 7 | Special Circumstances Guide |
| 8 | Full Simulation |
| 9 | Force Majeure — Extended Version |
| 10 | Severability — Extended Version |
| 11 | Mechanism for Submitting Development Proposals |
| 12 | Emergency Continuity Protocol — Extended Version |
| 13 | Global Transparency Ledger Mechanism |
| 14 | Graduated Hardship Extension for Fixed Terms Under Special Circumstances |
| 15 | Individual-Initiated Tokenization Mechanism, for the purpose of generating long-term income, including consent requirements, valuation, and gradual or full sale models |
| 16 | A second, lighter-weight layer of this document for companies and manufacturers (distinct from the sovereign-governance layer for governments), reconciled with the actual findings of pilot-phase reporting |

### 7.5 Pilot Governance Matrix (RACI)

The matrix below assigns responsibility for the principal pilot activities. R = Responsible (does the work), A = Accountable (owns the outcome), C = Consulted, I = Informed.

| Activity | Responsible | Accountable | Consulted | Informed |
|---|---|---|---|---|
| Asset custody | Licensed custodian | Licensed custodian | Independent Custody Oversight | National regulator, adopting government |
| Independent valuation | Independent appraisers | Independent appraisers | Licensed custodian | National regulator, adopting government |
| Registry operation and issuance | Licensed registry | Licensed registry | Implementation Partner | National regulator, adopting government |
| Market operation and trading | Licensed platform | Licensed platform | Licensed registry | National regulator, adopting government |
| Supervision and enforcement | National regulator | National regulator | Adopting government | Licensed platform, licensed registry, licensed custodian |
| Investor education | Licensed platform | Licensed platform | National regulator | Adopting government |
| Redemption execution | Redemption obligor (issuer or designated redemption agent) | Redemption obligor | Licensed registry, licensed custodian | National regulator, adopting government |
| Pilot evaluation | Independent evaluator | Independent evaluator | National regulator | Adopting government, Implementation Partner |

Operational accountability rests with the licensed operator performing each activity; the national regulator supervises, may intervene, and is Accountable only for supervision and enforcement and for regulatory decisions (including pilot approval and the stop decisions in Section 2.6).

This matrix covers pilot governance only; the operational responsibility matrix is in the Operational Companion, Section 7.1.

---

## 8. Force Majeure and Emergency Continuity Protocol

### 8.1 Force Majeure

In the event of war, sanctions, natural disaster, widespread internet disruption, or a legal or regulatory change that renders continued performance of a material obligation impossible or unlawful, the following rules apply (extended version: Operational Companion, Section 13.1).

**Obligations that may be suspended (for up to 12 months).** The following executive obligations may be suspended for up to 12 months from the onset, and no party is liable for loss from delay or non-performance of a suspended obligation during the suspension: (1) new token issuance; (2) new trading and opening new positions; (3) settlement of trades not yet settled (the T+2 ceiling is suspended and the suspension disclosed); (4) routine reporting deadlines (the regulator is notified); (5) the liquidity test and annual stress test, where performance is impossible; (6) marketing and promotional activity.

**Rights that can NEVER be suspended.** The following are never suspended, under any circumstances, including during force majeure, a trading halt, and the Emergency Continuity Protocol in Section 8.2: (1) **the redemption right** — every token holder's right to redeem under Section 5 remains legally in force at all times. Execution of a payment may be *delayed* only under the procedures already defined in this Framework (Sections 5, 5.1, and 13.2, and Operational Companion, Section 6.3) — but the right itself is never extinguished, never suspended, and never made conditional on the event. A delay of execution is not a suspension of the right, and must not be described as one; (2) **compensation-fund claims** — claims on the Damage Compensation Reserve Fund under Section 3.1 are never suspended; its balance, caps, and replenishment obligation continue, and any shortfall against the 90-day replenishment period is reported to the regulator; (3) **the registry record** — the record of who holds which tokens and the rights attached is never suspended, altered, or treated as inoperative; the system may be unavailable during a disruption (Section 13.2), but the record remains authoritative, and no token is created, destroyed, or transferred except through the registry or the Section 13.2 reconciliation; (4) **custody and insurance** — custody of the asset and insurance cover at full asset value (Section 3.1) are never suspended; (5) **the right to complain and to dispute resolution** — access to the three levels in Section 3.3 is never suspended.

**After 12 months.** If the suspension continues beyond 12 months, the parties may withdraw without penalty. Withdrawal does not extinguish any right above: on withdrawal, outstanding tokens are redeemed under Section 8.2, and the exit plan settles participants' rights as in Section 2.6, item (c).

### 8.2 Emergency Continuity Protocol

In the event of a fundamental failure of the governance arrangements underpinning an adoption, an automatic "Investor Protection" mode is activated to safeguard investor rights:

1. **Trading Halt:** new trading is suspended for a maximum of 72 hours.
2. **Interim Administration:** an Interim Trustee is appointed as set out below. This Interim Trustee role is a limited and temporary operational duty intended to protect investor rights over a short-term window, and does not transfer the price or liquidity risk of the tokenized assets to the host government. The government does not fund redemptions (Section 5.1).
3. **Interim Legal Framework:** all rights and obligations remain governed by the last valid version prior to the deviation.
4. **Review and Revision of the Standard:** the adopting governments shall arrange for the standard to be reviewed and, where necessary, revised within a reasonable period (target: 9 months), by the Implementation Partners or another qualified party.
5. **Preservation of Redemption Rights:** investors' redemption rights remain legally in force throughout this period and are not suspended; their execution follows the continuity procedure, subject to applicable law and asset safety. The redemption right is among the rights listed in Section 8.1 that can never be suspended; only execution of a payment may be delayed, and only under the procedures named there.

**The Interim Trustee — defined in writing.** The following terms govern the Interim Trustee, and must be recorded in writing in the Implementation Agreement before the pilot begins:

- **Appointment.** The Interim Trustee is appointed by the national regulator, from a person or institution named in advance in the Implementation Agreement, or, if none is available, by the adopting governments in consultation with one another; the appointment is recorded in writing with the Trustee's name, date, and trigger.

  **Correction note (Version 2.4.1).** Framework Version 2.3, Section 8.2, already stated this regulator-appointment rule and was the controlling text. Operational Companion Version 2.3, Section 13.3, and the Version 2.3 changelog summary erroneously described the host government with the largest asset volume as Interim Trustee. The Companion text was corrected in Version 2.4; this note records the error rather than silently rewriting the historical summary.
- **Mandate.** The Interim Trustee's mandate is limited to: (a) preserving the registry and its records; (b) appointing a successor custodian where the primary custodian cannot perform; (c) executing redemptions in accordance with the published redemption queue (Section 5.1), using only the funding available under the pilot's own arrangements; and (d) communicating with token holders and the regulator about the state of the pilot, the halt, and the steps being taken.
- **Limits.** The Interim Trustee may not: issue new tokens; transfer price risk or liquidity risk to the government or to any other party; or commit the government to fund redemptions. The Trustee's acts are confined to preservation and orderly continuity.
- **Funding.** The Interim Trustee is funded from the pilot's escrow and from transaction fees, up to a cap stated in writing before the pilot begins. All expenditure is accounted for and reported to the national regulator.
- **Liability.** The Interim Trustee is liable only for acts performed otherwise than in good faith; liability is retained for wilful misconduct and gross negligence.
- **Expiry.** The Interim Trustee's term expires **90 days** after appointment, renewable once by the national regulator for a further period stated in writing. This 90-day term is a **proposed pilot requirement set by the national regulator**, not a rule of law.
- **Public report.** On expiry of the term, or on the end of the emergency if sooner, the Interim Trustee publishes a public report on its actions, the registry and custody, the redemptions executed, and the expenditure incurred.

---

## 9. Severability

Should any provision of this Framework be invalidated by a competent authority, the remaining provisions shall continue in full force. The parties are required to draft a replacement provision that most closely achieves the original intent.

### 9.1 Governing Law and Dispute Resolution

This Framework makes no prescription as to governing law or dispute resolution. The parties to each Implementation Agreement should specify, by mutual agreement, the governing law and the forum for resolving disputes arising under that agreement.

### 9.2 Severability, the Non-Binding Framework, and Binding Issuance Contracts

This Framework is non-binding until its provisions are incorporated into a duly executed Implementation Agreement (see the Preface). Severability therefore operates at two distinct levels: (1) **At the level of this Framework.** Because it creates no enforceable obligation by itself, the "invalidation" of one of its provisions does not invalidate the document: the provision simply cannot be adopted in that jurisdiction. No replacement is legally required; any replacement speaks for its own publisher (Section 6.6). (2) **At the level of an Implementation Agreement or issuance contract.** Once provisions are incorporated into a duly executed Implementation Agreement or other binding contract, they are binding under that agreement's governing law. If a competent authority invalidates a provision of such an agreement, severability operates under that agreement's own clause and governing law: the remaining provisions continue in force, and the parties must draft a replacement that most closely achieves the original intent, within the period the agreement states (or, if none, within 90 days). Until a replacement is agreed, the parties apply the remaining provisions and the closest lawful equivalent under host law.

The rights that can never be suspended (Section 8.1) are stated here as proposed terms, and become enforceable only when incorporated into the binding issuance terms and Implementation Agreement for a pilot. A pilot whose issuance terms omit them has not adopted them. Once incorporated, such a right cannot be removed by severing another provision; where an invalidated provision is one a binding right depends on, the parties must replace it under paragraph (2), and the right remains in force meanwhile.

## 10. Institutional Adoptability and Global Alignment

This document is a technical-legal draft; final alignment of each provision with the specific laws of each country is, per Section 7.2, the responsibility of the adopting government and its local Implementation Partner. The survey below was source-audited on 4 December 2026 against official sources where available; it is not independent legal verification, and statuses and dates must be confirmed with licensed local counsel before any activity begins. Throughout this section, enacted law, proposals, and pilots are distinguished: a proposal or a pilot is not law.

### 10.1 Tokenised securities under existing law

The minimal-legislative-change design (Section 1, objective 2) rests on a narrower substance-over-form principle supported in the jurisdictions surveyed: a token that in substance confers rights amounting to a financial instrument or security does not escape existing securities regulation merely because it is issued or recorded using DLT — for example under MiFID II in the European Union, federal securities law in the United States, the Financial Instruments and Exchange Act in Japan, or the Securities and Futures Act in Singapore. This is not a rule of complete legal identity. Qualification is case-by-case and depends on the rights conferred and the structure used; a tokenised instrument may be a different class or a distinct entitlement from an untokenised counterpart, and DLT-specific subcategories or market-infrastructure regimes may apply. Adopters should therefore begin by classifying each token under the law already in force in the host jurisdiction, and treat the areas in Section 10.2 as points at which new legislation or a permanent statutory route may be required. **This is a claim about the pilot, conducted under existing securities law or within a sandbox. It is not a claim about operational scale** (see Section 10.2).

### 10.2 Areas that may require new legislation — gating items for scale

Three areas may genuinely require new legislation in some jurisdictions, and this Framework does not assume otherwise. For operational scale — as opposed to a pilot — these three areas are **gating items**: scale cannot proceed until each has been resolved under the law of the host jurisdiction.

(a) **Property rights in tokens.** Whether a token can be the object of property rights is not settled everywhere: England and Wales and Northern Ireland adopted a statute (the Property (Digital Assets etc) Act 2025, which received Royal Assent on 2 December 2025 and came into force that day; its extent as enacted does not include Scotland), and the UNIDROIT Principles on Digital Assets and Private Law are non-binding unless enacted domestically. Adopters must confirm the position under local law, including whether operational control of a token perfects a security right.

(b) **Stablecoin issuance.** Public issuance or offering of regulated fiat-referenced stablecoins is generally restricted to authorised or permitted issuers in the jurisdictions examined, but the perimeter is instrument- and activity-specific and must not be stated as a universal licensing rule. In the United States, the GENIUS Act (enacted 18 July 2025; effective 18 January 2027) restricts issuance of payment stablecoins, as statutorily defined, to permitted payment stablecoin issuers under federal or qualifying state pathways. In the European Union, MiCA imposes authorisation and supervision requirements principally on issuers of asset-referenced tokens and e-money tokens that offer them to the public or seek admission to trading, with different treatment by issuer type and exclusions for tokens qualifying under other regimes. Hong Kong and United Arab Emirates positions are stated in Section 10.3 as audited. Any settlement stablecoin used under this Framework must be issued by, or routed through, an issuer authorised or permitted for that activity in the relevant jurisdiction; it is not an unregulated design choice.

(c) **DLT market infrastructure at scale.** The position is jurisdiction-specific. In the European Union, DLT market infrastructure remains under the DLT Pilot Regime; in the United Kingdom, it remains within the Digital Securities Sandbox. Switzerland, by contrast, has a permanent statutory DLT trading-facility licence under the Financial Market Infrastructure Act (FinMIA), Articles 73a ff., in force since 1 August 2021. Germany has a permanent electronic-securities and crypto-securities register regime under the Electronic Securities Act (eWpG), in force since 10 June 2021, with BaFin licensing for crypto-securities register management; that is principally an issuance/register regime, not by itself a complete DLT trading-venue regime. This item is therefore gating only where host law lacks a permanent route for the intended trading, settlement, custody, or register activity.

### 10.2.1 International Compliance Matrix

The three gating items above are not the whole compliance picture. The matrix below covers the seven compliance areas a pilot must clear before issuance, per jurisdiction. Status means: **Settled** — established under law already in force (Section 10.3); **Gating** — a gating item for scale (Section 10.2); **Needs local advice** — this Framework states no position, and the position must be confirmed by licensed local counsel before any activity. Regulatory positions source-audited on 4 December 2026; a source audit is not independent legal verification.

| Jurisdiction | Bankruptcy and priority | Tax | Personal-data protection | AML | Property / land registration | Consumer protection | Custody / transfer licensing |
|---|---|---|---|---|---|---|---|
| European Union | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Gating — no statute | Needs local advice | Settled — MiFID II licensing |
| United Kingdom | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Settled — Act 2025 in force 2 Dec 2025 | Needs local advice | Gating — Sandbox only (to 8 Jan 2029) |
| United States | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Gating — no federal statute | Needs local advice | Settled — existing securities licensing |
| Singapore | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Gating — no statute | Needs local advice | Settled — CMS licence (SFA) |
| Hong Kong | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Gating — no statute | Needs local advice | Needs local advice |
| Japan | Needs local advice | Needs local advice | Needs local advice | Settled — existing AML law applies | Gating — no statute | Needs local advice | Settled — FIEA since 2020 |
| South Korea | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Gating — no statute | Needs local advice | Gating — from 4 Feb 2027 |
| United Arab Emirates | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Gating — DLD pilot only (Phase II from 20 Feb 2026) | Needs local advice | Needs local advice |
| Switzerland | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Settled — FinMIA DLT trading-facility licence (Art. 73a ff.) |
| Germany | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Needs local advice | Settled — BaFin authorisation for keeping a crypto-securities register (eWpG; register activity, not trading venue by itself) |

Bankruptcy and priority is "Needs local advice" everywhere: remoteness and priority depend on host law and the holding structure (Section 4.4.1). Tax, consumer protection, and personal-data protection are likewise "Needs local advice" everywhere and must be confirmed locally. A "Settled" entry means only that the named law applies to the activity, not that a particular pilot is licensed or exempt.

### 10.3 Jurisdictional alignment

| Jurisdiction | Instrument | Status (source-audited 4 Dec 2026) | Relevance to this Framework |
|---|---|---|---|
| European Union | MiCA, Regulation (EU) 2023/1114 | Entered into force 29 Jun 2023; Titles III–IV applied 30 Jun 2024; otherwise applied 30 Dec 2024; CASP transitional outer expiry 1 Jul 2026 | Covers crypto-assets within its scope; a token qualifying as a MiFID II financial instrument is excluded from MiCA and remains under the applicable financial-services regime |
| European Union | DLT Pilot Regime, Regulation (EU) 2022/858 | Enacted pilot, live since 23 Mar 2023; reform proposed 4 Dec 2025, Council position 9 Oct 2026 — pending, not law | DLT trading and settlement of tokenised financial instruments |
| Singapore | Securities and Futures Act 2001; MAS Project Guardian | SFA in force; Guardian Tokenised Collateral Framework published 19 Nov 2026 (industry/operational framework, not law) | Tokenised instruments that constitute capital markets products under the SFA are regulated under the SFA; Guardian outputs inform collateral and custody design without creating legal perfection or priority |
| Hong Kong | Stablecoins Ordinance, Cap. 656 | Passed 21 May 2025; in force 1 Aug 2025; first issuer licences granted 10 Apr 2026 | HKMA licensing regime for fiat-referenced stablecoin issuers within the Ordinance scope |
| Hong Kong | Project Ensemble / EnsembleTX | Controlled pilot; from 2 Nov 2026, participating banks settle tokenised deposit transactions in tokenised central bank money on a 24x7 basis | Tokenised deposits and interbank settlement; not a generally available market utility |
| United States | GENIUS Act | Enacted 18 Jul 2025; effective 18 Jan 2027; OCC final rule for OCC-jurisdiction entities issued 21 Oct 2026, effective 18 Jan 2027; BSA/AML/OFAC rules separate | Payment stablecoins as statutorily defined only; not yet in effect on 4 Dec 2026 |
| United States | SEC/CFTC Joint Interpretation (17 Mar 2026); proposed Regulation Crypto Assets (issued 18 Aug 2026; Federal Register 21 Aug 2026) | Interpretation issued; proposed rule, not final as of 4 Dec 2026 | Five-part crypto-asset taxonomy; proposed tailored offering regime excludes crypto assets that are themselves securities, which remain securities under existing federal law |
| United Kingdom | Property (Digital Assets etc) Act 2025 | Enacted; Royal Assent 2 Dec 2025; in force 2 Dec 2025 | Statutory model for property rights in tokens (a third category of personal property) |
| United Kingdom | Digital Securities Sandbox (SI 2023/1398) | Enacted pilot; in force 8 Jan 2024, ceases to have effect 8 Jan 2029 | DLT issuance, trading, and settlement of securities within the Sandbox; DIGIT is a planned pilot issuance, not yet issued as of 4 Dec 2026, first transaction expected by Q1 2027 |
| UAE / Dubai | DLD Real Estate Tokenisation Project | Controlled pilot; Phase II secondary-market resale from 20 Feb 2026 | Government-run, registry-linked fractional title tokens within a controlled pilot framework |
| UAE | VARA Guidance on the Virtual Asset Issuance Rulebook incl. ARVA requirements (9 Apr 2026, indicative guidance); CMA Resolution No. (04/Chairman) of 2026 | VARA guidance interprets existing rulebook; CMA Resolution issued 13 Feb 2026, gazetted 27 Feb 2026, in force 28 Feb 2026; CMA Virtual Assets Framework announced 13 Apr 2026 | ARVA issuance licensing in Dubai (ex-DIFC); federal virtual-asset licensing including MTFs for tokenized securities. Tokenised RWAs are within CMA scope only where they represent securities or a regulated virtual-asset activity, not as a general RWA category |
| Japan | Financial Instruments and Exchange Act / Payment Services Act, Act No. 64 of 2026 | Enacted 15 Jul 2026; promulgated 23 Jul 2026; principal crypto-asset provisions commence by Cabinet Order within one year of promulgation and were not yet in force on 4 Dec 2026 | Electronically recorded transferable rights/security tokens under the FIEA since 1 May 2020; on commencement, crypto-asset transaction regulation moves into the FIEA as a financial-instrument category distinct from securities; electronic payment instruments remain under the Payment Services Act |
| South Korea | Electronic Registration Act (Act No. 21318) and Financial Investment Services and Capital Markets Act (Act No. 21324) amendments | Passed 15 Jan 2026; promulgated 3 Feb 2026; Electronic Registration Act amendments and FSCMA Art. 166 effective 4 Feb 2027, other FSCMA provisions staggered | From 4 Feb 2027, security tokens legally recognised as a digitised form of securities with the distributed ledger recognised as a securities registry; enacted but not yet effective on 4 Dec 2026 |
| Switzerland | DLT Act amendments to FinMIA, Art. 73a ff. (DLT trading facilities) | Permanent statutory licence regime in force 1 Aug 2021; FINMA announced first DLT trading facility licence (BX Digital AG, small facility) 18 Mar 2025 | Permanent route for multilateral trading of DLT securities, subject to licence and facility conditions; first licensee does not offer custody |
| Germany | Electronic Securities Act (eWpG) | In force 10 Jun 2021; keeping a crypto-securities register is, as a rule, a BaFin-authorised financial service under the KWG | Permanent issuance/register route for electronic and crypto securities within eWpG scope; registration is distinct from trading-venue authorisation |
| International | UNIDROIT Principles on Digital Assets and Private Law (DAPL) | Adopted May 2023; soft law, non-binding | Private-law anchor for token property rights; needs domestic enactment |
| International | IOSCO tokenization reports | Final Report, Nov 2025; Monitoring Report, 18 Nov 2026 | Non-binding guidance; guiding principle stated by IOSCO as "same activity, same risk, same regulatory outcome" |
| International | BIS Project Promissa; SNB Project Helvetia | Promissa final report 23 Apr 2025 (proof of concept; more work required to operationalise); Helvetia pilot to run until at least Jun 2028, no permanent wCBDC commitment | Tokenised promissory notes; settlement of tokenised assets in central bank money |

Note: H.R. 3633, the Digital Asset Market Clarity Act (CLARITY Act), is not law. On 15 September 2026 the Senate did not invoke cloture on the motion to proceed (49–50); a motion to reconsider was entered the same day.

### 10.4 Regulatory Change Log

Each pilot must maintain a regulatory change log recording, for each relevant change in law or regulation: the date, the law or rule changed, the official source, and the impact on the pilot. The log is reviewed at each periodic reporting point. A template is in the Operational Companion, Section 8.4.

---

## 11. Benefits of Adoption for Governments

Adoption of this Framework by a government or national authority offers specific, tangible advantages over designing a domestic framework from scratch. The benefits below are stated in qualified terms: this Framework is a ready-made draft that still requires local legal review and adaptation, and its advantages depend on that review and on the pilot's results.

- **Time and cost savings:** designing, testing, and deploying a regulatory and technical framework for RWA is typically lengthy and costly. This Framework offers a ready-made starting point that still requires local legal review and adaptation (Section 10). The saving is in drafting time, not in the need for review.
- **Reduced regulatory risk:** anticipated compatibility with the international regimes surveyed in Section 10 reduces the risk of deviating from globally accepted practices. Compatibility is anticipated, not guaranteed, and must be confirmed under local law.
- **Reduced specialist burden:** governments need not design a framework from scratch; they still need licensed local counsel and qualified Implementation Partners (Section 10), but their resources go to oversight and enforcement rather than to drafting the framework itself.
- **Preservation of absolute sovereignty:** all technical, regulatory, and executive decisions remain entirely within the adopting government's authority.
- **Direct price and liquidity risk does not rest with the government;** remaining operational risks (including the Interim Trustee role under Section 8.2) are limited, temporary, and predefined. The government does not fund redemptions and does not guarantee the Damage Compensation Reserve Fund.
- **No license cost:** the Framework is free to use under CC BY 4.0 — there is no license fee, royalty, or other charge for adoption.
- **Social and economic benefit:** the ability of low-income citizens to gradually acquire ownership of assets such as housing, through implementing bodies under the government (such as municipalities), which provides a new avenue for economic participation. This benefit is subject to the Co-Ownership Deed and phasing requirements in Section 4.1, and to confirmation under local law; it is a potential benefit of a successful operational phase, not a promised outcome of the pilot.

---

## 12. Implementation Simulation — Singapore (Proof of Concept)

**Note:** the example below is purely a hypothetical scenario intended to demonstrate how the Framework would function within an actual regulatory environment. This example does not, in any way, represent the endorsement, cooperation, or official participation of the Monetary Authority of Singapore (MAS) or the Government of Singapore, and is provided solely for illustrative and simulation purposes.

**Phase A — Single-Asset Validation (months 1–6).** The tokenization of a 500-tonne aluminum warehouse valued at SGD 2,000,000 (approximately USD 1.5 million at the valuation date) within a Singapore free trade zone, as the pilot's primary asset, with one issuer (Asia Metals Pte. Ltd.) and a limited group of participants. Valuation and token issuance are conducted in Singapore dollars (Section 4.3). Phase A tests asset verification, issuance, legal rights, controlled transfers, settlement, and a test redemption. **No housing gradual ownership is tested in Phase A** (Section 4.1).

**Phase B — Controlled Multi-Asset Validation (months 7–12).** Two to three additional factories or companies (in the same or a similar industry) tokenize a small portion of their own assets, independently and under the same small-scale conditions. Phase B tests the secondary-market mechanism (Section 3.3) with multiple assets and multiple independent parties, and completes the full redemption cycle. Entry to Phase B requires (a) Phase A success against the Phase A gate criteria (Section 2.5) and (b) separate approval by MAS.

This scenario has been deliberately designed to be limited, local, and free of any public offering, so as to test the Framework's legal and technical mechanisms at a small scale.

**Token Structure (FT) for the primary asset:** 200,000 tokens, priced at SGD 10 per token, with a minimum investment of SGD 1,000. Any additional assets from other participating factories would each be tokenized independently, under the same proportional logic.

**Realistic Timeline — Pilot Phases A and B (12 Months):**

Per Successful Adoption (see Key Definitions), the pilot must continue for at least 12 months without mandatory suspension; months 7 through 12 (Phase B) involve controlled multi-asset validation, continued limited trading, ongoing reporting to MAS, completion of at least one full redemption cycle (Section 5), and independent evaluation of the final report (Section 2.7).

| Month | Activity |
|---|---|
| 1–2 | Legal assessment, consultation with MAS, and submission of the proposal for initial feedback; finalization of agreements with the primary asset owner; confirmation of the token's legal-rights classification under Section 4.4; execution of the custody agreement, including the succession procedure in Section 3.1 |
| 3–4 | Opening of the Damage Compensation Reserve Fund escrow account under the risk-based rule in Section 3.1 — the 0.5% pilot floor plus the risk add-on set in writing by MAS before issuance; registration of the asset; completion of the per-pilot redemption specification under Sections 5 and 5.1, including the named redemption obligor, the pre-agreed and pre-tested funding source, the named liquidity buffer or standby facility with its amount or formula, and the named liquidity backstop; token issuance for the asset |
| 5–6 | Commencement of limited trading and reporting to MAS, including at least one standard buy-and-sell token transaction between two independent entities or individuals, and submission of at least one test redemption request for validation under the redemption mechanism (Sections 5 and 5.1); the test redemption is executed through the actual funding source, from request to payment and token burn, within 10 business days; the full redemption cycle is completed in months 7–12 (Phase B) |
| 7–12 (Phase B) | Entry to Phase B on Phase A success against the Phase A gate criteria (Section 2.5) and separate MAS approval; tokenization by two to three additional factories or companies of a small portion of their own assets; secondary-market evaluation with multiple assets and multiple independent parties; completion of the full redemption cycle (Sections 5 and 5.1); independent evaluation of the pilot's final report (Section 2.7) |

**Costs and Fees (for simulation purposes only):**

| Item | Amount |
|---|---|
| Issuance fee (0.5%) | SGD 10,000 |

The full costs table, including the optional annual maintenance fee and the estimated annual transaction fees, is set out in the Operational Companion, Section 12.7, which is authoritative for the simulation's costs.

**Note:** the figures above are illustrative only. The 0.5% issuance fee is distinct from the 0.5% pilot escrow floor (Section 3.1). On this asset the floor equals SGD 10,000 (~USD 7,500); the risk add-on set by MAS before issuance determines the actual reserve. No fee is payable to the author; the Framework is free under CC BY 4.0 (Section 6).

**Redemption walkthrough (updated to Sections 5 and 5.1).** A holder submits a fully digital redemption request; the registry verifies the holding and the request. Payment is made from the pre-agreed funding source named in the issuance terms — in this simulation, issuer reserves held in escrow, backed by the named standby facility — within a maximum of 10 business days for FTs. The buffer and facility were tested before go-live through the test redemption in months 5–6, and are re-tested at each reporting point. If the funding source cannot pay, the timeline creates no payment guarantee: the failure is a stop condition under Section 2.6, item 7, the holder is notified, the cure period and escalation in Section 5.1 apply, and the government does not fund the redemption. On execution, the cash equivalent (SGD 10 per token) is paid to the holder's account and the redeemed tokens are burned.

### 12.1 Pilot-Phase Risks and Mitigations

No pilot framework is without risk. The following sets out the principal risks (certain or highly probable) and the potential risks (lower probability) of this phase, together with a mitigation strategy for each. This list pertains specifically to the pilot phase; the risks of the Future Operational Phase — which differ in scale and nature — are set out in a Detailed Risk Matrix (Section 7.4, Item 2; see Operational Companion, Section 1).

**Principal Risks:**

- **Absence of final regulatory approval:** notwithstanding initial consultation with MAS, minor adjustments may prove necessary during implementation. Mitigation: the initial 1-to-2-month window is allocated for this purpose.
- **The Framework's untested status:** this version has never been tested in a live environment. Mitigation: the pilot's limited scope (a single small asset, no public offering) minimizes the consequences of any error; the pilot's output is an evaluation report, not a large-scale executive commitment.

**Potential Risks:**

- **Custodian default or operational disruption:** Mitigation: the primary custodian and the Independent Custody Oversight (Section 3.1), the risk-based Damage Compensation Reserve Fund (Section 3.1), and full-value physical asset insurance (Section 3.1).
- **Limited liquidity in a small secondary market:** the number of participating traders may be limited. Mitigation: the redemption mechanism (Sections 5 and 5.1), including the pre-agreed funding source, the liquidity buffer, the named backstop, and the anti-run mechanism.
- **Temporary suspension due to force majeure:** Mitigation: the protocol under Section 8.1, including suspension of up to 12 months and the right to withdraw without penalty thereafter.
- **Redemption funding failure:** the funding source named under Section 5.1 may prove unable to pay. Mitigation: the pre-go-live liquidity test, the named buffer and backstop, the redemption queue, and the stop condition in Section 2.6, item 7. The government does not fund redemptions.

---

## 13. Soft Failure Protocol

**Purpose:** to ensure the pilot's continued operation under pressure, without a sudden shock to stakeholders — a system that, when it encounters a problem, does not collapse abruptly but instead responds slowly and predictably, allowing room for correction.

### 13.1 Failure in the Public Trust Layer

In the event of negative news or influential rumors concerning the pilot, a three-member response committee (a representative of the host government, a representative of the Implementation Partner, and a communications specialist) shall convene within 48 hours and issue a clarifying public statement through official channels within 72 hours. Should the trust crisis persist, marketing and promotional activity may be paused for up to 30 days, without suspending trading or investors' redemption rights (Section 5).

### 13.2 Failure in the Technical Layer (Registry Infrastructure Disruption)

Should the registry system (Section 3.2) experience a disruption lasting more than 24 hours, the following regime applies. **The seven-day paper-trading rule in Version 2.2 is replaced in full; paper trading is not permitted.**

**The shared offline protocol.** The protocol below is the single shared protocol for the Framework and the Operational Companion: it is stated once here and extended in operational detail in the Operational Companion, Section 13.5, and mirrored in Section 15.3 of the Companion. The identifiers, log, and verification steps defined here are the shared ones.

1. **Halt new trades and new issuance.** New trades and new issuance are halted immediately; nothing is entered into the registry and no new token is issued while the disruption continues.
2. **Offline intake only, with a unique transaction/request ID.** Requests received during the disruption are recorded only in the offline log in item 3. Every request is assigned a single **unique transaction/request ID** at intake, in the form stated before go-live. No two requests share an ID, and no request is recorded without one. A request bearing an ID already in the log is a duplicate (item 5).
3. **The offline log: sequentially numbered, dual-signed, hash-chained, timestamped.** The offline log is a single append-only log. Each entry contains: its sequential number (without gaps); the unique transaction/request ID; the request type; the holding and quantity; the parties, by attestation reference only (Section 3.3), with no raw identity data; a **trusted timestamp** — a time from a source independent of the recording party, specified before go-live; the **verifiable digital signatures** of two authorized persons, each signing with a key on file with the regulator; and a **hash-chain value**: each entry records the hash of the previous entry with its own contents, so any later alteration breaks the chain. The log records the request; it does not execute it. No other record of intake is kept.
4. **No settlement, no transfer of title, no redemption payment.** Until reconciliation under item 7, there is no settlement, no transfer of title, and no redemption payment. Redemption rights remain in force (Section 5), but no payment is made until the registry is reconciled and verified. The 10/45-day maximums run from reconciliation, and the delay and revised dates are disclosed.
5. **Duplicate-request control.** No request is executed twice: (a) an entry whose ID already appears in the log is a duplicate and is void; (b) a gap or repeated number is a discrepancy for verification; (c) a duplicated or altered entry breaks the hash chain; (d) because nothing is settled, transferred, or paid during the disruption, a duplicate cannot produce a duplicate settlement, transfer, or payment.
6. **Conflict-resolution rules on return.** Where two entries conflict, at reconciliation: (a) the earlier trusted timestamp prevails; (b) where timestamps are equal or indistinguishable, the lower sequential number prevails; (c) a redemption request prevails over a trade request for the same tokens, because the redemption right is never suspended (Section 8.1); (d) an entry not in the log, not dual-signed, or breaking the hash chain has no effect; (e) every conflict and the rule applied are recorded in the verification report.
7. **Independent reconciliation before resumption.** Before trading resumes, the log is independently verified against the registry by a party appointed by the regulator: the verifier checks the hash chain end to end, confirms every entry is sequentially numbered without gaps, dual-signed, and timestamped, confirms no entry is missing, duplicated, or inconsistent, applies items 5 and 6, and reports in writing. Trading resumes only after verification and the regulator's confirmation. Only verified entries are migrated into the registry.
8. **Maximum recovery and handover.** The maximum recovery period is **7 business days**; beyond that, the matter is handed to the emergency protocol in Section 8.2, including the Interim Trustee.
9. **T+2 suspended and disclosed.** The T+2 ceiling is suspended during the disruption and the suspension disclosed without undue delay.
10. **Double-spending prevention.** Items 5 and 7 are the operative controls; their effect is that no token can be spent, transferred, or redeemed twice.

### 13.3 Soft Failure Test During the Pilot

Once during the pilot period, a simulation exercise involving a limited failure scenario (such as a temporary loss of access to the registry system) shall be conducted. The results of this exercise will form part of the pilot's periodic reporting. The exercise must test the halt-and-offline-log regime in Section 13.2, including the unique transaction/request IDs, the dual-signed hash-chained log with trusted timestamps, the duplicate-request control, the conflict-resolution rules, and the independent verification before resumption.
---

## Appendix: Version History

Version 2.4.1 (4 December 2026) is an errata and correction release. It records the Interim Trustee appointment correction, unifies the official document name and attribution form, rewrites Section 10.2(c) jurisdiction-specifically, source-audits Section 10, aligns and qualifies the government-revenue wording, adds custodian liability-insurance requirements and residual-loss wording, and moves detailed version history from the Preface to this Appendix. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026.

Version 2.1 (24 November 2026) closes gaps identified in an independent review of Version 2.0: pilot success criteria and stop conditions (Sections 2.5–2.6), independent pilot evaluation (Section 2.7), data protection and cybersecurity (Section 3.5), a legal-rights and asset-linkage model (Section 4.4), a mandatory per-pilot redemption specification (Section 5), a pilot governance matrix (Section 7.5), and a regulatory change log (Section 10.4); it phases the pilot into two stages (Section 12); and it renames the second custody role (Independent Custody Oversight, Section 3.1) and distinguishes the three levels of dispute resolution (Section 3.3).

Version 2.2 (24 November 2026) corrects five issues in Version 2.1: it separates the Phase A gate criteria from the pilot-completion criteria (Section 2.5); corrects the pilot governance matrix so operational accountability rests with the licensed operator of each activity (Section 7.5); harmonizes the attribution provisions (Preface, Section 6.2, Concluding Note); removes overstatements in the benefits section (Section 11); and states the basis for the 0.5% pilot escrow ratio (Section 3.1).

Version 2.3 (1 December 2026) addresses an independent strict critique of Version 2.2: it repairs the Section 2.5 success-criteria table and separates the Phase A gate from the pilot-completion gate; makes the Section 5 redemption timelines conditional maximums and adds Section 5.1 (Redemption Liquidity Requirement) with a designated liquidity backstop; retires the 0.5% flat rate as the sole rule for the Damage Compensation Reserve Fund, replacing it with a risk-based minimum in Section 3.1, and deletes the EU Deposit Guarantee Directive analogy; requires a per-asset Co-Ownership Deed for residential or fractional assets (Section 4.1), restricting housing gradual ownership to Phase B and the operational phase; defines the Interim Trustee in Section 8.2; replaces the seven-day paper-trading rule in Section 13.2 with a halt-and-offline-log regime; adds Section 3.6 (Token-Native Minimum); adopts a verifiable-attestation model for identity and AML/KYC (Sections 3.3 and 3.5); reframes "minimal legislative change" as minimal for the pilot, not for scale (Sections 1, 10, and 11); and updates the Singapore simulation in Section 12. No section of Version 2.2 has been silently dropped.

Version 2.4 (1 December 2026) completes seven items left open by Version 2.3: (a) the bankruptcy-remoteness model in Section 4.4 — in whose name the asset is held, the priority order on issuer insolvency, whether the asset is remote from the bankrupt estate, and the custodian-succession procedure — stated as jurisdiction-dependent, requiring local-counsel confirmation per pilot; (b) a standard Risk Add-on formula in Section 3.1, labelled PROPOSED, with a worked example on the Singapore pilot asset, including simultaneous events; (c) the offline double-spending protocol in Section 13.2 as a single shared protocol with the Operational Companion, Section 13.5 — unique request identifiers, trusted timestamping, a hash-chained log, verifiable signatures, conflict rules, and independent reconciliation; (d) a full compliance matrix in Section 10 (seven areas, per jurisdiction), retaining the three gating items for scale; (e) long-term governance in Section 7.3, with or without a Foundation; (f) in Section 8.1, which obligations may be suspended for up to 12 months and which rights never can, and a reconciliation of Section 9 severability with the non-binding Framework and binding issuance contracts; and (g) the cybersecurity criteria in Section 3.5 as a regulator-verified pre-go-live checklist, citing only standards already in Version 2.3 or labelled as proposed. It also corrects the citation of the United Kingdom Property (Digital Assets etc) Act 2025, which received Royal Assent on 2 December 2025 and came into force that day. No section of Version 2.3 has been silently dropped, and no design decision of Version 2.3 has been reversed.

---

## Concluding Note

This Framework is published as a public, open standard. It is offered to governments, regulators, companies, and the public in the hope that it will be used, tested, adapted, and improved. Feedback, corrections, and contributions are welcome; future development of the Framework is a matter for its adopters.

The author's name remains attached to this Framework through the attribution requirement in Section 6 — permanently, on every use and every derivative — unless the author himself requests its removal from a particular version under Section 6.6.

**End of Document — Version 2.4.1, Public Release Edition (Errata)**

*RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan — Version 2.4.1 · CC BY 4.0 · 4 December 2026*
