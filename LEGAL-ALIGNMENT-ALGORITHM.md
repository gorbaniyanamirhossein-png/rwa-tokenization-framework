# Legal Alignment Algorithm — Clause-by-Clause International Legal Alignment

## RWA Tokenization Framework, Version 2.5

**Founder:** Amirhossein Gorbaniyan
**Status:** Open, non-binding proposal. Licensed CC BY 4.0.
**Companion documents:** RWA Tokenization Framework v2.5 (the "Framework") and RWA Tokenization Framework — Operational Companion v2.5 (the "Companion").
**Access date for all references in Section 13:** 18 December 2026.

> **What this document is, and is not.** This document specifies a verifiable procedure for testing, clause by clause and jurisdiction by jurisdiction, whether a proposed implementation of the Framework can be carried out under the law already in force in a host jurisdiction, and if so on what conditions. Alignment is a procedure, not a guarantee of legality. Nothing in this document is legal advice, a legal opinion, a regulatory approval, or evidence that any implementation has been live-tested, endorsed, authorized, or adopted by any government, regulator, court, or institution. The Framework is not law in any jurisdiction. A completed alignment exercise does not make an issuance lawful; only compliance with host law, as confirmed by qualified local counsel and, where required, by the competent regulator, can do that. A correct run of this algorithm can end in **NO-GO**. That outcome is a success of the procedure, not a failure of it: it means an unlawful or unprovable design was stopped before holders were exposed.

---

## 1. Purpose, status, and limits

### 1.1 Purpose

The Framework is deliberately jurisdiction-neutral. It describes token models, holder rights, custody, registry, redemption, governance, and emergency procedures in terms intended to be implementable under existing law where possible, and to identify honestly where new legislation, a license, or a sandbox permission would be required. Jurisdiction-neutral drafting creates a specific risk: a neutral clause may, in a host jurisdiction, (a) describe a regulated activity requiring a license the operator does not hold, (b) promise a proprietary right host property law does not recognize in that form, (c) conflict with mandatory insolvency, consumer, data, tax, or sanctions law, or (d) depend on a register, title system, or finality rule that does not exist there. This algorithm closes that gap auditably. For each material clause, jurisdiction, asset, and activity set, it requires the implementer to:

1. state the clause as a testable proposition;
2. classify the token and each activity under host law first, before choosing any regulatory route;
3. identify the governing host-law source from primary materials;
4. record an outcome — ALIGNED, ALIGNED-WITH-CONDITIONS, REQUIRES-AMENDMENT, or NO-GO — with evidence grade, source, condition or amendment, counsel sign-off, and review date;
5. stop issuance until every material clause has passed the sign-off gates in Section 9.

### 1.2 Status of the Framework and of alignment conclusions

The Framework and Companion are open proposals. They bind no one by themselves. Binding obligations arise only from instruments that host law recognizes: statute, regulation, license conditions, a regulator's permission or sandbox terms, and contracts such as an Implementation Agreement and issuance terms that are enforceable under their governing law. An alignment register entry is a record of analysis. It is not a filing, not a no-action letter, and not a substitute for either.

Alignment conclusions are also time-bound and fact-bound. A conclusion reached for one asset, one issuer structure, one holder class (for example, professional investors only), one transfer model (for example, permissioned, whitelisted holders), and one set of marketing materials does not transfer to a different asset, retail distribution, bearer-like transferability, or a yield promise added later. Any material change to facts reopens the affected tests (Section 10).

### 1.3 Limits

- **No guarantee.** Courts and regulators decide classification and enforceability. Counsel opinions reduce uncertainty; they do not eliminate it. Novel structures carry residual risk even after full alignment.
- **Local counsel gate.** No material clause may be marked ALIGNED or ALIGNED-WITH-CONDITIONS for a host jurisdiction without sign-off by counsel qualified in that jurisdiction (Section 9). Desk research by the implementer, however careful, is preparatory work, not sign-off.
- **NO-GO is possible and binding within the procedure.** If a material clause is NO-GO and cannot be amended into compliance without destroying a core holder protection, the implementation must not proceed in that jurisdiction in that form. Proceeding anyway is outside the Framework, and must not be described as Framework-aligned.
- **International standards are not host law.** The instruments in Section 13 (IOSCO, FSB, FATF, CPMI-IOSCO, UNIDROIT, UNCITRAL, Basel Committee, HCCH, ICMA) inform the tests. With the limited exception of a treaty in force for the host state, they do not themselves authorize, prohibit, or classify anything. Section 6 grades them accordingly.
- **Sanctions and export controls are hard constraints.** No alignment outcome may be used to route around sanctions, export-control, or anti-money-laundering law. Section 5, Step 13 is a stop test, not a balancing test.

## 2. Norm hierarchy and conflict rules

### 2.1 Hierarchy

Where sources conflict, the following order governs. A lower source never overrides a higher one.

| Rank | Source | Examples |
|---|---|---|
| 1 | Host constitution and statute, including directly applicable supranational law where the host system gives it that effect | Securities act, companies act, property and insolvency statutes, AML statute, data protection statute; in the EU, a regulation such as MiCA within its scope |
| 2 | Regulation, rule, and subordinate legislation made under statute; binding regulatory technical standards | Prospectus and market-abuse rules, custody rules, reporting rules |
| 3 | License conditions, regulator permissions, sandbox terms, and binding directions addressed to the operator | Capital markets services license conditions, sandbox testing parameters and exit conditions |
| 4 | Implementation Agreement and issuance terms, to the extent enforceable under their governing law | Token terms, custody agreement, registry rulebook incorporated by contract |
| 5 | Framework and Companion | This algorithm, token models, holder-protection principles |
| 6 | Industry guidance and international soft-law standards | IOSCO and FSB recommendations, UNIDROIT Principles, ICMA FAQs, market practice |

Rank is about authority, not importance: a rank-6 standard (for example, FATF Recommendation 15) often predicts rank-1/2 host law enacted to implement it, but the register must cite the host law. Private international law sits across the hierarchy: which jurisdiction's rank-1 law governs proprietary, contractual, and insolvency questions is itself a legal question, and a rank-4 governing-law clause cannot displace mandatory host law or the law governing title to a situated asset.

### 2.2 Stricter-rule-wins

Where two applicable rules can both be complied with, comply with both; the stricter requirement sets the operating standard. Examples: if host AML law sets a lower identification threshold than the Framework's attestation model, host law governs identification and the Framework model may add, but not subtract, controls. If the Framework requires a holder protection stricter than host law (for example, a redemption disclosure or a reserve floor), the stricter Framework term may be retained by contract, provided it does not mislead holders about statutory protection that does not exist. Stricter-rule-wins never permits a contract term that waives a mandatory holder or consumer right.

### 2.3 Conflict rules

