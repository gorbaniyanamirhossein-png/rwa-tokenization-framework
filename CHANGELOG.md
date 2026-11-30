# Changelog — RWA Tokenization Framework v2.2 → v2.3

**Version 2.3 — 1 December 2026**
**Author:** Amirhossein Gorbaniyan, Founder and Principal Architect
**Licence:** CC BY 4.0 (unchanged). No fee, royalty, veto, approval, or personal privilege in any version from 2.0 onward. Nothing from the v1.22 Sovereign Pilot Edition (royalty Options A/B/C, veto, logo licensing, staged identity disclosure) has been reintroduced.

**Basis of this edition:** an independent strict critique of v2.2 (Gemini, December 2026). Every point in that critique is addressed below. No section of v2.2 has been silently dropped; where a rule was replaced, the replacement is stated in the text and noted here.

**Regulations baseline:** unchanged — as of 22 November 2026. No new regulation, date, or statistic has been invented. New figures in v2.3 (90-day replenishment, 90-day Interim Trustee term) are labelled in the text as *proposed pilot requirements set by the national regulator*, not as law.

**Documents in this release:** Framework v2.3 (13,139 words), Operational Companion v2.3 (20,267 words), ESMA response v2.3 (8,378 words, 30 questions).

---

## 1. Editorial and version-consistency fixes (Gemini critique, group 1)

| # | Gemini point | v2.3 section | What changed |
|---|---|---|---|
| 1.1 | Framework Concluding Note said "Version 2.1" | Framework, Concluding Note | Now reads "End of Document — Version 2.3, Public Release Edition". The PDF footer reads "RWA Tokenization Framework — Version 2.3 — Public Release Edition — CC BY 4.0" (cover carries the full line with date and founder name). |
| 1.2 | Companion Concluding Note said "Version 2.1" | Companion, Concluding Note | Now reads "End of Document — Operational Companion, Version 2.3, Public Release Edition, 1 December 2026". |
| 1.3 | Framework §7.4 cited Operational Companion v2.1 | Framework §7.4; Companion Preface (§7.4 coverage map) | Both now cite Operational Companion **Version 2.3**. The Companion coverage map cites Framework v2.3 / Companion v2.3. |
| 1.4 | §2.5 table broken — columns/rows displaced | Framework §2.5 | Table rebuilt as a clean 8-row table (criterion / threshold / measurement method). Phase A gate and pilot-completion gate are now stated as two distinct gates: Phase A applies all eight criteria in full except Redemption in test-redemption form; pilot completion applies all eight including the full redemption cycle. |
| 1.5 | §3.3 punctuation/structure broken | Framework §3.3 | The three dispute-resolution levels are now cleanly punctuated as (1) regulatory complaint handling, (2) alternative dispute resolution, (3) judicial or arbitral resolution, with the sentence "The national regulator is not the final forum for all disputes." |
| 1.6 | Official-name duality, §6.2 vs §6.3 | Framework §§6.2–6.3; Preface; title; footer | Single official name everywhere: **"RWA Tokenization Framework — Founder: Amirhossein Gorbaniyan"**. §6.3 states it as the official name; the title and Preface use it. The Companion Preface and the ESMA response use the same full name on first mention. The PDF running footer uses the short form "RWA Tokenization Framework — Version 2.3 — Public Release Edition — CC BY 4.0". |
| 1.7 | (Consequential) | Framework Preface; Companion Preface | Both Prefaces now carry a dated v2.3 paragraph summarising what changed in this edition, so the version history is self-documenting. |

## 2. Redemption and liquidity (Gemini critique, group 2)

