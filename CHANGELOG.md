# Changelog — RWA Tokenization Framework

**Editorial note (Version 2.4.1, 4 December 2026):** AI model names and numerical review scores have been removed from this public changelog for institutional presentation and generalised to "independent strict review". The substance of the recorded changes is unchanged; detailed provenance is retained in the project archive. Historical entries below are otherwise preserved, except that the Interim Trustee summary in the v2.2 → v2.3 entry is marked with a correction note rather than silently rewritten. Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026.

---

# Changelog — RWA Tokenization Framework v2.4 → v2.4.1

**Version 2.4.1 — 4 December 2026**
**Author:** Amirhossein Gorbaniyan (author role: Founder and Principal Architect)
**Licence:** CC BY 4.0 (unchanged). No fee, royalty, veto, approval, or personal privilege has been introduced.

**Errata status.** Version 2.4.1 is a transparent correction release superseding Version 2.4 for future use. **Version 2.4 remains the version submitted to ESMA and the Bank of England on 1 December 2026.** Nothing in this release alters that submitted record, and no v2.4 file is overwritten by this changelog.

**Basis of this edition:** an independent strict review of v2.4, checked against the Framework, the Operational Companion, and official regulatory sources. Numerical review assessments, if any, are analytical judgements, not certification, and are not presented in the public documents.

## Corrections

| # | Correction | Section(s) | What changed |
|---|---|---|---|
| E1 | Interim Trustee appointment record | Framework Preface, §8.2; Companion §13.3; combined `CHANGELOG.md` | Regulator-appointment rule retained. Added explicit correction note: Framework v2.3 §8.2 was controlling; Companion v2.3 §13.3 and the v2.3 changelog summary erroneously described host-government appointment. Companion text had been corrected in v2.4; v2.4.1 records the error and clarifies that a public-authority trustee is appointed by the regulator and is never trustee merely by largest asset volume. |
| E2 | Official name / attribution duality | Framework title, Preface, §6.2, §6.3, footer; Companion Preface; README | Single official document name used throughout: "RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan". "Founder and Principal Architect" retained only as author-role description and expressly stated not to be part of the official document name. |
| E3 | DLT market infrastructure overstatement | Framework §1, §10.2(c), §10.2.1, §10.3; Companion §8.1 | Replaced the universal pilot/sandbox-only claim with a jurisdiction-specific statement: EU DLT Pilot Regime and UK Digital Securities Sandbox remain pilot/sandbox routes; Switzerland has a permanent FinMIA Art. 73a ff. DLT trading-facility licence (in force 1 August 2021); Germany has a permanent eWpG electronic/crypto-securities register regime (in force 10 June 2021), principally issuance/register rather than a complete trading-venue regime. The gating item now applies only where host law lacks a permanent route for the intended activity. |
| E4 | Regulation source audit | Framework §10.1, §10.2, §10.2.1, §10.3; Companion §8.2–8.3 | Every regulatory claim in the audited sections was checked against official sources on 4 December 2026. Verified claims retained with precise status wording; corrected claims rewritten; unverified claims removed or downgraded. The audit is a source check, not independent legal verification. See `REGULATION-SOURCE-AUDIT.md` for the full table, verdicts, and official-source URLs. Audit outcome: 51 separable sub-claims including Companion-only supplemental claims (39 Verified, 12 Corrected, 0 Unverified-removed); core Framework §10 audit 45 sub-claims (33 Verified, 12 Corrected, 0 removed). No claim was removed as unverified; corrected claims were rewritten or downgraded as listed in the audit. |
| E5 | Government revenue wording | Framework §1; Companion §7.2 | Aligned terminology with Companion §7.2 (issuance fees, transaction fees, digital taxes, compliance fines), added cross-reference, and qualified the claim: revenue depends on national law, activity volume, and fee rates; no amount or sustainability is guaranteed. Objective 3 qualified similarly. |
| E6 | Preface version history | Framework Preface + Appendix; Companion Preface + Appendix | Detailed version-history paragraphs removed from both Prefaces and moved to Appendices. Prefaces now state purpose, status, limits, licence, supersession, and errata status. |
| E7 | Custodian liability insurance and residual loss | Framework §3.1; Companion §2.7, §3.1, §4.2 | Added mandatory custodian professional-indemnity, fidelity/crime, and cyber-where-available insurance, separate from full-value physical-loss insurance and from the Damage Compensation Reserve Fund: regulator-set minimum limit, licensed insurer, material exclusions/deductibles/aggregate limits disclosed before issuance, certificate and continued cover verified at least annually. Stated that insurance does not substitute for segregation/bankruptcy-remoteness and that the Fund is first-loss operational compensation capped at its balance, not a principal guarantee. Worked example now states the illustrative SGD 40,000 reserve does not cover total loss of the SGD 2,000,000 asset; uncompensated loss follows §4.4 priority with no government backstop. |
| E8 | Public changelog presentation | Combined `CHANGELOG.md` | AI model names and numerical review scores removed from public presentation and generalised to "independent strict review", with an editorial note stating substance is unchanged and detailed provenance is retained in the project archive. Historical Interim Trustee summary marked with a correction note rather than silently rewritten. |