1. **Illegality:** if a Framework clause requires or assumes conduct that host law prohibits, the clause is REQUIRES-AMENDMENT if a lawful equivalent exists, otherwise NO-GO (Section 8).
2. **Impossibility:** if a clause assumes an institution or legal effect that host law does not provide (for example, statutory settlement finality for a private registry, or title transfer by token transfer alone for registered land), it must not be simulated by wording. The register records the missing institution, and the design must route around it or stop.
3. **Ambiguity:** if host law is genuinely unsettled on a material point, the outcome is at best ALIGNED-WITH-CONDITIONS, with the condition naming how uncertainty is contained (restricted holder class, capped pilot, regulator engagement, explicit risk disclosure, exit right). Ambiguity must never be recorded as ALIGNED.
4. **Framework-internal conflict:** if Framework and Companion conflict, the provision more protective of token holders applies until reconciled by a publicly logged erratum, per the Framework preface. The register records which provision was applied.
5. **Cross-border conflict:** if two jurisdictions' mandatory laws impose inconsistent requirements on the same act (for example, data localization versus a foreign disclosure duty), the act must be structured to satisfy both, restricted so the conflict does not arise, or not performed. Choosing the more convenient law is not an alignment outcome.

## 3. Clause inventory

### 3.1 ID scheme

Every testable proposition in the Framework and Companion receives a stable ID before any jurisdiction work begins:

- **RWA-F-\<section\>.\<paragraph\>** for Framework clauses, e.g. `RWA-F-4.1` (fungible token model), `RWA-F-4.4.1` (bankruptcy-remoteness model), `RWA-F-5.1` (redemption liquidity).
- **RWA-C-\<section\>.\<paragraph\>** for Companion clauses, e.g. `RWA-C-2.6` (reserve activation), `RWA-C-4.4` (verifiable-attestation identity model).
- Suffixes for sub-propositions where one paragraph contains several testable claims: `RWA-F-4.4.1(a)`, `(b)`, and so on. Each sub-proposition is tested separately; a paragraph must not receive a single outcome if its parts fare differently.
- IDs are never reused. If a clause is deleted in a later Framework version, its ID is retired and the inventory records the retirement. If a clause is materially rewritten, it keeps its ID with a version tag, e.g. `RWA-F-4.1@v2.5`, and prior register entries remain attached to the earlier tag.

### 3.2 Inventory table template

| Field | Content |
|---|---|
| Clause ID | As above, with version tag |
| Source document and section | Framework or Companion, section number |
| Proposition | One sentence, in testable form: who must/must not/may do what, for whom, with what legal effect claimed |
| Claimed legal effect | Contractual right / proprietary right / regulated activity / disclosure / governance / operational |
| Actors | Issuer, custodian, registry operator, market operator, holder, trustee, appraiser |
| Materiality | M1, M2, or M3 (Section 3.3) |
| Tests triggered | Step numbers from Section 5 |
| Dependencies | Other clause IDs that must pass first (for example, classification before licensing) |

The inventory is complete only when every normative sentence is inventoried or marked non-normative with a reason. Sentences a reasonable holder could read as a promise ("holders own the asset") are normative and must be inventoried.

### 3.3 Materiality grading

- **M1 — material:** affects holder rights, title, redemption, insolvency outcome, licensing perimeter, AML/sanctions compliance, consumer protection, or the lawfulness of issuance or transfer. M1 clauses require grade A or B evidence (Section 6), local counsel sign-off, and a sign-off gate before issuance.
- **M2 — significant:** affects disclosure quality, governance, fees, valuation, data handling, or operational resilience, without directly determining title or lawfulness. M2 clauses require grade A, B, or C evidence and counsel review; sign-off may be batched by topic.
- **M3 — minor:** presentational, definitional, or purely internal procedure with no external legal effect. M3 clauses may rest on grade C or D evidence and implementer review, recorded as such.

Materiality is graded per jurisdiction and per fact pattern, not once globally. A data clause that is M2 in one jurisdiction may be M1 where data law imposes localization or criminal liability. Downgrading materiality to reduce evidence burden is a register defect and must be treated as an audit finding.

## 4. Jurisdiction profile template

No clause testing begins until a jurisdiction profile exists for the host jurisdiction and for every other jurisdiction whose law is engaged (asset situs, issuer incorporation, custodian location, holder residence targeted, registry operation, governing law). The profile is a research record, not a conclusion.

| Block | Minimum content |
|---|---|
| Legal family and sources | Common law / civil law / mixed / other; hierarchy of sources; role of precedent; official gazette and consolidated statute source; official language(s) and which text prevails |
| Securities and financial-services perimeter | Statutory definitions of security / financial instrument / capital markets product / collective investment scheme / derivative; offer and prospectus regime and exemptions; market operator, intermediary, adviser, and custodian licensing; sandbox or pilot regime if any, with statutory basis |
| Payments, e-money, and crypto-asset perimeter | E-money and payment-services licensing; crypto-asset / digital payment token / virtual asset definitions; stablecoin rules if any; boundary rules between securities, payments, and crypto-asset regimes |
| Property and title system | Categories of property; whether digital assets can be objects of property rights and on what authority; title registration for the relevant asset class; transfer formalities; security interests and perfection; trust or equivalent segregation devices and their recognition |
| Insolvency | Issuer, custodian, and intermediary insolvency regimes; client-asset segregation and its insolvency effect; stays, clawback, and preference rules; resolution regime if banks or FMIs are involved |
| AML/CFT and sanctions | Obliged entities; customer due diligence; travel-rule implementation and threshold; licensing/registration of virtual asset service providers; sanctions lists and licensing authorities; reporting duties |
| Market integrity and consumer | Market abuse, insider dealing, misleading statements; retail distribution restrictions; appropriateness/suitability; unfair terms; cooling-off and redress; advertising rules |
| Data and cybersecurity | Personal data law, lawful bases, cross-border transfer rules, localization, breach notification, retention; cybersecurity and operational-resilience rules for regulated entities |
| Tax | Characterization of token issuance, holding, transfer, redemption; withholding; VAT/GST treatment; reporting (including crypto-asset reporting regimes where enacted); stamp or transfer taxes on the underlying asset |
| Courts, arbitration, enforcement | Competent courts; arbitration enforceability and any non-arbitrable subject matter; recognition of foreign judgments and awards; regulator enforcement powers and penalties |
| Official sources | For each block: official URL, publisher, consolidation date, access date. Secondary sources are listed separately and graded D |

A "no specific law" profile entry must satisfy Section 6.4 (sources, language, date). "Tokenization is unregulated" is almost always false — general securities, property, AML, consumer, and data law usually applies — and must not appear.


## 5. The algorithm

The algorithm is deterministic in order, not in outcome: the same inputs, evidence, and counsel judgments must produce the same register, and any divergence must be traceable to a recorded difference in facts, evidence grade, or legal judgment. Steps run in sequence. A step that produces NO-GO for an M1 clause stops dependent steps for that clause; the register records the stop rather than filling downstream rows with speculation.

