# Changelog — Version 2.4.1 to Version 2.5

**RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan**
Version 2.5, 18 December 2026. Substantive revision superseding Version 2.4.1 (errata release, 4 December 2026) for future use. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026; nothing in this release alters that submitted record, and no v2.4 or v2.4.1 file is overwritten.

Version 2.5 responds to a full weakness audit of v2.4.1 completed on 18 December 2026. Its dominant theme is replacing specification-by-deferral with stated parameters, formulas, thresholds, and procedures, and adding a clause-by-clause legal alignment algorithm. All new figures (bands, caps, gates, buffers, timelines, fee shares) are **proposed pilot requirements** for the adopting regulator to set in writing; none is empirically calibrated, none is a statement of existing law, and the Framework has never been tested live and is not endorsed by any government, central bank, or regulator.

## New document

- **LEGAL-ALIGNMENT-ALGORITHM.md** — deterministic clause-by-clause alignment procedure: norm hierarchy, clause inventory with IDs, jurisdiction profile, classification/licensing/property/insolvency/AML/market-integrity/FMI/private-law/electronic-records/prudential/data/tax/sanctions tests referencing verified international standards (IOSCO, FSB, FATF, CPMI-IOSCO PFMI, UNIDROIT, UNCITRAL MLETR, Basel SCO60, HCCH), evidence grading A–D, four decision outcomes with register template, conflict/severability rules with holder protection, local-counsel sign-off gates, 6-month review / 12-month expiry, and worked examples (Singapore pilot, EU MiFID II/MiCA boundary, UK digital-assets property Act). Alignment is a verifiable procedure, **not** a guarantee of legality in any jurisdiction and not legal advice. Summarised in Framework Section 10.5.

## Cross-document reconciliation decisions

- **Single fee waterfall** for both documents (Companion Section 7.2): platform/registry operations 55%, government revenue 20%, compensation-fund levy 15%, education 5%, emergency reserve 5% = 100% of the transaction fee.
- **One governance model** in both documents: Adopters' Council; optional Foundation as secretariat only; quorum/amendment/fundamental-change/dispute/canonical-version rules identical; contribution does not buy voting rights.
- **NAV redemption price** in both documents; no par guarantee anywhere.
- **Singapore worked figures** consistent: fund minimum SGD 45,000 (2.25%) under the Companion Section 2.4 rule; liquidity specification 15% of supply; maximum 200 pilot participants; tokens claim stored aluminum plus storage-contract rights, warehouse building excluded; all named institutions fictional.
- **Market/liquidity parameters** consistent: volatility cap 15%/25%; anti-run gate 10% per rolling 30 days, 90-day maximum; redemption-suspension aggregate cap 120 days in any rolling 12 months (impossibility exception only).
- **Spelling convention:** American "tokenization/tokenized/license" except official names/titles and verbatim quotes.
- **Precedence:** Framework governs principles and holder rights; Companion governs procedure; on conflict the provision more protective of holders applies until reconciled by errata.

## What could not be fixed on paper

- No live pilot, trading, redemption, disruption, or stress event has occurred; stressed redemption capacity, successor-custodian availability, insurance market pricing at pilot scale, actual demand, education effectiveness, and offline-protocol operation remain unproven until tested.
- Legal statements inherited from v2.4.1 in Companion Sections 8.2–8.3 were regression-corrected, evidence-graded, and re-dated, but not independently re-verified instrument-by-instrument against primary sources in this revision; unsurveyed cells are marked "not surveyed — algorithm test required," and adoption requires the Legal Alignment Algorithm with local counsel sign-off.
- Force-majeure impossibility, proving legal negatives, regulatory-source decay, and residual trust in a non-third-party source audit are inherent limits, mitigated by the review-by date (30 June 2027), evidence grading, and sign-off gates.

---

## Framework changes

# Framework v2.5 — Change List (vs v2.4.1 copy)