## Deliberately not changed

- No royalty, veto, logo licensing, or staged identity disclosure.
- No government backstop; the designated liquidity backstop is never the government.
- Redemption timelines remain conditional maximums, not payment guarantees.
- PROPOSED parameters remain labelled as proposed pilot requirements, not law or empirical findings.
- No live testing, independent validation, or regulator endorsement is claimed.
- The submitted v2.4 record is unchanged.

---

# Changelog — RWA Tokenization Framework v2.3 → v2.4

**Version 2.4 — 1 December 2026**
**Author:** Amirhossein Gorbaniyan (author role: Founder and Principal Architect)
**Licence:** CC BY 4.0 (unchanged). No fee, royalty, veto, approval, or personal privilege in any version from 2.0 onward. Nothing from the v1.22 Sovereign Pilot Edition (royalty Options A/B/C, veto, logo licensing, staged identity disclosure) has been reintroduced.

**Basis of this edition:** an independent strict review of v2.3. The review of the Framework was done without the Companion file, so v2.4 also re-checked both documents together and fixed the cross-reference mismatches found. The review links supplied were not readable in the drafting environment, so v2.4 implements the fix list supplied with them; no additional review point is claimed to have been addressed.

**Regulations baseline:** unchanged — as of 22 November 2026, except for one correction: the United Kingdom Property (Digital Assets etc) Act 2025 received Royal Assent on 2 December 2025 and came into force that day (UK Parliament / Law Commission). No new regulation, date, or statistic has been invented. New figures in v2.4 (Risk Add-on coefficients, quorum thresholds, 12-month force-majeure cap) are labelled in the text as *proposed pilot requirements set by the national regulator*, not as law.

**Documents in this release:** Framework v2.4 (15,995 words), Operational Companion v2.4 (23,472 words).

---

## 1. Framework v2.4 — the seven fixes

| # | Fix | v2.4 section | What changed |
|---|---|---|---|
| F1 | Bankruptcy-remoteness model | Framework §4.4.1 | Three holding structures (segregated custody / SPV / trust), proposed priority order on issuer insolvency (secured → token holders → general unsecured, subject to mandatory host law), explicit statement that the asset is truly remote only where host law + structure make it so, with a required local-counsel opinion, and a 6-step custodian-succession transfer procedure on custodian insolvency. Jurisdiction-dependent throughout; an asset is not issued if local counsel cannot confirm. |
| F2 | Compensation-reserve computation model | Framework §3.1 | Standard Risk Add-on formula, labelled PROPOSED: Required reserve = 0.5% floor + C × largest-custodian value + S × asset value. C and S are regulator-set pilot parameters, explicitly not derived from loss data (none exists). Worked example on the SGD 2,000,000 pilot asset with illustrative C = 1.0%, S = 0.5% → SGD 40,000 (2.0%). Simultaneous events covered via the S coefficient sized from stress-test scenarios. |
| F3 | Offline double-spending protocol | Framework §13.2 | Defined as the single shared protocol with Companion §13.5: unique transaction/request ID, sequential numbering, dual-signed verifiable digital signatures, trusted timestamping, hash-chained append-only log, duplicate-request control, 5 conflict-resolution rules, independent reconciliation before resumption, 7-business-day maximum recovery. |
| F4 | International compliance matrix | Framework §10.2.1 | The "three gating areas" framing is replaced by a full matrix: 8 jurisdictions × 7 areas (bankruptcy/priority, tax, personal-data protection, AML, property/land registration, consumer protection, custody/transfer licensing) with status Settled / Gating / Needs local advice. The three §10.2 gating items are retained inside the matrix as gating items for scale. Bankruptcy/priority, tax, consumer protection, and data protection are honestly "Needs local advice" everywhere. |
| F5 | Long-term governance | Framework §7.3.1 | Independent standard-development governance with or without a Foundation: member selection, independence, quorum (half present incl. half of government reps; two-thirds for standard changes; 90-day publication for fundamental changes), conflicts of interest, single canonical version publication, 3-stage inter-state dispute resolution, anti-forking rule. |
| F6 | Force majeure vs redemption | Framework §§8.1, 5, 8.2, 9.2 | §8.1 lists exactly which 6 executive obligations may be suspended up to 12 months and the 5 rights that can NEVER be suspended (redemption right, compensation-fund claims, registry record, custody/insurance, dispute-resolution access), distinguishing delay of execution from suspension of the right. §9.2 reconciles severability at the two levels (non-binding Framework vs binding Implementation Agreement/issuance contracts). |
| F7 | Cybersecurity criteria | Framework §3.5.1 | Complete pre-go-live cybersecurity checklist: 10 regulator-verified controls (key management, access control, immutable logging, incident response, audit/independent review, backup/recovery, third-party risk, data separation, dual confirmation, encrypted storage). The only standard cited is ISO 27001, already in Companion §4.1; everything else is labelled a proposed procedure. |