**Step 0 — Freeze the fact pattern.** Inputs: asset description and situs; issuer and custodian legal forms and jurisdictions; token rights in draft issuance terms (income, redemption, delivery, voting, transfer restrictions); holder class and marketing channels; transfer model (permissioned or open, whitelisting, secondary trading venue); settlement asset; data flows; fee model. Output: a dated fact-pattern memorandum with a hash. Decision point: if any element is "to be decided," every test depending on it is provisional and cannot pass a sign-off gate.

**Step 1 — Inventory and grade clauses.** Apply Section 3. Output: clause inventory with materiality and triggered tests.

**Step 2 — Build jurisdiction profiles.** Apply Section 4 for host and engaged jurisdictions. Output: profiles with official sources and access dates.

**Step 3 — Classification test.** For the token as documented (not as marketed, and not as intended), determine under each engaged jurisdiction whether it is, or could be treated as, one or more of: security / financial instrument / capital markets product; unit in a collective investment scheme; derivative; e-money or payment instrument; crypto-asset / digital payment token / virtual asset under a bespoke regime; commodity or warehouse-receipt-type document of title; contractual claim only; proprietary right in the token itself; proprietary interest in the underlying asset. Classification is substance-over-form: rights conferred, pooling, management by others, expectation of return, negotiability, and transferability decide, not the label "FT," "NFT," "utility," or "real-world asset." Output: classification memorandum per jurisdiction, listing each candidate category, the statutory elements, element-by-element mapping to token rights, and a conclusion with residual-uncertainty note. Decision point: if classification is genuinely contestable between a licensed and an unlicensed category, the design must either obtain regulator engagement (Step 15), restrict facts until one category clearly applies, or proceed on the more regulated classification. Choosing the lighter category because it is cheaper is prohibited.

**Step 4 — Licensing perimeter test.** For each actor and each activity (issuance/offer, dealing, arranging, operating a trading venue, custody/safekeeping, registry operation where regulated, advice, payment services, e-money issuance, virtual asset services), determine whether a license, authorization, registration, recognition, or exemption is required, and whether the proposed actor holds it or can obtain it before launch. Output: perimeter table (actor × activity × license/exemption × evidence). Decision point: an activity that requires a license no participant holds, with no realistic path to obtaining it before issuance, is NO-GO for that structure.

**Step 5 — Property, title, and register-hierarchy test.** Determine: (a) what the holder owns — token, claim against issuer, beneficial interest under trust, co-ownership share in the asset, or a document-of-title entitlement; (b) which register is legally authoritative for which right (land/title register, warehouse records, issuer register, securities account, distributed ledger), and the hierarchy if registers diverge; (c) how transfer of the token does or does not transfer each right, including formalities, notice, registration, and delivery; (d) how security interests over tokens and over the underlying asset are created, perfected, and prioritized; (e) conflict-of-laws analysis for proprietary issues, including, where securities are held with an intermediary, whether the HCCH Securities Convention applies in the relevant states and what law it designates, and the UNIDROIT Principles' applicable-law and control analysis as soft-law guidance. Output: title memorandum with register-hierarchy diagram in text form. Decision point: marketing or terms that claim direct asset ownership where law gives only a contractual claim is REQUIRES-AMENDMENT at minimum; if the Framework clause cannot be operated truthfully in that jurisdiction, NO-GO.

**Step 6 — Insolvency and bankruptcy-remoteness test.** Model, under host insolvency law, the failure of issuer, custodian, registry operator, market operator, and any trustee or special-purpose vehicle, separately and in combination. For each: are the underlying asset and client tokens segregated from the insolvent estate, on what statutory or trust basis, with what perfection and record-keeping conditions; what stays, clawbacks, or recharacterization risks apply; who can give instructions during insolvency; how holders prove claims and in what priority; what happens to redemption liquidity and the Damage Compensation Reserve Fund. Output: insolvency scenario table. Decision point: if holder assets would fall into an operator's general estate and no lawful segregation mechanism is available, clauses promising asset-backing are NO-GO in that structure.

**Step 7 — AML/KYC, CFT, and sanctions-screening test (FATF).** Map host implementation of the FATF Recommendations, in particular Recommendation 15 and its Interpretive Note for virtual assets and virtual asset service providers, customer due diligence, record-keeping, suspicious-transaction reporting, targeted financial sanctions screening, and the travel rule for transfers (originator and beneficiary information, thresholds as enacted locally — FATF permits a de minimis threshold; host law decides). Determine which actors are obliged entities, how the Framework's verifiable-attestation identity model satisfies (or fails) host identification and verification duties, how self-hosted wallets and peer-to-peer transfers are treated, and how screening is performed and evidenced. Output: AML control mapping (duty × obliged actor × control × evidence). Decision point: a transfer model that makes travel-rule or sanctions screening impossible in practice (for example, unrestricted bearer transfer to unidentified holders where host law requires identification) is NO-GO for that model, however elegant the cryptography.

**Step 8 — Market-integrity and consumer test (IOSCO).** Test offer disclosure, ongoing disclosure, conflicts of interest (including vertical integration of issuance, trading, custody, and valuation), market manipulation and insider-dealing controls, order handling, custody and client-asset protection, operational and technological risk, retail appropriateness and distribution, advertising, and complaints/redress, against host law informed by IOSCO's 18 recommendations for crypto and digital asset markets and its tokenization findings (legal uncertainty, interoperability, settlement-asset, and operational risks). Output: conduct and disclosure checklist with clause-level outcomes. Decision point: retail distribution of an illiquid, hard-to-value asset without host-law-compliant disclosure and appropriateness controls is NO-GO for retail; restricting to professional holders is a condition, not a workaround to be marketed around.

**Step 9 — FMI and settlement test (PFMI, where applicable).** Determine whether any component is, or functions as, a financial market infrastructure: payment system, central securities depository, securities settlement system, central counterparty, or trade repository. If so, test against host implementation of the CPMI-IOSCO Principles for Financial Market Infrastructures, in particular Principle 1 (legal basis), settlement finality, segregation and portability, default management, operational risk, and disclosure. If no component is an FMI, record why, and still test settlement finality as a contractual and property question: when is a transfer final, when can it be reversed, who bears loss on erroneous or fraudulent transfer, and what happens on ledger halt or fork. Output: FMI applicability memorandum and finality analysis.

**Step 10 — Private-law and control test (UNIDROIT).** Using the UNIDROIT Principles on Digital Assets and Private Law as soft-law guidance (they are legislative guidance and best practice, not binding law unless implemented), test: whether the token is capable of being subject to control; how control is established, transferred, and evidenced; custody models (direct, intermediated, omnibus) and holder rights in each; innocent-acquisition and priority rules; secured transactions using tokens as collateral; and treatment in insolvency. Output: control and custody memorandum.