| # | Gemini point | v2.3 section | What changed |
|---|---|---|---|
| 2.1 | 10 business days (FT) / 45 days (NFT) promised with no liquidity backstop — numbers read as an SLA, not a real commitment | Framework §5 + **new §5.1 "Redemption Liquidity Requirement"**; Companion §§6, 6.5 | The timelines are now **conditional maximums**, not guarantees. Each pilot MUST specify before issuance: redemption obligor; funding source (pre-agreed **and pre-tested**); liquidity buffer / standby facility (named, with amount or formula — never "to be decided"); liquidity test before go-live and at each reporting point; redemption queue; payment-failure cure/escalation. |
| 2.2 | No liquidator / market-maker / liquidity backstop | Framework §5.1; Companion §6.5; Framework §7.5 (RACI) | A **designated liquidity backstop** role is added: a redemption facility, standby buyer, or liquidator, named in the issuance terms. It is never the government. The government does not fund redemptions, under any circumstances. |
| 2.3 | Funding failure had no defined consequence | Framework §2.6 (stop condition 7) + §5.1; Companion §6.5 | If the funding source cannot pay, the timeline does **not** create a payment guarantee; the failure is a **stop condition** (loss of redemption capability). The right-vs-liquidity distinction is retained and stated plainly. |
| 2.4 | 7-day paper/offline recording (§13.2) conflicts with T+2 settlement and active redemption rights — double-spending / reconciliation risk | Framework **§13.2** (rewritten); Companion **§13.5** + **§15.3** | The 7-day paper-trading rule is **replaced in full; paper trading is not permitted**. New rule: disruption > 24 hours → halt new trades and new issuance; intake only in a sequentially numbered, dual-signed offline log; **no settlement, no transfer of title, no redemption payment until reconciliation**; independent verification of the offline log against the registry before resumption; maximum recovery 7 business days, then handover to the emergency protocol (§8.2). T+2 is suspended during disruption and disclosed. Double-spending prevention is stated explicitly (sequential numbering, dual signing, independent verification). |

**Numbering note (Companion):** in the Companion, §13.2 is *Severability — extended version*, and the disruption rule is a Framework §13.2 matter. To preserve the Companion's numbering and drop no section, the new disruption rule sits at **Companion §13.5 "Registry disruption — extended version (Framework, Section 13.2)"**, is cross-referenced in the Preface and coverage notes, and is mirrored in §15.3. Framework §13.2 itself carries the rule directly.

## 3. Damage Compensation Reserve Fund (Gemini critique, group 3)

| # | Gemini point | v2.3 section | What changed |
|---|---|---|---|
| 3.1 | EU Deposit Guarantee Directive 2014/49/EU analogy is invalid (bank deposits vs a specific physical asset) | Framework §3.1; Companion §2.4 | The analogy is **deleted as justification and explicitly withdrawn as not comparable**: bank deposits are standardised monetary claims in a diversified, supervised banking system; a tokenised RWA is a claim linked to a specific physical asset, exposed to custody, valuation, and legal risk with no counterpart in a deposit guarantee scheme. The Directive is not cited as a benchmark for any figure. |
| 3.2 | 0.5% flat rate is trivial — 0.5% of USD 1.5m = USD 7,500 | Framework §3.1; Companion §2 | The 0.5% flat rate is **retired as the sole rule** and retained only as a **pilot floor**. New rule: risk-based minimum = 0.5% floor **plus** a regulator-set risk add-on (asset class, custodian concentration, valuation uncertainty, operational history), set by the regulator **in writing, per pilot, before issuance**. |
| 3.3 | No per-claim cap, no replenishment time, no ultimate guarantor | Framework §3.1; Companion §§2.5–2.7 | Added: **per-claim cap, aggregate cap, replenishment within 90 days of a draw** (proposed pilot requirement), **annual stress test, annual public reporting** of the fund balance. Ultimate backstop stated honestly: **none** — the fund is capped at its balance, the government does not guarantee it, physical loss is covered by insurance at full asset value, and custodian default beyond the fund is a loss borne under the insolvency/priority rules (§4.4). |
| 3.4 | Worked example missing | Framework §§3.1, 12; Companion §2 | Worked example added: on the Singapore asset (SGD 2,000,000 / ~USD 1,500,000), the 0.5% floor is SGD 10,000 / ~USD 7,500 — and the text states why that sum alone is insufficient and why the risk add-on determines the actual reserve. |

## 4. Legal and governance gaps (Gemini critique, group 4)