## 2. Operational Companion v2.4 — the seven fixes

| # | Fix | v2.4 section | What changed |
|---|---|---|---|
| C1 | Initial Capitalisation Mechanism | Companion §2.10 | Shortfall funded by pilot parties in order (issuer → licensed institutions' capitalisation levy → named standby facility), never the government. A Funding Adequacy Certificate signed by the independent auditor and approved by the regulator is a gate before the operational phase; if unfunded, the phase is deferred, not underwritten. Gated also in §9 (Phases 1/4) and §7.1. |
| C2 | Quantitative Risk Scoring | Companion §§1.1–1.2 | Risk Scoring Methodology: 1–3 likelihood/impact scales with probability and severity definitions, required data sources, independent verification (auditor verifies, regulator confirms), residual measured by re-scoring (1–2 Low / 3 Low–Medium / 4 Medium–Low / 6 Medium / 9 High). Worked example justifies the liquidity-risk Medium–Low residual rating: inherent 2×3=6 (Medium); mitigations reduce impact, not likelihood, to 2×2=4 (Medium–Low), with an explicit correction rule to Medium (6) if the funding source was untested, the buffer unstated, or the backstop undefined. |
| C3 | Cryptographic Offline Recovery Protocol | Companion §13.5, items 9–11 | Unique transaction ID (`SG-REG-20261201-0007` format), hash chain, verifiable dual digital signatures, auditable time/order, duplicate control, independent recovery/reconciliation, log custody; Interim Trustee duties if recovery exceeds 7 days, including overdue redemption payments paid first in queue order from the named funding source/backstop, never from government funds or the Fund. §§15.3/15.5 cross-reference it rather than restating it. |
| C4 | Governance Voting and Dispute Rules | Companion §10.9 | Member selection, independence, quorum (majority incl. majority of government reps; two-thirds for standard changes), conflicts, official version publication, inter-state disputes on the three Framework §3.3 levels, mirroring Framework §7.3 terms and naming no forum (Framework §9.1 leaves forum to the Implementation Agreement). |
| C5 | Fund Allocation Reconciliation | Companion §10.5 | The 5% legal-defence allocation is funded from within the 10% contingency reserve (5% general contingency + 5% ring-fenced legal-defence reserve); reconciled table re-stated totalling 100%, with a separate-levy alternative explicitly requiring it to sit outside the 100%. |
| C6 | Independent Financial Stress Testing | Companion §§2.9, 12.9 | Independence defined (no financial interest, no outcome-contingent fee, did not design what is tested, reports directly to the regulator, appointed by the regulator); issuer-run tests expressly do not satisfy the section; done annually, before operational go-live, and on any material change. |
| C7 | Singapore Pilot Financial Validation | Companion §§12.8–12.9 | 7-item validation checklist (real custody/insurance costs, licensing costs, real investor demand, trading volume, liquidity-funding cost, redemption-counterparty default probability) plus independent stress testing of the Singapore model; §§12.8–12.9 state explicitly that the five-year projections are **not guaranteed revenue** — "illustrative arithmetic, not a financial case", actual revenue "may be zero". |

## 3. Cross-document alignment (found while checking both documents together)

| # | Issue | Fix |
|---|---|---|
| X1 | Companion v2.3 §13.3 item 2 said the Interim Trustee is "the host government with the largest asset volume", contradicting Framework §8.2. | Companion §13.3 corrected to Framework §8.2: appointed by the national regulator from a person/institution named in advance, or designated by the adopting governments in consultation. |
| X2 | Companion v2.4 as drafted still referred to "Framework, Version 2.3" as the accompanying edition (Preface, §7.4 map, marker convention, closing note). | Six references updated to Framework, Version 2.4. "Version 2.3" now appears in the Companion only in the version-history paragraph. |
| X3 | Framework v2.3 §13.2 had no hash-chain or unique-ID language; the Companion's cryptographic protocol could have looked like an invention of the Companion alone. | Framework §13.2 now defines the shared protocol (unique IDs, hash-chained log, signatures, trusted timestamps, conflict rules); Companion §13.5 implements it operationally and cross-references it. |
| X4 | UK Act citation. | Both documents now state: Property (Digital Assets etc) Act 2025, Royal Assent 2 December 2025, in force that day. |

## 4. Deliberately NOT changed

- **No independent validation claimed.** v2.4 is a drafting revision against a review; it has not been independently validated, live-tested, or endorsed by any regulator, and both documents continue to state that.
- **No v2.3 design decision reversed.** No royalty, veto, logo licensing, or staged identity disclosure; no government backstop (the designated liquidity backstop is never the government); redemption timelines remain conditional maximums; paper trading remains abolished; the compensation fund remains risk-based with the 0.5% pilot floor; the Interim Trustee appointment rule remains as defined in Framework v2.3 §8.2 (regulator appointment); Companion v2.3 §13.3 and the v2.3 changelog summary contained the host-government error corrected in v2.4 and recorded in v2.4.1.
- **No review score presented as a result.** Any numerical assessment in the underlying review was an analytical judgement, not certification; neither document states a score.
- **No ESMA/BoE window dates added.** The ESMA CfE (to 15 January 2027) and BoE consultation (to 12 February 2027) dates are not cited in v2.4; they belong in the distribution plan, not in the Framework.
- **No section of v2.3 silently dropped.** Where a rule was replaced, the replacement is stated in the text and noted here.

---

# Changelog — RWA Tokenization Framework v2.2 → v2.3

**Version 2.3 — 1 December 2026**
**Author:** Amirhossein Gorbaniyan (author role: Founder and Principal Architect)
**Licence:** CC BY 4.0 (unchanged). No fee, royalty, veto, approval, or personal privilege in any version from 2.0 onward. Nothing from the v1.22 Sovereign Pilot Edition (royalty Options A/B/C, veto, logo licensing, staged identity disclosure) has been reintroduced.

**Basis of this edition:** an independent strict critique of v2.2 (December 2026). Every point in that critique is addressed below. No section of v2.2 has been silently dropped; where a rule was replaced, the replacement is stated in the text and noted here.

**Regulations baseline:** unchanged — as of 22 November 2026. No new regulation, date, or statistic has been invented. New figures in v2.3 (90-day replenishment, 90-day Interim Trustee term) are labelled in the text as *proposed pilot requirements set by the national regulator*, not as law.

**Documents in this release:** Framework v2.3 (13,139 words), Operational Companion v2.3 (20,267 words), ESMA response v2.3 (8,378 words, 30 questions).

---

## 1. Editorial and version-consistency fixes (independent strict critique, group 1)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 1.1 | Framework Concluding Note said "Version 2.1" | Framework, Concluding Note | Now reads "End of Document — Version 2.3, Public Release Edition". The PDF footer reads "RWA Tokenization Framework — Version 2.3 — Public Release Edition — CC BY 4.0" (cover carries the full line with date and founder name). |
| 1.2 | Companion Concluding Note said "Version 2.1" | Companion, Concluding Note | Now reads "End of Document — Operational Companion, Version 2.3, Public Release Edition, 1 December 2026". |
| 1.3 | Framework §7.4 cited Operational Companion v2.1 | Framework §7.4; Companion Preface (§7.4 coverage map) | Both now cite Operational Companion **Version 2.3**. The Companion coverage map cites Framework v2.3 / Companion v2.3. |
| 1.4 | §2.5 table broken — columns/rows displaced | Framework §2.5 | Table rebuilt as a clean 8-row table (criterion / threshold / measurement method). Phase A gate and pilot-completion gate are now stated as two distinct gates: Phase A applies all eight criteria in full except Redemption in test-redemption form; pilot completion applies all eight including the full redemption cycle. |
| 1.5 | §3.3 punctuation/structure broken | Framework §3.3 | The three dispute-resolution levels are now cleanly punctuated as (1) regulatory complaint handling, (2) alternative dispute resolution, (3) judicial or arbitral resolution, with the sentence "The national regulator is not the final forum for all disputes." |
| 1.6 | Official-name duality, §6.2 vs §6.3 | Framework §§6.2–6.3; Preface; title; footer | Single official name everywhere: **"RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan"**. §6.3 states it as the official name; the title and Preface use it. The Companion Preface and the ESMA response use the same full name on first mention. The PDF running footer uses the short form "RWA Tokenization Framework — Version 2.3 — Public Release Edition — CC BY 4.0". |
| 1.7 | (Consequential) | Framework Preface; Companion Preface | Both Prefaces now carry a dated v2.3 paragraph summarising what changed in this edition, so the version history is self-documenting. |

## 2. Redemption and liquidity (independent strict critique, group 2)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 2.1 | 10 business days (FT) / 45 days (NFT) promised with no liquidity backstop — numbers read as an SLA, not a real commitment | Framework §5 + **new §5.1 "Redemption Liquidity Requirement"**; Companion §§6, 6.5 | The timelines are now **conditional maximums**, not guarantees. Each pilot MUST specify before issuance: redemption obligor; funding source (pre-agreed **and pre-tested**); liquidity buffer / standby facility (named, with amount or formula — never "to be decided"); liquidity test before go-live and at each reporting point; redemption queue; payment-failure cure/escalation. |
| 2.2 | No liquidator / market-maker / liquidity backstop | Framework §5.1; Companion §6.5; Framework §7.5 (RACI) | A **designated liquidity backstop** role is added: a redemption facility, standby buyer, or liquidator, named in the issuance terms. It is never the government. The government does not fund redemptions, under any circumstances. |
| 2.3 | Funding failure had no defined consequence | Framework §2.6 (stop condition 7) + §5.1; Companion §6.5 | If the funding source cannot pay, the timeline does **not** create a payment guarantee; the failure is a **stop condition** (loss of redemption capability). The right-vs-liquidity distinction is retained and stated plainly. |
| 2.4 | 7-day paper/offline recording (§13.2) conflicts with T+2 settlement and active redemption rights — double-spending / reconciliation risk | Framework **§13.2** (rewritten); Companion **§13.5** + **§15.3** | The 7-day paper-trading rule is **replaced in full; paper trading is not permitted**. New rule: disruption > 24 hours → halt new trades and new issuance; intake only in a sequentially numbered, dual-signed offline log; **no settlement, no transfer of title, no redemption payment until reconciliation**; independent verification of the offline log against the registry before resumption; maximum recovery 7 business days, then handover to the emergency protocol (§8.2). T+2 is suspended during disruption and disclosed. Double-spending prevention is stated explicitly (sequential numbering, dual signing, independent verification). |

**Numbering note (Companion):** in the Companion, §13.2 is *Severability — extended version*, and the disruption rule is a Framework §13.2 matter. To preserve the Companion's numbering and drop no section, the new disruption rule sits at **Companion §13.5 "Registry disruption — extended version (Framework, Section 13.2)"**, is cross-referenced in the Preface and coverage notes, and is mirrored in §15.3. Framework §13.2 itself carries the rule directly.

## 3. Damage Compensation Reserve Fund (independent strict critique, group 3)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 3.1 | EU Deposit Guarantee Directive 2014/49/EU analogy is invalid (bank deposits vs a specific physical asset) | Framework §3.1; Companion §2.4 | The analogy is **deleted as justification and explicitly withdrawn as not comparable**: bank deposits are standardised monetary claims in a diversified, supervised banking system; a tokenised RWA is a claim linked to a specific physical asset, exposed to custody, valuation, and legal risk with no counterpart in a deposit guarantee scheme. The Directive is not cited as a benchmark for any figure. |
| 3.2 | 0.5% flat rate is trivial — 0.5% of USD 1.5m = USD 7,500 | Framework §3.1; Companion §2 | The 0.5% flat rate is **retired as the sole rule** and retained only as a **pilot floor**. New rule: risk-based minimum = 0.5% floor **plus** a regulator-set risk add-on (asset class, custodian concentration, valuation uncertainty, operational history), set by the regulator **in writing, per pilot, before issuance**. |
| 3.3 | No per-claim cap, no replenishment time, no ultimate guarantor | Framework §3.1; Companion §§2.5–2.7 | Added: **per-claim cap, aggregate cap, replenishment within 90 days of a draw** (proposed pilot requirement), **annual stress test, annual public reporting** of the fund balance. Ultimate backstop stated honestly: **none** — the fund is capped at its balance, the government does not guarantee it, physical loss is covered by insurance at full asset value, and custodian default beyond the fund is a loss borne under the insolvency/priority rules (§4.4). |
| 3.4 | Worked example missing | Framework §§3.1, 12; Companion §2 | Worked example added: on the Singapore asset (SGD 2,000,000 / ~USD 1,500,000), the 0.5% floor is SGD 10,000 / ~USD 7,500 — and the text states why that sum alone is insufficient and why the risk add-on determines the actual reserve. |

## 4. Legal and governance gaps (independent strict critique, group 4)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 4.1 | Gradual Ownership for low-income housing unresolved: land registry, mortgage, transfer tax on repeated transfers, maintenance/service charges, use rights, holder death, intermediary bankruptcy, co-owner disputes | Framework §4.1; Companion §§5.1, 11.5 | A **per-asset Co-Ownership Deed, confirmed by local counsel before issuance**, is now mandatory for any residential/fractional asset, covering: maintenance/service charges; tax on each transfer; use/occupation rights; holder death/inheritance; holder/intermediary bankruptcy; co-owner disputes; exit. The limits are stated honestly — the deed is a precondition, not a solved problem. |
| 4.2 | Housing gradual ownership in the pilot | Framework §4.1; Companion §§5.1, 9 | Housing gradual ownership is **restricted to Phase B / the operational phase only — not Phase A**. Phase A tests a single non-residential asset. |
| 4.3 | Interim Trustee (§8.2) vague — powers, funding, who pays admin/legal costs | Framework §8.2; Companion §13.3 | Defined in writing: **appointment** (host government with the largest asset volume, or an alternative designated by the governments) **[Correction note, v2.4.1: this summary was erroneous. Framework v2.3 §8.2 provided for appointment by the national regulator and was controlling; Companion v2.3 §13.3 contained the same host-government error, corrected in v2.4.]**; **mandate** (preserve the registry, appoint a successor custodian, execute redemptions per queue, communicate); **limits** (no new issuance, no price/liquidity risk transfer); **funding** (from escrow + transaction fees, capped, accounted, reported to the regulator); **liability** (good faith only; wilful misconduct/gross negligence retained); **expiry 90 days, renewable once by the regulator** (proposed); **public report**. |

## 5. Architecture (independent strict critique, group 5)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 5.1 | Free tech choice (DLT / blockchain / traditional) + T+2 makes tokenisation indistinguishable from classic securitisation | Framework **new §3.6 "Token-Native Minimum"**; Companion **§§4.4–4.5** | New §3.6 requires, of every registry: authoritative record of holdings; fractional transfer; programmable transfer restrictions enforced at the registry; immutable audit log; supervisory API. The Framework now **admits honestly** that where a traditional centralised system is used, the distinct value vs classic securitisation is **fractional ownership + auditability + registry discipline, not settlement speed**; T+2 is a ceiling, and near-instant settlement applies only where the host regime permits it. |
| 5.2 | Identity separation (§3.5) vs automated AML/KYC (§3.3) — no verifiable-identity architecture | Framework §§3.3, 3.5; Companion §4.4 | **Verifiable-attestation model** adopted: identity data is held **only** by the licensed KYC provider that collected it; the platform and registry receive only an attestation (eligible/not, jurisdiction, limits); no raw identity data in transaction data; the regulator obtains identity data only via lawful process. The Framework does **not** claim zero-knowledge proofs or any privacy-enhancing cryptography unless actually implemented and independently verified. |
| 5.3 | (Consequential) | Companion §1 (risk matrix) | New liquidity-risk row added (mitigation = the §5.1 liquidity specification and backstop, not a government guarantee). |

## 6. "Minimal legislative change" (independent strict critique, group 6)

| # | Review point | v2.3 section | What changed |
|---|---|---|---|
| 6.1 | The headline claim overstates: §10.2 itself admits 3 areas may need new law | Framework Preface, §1, §10.1–10.2, §11; Companion §8 | Reframed as **"minimal for the pilot under existing securities law / sandbox, not for scale"**. §10.2's three areas (token property rights; stablecoin issuance; DLT market infrastructure at scale) are now headed **"gating items for scale"**. §1 states the scope of the claim explicitly. |
| 6.2 | §11 benefits overstated | Framework §11 | Benefits rewritten in qualified language (a ready-made draft that still requires local legal review; revenue from fees, not from asset performance; no claim that adoption is costless or risk-free). |

## 7. Singapore simulation (updated, not dropped)

| Item | v2.3 section | What changed |
|---|---|---|
| Escrow | Framework §12 (months 3–4); Companion §12 | Escrow is now the risk-based figure (0.5% floor + MAS-set add-on in writing), not a flat 0.5%. The 0.5% floor on this asset is SGD 10,000 / ~USD 7,500, stated as insufficient alone. |
| Redemption walkthrough | Framework §12; Companion §12 | Walkthrough now names the funding source (issuer reserves in escrow), the standby facility, the pre-go-live test redemption (months 5–6), re-testing at each reporting point, and the stop-condition consequence of payment failure. |
| MAS disclaimer | Framework §12; Companion §12 | Retained: the simulation is illustrative only and does not represent the endorsement, cooperation, or participation of MAS or the Government of Singapore. |

## 8. ESMA response — completion (separate document, ESMA-response-v2.3.md)

| Question | v2.2 draft | v2.3 status |
|---|---|---|
| Q4 (default handling) | Partial | **Full, with stated limits** — using v2.3 redemption-liquidity and emergency rules; states prominently the Framework is NOT a CCP default-management design and its timelines are NOT CCP timelines. |
| Q6 (CCP exercise of rights) | Partial | **Full, with stated limits** — same conditions; states the Framework does not model CCP enforcement. |
| Q11 (porting) | Partial in body, "unanswered" in Scope (mismatch) | **Partial, with stated limits** — Framework does not model clearing-member porting; closest analogue is custodian succession (§3.1); portability dependencies listed (registry access, KYC/identity records under the attestation model, golden-record reconciliation). No CCP porting evidence invented. Scope paragraph fixed to match the body. |
| Q19 (EMIR Art. 47) | No answer | **Explicit no answer, with reason** — Framework does not address CCP investment policy under EMIR Article 47; respondent has no evidence. Nothing fabricated. |
| Q26 (market structure) | Partial | **Full, with stated limits** — design observation only, explicitly not a forecast or market-structure study. |
| Q13, Q22 | Cited the old manual-backup rule | Updated to the v2.3 disruption rule (halt, offline log, no settlement/title/redemption until reconciliation). |
| Scope paragraph | Counts mismatched the body | Reconciled: **25 full, 3 full-with-stated-limits (Q4, Q6, Q26), 1 partial-with-limits (Q11), 1 unanswered (Q19) = 30**. |
| General | Cited v2.2 | Now cites Framework v2.3 (1 December 2026) throughout; date updated to 1 December 2026; GitHub-link placeholder kept at that drafting stage. **[Resolved before submission: the submitted v2.4 ESMA/BoE responses carried the real v2.4 release link.]** |

## 9. What was preserved from v2.2

Pilot gates (§2.5–2.6), independent pilot evaluation (§2.7), data protection and cybersecurity (§3.5), legal-rights and asset-linkage model (§4.4), per-pilot redemption specification (§5), pilot governance matrix / RACI (§7.5), regulatory change log (§10.4), phased pilot (§12), dispute-resolution distinction (§3.3), Foundation as suggested/non-mandatory (§7.3), and the full Companion structure (§§1–16). No v2.2 section was silently dropped.

## 10. What v2.3 does NOT do

- It does not claim the Framework has been tested live, piloted, or endorsed by any government, regulator, or institution.
- It does not claim the redemption timelines are achievable without the §5.1 preconditions.
- It does not claim the compensation fund can cover every loss, or that any government guarantees it.
- It does not present the Co-Ownership Deed, the Interim Trustee, or the liquidity backstop as tested mechanisms — they are proposed pilot requirements to be set in writing by the regulator before issuance.
- It does not answer ESMA Q19. That question is left explicitly unanswered, by design.