**Step 11 — Electronic transferable record test (UNCITRAL MLETR).** Where the token or an associated record is intended to function as a transferable document or instrument (bill of lading, warehouse receipt, bill of exchange, promissory note), test against host law, including whether the host has enacted legislation based on or influenced by the UNCITRAL Model Law on Electronic Transferable Records (adopted 13 July 2017), and if so its scope and exclusions. MLETR functional equivalence requires a reliable method to identify the record, render it capable of control from creation to expiry, and retain integrity; control is the functional equivalent of possession. MLETR does not change the substantive law of transferable documents, and its text contemplates exclusion of securities and other investment instruments — a token classified as a security in Step 3 must not be routed through an MLETR analysis to escape securities law. Output: ETR applicability note. Decision point: if host law does not recognize the electronic record as a document of title, delivery and title claims depending on it are REQUIRES-AMENDMENT or NO-GO.

**Step 12 — Prudential test (Basel SCO60, where banks are involved).** Where a bank will hold, custody, finance, or make markets in the token, or accept it as collateral, determine the expected prudential classification under host implementation of the Basel Framework chapter SCO60 (Cryptoasset exposures): Group 1a tokenized traditional assets and Group 1b effectively stabilized cryptoassets that meet all classification conditions, versus Group 2 assets that fail any condition and attract conservative capital treatment and exposure limits. The test records which classification conditions (legal rights, redemption, network and infrastructure risks, regulated entities in the chain, and others as specified in SCO60) the design meets, fails, or cannot evidence. Output: prudential classification worksheet, or a recorded statement that no bank involvement is proposed.

**Step 13 — Data, privacy, and cybersecurity test.** Map personal data processed (identity attestations, wallet-holder linkage, travel-rule data, registry records), lawful bases, data-minimization (in particular, personal data must not be written to an immutable public ledger where host law gives erasure or rectification rights that cannot then be honored), cross-border transfers, retention, breach notification, and holder rights. Test cybersecurity and operational-resilience duties applicable to regulated actors, key management, and incident response against host requirements. Output: data-flow register and control mapping.

**Step 14 — Tax test.** Determine characterization and consequences for issuer, custodian, and holders (resident and, where targeted, non-resident): issuance, income/yield, transfer, redemption, delivery of the underlying asset, withholding, VAT/GST, transfer taxes, and reporting obligations, including any enacted crypto-asset reporting regime. A structure whose economics depend on a tax characterization counsel cannot support is REQUIRES-AMENDMENT or NO-GO. Output: tax memorandum summary.

**Step 15 — Sanctions, export-control, and regulator-engagement test.** Screen the asset, parties, jurisdictions, technology, and payment rails against applicable sanctions and export-control regimes (host, and any other regime with jurisdiction over participants or the settlement currency). Separately, determine what regulator engagement is required or prudent before issuance: license application, sandbox admission, prospectus approval, notification, no-action or interpretive request, or documented decision that no engagement is required and why. Output: sanctions screening record and engagement log. Decision point: a sanctions or export-control prohibition affecting a material element is NO-GO; it cannot be conditioned away.

**Step 16 — Clause outcomes and register completion.** Assign each clause-test pair an outcome under Section 7, with evidence grade and source. Output: completed alignment register for the jurisdiction.

**Step 17 — Conflict resolution and amendment.** Apply Section 8 to every REQUIRES-AMENDMENT and NO-GO row: lawful equivalent, holder protection, challenge/vote/exit where holders already exist, deadline.

**Step 18 — Sign-off gates.** Apply Section 9. No issuance, offer, or admission to trading before gates pass for all M1 clauses.

**Step 19 — Publication and monitoring.** Publish the public alignment register summary (Section 9.3), set review dates, and enter the implementation into change monitoring (Section 10).

Classification determines which licensing, disclosure, and prudential regimes apply; property/insolvency analysis determines whether holder promises are true; AML, data, tax, and sanctions tests determine whether the model can lawfully operate. Passing classification but failing segregation is not "mostly passed."

## 6. Evidence grading and source rules

### 6.1 Grades

| Grade | Source type | Examples |
|---|---|---|
| A | Primary law | Constitution, statute, directly applicable regulation, treaty in force for the host state, binding court decision |
| B | Regulator rule or license condition | Subordinate legislation, binding regulatory standards, license conditions, sandbox terms, binding directions |
| C | Regulator guidance | Official guidance, policy statements, frequently asked questions, supervisory expectations, ESMA/MAS-type guidelines |
| D | Secondary or commentary | Law-firm notes, academic writing, industry guidance (including ICMA FAQs), international soft-law standards not implemented in host law, press reporting |

International instruments are graded by their host-law status, not their prestige. FATF Recommendations as implemented in host AML statute: the statute is grade A, the Recommendations themselves grade D for host-law purposes (while remaining the interpretive reference). UNIDROIT Principles and MLETR as model/soft law: grade D until enacted, at which point the enactment is grade A and the model text is an interpretive aid. IOSCO, FSB, PFMI, and Basel standards: grade D until implemented through host law or regulator rules, then the implementing measure carries grade A or B.

### 6.2 Minimum grade per test

- Classification, licensing perimeter, property/title, insolvency, sanctions: **grade A required** for ALIGNED; grade B may support ALIGNED-WITH-CONDITIONS where the condition is a license or permission not yet obtained. Grade C or D alone can never support ALIGNED on an M1 clause.
- AML/KYC, market integrity/consumer, data, tax: grade A or B required for ALIGNED; grade C may explain how a duty is discharged in practice.
- FMI/settlement, prudential: grade A or B where host implementation exists; where the analysis is that PFMI/SCO60 does not apply, the non-applicability reasoning must cite the grade A scope provisions relied on.
- Private-law/control and ETR tests: grade A for any claim of legal effect; UNIDROIT/MLETR analysis is recorded as grade D supporting reasoning and must be labeled as such.

### 6.3 Primary-source and citation rules

1. Cite the primary text, not a summary of it. Press releases may prove that an instrument exists and its date; they do not prove its content.
2. Every citation records: exact title, issuer, date of adoption/publication, official URL (https, no tracking parameters), access date, and the specific provision relied on (article/section/principle number).
3. URLs must be copied verbatim from the official source as accessed. If a URL cannot be verified, the reference is downgraded or excluded and the gap recorded; URLs must never be reconstructed from memory or pattern.
4. Where the official text is not in a language the reviewer reads, cite the official text and record the translation relied on, who produced it, and that the official text prevails.
5. Archive a copy or a cryptographic hash (SHA-256) of each grade A/B source as accessed, with access date, so later reviewers can tell whether the law changed or the citation was wrong.
6. Consolidation status must be stated: as enacted, as amended to a stated date, or unofficial consolidation. EU regulations and directives must be distinguished: a regulation's direct applicability and a directive's transposition into member-state law are different evidence positions, and the register must cite the member-state law where the directive is the source.

### 6.4 Negative claims

Claims of absence ("no statute," "no license category," "no case law") must be bounded: sources searched, search terms or table of contents reviewed, language, and date. Form: "No [specific instrument] identified in [official sources] as of [date]." Unbounded negative claims are register defects. A bounded negative claim supports, at most, ALIGNED-WITH-CONDITIONS on an M1 clause, because absence of a specific statute usually means general law applies, and general law must then be tested.

