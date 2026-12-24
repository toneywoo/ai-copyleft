# Open Questions

This list is one of the reasons the project exists. **Draft 0.2 answers none of the following.** They are left to lawyers, open-source maintainers, ML engineers and other participants.

Ordered by "what blocks us soonest."

---

## I. Legal structure

1. **Does training require a license at all?** Three jurisdictions differ. Should there be a different version per jurisdiction, or one text whose effect varies naturally by jurisdiction?
2. **Condition or covenant?** The draft chose condition + automatic termination. Get this wrong once and all remedies downgrade. Needs item-by-item review by counsel.
3. **Is a model a derivative work?** Decides whether Section 4 is copyright control or purely contractual promise.
4. **Can a contract exclude fair use?** US courts are divided; needs precedent.
5. **How to make an EU machine-readable reservation recognized?** (robots.txt? ai.txt? license metadata?)
6. **Relation to GPL**: incompatibility is a fact; should we provide an "additional terms" mechanism so GPL projects can attach AICPL on top?
7. **Relation to existing AI licenses**: OpenRAIL, RAIL, CC BY-NC, Fair Source, Commons Clause, MITNC-1.0 (exclusion), CCAI (derivative-work) — which can coexist, which conflict? (analysis §4.5)

## II. Scope and thresholds

8. **Share thresholds and tier boundaries.** Section 4.4 now has four contagion tiers (trace/component/substantial/dominant), but boundaries are blank. What numbers? By token, by parameters, by gradient contribution? How measured?
9. **Boundary of "training."** Retrieval augmentation (RAG), vector indexing, knowledge-base construction and evaluation sets are now treated as Training under Section 1.5 (Section 2.7), with the tier determined under Section 4.4; personal reading, retrieval and one-off questions are excepted. The text applies without exception to small fine-tuning runs and research use; whether to create an exemption or threshold is left for discussion.
10. **Does an API count as distribution, and should that be relaxed?** The text now settles it: Section 1.9 treats network interactive provision as distribution, and Section 4.5 expressly provides that "a provider of services remains a distributor." Providing a Training Result by API therefore triggers Section 4.2; Section 4.2(C) requires, from tier 2 and within the part the distributor may lawfully grant, public release of the Training Result including weights and parameters sufficient to load, run and reproduce it, and an API, hosted service or other access without delivering weights does not satisfy it. Services provided to others using Model Processing Materials or a Training Result are separately addressed in Section 4.7 (Affected Services), which requires only disclosure, attribution and downstream pass-through and does not require opening a third-party foundation model's weights (Section 1.8). Section 2.7 separately addresses the input side — fixed prompts, knowledge bases, retrieval augmentation, model services and model-purpose caching. This is very strong and hard to enforce; whether 1.0 should let an API substitute for weights, or create a lower-intensity service track, is left for discussion.
11. **Distillation.** Does Section 4.5 bite? Retraining on model outputs makes provenance vanish at "generation." This is the hardest hole.
12. **Post-training data** (SFT, RLHF, synthetic data): disclose separately? Much smaller than pre-training data, but far more informative.

## III. Enforcement and institutions

13. **Who enforces?** Single authors cannot litigate. Collective organization, foundation, or a GPL-style compliance body?
14. **Who sees the disclosure?** Public registry? Licensor? Regulator?
15. **How to get into procurement?** Enterprise procurement terms, audit rights, supplier commitments — least discussed and most likely to matter.
16. **Penalties**: liquidated damages, injunction, or public naming. The draft only has automatic termination.
17. **Domain and name**: AI Copyleft / AICPL availability and conflicts.

## IV. Governance

18. **Who may amend the license?** Currently "project maintainers"; needs a clearer process.
19. **Versioning**: released versions remain valid; how are new versions adopted?
20. **Language versions and enforceability**: with multiple language texts and localized versions simultaneously effective and the user able to choose (see LICENSE 8.6), does that affect incorporation or valid notice in jurisdictions where neither language is local? For counsel-reviewed local versions in major markets, how should their territory be marked and differences from the general texts handled?

## V. Disputes not written into the terms

