# AICPL vs. AICL: Different Licensing Paths

> Prepared on 2026-12-25. This comparison is based on the AICPL 0.3 draft (2026-12-25) and the public v0.1 draft and documentation of [Andy7yan/ai-copyleft-license](https://github.com/Andy7yan/ai-copyleft-license); the AICL summary is based on its public v0.1 text and documentation without independent line-by-line verification, and its official text controls. It is a design comparison between proposals, not legal advice. Outcomes depend on jurisdiction, work type, license text, evidence and the facts of each dispute.

## 1. One-sentence difference

**AICL resembles a post-deployment, stage-by-stage disclosure and reciprocity mechanism: training may initially be within the grant, but deployment triggers a choice between releasing parameters or training data for each applicable stage.**

**AICPL resembles an input-side authorization and condition mechanism: for new versions explicitly released under AICPL, training, RAG, knowledge bases, fixed prompts, model-service context and model-purpose caching are placed outside the default grant or subject to specific conditions. Use requires a separate license or compliance with disclosure, records, attribution and downstream flow-down obligations.**

Both seek to make training, evaluation, retrieval augmentation and model-service use traceable and reciprocal. They differ in their legal entry point, trigger event, remedies and enforcement model.

## 2. Basic facts

| Topic | AICPL | AICL |
|---|---|---|
| Name | AI Copyleft Public License 0.3 draft | AI Copyleft License v0.1 Public Draft |
| Repository | [toneywoo/ai-copyleft](https://github.com/toneywoo/ai-copyleft) | [Andy7yan/ai-copyleft-license](https://github.com/Andy7yan/ai-copyleft-license) |
| Timing information | Draft dated December 2026; comparison baseline `e88d60f` | Repository created 2026-12-22 01:13 UTC, i.e. 09:13 Beijing time |
| Text/document license | Repository contents are released under the AICPL 0.3 draft; the license is provided in Chinese and English without a language-choice or conflict rule, while the repository's own maintenance note is in the README copyright/release section | AICL license text and documentation are under CC BY 4.0; other repository materials retain their own notices |
| Legal certainty | Explicitly recognizes uncertainty around U.S. fair use, contract formation, China/EU/U.S. applicability and weight/output infringement | Explicitly says the draft has not been production-validated, has no OSI approval and is not guaranteed enforceable; weight copyright, downstream rights, privacy and third-party data remain open |

## 3. AICL’s main path

### 3.1 Training is not initially excluded

AICL Section 2 grants worldwide, non-exclusive, royalty-free copyright permission to copy, modify, share, publicly display and perform the Work, including for commercial purposes and Training, subject to Sections 3–7. Its emphasis is therefore not a separate pre-training permission, but **post-training and post-deployment disclosure, reciprocity, downstream licensing and compliance**.

AICL Section 6 separately addresses text and data mining reservations. Where the law permits, the licensor may expressly reserve reproduction and extraction for TDM outside the grant; exceptions that cannot be reserved remain available. If a required route is unlawful, the draft requires separate permission before Deployment or suspension of affected deployment until a compliant alternative is available.

### 3.2 Deployment is the trigger

AICL defines Deployment to include:

- supplying a model or adapter to another party;
- offering hosted inference, including a free demo;
- internal commercial production.

Private testing alone is excluded. Training performed or commissioned for deployment, including work by affiliates, contractors, intermediaries or on behalf of the licensee, may be in scope.

### 3.3 Choose A or B for each applicable stage within 30 days

Within 30 calendar days after first Deployment, AICL requires publication of route A or B for each applicable training stage:

| Stage | A: Parameters | B: Data |
|---|---|---|
| Initial or continued pretraining | Full checkpoint | Stage corpus |
| Fine-tuning or reinforcement learning | Usable delta or full result | Stage inputs and feedback |
| Distillation | Student checkpoint | Inputs and targets |

Route A is not satisfied by an encrypted file, a paid API or an adapter that cannot be loaded independently. It requires usable parameters, architecture code, configuration, necessary tokenizer and loading instructions. Route B requires enough data to reconstruct the inputs, including synthetic examples, preferences, rewards, targets, provenance, processing code, filters and mixing instructions. A manifest alone is insufficient.

### 3.4 Final checkpoints and lineage

If a final complete checkpoint retains updates from earlier pretraining, SFT or RL stages, publishing that complete checkpoint may cover multiple stages, provided the lineage and stages are identified. Publishing only a delta generally does not satisfy this multi-stage rule.

AICL also requires records of the steps that produced the model, including stages, data routes, licensing and deployment information. Splitting runs, renaming them, hiring intermediaries or using affiliates does not automatically break the chain.

### 3.5 Distillation, synthetic data and software source

AICL treats the following as Training:

- using protected material as examples, targets or feedback;
- generating examples from the Work for training;
- updating a covered model even with unrelated data;
- deliberate distillation from such a model.

For distributed executable software, AICL also requires editable source code, build scripts and related materials. Merely running a training library, simulator, reward function or other infrastructure does not itself trigger a model-release obligation.

### 3.6 Breach and cure

Under AICL Section 7, a violation ends the license. For a first violation, full cure within 30 calendar days of written notice reinstates permissions. The cure period does not extend the publication deadline. Termination does not cancel independent grants to compliant downstream recipients.

## 4. AICPL’s main path

### 4.1 Separate authorization scope from contagion level

AICPL distinguishes:

1. whether a use is within the default license grant; and
2. what downstream obligations apply once the use is authorized or conditions are met.

For new versions explicitly released under AICPL, training, fine-tuning, distillation, evaluation, RAG, vector indexes, knowledge-base construction, fixed prompts, system instructions, few-shot examples, agent rules, model-service context, and persistent caching, tokenization, embedding and indexing for those purposes are excluded from the Section 2.1 default grant by Section 2.7.

This does not prohibit every retrieval, evaluation or one-off question. AICPL provides exceptions for personal reading, retrieval, commentary, teaching and one-off questions, as well as temporary caching needed for transmission, browsing, security, logging, billing, failure recovery and backup. Retrieval augmentation, vector indexing, knowledge-base construction and evaluation are now expressly treated as Training under Section 1.5, so the path to authorization is the same as for other training; Section 4.4 creates no lower-obligation tier, and external service carries the same obligations as any other Training Result — disclosure, attribution, same-terms downstream licensing and pass-through, public release of a fully reproducible result and corresponding materials. **Authorization and downstream obligations are separate questions, but this version no longer grades them by purpose.**

### 4.2 Two paths for using the work

AICPL currently offers two principal paths:

1. a separate written license from the licensor; or
2. compliance with AICPL’s disclosure, record-keeping, attribution, full reproducibility and result release upon external distribution, and downstream flow-down obligations.

Disclosure identifies whether the work was used, the version used, its approximate share of the training data, the training stages involved (pre-training, fine-tuning, alignment, distillation, retrieval, evaluation), and the type and scale of the training result; model services and the like fall within the Section 2.7 license scope, not the Section 3.3 disclosure items. Exact data granularity, burden of proof and record retention remain engineering and legal open questions.

### 4.3 Uniform strong obligations, not contribution tiers

AICPL 0.3 strong-obligation version no longer divides Training Results into four tiers. It has one set of obligations: every Training Result — whether the Work serves only as an evaluation set, retrieval/index corpus, training-data component, significant source or primary source of capability, and regardless of share or whether it can be separated into independent adapters or modules — when distributed externally or provided as a service, must be licensed under the same terms, publicly released in a form that can fully reproduce all functionality (including weights, parameters and necessary materials), provided with corresponding materials, and passed downstream.

The choice avoids embedding lower-obligation tiers in the same license: the old tier 1 required only disclosure and tier 2 omitted corresponding materials, directly conflicting with "any external distribution must be fully reproducible" and being invoked to refuse opening; the old Section 4.4 also graded "separable parts" separately, reopening the adapter-only or module-only gap. Lower-obligation versions (such as a disclosure-only evaluation/RAG version) will be released separately, not as exceptions within this License.

**Boundaries.** "Attributable to the Work" does not require model weights to be derivative works under copyright law or substantially similar to the Work; Reproducing Outputs remain limited to substantial similarity (Section 1.7). Evaluation reports, metric tables, leaderboards and analysis articles are not themselves Training Results; only substantial portions, indices, datasets, checkpoints, prompts or executable processing materials they contain are governed by the corresponding sections (Sections 1.7, 4.4). Full Reproducibility is assessed with respect to the result itself: recipients must be able to independently load, run and modify the Training Result and obtain substantially the same functionality, behaviour and outputs under the same or an identifiable version, inputs, parameters, random seeds, retrieval snapshot and publicly documented runtime environment; no retraining from the original corpus is required, non-material variance from randomness, hardware, framework or quantization is tolerated, but differences maintained through undisclosed server-side processing, hidden data or additional keys are not; for a model result, recipients must at least obtain weights and components sufficient to independently load and achieve all functionality (Section 1.12). A third-party foundation model is not itself a Training Result and its weights need not be opened, but Path B is equally unavailable where the delivered artifact depends on a base that cannot lawfully be obtained and cannot fully reproduce the result (Sections 1.8, 4.7). Fixed prompts, caches and other non-training processing require a separate Section 3.1 license; an API returning only Reproducing Outputs is still an Affected Service and cannot rely on "we provide only outputs" to evade Full Reproducibility (Sections 2.7, 4.6, 4.7). Original training corpora unrelated to reproduction need not be opened; derived data, indices and cleaning pipelines that are loadable deliverable components or required for Full Reproducibility must be made public, failing which Path B does not hold; other corresponding materials may be provided in redacted, summarized, banded or confidential-review form (Sections 1.10, 1.12, 4.2).

### 4.4 No retroactive relicensing of legacy GPL/MIT works

AICPL does not automatically change versions previously released under GPL, MIT, BSD, Apache, CC or other licenses. Rights already granted for old versions cannot be unilaterally withdrawn by the new agreement.

Relicensing a legacy project requires rights-holder consent, multi-contributor authorization, dual licensing, a valid relicensing process or another legal mechanism. For multi-contributor projects, the relevant question is not merely community support but whether the necessary rights holders have authorized the change.

## 5. Comparison table

| Dimension | AICPL current draft | AICL v0.1 draft |
|---|---|---|
| Primary legal move | Retain or condition training, RAG, knowledge bases, prompts, model-service context and model-purpose caching in the input-side grant | Initially grant training, then impose post-deployment disclosure and reciprocity |
| Main trigger | Training/model processing, RAG, knowledge bases, prompts, model services and related use; external distribution or service uniformly carries full reproducibility and all downstream obligations | Deployment of models, adapters, hosted inference or commercial internal production; private testing excluded |
| Core remedy/return | Disclosure, training records, attribution, public release of a fully reproducible result upon external distribution, corresponding materials and downstream flow-down; no tiers | Within 30 days per stage, choose parameters or data/feedback release, with provenance and reconstruction materials |
| Relationship of weights and data | Does not make derivative-work status of weights a prerequisite for license conditions; weights, outputs and services are subject to uniform obligations | Does not assume copyright in weights; relies on license conditions, deployment obligations and a parameter/data choice |
| Data-release intensity | Focuses on source, version, share range, stage, records and flow-down; external distribution requires corresponding materials; third-party training corpora are not required to be opened by this License | Route B requires substantial stage inputs, feedback, synthetic data, sources, filters and reconstruction instructions; independent third-party corpus is not automatically required merely because a base model was obtained |
| RAG, retrieval and evaluation | Section 2.7 specifically addresses RAG, vector indexes, knowledge-base construction and evaluation, with exceptions for one-off questions and ordinary temporary caching; external services are subject to the same full reproducibility and downstream obligations as training, with no lower tier | Evaluation and retrieval alone are excluded, but feeding protected passages or demonstrations into a learning update can be Training |
| Prompts and caching | Fixed prompts, system instructions, few-shot examples, agent rules, model-service context and model-purpose persistent caching, tokenization, embedding and indexing are expressly addressed | The reviewed text does not provide equally granular prompt, vector-store or cache rules; these are handled mainly through Training, Deployment, stage inputs and data-disclosure concepts |
| Software source code | Software derivative, distribution and source obligations depend on AICPL Sections 3–4 and the actual work/product form | Executable software distribution requires editable source, build scripts and related instructions |
| Downstream transfer | License chain follows copies, distribution, sublicensing, services and results; no obligation may be lowered, split or evaded through entity substitution, and Section 4.5 sets the full-chain rule | Pass-through applies to works, parameters, datasets and adapted products; additional restrictions are prohibited, with specific rules for model and data releases |
| Breach handling | License terminates automatically; a first non-willful violation is reinstated if cured within 30 days after notice; intentional false disclosure and the like are deemed never to have obtained a license under Section 3.6 and cannot be cured. Post-termination infringement, statutory exceptions and damages are determined by the competent authority under applicable law | First violation has a 30-day cure period; cure restores permission, but does not extend disclosure deadlines |
| Legacy licenses | No automatic retroactivity for GPL/MIT and similar old releases; relicensing requires valid authorization or consent | No automatic upgrade; no blanket compatibility assumption with GPL, CC BY-SA or similar licenses |
| Enforcement difficulties | Proving training facts, shares, vector indexes, caching, service calls and downstream use; multi-jurisdiction fair-use and TDM exceptions | Training lineage, merging/pruning/partial initialization, affiliates and contractors, privacy, third-party rights, hosting cost and anonymous mirrors |
| Engineering work | Bilingual text, analysis, open questions and machine-readable metadata discussion; SPDX structuring remains open | Test cases, scenarios, machine-readable reservations and open questions are published |

## 6. How the two can complement each other

They are not mutually exclusive. A possible combination is:

1. **Use AICPL as the baseline input-side authorization layer.**
   Define when training, RAG, knowledge bases, prompts, vector indexes, caching and model services require permission, and preserve exceptions for personal use and ordinary infrastructure caching.

2. **Use AICL’s lineage and parameter/data choice as an optional strong-reciprocity module.**
   Projects willing to bear full data or weight disclosure can add stage records, deployment deadlines, final-checkpoint rules, delta rules, distillation rules and data-reconstruction requirements.

3. **Separate disclosure obligations from complete data-release obligations.**
   Disclosure and record-keeping may be easier for small projects and can better accommodate privacy, trade-secret and third-party copyright constraints. Full data release is stronger but carries higher privacy, security, cost and authorization risks.

4. **Engineer evidence for APIs, agents and RAG.**
   Records should distinguish requested context, persistent knowledge-base storage, feedback training, cache retention, retrieval-source versions, vector-index versions and model versions. Output similarity alone is weak evidence of input-side use.

5. **The same logic supports commercial licensing for non-open works.**
   Proprietary software, datasets, corpora, documentation, APIs, SaaS offerings and enterprise data do not need copyleft contagion, but can exclude training, RAG, knowledge bases, fixed prompts, model caching and model services in an EULA, data license, SaaS agreement or enterprise procurement contract. A separate commercial license, data-processing agreement, audit and indemnity terms can then govern permitted use. The reciprocal open-source track sets public rules; the commercial track serves enterprises that do not want to disclose training data, weights, prompts or pipelines.

6. **Handle compatibility through consent and license merging.**
   Shared spirit does not mean the licenses can be combined, are GPL-compatible, or bind every downstream model automatically. Conflicting deadlines, termination, cure, privacy, third-party data, contributor consent and cross-border enforcement must be resolved.

## 7. Legal layers that should not be conflated

First, **license scope** asks whether a use is authorized and what conditions apply.

Second, **infringement and statutory exceptions** ask whether an unauthorized or noncompliant use may nevertheless be lawful under fair use, TDM exceptions, contract exceptions, privacy rules or other local law.

Third, **whether weights or outputs are derivative works, copies or substantially similar** is a post-dispute copyright question. It may affect damages, injunctions and evidence, but it should not be treated as the only prerequisite for creating a training-license condition.

Fourth, **contract formation, standard terms, consumer protection, server/user location and cross-border enforcement** may affect actual validity. Neither draft has completed that multi-jurisdictional validation.

## 8. Commercial software, commercial content and the stability of AICL

Training licensing is not open-source-only. Proprietary software, datasets, corpora, documentation, APIs, SaaS outputs, model weights and enterprise data can use existing rights in reproduction, extraction, storage, indexing, adaptation, communication to the public, database rights, contract rights, trade secrets and data processing to separate training, fine-tuning, distillation, RAG, knowledge bases, prompts, model services and model-purpose caching. EULAs, data licenses, SaaS agreements, model licenses, data-processing agreements and enterprise procurement contracts can set fees, term, territory, model scope, usage volume, audit, retention, output ownership, indemnity and breach liability.

However, a standalone “training right” is not yet a clearly recognized new copyright right in every jurisdiction. The safer formulation is that the rightsholder has not licensed the copying, storage, extraction, indexing or service provision needed for training and related processing, and may therefore allocate those uses through license scope and contractual conditions. For facts, ideas, methods, unprotected data or materials with an unclear rights chain, copyright licensing alone may be insufficient; contracts, access controls, database rights, trade secrets, data compliance or unfair-competition claims may also be needed.

AICL is operationally strong as a contract and compliance framework because it defines deployment, training stages, lineage, affiliates, contractors, distillation, synthetic data, parameter-or-data disclosure, cure periods and third-party-right limitations. Its copyright enforcement remains subject to unresolved issues: whether training reproduction falls within fair use, TDM exceptions or other statutory exceptions; whether weights or outputs protect expression; whether full training data conflicts with privacy, trade secrets, third-party copyright or cross-border transfer rules; whether contractual duties bind unsigned downstream parties, affiliates and common-control entities; and whether merging, pruning, commissioned training or intermediary arrangements can be proven.

AICL is therefore best understood as a post-deployment disclosure, stage reciprocity and commercial negotiation framework. AICPL is better suited to input-side reservation, model-processing boundaries, provenance records and open-source license chains. A combined model can offer baseline authorization, optional strong reciprocity and enterprise commercial licensing, but it does not replace jurisdiction-specific legal review, contributor consent, data compliance or real dispute validation. For this repository, the AICPL main text is aimed at open-source and commercial open-source works; training reservation on purely proprietary software, documentation or outputs is the rightsholder's own commercial choice, handled through a separate commercial training license, not folded into AICPL and not dependent on an AICPL Path B switch.

## 9. Questions for the next revision

- Retrieval augmentation, vector indexing, knowledge-base construction and evaluation are already treated as Training; the remaining boundary is how technical fields distinguish personal reading, retrieval and one-off questions from provision to others through model services, RAG or knowledge bases?
- When do fixed prompts and agent rules become user input rather than a licensor-provided model-service component?
- How should retention, deletion and audit rules differ for ordinary caches, model-purpose caches, vector indexes and training datasets?
- What evidence chain can connect output similarity, missing source notices, API logs, prompts and training records?
- How can complete data release be replaced when training data contains personal information, trade secrets or third-party copyright material?
- How should multi-contributor relicensing, old-version rights and downstream consent be documented?
- What are the trigger and termination points for distillation, synthetic data, adapters, APIs, agent workflows and downstream open models?

## 10. Sources

- [AICPL repository](https://github.com/toneywoo/ai-copyleft)
- [AICPL discussion: authorization scope is not a derivative-work argument](https://github.com/toneywoo/ai-copyleft/discussions/2#discussioncomment-20696565)
- [AICL repository](https://github.com/Andy7yan/ai-copyleft-license)
- [AICL v0.1 draft](https://github.com/Andy7yan/ai-copyleft-license/blob/main/licenses/AICL-0.1-draft.txt)
- [AICL open questions](https://github.com/Andy7yan/ai-copyleft-license/blob/main/docs/open-questions.md)
- [AICL related work and legal context](https://github.com/Andy7yan/ai-copyleft-license/blob/main/docs/related-work.md)