## 7. Decision outcomes and the alignment register

### 7.1 Outcomes

- **ALIGNED:** the clause as written can be implemented as documented under host law, on grade-sufficient evidence, with counsel sign-off. No condition outstanding.
- **ALIGNED-WITH-CONDITIONS:** implementable if stated conditions are satisfied before or during operation (license obtained, holder class restricted, disclosure added, regulator notification made, segregation account opened). Each condition has an owner, evidence of satisfaction, and a deadline. Until satisfied, the clause does not pass the sign-off gate.
- **REQUIRES-AMENDMENT:** the clause as written conflicts with host law or overstates legal effect, but a lawful equivalent preserving the holder-protection purpose appears available. The amendment is drafted, re-tested, and recorded; the original clause must not be operated in that jurisdiction.
- **NO-GO:** the clause cannot lawfully or truthfully be implemented in that jurisdiction in that structure, or evidence sufficient to prove lawfulness cannot be obtained. NO-GO on an M1 clause blocks issuance in that structure.

Outcomes attach to clause-test-jurisdiction triples, not to the Framework as a whole. There is no global "aligned" status, and marketing must not imply one.

### 7.2 Register template

| Field | Content |
|---|---|
| Register ID | Sequential, stable |
| Clause ID and version | e.g. RWA-F-4.4.1(a)@v2.5 |
| Jurisdiction | Host (and engaged jurisdiction if different) |
| Test | Step number and name |
| Proposition tested | As inventoried |
| Evidence grade | A / B / C / D |
| Source | Exact title, issuer, date, provision, official URL, access date, archive/hash |
| Analysis | Element-by-element mapping; uncertainty stated |
| Outcome | ALIGNED / ALIGNED-WITH-CONDITIONS / REQUIRES-AMENDMENT / NO-GO |
| Condition or amendment | Text, owner, deadline, evidence of satisfaction |
| Counsel sign-off | Name/firm, qualification jurisdiction, date, scope and qualifications of opinion |
| Review date | No later than 12 months from sign-off (Section 10) |
| Status history | Prior outcomes and what changed |

The register is a controlled document: versioned, hash-chained or otherwise tamper-evident, with changes logged and prior versions retained. Deleting an adverse row is falsification, not editing.


## 8. Conflict resolution and severability with holder protection

### 8.1 Choosing the closest lawful equivalent

Where a clause is REQUIRES-AMENDMENT, the replacement is chosen by the following order of decision-makers and criteria:

1. **Host law decides what is possible.** Counsel identifies the set of lawful equivalents; options outside that set are not candidates, however faithful to the Framework text.
2. **Holder protection decides among lawful options.** Among lawful equivalents, choose the one that best preserves the economic substance and protective purpose of the original clause for holders, assessed from the holder's position, not the operator's convenience or cost. If equivalents trade off different holder interests (for example, liquidity versus segregation strength), the trade-off is disclosed in the register and in holder-facing documents.
3. **The operator proposes; counsel confirms lawfulness; the governance body under the Implementation Agreement approves.** The Framework author has no approval role in a specific implementation and must not be presented as having one.
4. **Regulator conditions prevail.** If a license or sandbox condition dictates the equivalent, that condition is recorded as the source (grade B) and the choice analysis is shortened accordingly.

### 8.2 Severability

If a clause or issuance term is held invalid or unenforceable in a jurisdiction: (a) the invalid provision is severed or read down to the minimum extent necessary, where host law permits; (b) the remaining provisions continue, provided the holder's core economic rights (asset claim, redemption, information, exit) remain substantially intact; (c) if severance would destroy a core right, the consequence is not silent continuation but a holder-protection event under Section 8.3 — suspension of new issuance, disclosure, and an exit or redemption offer on the closest lawful terms. Severability wording in issuance terms must be tested against host law (including consumer unfair-terms law, which may deny severance of unfair terms in some systems); boilerplate severability clauses are not self-proving.

### 8.3 Holder challenge, vote, and exit

Where holders already exist and a legal change, court decision, or alignment review requires amendment of their rights:

- **Notice:** holders receive plain-language notice of what changed, why, the legal source, and the effect on their rights, within the period stated in issuance terms and no later than any host-law deadline.
- **Challenge:** holders may challenge the amendment through the dispute mechanism in the issuance terms and, where host law provides, before the regulator or a court. The operator must not contract out of mandatory challenge or redress rights.
- **Vote:** amendments that materially reduce holder rights, change the asset claim, or alter redemption require the holder vote threshold stated in issuance terms, tested for enforceability under host law (including whether token-weighted voting is lawful and how conflicts of interest of large or affiliated holders are handled).
- **Exit:** a holder who does not accept a material adverse amendment must have an exit: redemption or sale back on terms no worse than the closest lawful equivalent of the pre-amendment position, within a stated window. If exit at that level is impossible (for example, asset illiquidity or insolvency stay), that impossibility, its legal basis, and the expected recovery process are disclosed immediately; illiquidity must not be discovered by holders only when they try to leave.
- **Deadline:** the amendment, vote, and exit timetable is fixed in the register when the triggering outcome is recorded, with a named owner. Open-ended "in due course" remediation of an M1 defect is treated as a continuing NO-GO for new issuance.

## 9. Sign-off gates

### 9.1 Gates

No issuance, public offer, admission to trading, or marketing that invites investment may occur until all of the following gates pass for the host jurisdiction and structure:

- **Gate 1 — Classification and perimeter:** Step 3 and Step 4 outcomes are ALIGNED or ALIGNED-WITH-CONDITIONS with conditions satisfied, supported by local counsel opinion. Licenses relied on are held, not merely applied for, unless host law expressly permits operation pending determination and that permission is cited at grade A/B.
- **Gate 2 — Holder rights truthfulness:** Steps 5, 6, 10, and 11 confirm that every holder-facing claim (ownership, asset-backing, segregation, delivery, settlement finality) is legally accurate as worded.
- **Gate 3 — Operating lawfulness:** Steps 7, 8, 13, 14, and 15 confirm AML, conduct, data, tax, and sanctions compliance can be performed in operation, with controls staffed and evidenced, not only designed.
- **Gate 4 — Regulator engagement:** every engagement identified as required in Step 15 is complete, and its outcome recorded accurately, including conditions imposed and questions left open.
- **Gate 5 — Disclosure consistency:** offer documents, website, and marketing are checked line-by-line against the register; no statement claims approval, endorsement, insurance, guarantee, or legal effect that the register does not support.

### 9.2 Counsel sign-off

Sign-off means a written opinion or memorandum from counsel qualified in the host jurisdiction, addressed to the operator (and, where obtainable, capable of being shown to the regulator), stating scope, facts assumed, law as of a date, conclusions per M1 clause or topic, qualifications, and residual uncertainties. A generic "structure is compliant" letter without clause-level scope does not pass Gate 1 or 2.