| # | Gemini point | v2.3 section | What changed |
|---|---|---|---|
| 4.1 | Gradual Ownership for low-income housing unresolved: land registry, mortgage, transfer tax on repeated transfers, maintenance/service charges, use rights, holder death, intermediary bankruptcy, co-owner disputes | Framework §4.1; Companion §§5.1, 11.5 | A **per-asset Co-Ownership Deed, confirmed by local counsel before issuance**, is now mandatory for any residential/fractional asset, covering: maintenance/service charges; tax on each transfer; use/occupation rights; holder death/inheritance; holder/intermediary bankruptcy; co-owner disputes; exit. The limits are stated honestly — the deed is a precondition, not a solved problem. |
| 4.2 | Housing gradual ownership in the pilot | Framework §4.1; Companion §§5.1, 9 | Housing gradual ownership is **restricted to Phase B / the operational phase only — not Phase A**. Phase A tests a single non-residential asset. |
| 4.3 | Interim Trustee (§8.2) vague — powers, funding, who pays admin/legal costs | Framework §8.2; Companion §13.3 | Defined in writing: **appointment** (host government with the largest asset volume, or an alternative designated by the governments); **mandate** (preserve the registry, appoint a successor custodian, execute redemptions per queue, communicate); **limits** (no new issuance, no price/liquidity risk transfer); **funding** (from escrow + transaction fees, capped, accounted, reported to the regulator); **liability** (good faith only; wilful misconduct/gross negligence retained); **expiry 90 days, renewable once by the regulator** (proposed); **public report**. |

## 5. Architecture (Gemini critique, group 5)

| # | Gemini point | v2.3 section | What changed |
|---|---|---|---|
| 5.1 | Free tech choice (DLT / blockchain / traditional) + T+2 makes tokenisation indistinguishable from classic securitisation | Framework **new §3.6 "Token-Native Minimum"**; Companion **§§4.4–4.5** | New §3.6 requires, of every registry: authoritative record of holdings; fractional transfer; programmable transfer restrictions enforced at the registry; immutable audit log; supervisory API. The Framework now **admits honestly** that where a traditional centralised system is used, the distinct value vs classic securitisation is **fractional ownership + auditability + registry discipline, not settlement speed**; T+2 is a ceiling, and near-instant settlement applies only where the host regime permits it. |
| 5.2 | Identity separation (§3.5) vs automated AML/KYC (§3.3) — no verifiable-identity architecture | Framework §§3.3, 3.5; Companion §4.4 | **Verifiable-attestation model** adopted: identity data is held **only** by the licensed KYC provider that collected it; the platform and registry receive only an attestation (eligible/not, jurisdiction, limits); no raw identity data in transaction data; the regulator obtains identity data only via lawful process. The Framework does **not** claim zero-knowledge proofs or any privacy-enhancing cryptography unless actually implemented and independently verified. |
| 5.3 | (Consequential) | Companion §1 (risk matrix) | New liquidity-risk row added (mitigation = the §5.1 liquidity specification and backstop, not a government guarantee). |

## 6. "Minimal legislative change" (Gemini critique, group 6)

| # | Gemini point | v2.3 section | What changed |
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
| General | Cited v2.2 | Now cites Framework v2.3 (1 December 2026) throughout; date updated to 1 December 2026; GitHub-link placeholder kept (link to be inserted before submission). |

## 9. What was preserved from v2.2

Pilot gates (§2.5–2.6), independent pilot evaluation (§2.7), data protection and cybersecurity (§3.5), legal-rights and asset-linkage model (§4.4), per-pilot redemption specification (§5), pilot governance matrix / RACI (§7.5), regulatory change log (§10.4), phased pilot (§12), dispute-resolution distinction (§3.3), Foundation as suggested/non-mandatory (§7.3), and the full Companion structure (§§1–16). No v2.2 section was silently dropped.

## 10. What v2.3 does NOT do

- It does not claim the Framework has been tested live, piloted, or endorsed by any government, regulator, or institution.
- It does not claim the redemption timelines are achievable without the §5.1 preconditions.
- It does not claim the compensation fund can cover every loss, or that any government guarantees it.
- It does not present the Co-Ownership Deed, the Interim Trustee, or the liquidity backstop as tested mechanisms — they are proposed pilot requirements to be set in writing by the regulator before issuance.
- It does not answer ESMA Q19. That question is left explicitly unanswered, by design.
