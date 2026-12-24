# Write your own version: the design space and trade-offs

This draft is a **reference implementation**, not a standard and not the only version. Its purpose is to show that "carving reproduction for training purposes out of the grant" can be written down as a text.

Anyone may take one clause and write their own version for their own kind of work, jurisdiction and enforcement capacity. The license text itself may be freely copied, distributed, cited and modified under Section 8.2; a modified version only has to say that it is modified and not present itself as the official AICPL text (name protection: Section 2.4).

This page lays out the decisions that have to be made first. Each item gives the options, the choice this draft makes and its cost — not to decide for anyone, but so that changing one point comes with a view of what it pulls along.

## Five decisions that come first

| Decision | Options | This draft |
|---|---|---|
| What to reserve | (a) only "reproduction for training is outside the grant"; (b) reserve, plus conditions such as disclosure; (c) disclosure only, no reservation | (b): reservation is the premise, obligations are conditions |
| Legal hook | Scope of the grant (reproduction right) / contractual covenant / both | Both, with the scope of the grant first |
| Who bears the obligations | Trainer / distributor / service provider / downstream recipient | Trainer and distributor; service providers treated as distributors (now express in Sections 1.7 and 4.5) |
| Tiering | None / two tiers / four tiers | None in this version; uniform strong obligations |
| Enforcement and governance | Automatic termination / notice-and-cure / registration / no enforcement body | Automatic termination + 30-day cure; no enforcement body |

## 1. What to reserve

- **Reserve only (a)**: shortest, easiest to explain, closest to "all rights reserved by default." Cost: no disclosure or pass-through; the only question is whether the training copies were separately licensed, and proof and enforcement rest entirely on litigation.
- **Reserve plus conditions (b)**: this draft's choice. Reservation is the gate; disclosure, records, same-terms licensing, public release of a fully reproducible result and corresponding materials are uniform conditions. Cost: the heavier the obligations, the weaker the enforceability and the higher the barrier to adoption; public release of the Training Result (including weights) and "corresponding materials" are the two heaviest clauses in the text.
- **Disclosure only (c)**: closer to the US CLEAR / TRAIN bills and CC Signals' SourceConnection. It is easy to align with legislation and industry practice; the cost is that it does not stop training, only makes it visible, and it needs a registry or platform cooperation.

When changing this: reservation (a) and disclosure (c) can coexist, but do not make disclosure a precondition of permission, or you slide back to "approve first, train later" and lose the difference that conditions apply automatically.

## 2. The legal hook

- **Scope of the grant**: exclude training copies from the license; acting outside it means no permission, with no separate contract needed. This is Section 2.2 and the irreplaceable part of the project. Limit: in jurisdictions with broad statutory exceptions (fair use, TDM exceptions) it can be bypassed.
- **Contractual covenant**: require adopters, once they accept, to disclose and pass terms on. It binds those who sign, not those who do not; the benefit is that it does not depend on unsettled questions such as whether weights are adaptations.
- **Both**: this draft's choice. Scope of the grant handles "no permission"; contract handles "permission obtained but conditions breached." Cost: readers must keep the two claims distinct, and the text mixes easily (Section 6.3's "under copyright law and other laws" is there for this reason).
- **Where the claim lands**: the analysis focuses on persistent copies and outputs (capture to disk, dataset building, deduplication and tokenization, and outputs substantially similar to the work), not parameterization itself. This is an evidentiary strategy, not a definition of the right; Section 1.4 keeps the broad definition.

## 3. Who bears the obligations

- **Trainer**: closest to the act, but only useful if you can find and prove it.
- **Distributor**: the main bearer in this draft. Distribution is visible and traceable (weights, adapters, checkpoints, services).
- **Service provider**: Section 1.9 counts "making available to the public for interactive use over a network" as distribution, and Section 4.5 now expressly says "a provider of services remains a distributor." On the current text, a provider delivering a Training Result by API triggers Section 4.2; Section 4.2(C) requires public release of the Training Result including weights, parameters and other necessary materials sufficient to load, run and reproduce all functionality of the Training Result, and an API alone does not satisfy it; distributing a Training Result also presupposes that recipients can fully reproduce it under Section 1.12, failing which distribution or external service under Path B is not permitted. Whether later versions should relax this or offer a separate lower-obligation version is left to open questions 10 and 32.
- **Affiliates and subcontractors**: Section 1.3 brings Affiliates that control, are controlled by or are under common control with you, and contractors, subcontractors and cloud providers, into "You"; their acts are deemed yours. Section 3.7 bars evasion by swapping entities, clouds, API resale, asset transfers or reorganization. The cost is privity: an Affiliate that has not accepted the License is not automatically a party, and what is enforceable is a breach claim against the contracting party, so Affiliates must accept the License or sign a commercial license before using the Work in their own name.
- **Downstream recipient**: Section 6.6 protects good-faith recipients: where an upstream party is deemed never to have obtained a license under Section 3.6, their authorization is unaffected. The cost is that Section 3.6 deters the false discloser and knowing downstream, not the good-faith recipient.
- **How to choose**: placing duties on the person closest to the model or on the person closest to the revenue decides whether the clause can be enforced — and whether small projects are scared off. Most variants will pick only one or two of these actors.