### 9.3 Public alignment register summary

Before issuance, the operator publishes a summary containing: jurisdiction and structure; clause IDs tested and outcomes by category; conditions outstanding and satisfied; licenses held (type, regulator, scope — not license numbers if host law restricts publication); counsel sign-off existence, date, and scope (not privileged content); review/expiry date; and a statement that alignment is a procedure, not a guarantee of legality, and that the Framework is a non-binding proposal not endorsed by any regulator.

## 10. Change monitoring

- **Review cycle:** the full register for a live implementation is reviewed at least every 6 months, and the jurisdiction profile refreshed from official sources.
- **Trigger events** requiring immediate targeted review: new or amended statute, regulation, license condition, or regulator guidance affecting a tested clause; court or tribunal decision on classification, property status, or insolvency treatment; sanctions designation affecting parties, asset, or rails; change in issuer, custodian, registry, or venue; change in token rights, holder class, marketing, or transfer model; security incident affecting control or records; tax law or ruling change.
- **Expiry:** an alignment conclusion expires 12 months after counsel sign-off at the latest, earlier if a trigger event affects it. Expired conclusions cannot support new issuance or new holder onboarding until refreshed. Existing holders are notified if expiry reflects a material legal change affecting their rights (Section 8.3).
- **Regulatory change log:** each implementation maintains a log binding Framework, Companion, and register together: date, jurisdiction, legal change and official source, clauses affected, outcome changes, amendments made, holder notice given, register version before and after. The log format follows the Framework Section 10.4 and Companion Section 8.4 templates; entries are append-only.
- **Versioning:** register versions are numbered and hashed; the public summary states the current version and hash. Framework or Companion amendments trigger re-inventory of changed clauses (Section 3.1) before they are relied on in a live implementation.

## 11. Worked examples

The examples are illustrations of method on stated hypothetical facts. They are not legal advice, not opinions on any real structure, and not evidence of any regulator's position. Register rows are abbreviated; a live register contains every field in Section 7.2.

### 11.1 Singapore pilot — aluminum warehouse fungible token (sample clauses)

**Hypothetical facts (Framework Section 12 simulation):** 500 tonnes of aluminum in a Singapore free trade zone warehouse, valued SGD 2,000,000; one issuer; 200,000 fungible tokens at SGD 10, minimum investment SGD 1,000; limited participants; controlled transfers; test redemption. The simulation does not represent endorsement, cooperation, or participation by the Monetary Authority of Singapore (MAS) or the Government of Singapore.

**Step 3 classification, in outline.** MAS guidance has consistently taken a substance-over-form approach: offers or issues of digital tokens may be regulated if the tokens are capital markets products under the Securities and Futures Act 2001 (SFA) — which includes securities, units in a collective investment scheme, and derivatives contracts — and MAS examines the structure, characteristics, and rights attached to the token. A warehouse token must therefore be mapped element-by-element: does it confer a share or debenture-like claim on the issuer, a unit in a collective investment scheme (pooling, management by the issuer/operator, holders without day-to-day control), a derivatives contract referencing aluminum prices, a document-of-title or delivery entitlement against the warehouse, or only a contractual claim? Fractional interests in a pooled, operator-managed warehouse asset offered to multiple investors point toward collective-investment analysis and must not be assumed away by calling the token a commodity token. Separately, digital payment token services under the Payment Services Act 2019 are relevant only if the token or associated services meet that Act's definitions (a digital payment token is, in outline, a unit-expressed digital representation of value, not denominated in or pegged to a currency, intended as a medium of exchange); an asset-referenced warehouse token is not assumed to be a digital payment token, and the analysis must be recorded either way. Counsel must also check the current MAS guidance position at the time of the pilot, since guidance is grade C and changes; the statute is grade A.

| Clause | Test | Evidence | Outcome (illustrative) | Condition / amendment |
|---|---|---|---|---|
| RWA-F-4.1 (FT model; fractional interests) | Step 3 classification (SFA capital markets product / CIS analysis) | A: SFA (Singapore Statutes Online). C: MAS digital token guidance | ALIGNED-WITH-CONDITIONS | Counsel opinion on CIS/securities classification on final terms; if capital markets product, offer only under an available SFA exemption or with registered prospectus; holder class restricted accordingly |
| RWA-F-3.3 (regulated market layer) | Step 4 licensing perimeter | A: SFA licensing provisions | ALIGNED-WITH-CONDITIONS | Each regulated activity (dealing, operating a market, custody where regulated) performed only by appropriately licensed persons or within a cited exemption; license scope evidenced before issuance (Gate 1) |
| RWA-F-4.4 (asset linkage) | Step 5 property/title | A: host property, sale-of-goods, warehouse, and trust law as advised | REQUIRES-AMENDMENT (illustrative) | If holders receive a beneficial interest under trust or a contractual delivery claim rather than direct co-ownership of identified aluminum, terms and marketing amended to say exactly that; register hierarchy stated (warehouse records vs ledger) |
| RWA-F-4.4.1(a) (bankruptcy remoteness) | Step 6 insolvency | A: host insolvency and trust/segregation law | ALIGNED-WITH-CONDITIONS | Segregation mechanism executed and perfected as counsel advises; custodian succession and holder claim process documented; untested aspects disclosed |
| RWA-C-4.4 (attestation identity) | Step 7 AML/KYC (FATF R.15 as implemented) | A/B: host AML statute and MAS notices as applicable | ALIGNED-WITH-CONDITIONS | Attestation model mapped duty-by-duty to obliged-entity requirements; travel-rule data flows for transfers implemented; no anonymous transfer path |
| RWA-F-5 (redemption) | Steps 6, 8 (liquidity, disclosure) | A/B as above | ALIGNED-WITH-CONDITIONS | Redemption liquidity source and limits disclosed; physical delivery in minimum lots only if warehouse and title law permit; no promise of continuous liquidity |

The teaching point: the pilot's small size (SGD 2,000,000) reduces loss exposure; it does not reduce classification, licensing, or title analysis. Exemptions, if relied on, are element-tested like licenses.

### 11.2 European Union — one clause at the MiFID II / MiCA boundary

**Clause:** RWA-F-10.1 (tokenized securities under existing law), tested for an EU member state on facts where the token confers rights equivalent to a bond (repayment of principal with interest) and is negotiable.

**Analysis.** Regulation (EU) 2023/1114 on markets in crypto-assets (MiCA), Article 2(4)(a), provides that MiCA does not apply to crypto-assets that qualify as financial instruments. Article 2(5) required ESMA to issue guidelines on the conditions and criteria for qualification as financial instruments; ESMA's Final Report of 17 December 2024 contains those guidelines, proceeding on technology neutrality: the technological format is not the determining factor, and tokenization of a financial instrument does not change its classification. Financial instruments are defined by reference to Directive 2014/65/EU (MiFID II), Article 4(1)(15) and Annex I, Section C (transferable securities, money-market instruments, units in collective investment undertakings, derivatives, and others), as transposed in the member state. On the stated facts, the bond-equivalent, negotiable token is analyzed as a transferable security: MiCA is excluded, and MiFID II authorization, prospectus, market-abuse, and custody/settlement regimes (as applicable, including any DLT pilot route if its conditions are met) govern instead. The register must cite the member-state transposition for MiFID II points (grade A) and MiCA itself as directly applicable regulation (grade A), with ESMA guidelines at grade C.

