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
| Tiering | None / two tiers / four tiers | Four tiers |
| Enforcement and governance | Automatic termination / notice-and-cure / registration / no enforcement body | Automatic termination + 30-day cure; no enforcement body |

## 1. What to reserve

- **Reserve only (a)**: shortest, easiest to explain, closest to "all rights reserved by default." Cost: no disclosure or pass-through; the only question is whether the training copies were separately licensed, and proof and enforcement rest entirely on litigation.
- **Reserve plus conditions (b)**: this draft's choice. Reservation is the gate; disclosure, same-terms licensing, public release and corresponding materials are tiered conditions. Cost: the heavier the obligations, the weaker the enforceability and the higher the barrier to adoption; public release of the Training Result (including weights) and "corresponding materials" are the two heaviest clauses in the text.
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
- **Service provider**: Section 1.9 counts "making available to the public for interactive use over a network" as distribution, and Section 4.5 now expressly says "a provider of services remains a distributor." On the current text, a provider delivering a Training Result by API triggers Section 4.2; Section 4.2(C) requires, from tier 2, public release of the Training Result including weights, parameters and other necessary materials sufficient to load, run and reproduce the outputs and functionality related to the Work's contribution, and an API alone does not satisfy it; distributing a Training Result also presupposes that recipients can fully reproduce it under Section 1.12, failing which distribution under Path B is not permitted. Whether later versions should relax this is left to open questions 10 and 32.
- **Affiliates and subcontractors**: Section 1.3 brings Affiliates that control, are controlled by or are under common control with you, and contractors, subcontractors and cloud providers, into "You"; their acts are deemed yours. Section 3.7 bars evasion by swapping entities, clouds, API resale, asset transfers or reorganization. The cost is privity: an Affiliate that has not accepted the License is not automatically a party, and what is enforceable is a breach claim against the contracting party, so Affiliates must accept the License or sign a commercial license before using the Work in their own name.
- **Downstream recipient**: Section 6.6 protects good-faith recipients: where an upstream party is deemed never to have obtained a license under Section 3.6, their authorization is unaffected. The cost is that Section 3.6 deters the false discloser and knowing downstream, not the good-faith recipient.
- **How to choose**: placing duties on the person closest to the model or on the person closest to the revenue decides whether the clause can be enforced — and whether small projects are scared off. Most variants will pick only one or two of these actors.

## 4. Whether to tier

- **No tiers (0/1)**: one work in, the whole model under one set of obligations. The problem is not that it is too strict but that **nothing can be released**: a model typically mixes works under incompatible licenses, and 0/1 contagion makes every model undistributable by anyone. That is a prohibition, not copyleft.
- **Two tiers**: trace (light obligations, without public release or corresponding materials) and substantial (full obligations). Easiest to explain and closest to measurable; the cost is that there is no place for the middle ground (component).
- **Four tiers**: this draft's choice: trace / component / substantial / dominant. Obligations escalate; Section 4.5 applies to every tier, and no tier may be lowered through retraining, distillation, adapters, synthetic data or services. The cost is that "contribution" has no agreed metric; tiers are self-reported, and in dispute the higher tier applies — the biggest weakness the draft itself admits (open question 26).
- **How to measure**: share, share after dedup, capability attribution and output similarity each measure something different. If you are writing a version for your own use, keep only the dimension you can actually measure; do not copy four tiers by reflex.

## 5. Enforcement and governance

- **Automatic termination + cure**: this draft's choice. Breach terminates automatically (Section 6.1); a first non-willful breach may be cured within 30 days of notice (Section 6.2); willful false disclosure is void ab initio (Section 3.6). It depends on no enforcement body, but on someone willing to send notice and sue.
- **Registration**: the US CLEAR Act protects only registered works. Requiring registration aligns with legislation but excludes blogs, documentation and community answers; for such works the contractual path is more realistic than registration.
- **No enforcement body**: the 0.2 choice. Light, but "who sues" has no answer (open question 13).
- **Governance**: revisions by the maintainer through public discussion, released versions remain valid (Section 8.4); who may change the text and how input is taken in is still open question 18.

## Four smaller decisions

- **Language**: the Chinese and English texts are both official and effective at the same time, and the user may choose (Section 8.6); localized versions for specific jurisdictions can likewise be effective alongside the general texts. For multi-jurisdiction adoption, state each localized version's territory, its relation to the general texts, and how conflicts are resolved.
- **Modification and name**: others may modify the text (Section 8.2), but modified versions must identify themselves, and the name does not travel with the text (Section 2.4 grants no trademark rights).
- **Patents**: this draft grants no patent rights (Section 2.4); the contribution guide only asks contributors for a non-assertion undertaking (CONTRIBUTING). Adding a patent-retaliation clause would significantly expand the strength — a route choice.
- **Good-faith downstream**: whether to protect good-faith recipients (Section 6.6) is a value judgment: protect them and the chain breaks slowly and compliant parties dare to take a license; do not, and deterrence is stronger but one upstream false disclosure zeroes out the whole chain.

## A minimal viable version

If all you want is to state a position, three clauses are enough; there is no need for eight:

1. The license grants copying, adaptation and distribution, but **reproduction for training purposes is outside the grant**;
2. A distributor of a Training Result produced under this license shall offer it on the same terms and retain source attribution;
3. No warranty; breach terminates.

These three keep the core proposition; the cost is no tiering, no disclosure, no downstream protection — every specific question is left to be added in use.

## Three ways to write it badly

- **Write it as a prohibition**: unconditionally requiring everything to be open makes models with mixed licenses undistributable; the end is not protecting public knowledge but nobody daring to use it.
- **Unmeasurable obligations**: everyone self-reports tiers and every metric measures something else, so the clause is only a confession; keep at least one dimension you can prove.
- **Put identity into the operative rule**: making "closed source" the rule's criterion conflicts with "the license applies equally to everyone"; keep mobilizing language in the manifesto, not in the obligations.

---

See also: [Charter](charter.md) · [Analysis](analysis.md) · [Open questions](open-questions.md) · [License text](../LICENSE)