Document: `RWA-Tokenization-Framework-v2.5.md` — Version 2.5, 18 December 2026.
Shared conventions applied throughout: American spelling (tokenization/tokenized/license) except official names/titles and verbatim quotes; one governance model (Adopters' Council, one seat/one vote per adopting government; optional Foundation as secretariat/administrator only, board 5–7, no power over adopters; quorum more than half AND at least 3; amendments two-thirds with at least 3 affirmative votes, single adopter cannot amend alone, author errata only until 3 adopters; Fundamental Change defined; negotiation → mediation → binding 3-member panel only with Implementation Agreement consent; canonical version by SHA-256 in transparency ledger; forks use a different name); NAV redemption price = (independently valued asset + cash − liabilities − accrued costs) / outstanding tokens, never par; single transaction-fee waterfall summing to 100%: platform/registry operations 55%, government revenue share 20%, compensation-fund levy 15%, education 5%, emergency/continuity reserve 5% (reconciled to the Companion Section 7.2 waterfall, the single waterfall for both documents).

## Title block, Preface, Key Definitions, TOC
- Version 2.5, 18 Dec 2026, substantive revision superseding v2.4.1; stable identifier placeholder "SHA-256 recorded in release notes".
- Preface rewritten: status (never live-tested, not endorsed, not law); errata history (v2.4 submitted ESMA/Bank of England 1 Dec 2026, record unchanged; v2.4.1 errata 4 Dec 2026; v2.5 substantive); audit scope accurate (only §§10.2.1/10.3 source-audited 4 Dec 2026, carried forward, statuses as of 18 Dec 2026, review by 30 June 2027; no other section audited); spelling convention; Framework↔Companion precedence (Framework principles/rights, Companion procedure; conflict → provision more protective of holders until errata; synchronized amendment); canonical version/forks; no royalty/veto/logo licensing/staged identity.
- Definitions: Adopters' Council, Foundation (secretariat only, board 5–7), NAV, Fundamental Change, fee waterfall added/revised. TOC regenerated to match all headings incl. new subsections.

## §1 Executive Summary
- Removed unquantified "most jurisdictions" claim; pilot route to be established case-by-case via §10.5 + local counsel. Benefits qualified as conditional/undemonstrated; revenue price/volume-dependent, gross≠net, waterfall referenced; continuity = rights persist, not execution guarantee.

## §2 Pilot
- §2.2 eligibility, concentration caps (20% single incl. related parties, 60% top five, continuing), independence minimum (≥5), suitability (education pass, disclosure, total-loss confirmation, no leverage).
- §2.3 reporting points prescribed: monthly pilot, quarterly operational; contents, public summary in 15 business days; missed-report consequences.
- §2.5 criteria 8→13: participation/diversity (≥10), trades (≥20 Phase A / ≥50 pilot, independent only), redemptions (test + ≥3 Phase A; full cycle + ≥10 total), duration (6/12 months), error/complaint/uptime thresholds (0 unresolved, ≤2 resolved errors/phase; complaints 5/30-day, 0 upheld mis-selling; uptime ≥99%). No retrospective lowering.
- §2.6 threshold table mapping each stop item to halt/suspend/terminate, regulator as measurement owner, 24h/4h operator notice, 5-business-day regulator confirmation.
- §2.7 evaluator qualifications, raw-record access, sampling (≥25% trades, 100% redemptions/incidents, re-performed reconciliation), published report, unverifiable = not met, liability.
- New §2.8 exit plan approved and pre-funded BEFORE issuance: authority, 180-day deadline, sale method/reserve price, valuation date, unsold illiquid fallback, segregated wind-down reserve (≥12 months costs, never from compensation fund).

## §3 Architecture
- §3.1 two appraisers for every pilot asset (single-appraiser only with written regulator justification); fund contributors/replenisher (issuer + 15% levy), independent adjudicator (60 days, appeal), proration, escrow segregation/investment limits.
- New §3.1.1 physical verification: inspection frequency, title/encumbrance search, environmental, quality spec, fungible-bulk substitution/mixing/movement/consumption.
- New §3.1.2 insurance: valuation basis/date, insurer credit quality, deductibles/exclusions, loss payee/assignment to holders, partial loss, insurer failure/delay.
- New §3.1.3 valuation summary (Companion §3.2-consistent, event-driven revaluation, stale-valuation ban); §3.1.4 claims/fund summary (Companion §2-consistent).
- New §3.2.1 registry vs external legal registers hierarchy, legally decisive transfer moment (registry final record after PvD), erroneous-entry reversal (joint registry+regulator correcting entry), divergence reconciliation/halt.
- New §3.2.2 payment-versus-delivery: payment leg, prefunding, settlement asset, fails/buy-in/penalties, business-day/timezone definition.
- New §3.2.3 interoperability/vendor exit: data schema, API standard, export format/deadline, source escrow, migration testing, smart-contract upgrade control, registry/platform succession.
- New §3.3.1 market integrity: manipulation, wash trading, insider dealing, best execution, erroneous-price halts, volatility cap 15% in one day / 25% in 5 business days vs reference price (Companion Section 4.2) with halt/reopen, continuing concentration cap.
- New §3.3.2 attestation lifecycle: expiry (≤12/3 months), revocation, monthly sanctions refresh, beneficial-ownership change, anti-Sybil, KYC provider liability/insurance/audit, tax residency/withholding fields.
- §3.4 education funded by 5% waterfall share; new §3.4.1 effectiveness standard: ≥20 questions, 80% pass + mandatory items, language/accessibility, annual refresher, records/pass-rate review, gifts/inheritance/corporate transfers with 90-day estate grace.
- §3.5 quantified: daily/weekly backups, RPO 24h/1h, RTO 72h/7 business days, incident notice 24h/4h, log retention ≥10 years SHA-256 hash-chained, key ceremony/threshold 2-of-3/HSM, algorithm standards, API auth/rate limits, pen-test scope/annual, vuln deadlines (critical 14d/high 30d/medium 90d), ISO 27001 equivalence criteria.
- §3.5.1 exception narrowed: critical items 1,2,3,6,8,9 cannot be waived/deferred by remediation plan; non-critical ≤90-day plan only.
- New §3.5.2 holder-key loss recovery, unauthorized transfer freeze/reversal, death/succession, incapacity. New §3.5.3 immutable log vs privacy: minimization, rectification/erasure, crypto-shredding, court-ordered appended correction, retention, API authorization/access logging, data residency, breach responsibility.

## §4 Token Legal Model
- New §4.1.1 max vs outstanding supply, NAV allocation of depreciation/expenses/income/partial destruction/capex, reissuance rules (≥NAV, cap, consent), claims after partial redemption.
- New §4.1.2 holdout/squeeze-out: 90% buyout at independent valuation, drag-along, partition/forced sale, taxes/registration costs, 90-day timing, honest no-squeeze-out disclosure where host law bars it.
- §4.2 NFT required terms: income source/distribution, valuation, buyer/title registration, operating control/operator replacement, expenses, environmental/decommissioning liability, license transfer, whole-asset redemption funding/valuation.
- §4.3 currency neutrality qualified as conditional pass-through (FX/inflation/convertibility/capital-control exposure disclosed).
- §4.4 minimum holder-rights bundle across all three rights models. §4.4.1 complete insolvency priority (mandatory tax/employee, secured, SPV/trustee costs, capped custodian/registry/platform liens/fees, holders incl. insurance proceeds, general creditors), prohibition on new encumbrances after issuance, bankruptcy-remoteness host-law-dependent everywhere.

## §5 Redemption
- §5.1 liquidity specification sized at ≥15% of outstanding supply within timelines assuming simultaneous requests, actual test redemption ≥1% of supply plus paper exercise at full sizing, backstop drawdown test, failure threshold/consequences; backstop creditworthiness, collateral, commitment fee, expiry, 30-day replacement.
- New §5.2 NAV redemption price (valuation/record date, forward pricing, deductions/fees/taxes/FX, minimum, accrued income, no par guarantee/subsidy) and quantified anti-run: 10%-per-rolling-30-days gate, 90 consecutive days maximum, pro-rata within gate, timestamp queue, no related-party priority, max suspension 30+30 days / 90 days per 12 months, partial payment, cancellation right, consequences beyond 10/45-day maximums.

## §6 Attribution and License
- Separated (a) CC BY 4.0 copyright/attribution, (b) official-name protection, (c) governance; "sole condition" contradiction removed; permanence reconciled with author waiver/removal recorded in transparency ledger; forks different name.

## §7 Governance
- Rewritten to the one shared model (§§7.1/7.3/7.3.1); author role honest (no seat/vote/veto; errata-only until 3 adopters). §7.4 Companion Version 2.5. §7.5 RACI completed (disclosure, appraiser, insurer, data protection, tax withholding, backstop monitoring, wind-down, escalation) + ban/limit on common ownership of core roles with independent checks.

## §8 Force Majeure / Emergency
- §8.1 triggers narrowed (impossible/unlawful, not costlier; market/liquidity/operator failure excluded), partial performance/mitigation/evidence, notice within 72 hours, right-vs-execution applied consistently; suspension hierarchy + aggregate cap table.
- §8.2 "fundamental failure" defined; Interim Trustee funding cap protecting compensation pool, liability = willful misconduct + gross negligence, max tenure 180 days incl. renewal, successor-trustee failure procedure.

## §9 Severability
- Closest lawful equivalent selected by regulator + independent holder representative; holder challenge/vote/exit at NAV/compensation; 90-day deadline; no-agreement consequence incl. stop condition if essential provision deleted.

## §10 Institutional Adoptability
- §10.1 spelling; MiFID "qualifies as a financial instrument" condition. §10.2 UNIDROIT adopted 10 May 2023.
- §10.2.1 matrix relabeled honestly ("existing law applies — not audited cell-by-cell", no "Settled"), Singapore CMS license and UK sandbox qualified as in-scope routes only, property split into digital-asset property vs land/asset registration (8 areas), no unaudited negatives ("no dedicated statute identified in audit scope").
- §10.3 precision: IOSCO phrase attributed to Secretary General keynote; UK property England & Wales + Northern Ireland only, Scotland excluded, no "third category" claim; statuses as of 18 Dec 2026. EU member-state variation noted; explicit omissions (prospectus, market abuse, accounting, sanctions/export, capital controls, withholding tax — via §10.5 tests, not surveyed).
- §10.4 survey review by 30 June 2027 + change log binding the Framework itself (stale-survey rule).
- New §10.5 Legal Alignment Algorithm summary (norm hierarchy, clause inventory IDs, classification/licensing/property/insolvency/AML/consumer/data/tax tests, stricter-rule-wins, no-go gates, evidence grading, local-counsel sign-off gate, review cycle/expiry) cross-referring LEGAL-ALIGNMENT-ALGORITHM.md.

## §11 Government Benefits
- Baseline/cost/incidence qualification; "absolute sovereignty" removed/qualified; revenue price/volume dependence, gross vs net, fee waterfall referenced; no-license-cost ≠ costless.

## §12 Singapore Simulation
- Asset identity explicit: tokens claim 500 t stored aluminum + storage-contract rights; warehouse building/land/business excluded. Participant count (12 Phase A, ≤25 Phase B). Labeled arithmetic (200,000 × SGD 10 = SGD 2,000,000) with ±10% sensitivity (SGD 9/11) and cost-drift note. Full cost categories incl. custodian liability insurance, evaluation, wind-down reserve. All fictional institutions marked fictional incl. escrow trustee; MAS/Government named without endorsement implication. One timeline: Phase A months 1–6, Phase B 7–12, total 12, consistent with Companion §12. Redemption walkthrough at NAV, no par SGD 10.

## §13 Soft Failure
- §13.1 measurable triggers/baselines, independent chair, false-statement correction, simultaneous disclosure, evidence preservation, independent investigation; no suppression of truthful reporting.
- §13.2 first 24 hours governed (halt, 4h regulator notice, 24h holder notice, log from hour 0); named timestamp provider + fallback, SHA-256, signer failure/compromise + alternates, clock disputes, multi-channel submission, batch processing window equity (not pure speed), duplicate/hash-failure remedy/appeal, two-copy divergence rule.

## Appendix / Concluding Note / terminology
- Version history ordered v2.1→v2.5, deduplicated, earlier private drafts noted as not public; concluding note updated (attribution/waiver, forks, Council); stale "new in this edition" claims removed; terminology unified; no AI model names/scores anywhere. Companion cross-references use Companion numbering (risk §1, fund §2, governance §10, Singapore §12, etc.).


---

## Operational Companion changes

# Operational Companion v2.5 — Change List

Document edited: `RWA-Operational-Companion-v2.5.md` (Version 2.5, 18 December 2026; supersedes v2.4.1 errata of 4 Dec 2026; v2.4 remains the 1 Dec 2026 ESMA/Bank of England submission). Section numbering 1–16 kept stable; TOC now includes Appendix and Concluding Note. Nothing published or sent.

## Shared conventions applied
- American spelling (tokenization/tokenized/license) throughout, stated in Preface; British forms remain only in official names ("DLD Real Estate Tokenisation Project", MAS "Guide on Tokenisation of Capital Markets Products", DFSA "Tokenisation Regulatory Sandbox") and the Preface example.
- One governance model (Section 10): Adopters' Council, one seat/one vote; optional Foundation = secretariat/administrator only, board 5–7, no power over adopters; quorum >half AND at least 3 (arithmetic table given); amendments two-thirds with at least 3 affirmative; no amendment until 3 adopters (author errata only, publicly logged); "fundamental change" defined; disputes negotiation → mediation → binding 3-member panel only where consented in Implementation Agreement; canonical version = author's release by SHA-256 hash in transparency ledger; forks must rename. Former §10.4 pay-to-vote removed and expressly negated; contribution funds operations only.
- Redemption at NAV, never par (Sections 5.2, 6.1, 12.6, 13.3).
- Single fee-allocation waterfall (Section 7.2, applied in Sections 2.3, 12.5, 14.3): platform/registry operations 55%, government revenue 20%, compensation-fund levy 15%, education 5%, emergency reserve 5% = 100% of transaction fee. Levy = 15% of fee (= 0.03% of transaction value at the illustrative 0.20% fee), replacing the former 0.1%-of-fees rate.

## Section-by-section
1. **Preface** — v2.5/18 Dec 2026; precedence/conflict rule (Framework principles/rights, Companion procedure, holder-protective provision wins until errata); spelling convention; honest audit scope; sources note (provenance, method/languages, evidence grading in-force/proposed/guidance/not-surveyed, review-by 30 June 2027); "new in this edition" re-based (initial capitalization/offline IDs credited to v2.4); cross-refers to Framework and LEGAL-ALIGNMENT-ALGORITHM.md by name.
2. **§1** — Actual Detailed Risk Matrix written (new §1.2): 11 rows (liquidity, custody, valuation, fraud, cyber, legal/regulatory, concentration, market integrity, operational, governance, force majeure) with inherent score, controls, residual score, owner, trigger/KPI. Liquidity worked example renumbered §1.3 and corrected: impact stays High (3), likelihood reduced 2→1, residual 3 Low–Medium. Ordinal/no-pseudo-precision, correlation/common-cause, confidence levels added.
3. **§2** — Risk add-on decision rule: 4-input band table (pp of asset value, weights stated, max add-on 3.50pp / total 4.00%), worked Singapore calculation (add-on 1.75pp, minimum SGD 45,000). §2.10 fee-base error fixed (levy share SGD 7,500/yr base case, not SGD 50,000 nor SGD 50) and day-one rule (only prepaid/irrevocably committed counts; projections count zero). Replenishment assured: mandatory contributor obligations + standby contribution facility ≥ minimum + levy third, with arithmetic. Segregated sub-fund per pilot/asset decided; no cross-subsidy without disclosure + regulator approval; surplus/refunds/unclaimed/wind-down distribution. Complete claims procedure (180-day deadline, balance-of-probabilities, claimant-after-transfer, appeal to independent adjudicator, interest, tax, subrogation, double-recovery, priority vs insurance/insolvency, claims-window proration replacing "pro rata in the order"). Administrator/claims assessor/adequacy certifier separated. Stress-test design specified (shocks, correlations, 12-month horizon, haircuts, 80% pass/fail, reverse stress, published assumptions). Escrow segregation/investment rules.
4. **§3** — Custodian succession timetable (day 0–1/5/15/30), pre-committed successor, cost allocation, disputed condition, lapsed-insurance remedy. Concentration cap at any count (40% with 2, 30% with 3+; higher-limit criteria; 12-month transition/grandfathering). Physical verification (quarterly/monthly, unannounced, title/encumbrance, environmental, quality spec, fungible bulk). Valuation complete (60/40 weights, 5% of mean denominator, frequency, method, valuation date, independence, fee payer, stale-price rule, NAV formula, event-driven revaluation, two appraisers for every pilot, illiquid/high-volatility defined). USD thresholds FX date/source + FX-only-crossing grace. Micro-asset standard (95% CI ±5%, lower confidence bound, title verification, heterogeneity limit, error correction, holder standing incl. §6.3 objection). §3.5 aligned to §2.4 bands.
5. **§4** — Registry quantified (RPO ≤15 min, RTO 4h/24h, key ceremony/2-of-3 threshold/HSM, named algorithms, API auth/rate limits/versioning, 10-year log retention, incident 24h/72h, vendor exit/export/escrow/migration, registry/platform succession). Market integrity (manipulation, wash trading, insider dealing, best execution, erroneous-trade rule, volatility cap 15%/25% with reference price and halt/reopen, 20% concentration cap at and after issuance closing the issuance-only loophole). Attestation lifecycle (≤12-month expiry, revocation, daily sanctions refresh, beneficial-ownership change, anti-Sybil, KYC liability/breach, tax residency/withholding fields). Privacy vs immutable log (appended rectification, erasure/crypto-shredding, retention, court correction, API authorization, access logging, data residency, breach responsibility). Holder-key loss/death/incapacity recovery.
6. **§5** — FT holdout/squeeze-out/sell-out, taxes/registration/timing at 100%; fixed maximum vs outstanding supply, depreciation/expenses/income/capex/partial destruction, reissuance prohibition unless reserved, partial redemption. NFT mechanism complete (income, valuation, buyer, title/control, expenses, environmental/decommissioning, license transfer, operator replacement, whole-asset redemption). §5.3 rewritten as conditional pass-through, not currency immunity. Physical delivery and individual-initiated safeguards completed.
7. **§6** — NAV redemption procedure (formula cross-ref, valuation/record dates, deductions/fees cap/taxes/FX, minimum, accrued income). Anti-run quantified (10%/30-day gate, 90-day max gate, pro-rata, no related-party priority, queue timestamp, partial payment, cancellation, breach consequences/interest/stop condition). Suspension hierarchy + 120-day aggregate cap. Liquidity specification sized (15% of supply, simultaneous requests, 1% test redemption, failure threshold, backstop creditworthiness/collateral/fee/expiry/replacement, drawdown order). Disputes completed.
8. **§7** — RACI completed (disclosure, appraiser, insurer, data protection, tax withholding, backstop monitoring, claims, wind-down, escalation) + common-ownership incompatibilities. Government revenue corrected (price-and-volume dependent, gross vs net incl. supervision/education/trustee costs, waterfall applied).
9. **§8** — Regressions fixed: MiFID "qualifies as a financial instrument" (case-by-case), UK property Act England & Wales + Northern Ireland only, no "third category", Hong Kong secondary trading "approved" not "piloted", DFSA Tokenisation Regulatory Sandbox dated March 2025, UNIDROIT adopted 10 May 2023, IOSCO reports attributed to IOSCO as organization (keynote statements not relied on). §8.1 bankruptcy-remoteness host-law-dependent. Comparative adaptation mapping table (10 jurisdictions × custody/property/insolvency/tax/consumer/market-abuse) with honest "not surveyed — algorithm test required" cells. Singapore FTZ legal analysis. Japan AML/tax expressly not surveyed in authoritative texts. Primary-source URLs (https, no tracking parameters, accessed 18 Dec 2026), review-by 30 June 2027, change-log template binding the Companion too.
10. **§9** — One timeline (Phase 0 months 1–2, Phase 1 months 3–4, Phase 2 months 5–6, Phase 3 months 7–12; application-to-issuance ~4 months; assumptions stated), reconciling former §9.1/§12.8 figures. Budget table assigns payer, affordability test, and overrun owner per line; custodian liability-insurance premium budgeted as its own line.
11. **§10** — Governance memorandum rewritten to the single shared model (see above); quorum arithmetic; gross misconduct measurable (unauthorized-change act + 30% value-harm causation test, bribery aggregation over rolling 12 months, panel enforceability via constitution/contracts); Foundation funding options made equivalent by construction (Option B = median Option A) + minimum operating budget USD 120,000/yr floor; canonical version/fork rule; deadlock procedure with safety-critical interim measure.
12. **§11/§16** — Remote custodian/registry: title enforcement, seizure, data sovereignty, sanctions/AML conflicts, inspection rights, foreign-provider-failure recourse. Weak-institution and high-inflation guidance qualified (no floor-lowering; no inflation-hedge claim). Sanctions: lawful compliance only, no workaround. Hardship extension tied to §6.3 hierarchy/aggregate cap. Company layer dynamic assets: inventory/receivables turnover and eligibility, collection/default reserves, double-pledge prevention, set-off/commingling, quarterly audit, what may/may not scale, micro-asset cross-refs.
13. **§12** — Singapore simulation rebuilt: tokens claim stored aluminum + storage contract rights, building expressly excluded; max 200 pilot participants; volume labeled arithmetic with low/base/high sensitivity (SGD 10k/50k/100k annualized fees) and price sensitivity; spread/depth/volatility/concentration assumptions stated as unobserved; full cost table with payer/payee (custody, physical + liability insurance, valuation, registry/platform, KYC, education, audit/oversight/stress test, liquidity + standby facilities, tax, regulator); five-year projection with 8% net attrition, redemption burn, 5% discounting (PV ≈ SGD 186,000 base; low case shown); waterfall applied; **all** named institutions marked fictional, escrow trustee "registered with MAS" claim withdrawn; §12.9 validation incl. liability-insurance premium and §2.9 stress design; redemption walkthrough at NAV SGD 9.40, not par.
14. **§13** — Force majeure narrowed (exhaustive triggers, exclusions, partial performance/mitigation/evidence, 72-hour notice, hierarchy/aggregate-cap interaction). Severability mirroring Framework (Council thresholds, holder protection, logging). Emergency continuity/Interim Trustee consistent (trigger, emergency-reserve funding with cap, liability, 180-day max tenure, successor-failure panel). Transparency ledger authentication (operator, registrant verification, SHA-256 hash check, false-adoption correction, 30-day update compulsion). Offline protocol: first-24-hours duties, SHA-256, RFC 3161 timestamp provider, signer failure/compromise, clock disputes, multi-channel single sequence/batch equity, duplicate/hash-failure remedy and appeal, two-copy divergence.
15. **§14** — Education effectiveness (80% pass mark + mandatory questions, retake limits, language/accessibility, 24-month refresher, records/pass-rate reporting, gifts/inheritance/corporate holders); funding adequacy from 5% waterfall share with top-up duty + conflict management; transparency reporting (gross/net, cap-day counting); operational criteria incl. liability insurance; disclosure statement expanded to 15 items.
16. **§15** — Soft-failure thresholds/baselines table, independent chair, false-statement correction within 24h, simultaneous disclosure, evidence preservation, independent investigation, measurable recovery criteria (baseline bands, consecutive periods).
17. **Appendix** — TOC includes it; history ordered/deduplicated v1.19–1.22 archive through v2.5, honestly bounded; concluding note updated to v2.5; terminology unified; no AI names or scores anywhere.

## Verification performed
- Grep: "v2.4.1" appears only historically (Preface version status, provenance, Appendix); "tokenisation/tokenised/licence" only in the three official names + Preface example; AI product/company names = 0; no http:// links, no tracking parameters; no "community governance body", "previous edition", or stale timeline/revenue claims remain.
- TOC headings match document headings (Preface, §§1–16, Appendix, Concluding Note); subsection numbering continuous (incl. new §§1.2–1.3, §§10.1–10.9 retained).
- Arithmetic checked: waterfall sums to 100%; Singapore add-on 0.25+1.00+0.20+0.30 = 1.75pp, total 2.25% × SGD 2,000,000 = SGD 45,000; levy 15% × SGD 50,000 = SGD 7,500; five-year fees SGD 213,074, PV at 5% ≈ SGD 186,000; quorum examples (3→3, 4→3, 5→3, 6→4, 7→4).

## Not fixable within this document / flags for parent
- Legal statements inherited from v2.4.1 (2025–2026 instruments, dates, sandbox/pilot statuses in §8.2–8.3) were corrected for the listed regressions and re-dated to an 18 Dec 2026 access check, but were **not independently re-verified against primary sources** in this edit; §8 now grades them and marks unsurveyed areas honestly, and adoption still requires the LEGAL-ALIGNMENT-ALGORITHM.md test with local counsel. Primary-source URLs are official entry points, not deep links to each instrument.
- Proposed figures (bands, caps, gates, buffers, timelines, waterfall shares, USD 120,000 Foundation floor) are labeled proposed pilot requirements; none is empirically calibrated or live-tested, and the document says so.
- Cross-document consistency (Framework, LEGAL-ALIGNMENT-ALGORITHM.md) is by name/section reference as instructed; those files were not read or edited.


---

## Legal Alignment Algorithm — source verification notes

# Legal Alignment Algorithm — change/notes

New file: `~/workspace/rwa-v2.5/LEGAL-ALIGNMENT-ALGORITHM.md`
Access date used throughout: 18 December 2026. American spelling (tokenization/tokenized/license) except official titles.

## Sources verified from official sources (browser search, primary texts preferred)

- IOSCO, *Policy Recommendations for Crypto and Digital Asset Markets: Final Report*, FR11/2023, 16 Nov 2023 — https://iosco.org/library/pubdocs/pdf/ioscopd747.pdf (18 recommendations, CASPs, market integrity/investor protection).
- IOSCO, *Tokenization of Financial Assets: Final Report*, FR/17/25, Nov 2025 (published 11 Nov 2025) — https://www.iosco.org/library/pubdocs/pdf/IOSCOPD809.pdf
- FSB, *FSB Global Regulatory Framework for Crypto-Asset Activities*, umbrella note, 17 July 2023 — https://www.fsb.org/wp-content/uploads/P170723-1.pdf (two recommendation sets; CBDCs excluded; not comprehensive for all risk categories).
- FATF Recommendations incl. Recommendation 15 (updated Feb 2025 consolidated text) — https://www.fatf-gafi.org/content/dam/fatf-gafi/recommendations/Feburary%202025%20FATF%20Recommendations.pdf (URL spelling "Feburary" is verbatim from FATF site). Travel rule via Interpretive Note to R.15 / R.16 application; local threshold decides.
- FATF, *Updated Guidance for a Risk-Based Approach to Virtual Assets and Virtual Asset Service Providers*, 28 Oct 2021 — https://www.fatf-gafi.org/en/publications/Fatfrecommendations/Guidance-rba-virtual-assets-2021.html
- CPMI-IOSCO (CPSS-IOSCO), *Principles for Financial Market Infrastructures*, Apr 2012 — https://www.iosco.org/library/pubdocs/pdf/IOSCOPD377-PFMI.pdf ; BIS overview https://www.bis.org/committees/cpmi/pfmi/overview
- UNIDROIT, *Principles on Digital Assets and Private Law*, adopted 10 May 2023 (102nd Governing Council session) — PDF https://www.unidroit.org/wp-content/uploads/2024/01/Principles-on-Digital-Assets-and-Private-Law-linked-1.pdf ; adoption page https://www.unidroit.org/unidroit-principles-on-digital-assets-and-private-law-adopted-at-the-102nd-session-of-the-governing-council/
- UNCITRAL, *Model Law on Electronic Transferable Records*, adopted 13 July 2017 — https://uncitral.un.org/en/texts/ecommerce/modellaw/electronic_transferable_records (functional equivalence: identification, control, integrity; securities exclusion contemplated).
- Basel Committee, Basel Framework SCO60 *Cryptoasset exposures* (finalized Dec 2022; consolidated version published 27 Nov 2024, effective 1 Jan 2026 in Basel Framework) — https://www.bis.org/committees/bcbs/basel-framework/standard/sco/60/inforce/2026-01-01/published/2024-11-27 (Group 1a/1b vs Group 2; CBDCs outside chapter).
- HCCH, *Convention of 5 July 2006 on the Law Applicable to Certain Rights in Respect of Securities held with an Intermediary* (No. 36, in force 1 Apr 2017) — https://www.hcch.net/en/instruments/conventions/full-text/?cid=72 (conflict-of-laws only, intermediated securities only).
- ICMA, *Frequently Asked Questions on DLT and blockchain in bond markets*, first published Sep 2022 — https://www.icmagroup.org/assets/ICMA-DLT-and-blockchain-in-bond-markets-FAQ-220922.pdf (information only, expressly not legal/financial advice; graded D).
- EU: Regulation (EU) 2023/1114 (MiCA), Art. 2(4)(a), 2(5) — https://eur-lex.europa.eu/eli/reg/2023/1114 ; ESMA Final Report guidelines on qualification of crypto-assets as financial instruments, 17 Dec 2024 — https://www.esma.europa.eu/sites/default/files/2024-12/ESMA75453128700-1323_Final_Report_Guidelines_on_the_conditions_and_criteria_for_the_qualification_of_CAs_as_FIs.pdf ; MiFID II Annex I Section C categories verified.
- UK: Property (Digital Assets etc) Act 2025, c. 29, passed/in force 2 Dec 2025, s.1 and s.2(1) extent England and Wales and Northern Ireland (Scotland excluded) — https://www.legislation.gov.uk/ukpga/2025/29/enacted/data.htm?view=plain
- Singapore: Securities and Futures Act 2001 consolidated text — https://sso.agc.gov.sg/Act/289 ; MAS *A Guide to Digital Token Offerings*, last updated 26 May 2020 — https://www.mas.gov.sg/-/media/MAS/Sectors/Guidance/Guide-to-Digital-Token-Offerings-26-May-2020.pdf (grade C, no legal effect; substance-over-form / capital markets products). Singapore pilot facts taken from Framework v2.5 Section 12 (500 tonnes aluminum, SGD 2,000,000, 200,000 FT at SGD 10, minimum SGD 1,000).

## Could NOT verify / excluded or downgraded — never invented

- **ISDA tokenization guidance:** searches of isda.org located consultation responses (e.g., 30 July 2025 BIS tokenization consultation response; the returned URL contained tracking parameters) and speeches, not a general ISDA tokenization standard suitable for clause-level reliance. **Excluded from the reference table**; the document states this explicitly and routes derivatives/collateral ISDA analysis to counsel as a separate workstream. No ISDA URL cited.
- **MAS guide currency:** a secondary source claimed a November 2025 MAS tokenization guide replaced the 2020 digital token guide; this was **not verified from an official MAS source**, so the document does not assert replacement and instead instructs implementers to verify current MAS guidance before relying on the 2020 guide.
- **Singapore Payment Services Act 2019 official URL:** statute and digital payment token definition verified in substance, but no clean official SSO URL for the Act itself was returned (only subsidiary regulations). The document cites the Act by name without a URL and directs counsel to the consolidated text, rather than reconstructing a URL.
- **FSB component PDFs:** umbrella framework PDF verified; separate component file numbering was inconsistently described in secondary sources, so only the verified umbrella URL is cited and the two recommendation sets are described from the umbrella text.
- **Basel December 2022 PDF URL:** SCO60 consolidated chapter URL verified and cited; the standalone 2022 PDF URL was not cited because its exact path could not be confirmed verbatim from search results.
- No reference was included on the basis of press releases alone for content; press/media items were used only to confirm existence/date where the primary text was also located.

## Design choices

- Clause IDs follow the task scheme (RWA-F-/RWA-C-) mapped to actual Framework/Companion section numbers checked in the v2.5 files (e.g., RWA-F-4.1, RWA-F-4.4.1, RWA-C-4.4).
- Worked examples are labeled hypothetical/illustrative, with register rows showing conditions/amendments rather than clean passes, to avoid implying live testing or regulator endorsement.
- International standards graded D for host-law purposes until implemented (Section 6.1), to prevent soft law being cited as law.


---

## Addendum — 18 December 2026 consistency fixes and survey re-verification (pre-publication)

Preparation only; v2.5 not yet published, nothing sent. Each edit below was
made to remove an internal inconsistency flagged in audit, or to correct /
evidence-grade a jurisdictional survey statement after re-verification
against official sources accessed 18 December 2026 (full note with URLs and
evidence grades: `parts/survey-reverification.md`; heading-mapped coverage
tables: `parts/annex-tables.md`). Where two values conflicted, the more
holder-protective value was adopted as canonical, stated once, and
cross-referred to elsewhere so the documents cannot diverge again.

### RPO/RTO (Framework §3.5 vs Companion §4.1)
- **Framework §3.5:** RPO "24 hours for registry records, 1 hour for the
  audit log where technically feasible" and RTO "72 hours read-only /
  7 business days full operation", with daily-incremental backups →
  canonical **RPO ≤ 15 minutes** of committed transactions including
  audit-log entries; **RTO ≤ 4 hours** read-only holder/regulator access,
  **≤ 24 hours** full transaction-processing capability; replication or
  log-shipping at intervals sufficient to meet the RPO, weekly full backup,
  restore tested at least quarterly with results reported to the regulator.
  Added: RTO is technical restoration only — resumption of trading,
  settlement, and redemption payment additionally requires independent
  reconciliation and regulator confirmation under §13.2 (maximum recovery
  period and handover unchanged); a registry unable to meet the objectives
  must say so before issuance, shortfall priced into the risk add-on and
  disclosed. *Why:* the Companion's stricter objectives are the
  holder-protective ones; daily backups could never meet a 15-minute RPO.
- **Framework §3.5.1 checklist item 6:** "Daily incremental and weekly full
  backups … restore tested" → replication/log-shipping sufficient for the
  §3.5 RPO, weekly full backups, restore tested at least quarterly,
  RPO/RTO as §3.5 (canonical).
- **Companion §4.1:** restated values (RPO ≤ 15 minutes; RTO ≤ 4 hours /
  ≤ 24 hours; restore exercise at least twice a year) → cross-reference to
  Framework §3.5 as canonical, values deliberately not restated; quarterly
  restore testing (the more frequent of quarterly/twice-yearly) now applies
  via the canonical paragraph; reconciliation-before-resumption and
  shortfall-disclosure rules retained. Backup bullet now requires the
  replication/log-shipping frequency Framework §3.5 requires.
- **Companion §1.2 and §15 trigger table:** RPO/RTO references updated to
  cite Framework §3.5 (canonical) alongside §4.1.

### Sanctions/AML screening frequency (Framework §3.3.2 vs Companion §4.4)
- **Framework §3.3.2(c):** "screening is refreshed at least monthly and on
  every list update" → canonical frequency **at least daily** and on every
  list update, stated once there and applicable throughout both documents.
  *Why:* daily is the holder-protective value and matches the Companion's
  24-hour match-actioning duty.
- **Companion §4.4:** "lists re-screened at least daily" → cross-reference
  to the canonical frequency in Framework §3.3.2(c); matches actioned
  within 24 hours unchanged.

### Survey re-verification corrections (EU / UK / Singapore)
- **UK Digital Securities Sandbox end date (stale):** Companion §8.2, §8.3
  and Framework §10.3 "ceases to have effect 8 Jan 2029" → originally to
  cease 8 Jan 2029, **extended to 8 Jan 2032 by SI 2026/1302** (made
  9 Dec 2026, in force 31 Dec 2026).
- **Singapore name spelling:** "Guardian Tokenized Collateral Framework" →
  "Guardian **Tokenised** Collateral Framework" (Companion §8.2, §8.3).
- **Singapore CMS licence (imprecise):** Companion §8.3 "A CMS license …
  applies where the token constitutes a capital markets product" →
  carrying on a regulated activity (e.g. dealing in, or providing custody
  of, capital markets products) requires a Capital Markets Services licence
  unless exempt; the licence attaches to the activity, not the token.
- **EU Council position (precision):** "Council negotiating position of
  9 Oct 2026" → "key elements of the Council negotiating position agreed
  on 9 Oct 2026" (Companion §8.2, §8.3; Framework §10.3); pending, not law.
- **UK cryptoasset regime (modal):** Companion §8.3 "commences
  25 Oct 2027" → "is expected to commence on 25 Oct 2027" (FCA wording).
- **EU CASP term:** Companion §8.3 "require a MiCA license" → "require
  authorisation under MiCA".
- **Evidence grading:** EU/UK cells verified against EUR-Lex/ESMA,
  legislation.gov.uk, Bank of England, and FCA sources; Singapore SFA cells
  verified on Singapore Statutes Online, but mas.gov.sg was unreachable
  (maintenance page) on 18 Dec 2026, so MAS-publication-dependent cells
  are graded C (secondary corroboration) in `parts/survey-reverification.md`
  and must be re-checked on the MAS site before any upgrade. No other
  EU/UK/SG cell was found wrong; unsurveyed cells remain labelled as such.