| Clause | Test | Evidence | Outcome (illustrative) | Condition / amendment |
|---|---|---|---|---|
| RWA-F-10.1 | Step 3 classification (MiFID II / MiCA boundary) | A: MiCA Art. 2(4)(a), 2(5); MiFID II as transposed. C: ESMA guidelines final report, 17 Dec 2024 | ALIGNED-WITH-CONDITIONS | Structure documented and operated as a financial instrument, not as a MiCA crypto-asset; no MiCA white paper substituted for securities disclosure; member-state counsel confirms transferable-security analysis on final terms, including negotiability and class-of-securities elements |

Boundary discipline: the same token with rights redesigned to remove bond equivalence would need a fresh Step 3 analysis (asset-referenced token, e-money token, or other crypto-asset under MiCA, or outside both regimes). Classification follows rights, and small rights changes move regimes.

### 11.3 United Kingdom — one clause on property status

**Clause:** RWA-F-4.4 (legal rights and asset linkage), tested for England and Wales on a claim that "the token is the holder's property."

**Analysis.** The Property (Digital Assets etc) Act 2025 (c. 29), in force on the day it was passed, 2 December 2025, provides in section 1 that a thing, including a thing digital or electronic in nature, is not prevented from being the object of personal property rights merely because it is neither a thing in possession nor a thing in action. Section 2(1) provides that the Act extends to England and Wales and Northern Ireland. It does not extend to Scotland, where property law is a separate system requiring separate analysis. The Act removes a categorical obstacle; it does not declare every token to be property, define digital assets, create a register, or decide title to any underlying real-world asset. Whether a specific token is an object of personal property rights, what rights the holder has against issuer and custodian, and whether the underlying asset is held on trust or otherwise segregated remain questions for general law, the issuance terms, and counsel opinion.

| Clause | Test | Evidence | Outcome (illustrative) | Condition / amendment |
|---|---|---|---|---|
| RWA-F-4.4 | Step 5 property/title (England and Wales) | A: Property (Digital Assets etc) Act 2025, ss. 1–2 | ALIGNED-WITH-CONDITIONS | Terms claim only what counsel confirms: token capable of being object of personal property rights is not equated with ownership of the underlying asset; asset claim, trust/segregation, and transfer effect stated separately; Scotland expressly excluded from this row and separately profiled if engaged |

## 12. Alignment scoring honesty

Coverage percentages are completeness metrics, never legality scores. "92% of inventoried clauses tested" describes how much of the inventory has register rows; it says nothing about whether the untested 8% contains the clause that makes issuance unlawful, and a single M1 NO-GO blocks issuance regardless of coverage. Accordingly:

- Report coverage as counts with denominators: clauses inventoried, clauses tested per jurisdiction, outcomes by category, M1 clauses outstanding. Percentages may accompany counts, never replace them.
- Never average outcomes into a composite "alignment score," grade jurisdictions by a single number, or present coverage with decimal precision implying measurement accuracy the procedure does not have.
- Weight by materiality in narrative: ten M3 passes do not offset one M1 failure, and summaries must lead with M1 status.
- State evidence-grade distribution. A register resting mainly on grade D commentary is weaker than one resting on grade A law, at identical coverage.
- Expired, provisional, and condition-outstanding rows are reported as such, not counted as passes.


## 13. References

All references verified from official sources; accessed 18 December 2026. "Covers / does not cover" states the use made of each instrument in this algorithm. Inclusion is not endorsement by the issuer of the Framework, and no instrument below makes the Framework law.