## 4. Whether to tier

- **This version: no tiers (uniform strong obligations)**. Once the Work enters Training, obligations do not vary by share, purpose, contribution or separability of modules; any external distribution of a Training Result or provision of an Affected Service must perform all of Section 4.2 and satisfy Full Reproducibility. The early 0.2 draft had four tiers (trace/component/substantial/dominant), but tiers 1 and 2 did not require public release or corresponding materials, directly conflicting with "any external distribution must be fully reproducible" and being invoked to refuse opening; the old Section 4.4 also allowed "separable parts" to be graded separately, reopening the adapter-only gap. The strong version removes all lower tiers.
- **Why two/four tiers no longer sit inside one license**: lower tiers (disclosure-only evaluation/RAG, component tier without corresponding materials) are indeed easier to adopt, but they are a different bargain and belong in a separate light license, not as exceptions inside the strong one. Mixing them makes enforcement first argue about "which tier applies" and explains the mutually exclusive clause away.
- **Cost**: "contribution" no longer needs measurement, but the threshold is high — evaluation, RAG and index services provided externally must also fully reproduce the result (no retraining required, but at least independently loadable, runnable and modifiable); where a closed base model or unavailable necessary component cannot support that, only a Section 3.1 commercial license remains. This is the strong version's choice.
- **Boundaries**: evaluation reports, metric tables, leaderboards and analysis articles are not themselves Training Results (Sections 1.7, 4.4); a third-party base model is a dependency, not automatically a copyrighted object (Sections 1.8, 4.7); fixed prompts, caches and other non-training processing require a separate license (Sections 2.7, 4.7); an API returning only Reproducing Outputs remains an Affected Service and does not evade Full Reproducibility (Sections 4.6, 4.7); Full Reproducibility is outcome-level — no retraining is required, but the result must at least be independently loadable, runnable and modifiable; derived data, indices and cleaning pipelines that are loadable components or required for Full Reproducibility must be public, other corresponding materials may be provided in restricted form, and original corpora unrelated to reproduction need not be opened (Sections 1.10, 1.12, 4.2).
- **How to measure**: this version does not measure by tier; disclosure still requires share range, stage and scale. If a lower-obligation version is released later, metrics such as share, share after dedup, capability attribution or output similarity can be determined separately; do not copy them into the strong version.

## 5. Enforcement and governance

- **Automatic termination + cure**: this draft's choice. Breach terminates automatically (Section 6.1); a first non-willful breach may be cured within 30 days of notice (Section 6.2); willful false disclosure is void ab initio (Section 3.6). It depends on no enforcement body, but on someone willing to send notice and sue.
- **Registration**: the US CLEAR Act protects only registered works. Requiring registration aligns with legislation but excludes blogs, documentation and community answers; for such works the contractual path is more realistic than registration.
- **No enforcement body**: the 0.2 choice. Light, but "who sues" has no answer (open question 13).
- **Governance**: revisions by the maintainer through public discussion, released versions remain valid (Section 8.4); who may change the text and how input is taken in is still open question 18.

## Four smaller decisions

- **Language**: the current AICPL text does not regulate language versions, adopter choice or text conflicts; which language a downstream project includes or labels is part of its own release arrangement. The note that this repository's own content is governed by the Chinese text appears only in the README copyright/release section and does not bind adopters. If formal jurisdiction-specific localized versions are later published, their territory, relationships and conflict rules should be stated then.
- **Modification and name**: others may modify the text (Section 8.2), but modified versions must identify themselves, and the name does not travel with the text (Section 2.4 grants no trademark rights).
- **Patents**: this draft grants no patent rights (Section 2.4); the contribution guide only asks contributors for a non-assertion undertaking (CONTRIBUTING). Adding a patent-retaliation clause would significantly expand the strength — a route choice.
- **Good-faith downstream**: whether to protect good-faith recipients (Section 6.6) is a value judgment: protect them and the chain breaks slowly and compliant parties dare to take a license; do not, and deterrence is stronger but one upstream false disclosure zeroes out the whole chain.

## A minimal viable version

If all you want is to state a position, three clauses are enough; there is no need for eight:

1. The license grants copying, adaptation and distribution, but **reproduction for training purposes is outside the grant**;
2. A distributor of a Training Result produced under this license shall offer it on the same terms and retain source attribution;
3. No warranty; breach terminates.

These three keep the core proposition; the cost is no lower-obligation track, no disclosure, no downstream protection — every specific question is left to be added in use.

## Three ways to write it badly

- **Write it as a prohibition**: unconditionally requiring everything to be open makes models with mixed licenses undistributable; the end is not protecting public knowledge but nobody daring to use it.
- **Unsustainable obligations**: set the threshold too high with no low-obligation exit, and adopters will all drift to commercial licensing; either accept low adoption or release an explicit lower-obligation version — do not secretly tier inside the same text.
- **Put identity into the operative rule**: making "closed source" the rule's criterion conflicts with "the license applies equally to everyone"; keep mobilizing language in the manifesto, not in the obligations.

---

See also: [Charter](charter.md) · [Analysis](analysis.md) · [Open questions](open-questions.md) · [License text](../LICENSE.en.md) ([Chinese](../LICENSE.zh.md))