21. **Can "use" become an independent controlled act?** Training is "use," but copyright lists reproduction, distribution, adaptation, performance. Making "use" itself controlled requires legislation (the EU TDM exception is an example), not drafting. If not, every constraint must land through reproduction/adaptation.
22. **Are weights adaptations?** If yes, are models with mixed licenses undistributable (every model an adaptation of millions of works)? If no, does Section 4 treatment of Training Results reduce to contractual promise only?
23. **Can the subject element defeat the "learning" analogy?** Does "personal" in PRC Copyright Law Art. 24(1) mean natural person, private, non-commercial only (is company-initiated training outside its scope from the start)? How to answer the "reading like a human" analogy in US decisions?
24. **How does the idea/expression dichotomy apply to weights?** The "learned regularities" are unprotected, but "expression copied during training" is protected — how to divide them evidentially? Who bears the burden of proving "only ideas were learned"?
25. **How to attribute acts of fully autonomous systems that exceed design goals?** Can "unforeseeable and unstoppable" break attribution? Does liability fall on designers, deployers, operators, or nobody? Who bears risk-creation and oversight duties — needs legislation/precedent; the license can pre-agree that "acts of systems you deploy or control are your acts," but cannot handle true loss of control.
26. **How are contagion tiers measured and proven?** Section 4.4 grades by "contribution" across four tiers, but token share, dedup share, capability attribution and output similarity each measure something else; no agreed metric. Distributor self-reports; if disputed and no proof of a lower tier, the higher tier applies — is that reverse burden workable? How to verify "distillation may not downgrade"? Section 4.4 last paragraph also lets "separable parts" (independent adapters, modules, separable weights) be graded separately; whether the test is technical isolation or independent attribution, and who bears the burden, is unsettled (analysis §3.1).
27. **Are "different terms" enough in US law?** AICPL expressly reserves training rights, distinguishing it from old MIT/GPL/CC licenses. Can that support "beyond scope" infringement, §504(c) willfulness, and the licensing-market argument under fair use factor four? How to answer "the market is self-created"? What evidence (real license deals, industry adoption, notice methods) keeps a court from treating it as a paper statement? Kadrey v. Meta (N.D. Cal. 2025) rejected "lost licensing market for training" as circular (analysis §4.1); what actual transactions, prices and refusals would avoid that objection?
28. **Can PRC Copyright Law Article 29 reach "training"?** It speaks of "rights not expressly licensed," while training uses the existing reproduction right; old licenses (MIT/GPL) expressly grant reproduction. Is training an unforeseen new mode of use that narrows the old grant? If the old license already expressly licensed reproduction, what room is left for Article 29? (analysis §4.3)
29. **Persistent copies or parameterization?** Medusa excluded training parameters themselves from reproduction; should the claim rest on persistent copies (crawling/storage, dataset building, deduplication, tokenization/preprocessing), or should Section 1.4 keep its broad definition covering transient copies? Split the definition, or keep it broad and shift the evidentiary focus in litigation? (analysis §4.3)
30. **Does the highest tier's openness extend to the training recipe and reproduction method?** Section 1.10's "corresponding materials" already include architecture and configuration, training code, key hyperparameters, data processing and cleaning pipelines, data-source lists and checkpoints, and Section 4.2(丁) requires them from tier 3; tier 4 is "same as tier 3" — so the recipe and reproducible method are handed over at tier 3. Whether to move (丁) up to tier 4, or narrow "corresponding materials" to "the minimal technical description needed to understand," is disputed (some see it as too heavy, practically impossible); the text is left unchanged for adopters to discuss. Section 4.2(C) already requires, from tier 2 and within the part the distributor may lawfully grant, public release of the Training Result including weights and parameters sufficient to load, run and reproduce it, and an API does not substitute; whether to relax this is left for discussion. (analysis §4.3)
31. **Should Affected Services be a separate tier?** The 0.2 draft lists RAG, knowledge-base, agent and model services provided to others using Model Processing Materials or a Training Result as an "Affected Service" (Section 4.7), with disclosure, attribution and downstream pass-through obligations, without requiring a third-party foundation model's weights to be opened; where the service delivers a Training Result and meets the public-release threshold, Section 4.2(C) still applies. Is this sufficient reciprocity, or should services be tiered by scale or depth of use? Should an API-only service without weight delivery remain "not satisfying" Section 4.2(C), or may higher disclosure and audit substitute for a lighter openness obligation? (analysis §5.1)

---

New questions: one-sentence question + why it blocks + who can answer. Open an issue.