| # | Exact title (issuer, date) | Official URL | Covers / does not cover |
|---|---|---|---|
| 1 | *Policy Recommendations for Crypto and Digital Asset Markets: Final Report*, FR11/2023 (International Organization of Securities Commissions, 16 November 2023) | https://iosco.org/library/pubdocs/pdf/ioscopd747.pdf | 18 market-integrity/investor-protection recommendations for crypto-asset service providers. Does not classify tokens under host law; not binding. |
| 2 | *Tokenization of Financial Assets: Final Report*, FR/17/25 (International Organization of Securities Commissions, November 2025; published 11 November 2025) | https://www.iosco.org/library/pubdocs/pdf/IOSCOPD809.pdf | Findings on tokenization adoption and legal/interoperability/settlement/operational risks. Creates no regime; approves no model. |
| 3 | *FSB Global Regulatory Framework for Crypto-Asset Activities* — umbrella public note to accompany final framework (Financial Stability Board, 17 July 2023), comprising high-level recommendations for crypto-asset activities and markets and revised recommendations for global stablecoin arrangements | https://www.fsb.org/wp-content/uploads/P170723-1.pdf | "Same activity, same risk, same regulation" financial-stability baseline. Not a consumer/data/property code; CBDCs excluded; not self-executing. |
| 4 | *International Standards on Combating Money Laundering and the Financing of Terrorism & Proliferation* (FATF Recommendations, adopted February 2012; updated February 2025), including Recommendation 15 (New Technologies) and its Interpretive Note | https://www.fatf-gafi.org/content/dam/fatf-gafi/recommendations/Feburary%202025%20FATF%20Recommendations.pdf | Global AML/CFT standard; R.15 requires VASP regulation/licensing/registration and preventive measures including travel rule. Operator duties arise from host implementation. |
| 5 | *Updated Guidance for a Risk-Based Approach to Virtual Assets and Virtual Asset Service Providers* (Financial Action Task Force, 28 October 2021) | https://www.fatf-gafi.org/en/publications/Fatfrecommendations/Guidance-rba-virtual-assets-2021.html | Guidance on definitions, stablecoins, peer-to-peer risks, licensing, travel rule. Not the standard itself; check later revisions. |
| 6 | *Principles for Financial Market Infrastructures* (Committee on Payment and Settlement Systems — now CPMI — and International Organization of Securities Commissions, April 2012) | https://www.iosco.org/library/pubdocs/pdf/IOSCOPD377-PFMI.pdf | 24 principles for FMIs including legal basis and settlement finality. Applies via host implementation; a private registry is not automatically an FMI. Overview: https://www.bis.org/committees/cpmi/pfmi/overview |
| 7 | *UNIDROIT Principles on Digital Assets and Private Law* (International Institute for the Unification of Private Law; adopted by the Governing Council at its 102nd session, 10 May 2023; published 2023) | https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf | Soft-law guidance on control, linked assets, applicable law, custody, secured transactions, insolvency. Not binding unless implemented. Adoption record: https://www.unidroit.org/unidroit-principles-on-digital-assets-and-private-law-adopted-at-the-102nd-session-of-the-governing-council/ |
| 8 | *UNCITRAL Model Law on Electronic Transferable Records* (United Nations Commission on International Trade Law, adopted 13 July 2017) | https://uncitral.un.org/en/texts/ecommerce/modellaw/electronic_transferable_records | Model law for electronic transferable records (identification, control, integrity). No force until enacted; securities are contemplated exclusions. |
| 9 | Basel Framework, chapter SCO60, *Cryptoasset exposures* (Basel Committee on Banking Supervision; standard finalized December 2022; consolidated chapter version published 27 November 2024, effective 1 January 2026 in the Basel Framework) | https://www.bis.org/committees/bcbs/basel-framework/standard/sco/60/inforce/2026-01-01/published/2024-11-27 | Bank prudential treatment: Group 1a/1b meeting all conditions vs Group 2 conservative treatment/limits; CBDCs excluded. Binds via host implementation only. |
| 10 | *Convention of 5 July 2006 on the Law Applicable to Certain Rights in Respect of Securities held with an Intermediary* (Hague Conference on Private International Law, HCCH No. 36; entered into force 1 April 2017) | https://www.hcch.net/en/instruments/conventions/full-text/?cid=72 | Conflict-of-laws only for intermediated securities. No substantive property law; no direct/non-intermediated holdings; only as in force for relevant states. |
| 11 | *Frequently Asked Questions on DLT and blockchain in bond markets* (International Capital Market Association, first published September 2022) | https://www.icmagroup.org/assets/ICMA-DLT-and-blockchain-in-bond-markets-FAQ-220922.pdf | Industry information on DLT bond models; expressly not legal/financial advice. Grade D only. |
| 12 | Regulation (EU) 2023/1114 of the European Parliament and of the Council of 31 May 2023 on markets in crypto-assets (MiCA), Articles 2–3 in particular | https://eur-lex.europa.eu/eli/reg/2023/1114 | EU crypto-asset regime; Art. 2(4)(a) excludes financial instruments. Does not decide property/title. |
| 13 | *Final Report: Guidelines on the conditions and criteria for the qualification of crypto-assets as financial instruments*, ESMA75453128700-1323 (European Securities and Markets Authority, 17 December 2024) | https://www.esma.europa.eu/sites/default/files/2024-12/ESMA75453128700-1323_Final_Report_Guidelines_on_the_conditions_and_criteria_for_the_qualification_of_CAs_as_FIs.pdf | Grade C MiCA/MiFID II boundary guidance. Does not replace member-state law or authority decisions. |
| 14 | Property (Digital Assets etc) Act 2025, c. 29 (United Kingdom, passed 2 December 2025) | https://www.legislation.gov.uk/ukpga/2025/29/enacted/data.htm?view=plain | S.1 removes categorical bar to personal property rights; s.2: England and Wales and Northern Ireland, in force on passing. Not Scotland; confers no underlying-asset title. |
| 15 | Securities and Futures Act 2001 (Singapore), consolidated text, Singapore Statutes Online | https://sso.agc.gov.sg/Act/289 | Grade A source for Section 11.1. Read with subsidiary legislation, MAS notices, and Payment Services Act 2019. |
| 16 | *A Guide to Digital Token Offerings* (Monetary Authority of Singapore, last updated 26 May 2020) | https://www.mas.gov.sg/-/media/MAS/Sectors/Guidance/Guide-to-Digital-Token-Offerings-26-May-2020.pdf | Grade C guidance, no legal effect, not exhaustive. Verify current MAS guidance before relying on it. |

No ISDA tokenization text is cited as a normative reference: verification located ISDA consultation responses and speeches on tokenization in derivatives and collateral markets, not a general ISDA tokenization standard suitable for clause-level reliance, so ISDA material is excluded from the reference table rather than downgraded silently. Where a derivatives or collateral use case is proposed, ISDA documentation analysis is a separate workstream for counsel.

## 14. Appendix: blank templates

### 14.1 Jurisdiction profile (blank)

```text
Jurisdiction: ______________________  Profile version/date: ____________
Prepared by: _______________________  Counsel reviewer: ________________
Legal family / source hierarchy / official gazette / prevailing language:
Securities perimeter (definitions, offer regime, exemptions, licensing, sandbox):
Payments / e-money / crypto-asset perimeter and boundary rules:
Property and title system (digital-asset status, registration, transfer, security interests, trusts):
Insolvency (segregation, stays, clawback, resolution):
AML/CFT and sanctions (obliged entities, travel rule + threshold, VASP licensing, lists):
Market integrity and consumer (abuse, retail, advertising, redress):
Data and cybersecurity (lawful bases, transfers, localization, breach, retention):
Tax (characterization, withholding, VAT/GST, reporting, transfer taxes):
Courts / arbitration / enforcement:
Official sources (title, issuer, date, URL, access date, consolidation status):
Bounded negative claims (sources searched, terms, language, date):
Open questions for counsel:
```

### 14.2 Clause register row (blank)

```text
Register ID: __________  Clause ID/version: __________  Jurisdiction: __________
Test (Step): __________  Materiality: M1 / M2 / M3
Proposition tested:
Evidence grade: A / B / C / D
Source (title, issuer, date, provision, official URL, access date, archive/hash):
Analysis (element mapping; uncertainty):
Outcome: ALIGNED / ALIGNED-WITH-CONDITIONS / REQUIRES-AMENDMENT / NO-GO
Condition or amendment (text, owner, deadline, evidence of satisfaction):
Counsel sign-off (name/firm, qualification, date, scope, qualifications):
Review/expiry date: __________  Status history:
```

### 14.3 Sign-off certificate outline

```text
Implementation: __________________  Host jurisdiction: __________________
Fact-pattern memorandum (date/hash): ____________________________________
Framework/Companion versions: __________  Register version/hash: __________
Gates 1–5 (Section 9.1): pass/fail each, with register row references
M1 clauses: total ___  ALIGNED ___  conditions satisfied ___  outstanding ___
Licenses held (type, regulator, scope, conditions):
Regulator engagement completed (authority, date, outcome, open items):
Counsel opinion (firm, date, scope, qualifications, expiry):
Public summary location and version:
Statement: Alignment is a verifiable procedure, not a guarantee of legality
and not legal advice. The RWA Tokenization Framework is an open,
non-binding proposal (Founder: Amirhossein Gorbaniyan; CC BY 4.0) and is
not law, and has not been endorsed or approved by any regulator, by
virtue of this certificate.
Signed (operator): __________________  Date: ____________
Next review date (max 12 months; earlier on trigger events): ____________
```

---

*End of Legal Alignment Algorithm, RWA Tokenization Framework v2.5. Founder: Amirhossein Gorbaniyan. Open non-binding proposal, CC BY 4.0. Alignment is a verifiable procedure, not a guarantee of legality and not legal advice.*
