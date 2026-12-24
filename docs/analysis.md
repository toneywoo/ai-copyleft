# Analysis and Boundaries

This document collects the legal and engineering judgments from the December 2026 launch discussion. **It is not legal advice.** All legal information comes from public decisions and documents as of December 2026; every item may be overturned — bring case law.

---

## 1. First, split "disclosure" apart

One word mixes four things; mixed together they never get discussed clearly:

1. **A list filed before or after training** — which sources, which version, which license, what share.
2. **Proving ex post "I did use it"** — finding traces of your text inside a model.
3. **Proving ex post "I did not use it"** — companies will certainly demand this one.
4. **Disclosing training products too** (post-training data, synthetic data, distilled data).

Item 1 is engineering discipline. Items 2 and 3 are statistical, and **asymmetric**: one can occasionally prove "used"; proving "did not use" is essentially impossible. Item 4 runs straight into privacy and third-party contracts, and contains a technical hole nobody has closed (see §5).

---

## 2. The legal pivot: condition, covenant, property right

GPL works not because its text is elegant, but because its condition hangs on an act controlled by an **exclusive right**: distributing copies. If you do not accept the license, distribution infringes. No signature, no counterparty needed, assertable against the world, injunctive relief available — this is a **condition**, the way a property right operates.

"You promise not to use it for training" is something else: a **covenant**, remedied in contract, requiring proof of loss, hard to quantify, binding only signatories.

**Key correction**: training is a "use," but training necessarily involves **reproduction** (crawling to disk, deduplication, tokenization, batches during training). So the right drafting is not to restrict "use" but to translate the restriction into the reproduction right:

> Reproduction is licensed, but licensed reproduction does not include reproduction for training purposes.

Drafted this way it lands on an exclusive right and is a condition. **The only thing that can defeat it is not doctrine, but an exception clause**: if a jurisdiction treats "reproduction for training" as fair use or a TDM exemption, that reproduction needs no license, and the condition never gets on the field.

- PRC Copyright Law: use beyond the license scope is infringement, not breach of contract. The reproduction route is viable in Chinese law.
- Drafting requirement: write "not licensed outside the scope" plus **automatic termination**; once written as "you promise not to use for training," it degrades to a covenant and remedies downgrade.

### 2.1 Why reproduction, not adaptation

Bottom line first: **"learning knowledge" is no defense; but "weights are adaptation" also fails.** When both fail, the only defensible landing point is the reproduction right.

**Subject.** Only natural persons, legal persons or unincorporated organizations can act in law; machines do not act, and acts are attributed to developers. So "the machine cannot learn" does not imply "therefore adaptation"; it implies "therefore this is something **the company** did." This is why the license puts obligations on "you" (natural person, legal person, unincorporated organization), not on the model.

**"Learning" is neither a right nor a defense.** It appears only in a narrow exception: PRC Copyright Law Art. 24(1), "for **personal** study, research or appreciation, using a published work of another." The subject is a natural person, private, non-commercial. An industrial training run initiated by a company over a full corpus is outside that sentence; it does not even get a ticket. US decisions have used the "reading like a human" analogy (Bartz) — a target to argue against, not settled law.

**The idea/expression dichotomy protects "you learned the idea without infringing"; it does not protect "you reproduced the expression while learning the idea."** And training necessarily makes copies. That sentence is enough to defeat the "learning" defense on the elements.

**Why not adaptation:**

- Adaptation and derivative works require the original expression to be identifiable in the result (substantial similarity). Weights contain no identifiable expression; laws and methods are ideas, unprotected. The adaptation theory needs a precedent holding that weights carry expression.
- If weights were adaptations, every model would be an adaptation of millions of works under mutually incompatible licenses, and no one could release anything. Courts will avoid that conclusion.
- Chinese practice is the same: in the Yiruike case, model structure and parameters were protected through unfair competition (competitive interests), not copyright.

So the "weights are adaptation" view needs new rules; it is not a reading of current law. The draft therefore lands on reproduction (Section 2.2) and output (Section 1.7(b)), not on "weights = adaptation."

Section 1.1 therefore does not presuppose whether model weights or parameters are works: the Work may include code, documentation, data, databases, weights, parameters, adapters, indices and other materials, but rights are granted only within the scope the Licensor lawfully holds or is entitled to grant, with rights and remedies under trade-secret, contract and other law reserved. That covers training copies and database extraction without handing the other side an attack that the draft created a new copyright entitlement.

**A connected question: where does a downstream license come from?** This License does not adopt the GPLv3 §10 structure under which each recipient receives a license directly from the original licensor; instead authorization travels hop by hop through Section 4.2(B) and Section 5.2. Section 6.5 blocks only "upstream breach causing termination," not Section 3.6's "upstream never obtained a license" — if upstream never had one, the authorization it gives under Section 4.2(B) has no source. Section 6.6 fills that gap: where an upstream party is deemed never to have obtained a license under Section 3.6, a good-faith downstream recipient's authorization is unaffected, and the Licensor agrees not to assert infringement claims against it on that basis; after notice, however, the recipient must stop further distribution and provide records. The cost is that Section 3.6 deters the false discloser and knowing downstream, not the good-faith recipient.

**Downstream licensing leaves no room to open only a part (filled in and tightened by the 0.2 draft).** Licensing under Section 4.2(B) and Section 5.2 was previously confined to the scope of rights the distributor "holds or is entitled to grant"; that opening is easily bypassed — license the Training Result to a subsidiary, fine-tune on a closed model, release only an adapter or delta, then argue that the obligation reaches no further than the part "I hold rights in". The 0.2 draft makes the rule mutually exclusive and treats third-party rights clearance as the licensee's performance risk; the 0.3 draft further anchors Full Reproducibility at the outcome level: it is assessed with respect to the Training Result itself (deliverable components such as weights, parameters, adapters, indices, knowledge bases and Derived Data Materials), and requires that recipients can independently load, run and modify the result and obtain substantially the same model functionality, behaviour and outputs as provided by the distributor under the same or an identifiable version, inputs, parameters, random seeds, retrieval snapshot and publicly documented runtime environment, without depending on the distributor or the Licensor to supply undisclosed parts; recipients are not required to re-execute the training process from the original corpus, and for a model result must at least obtain weights, parameters and other components sufficient to independently load, run and achieve all functionality (Sections 1.10, 1.12, 4.2). non-material variance from randomness, hardware, framework or quantization that can be explained or eliminated does not fail the test, while differences maintained through undisclosed server-side processing or hidden data do not satisfy it (third-party components the recipient can lawfully obtain from a public source under their original licenses permitting the use do not constitute an obstacle). The draft does not permit partial reproduction "related to the Work's contribution" or the splitting off of individual weight modules: splitting by module, functionality or source of contribution looks like demanding only the part related to the Work, but in practice leaves the distributor to argue which modules are independent and which are related, opening a discretionary gap. The rule is therefore all or nothing — either enable recipients to obtain weights, parameters and necessary components sufficient to independently load, run, modify and fully reproduce the Training Result (at minimum loadable weights), or do not distribute or provide services under Path B (Sections 3.2, 4.2). Public components the recipient can itself lawfully obtain from a public source (such as a public foundation model) do not affect Full Reproducibility.

**Adapters, APIs, demo sites and training logs do not automatically count.** Where an adapter paired with a public base model recipients can lawfully obtain enables recipients to independently load, run, modify and reproduce all functionality of the Training Result, the adapter may satisfy the requirement; the 0.3 draft does not require training code, cleaning pipelines, checkpoints or the original corpus to let recipients re-run training — those are Corresponding Materials under Section 4.2(D) that may be provided in redacted, summarized, banded or confidential-review form, and only parts that are loadable deliverable components or components required for Full Reproducibility must be public. Where the base model is closed and unavailable to recipients, or releasing only an adapter, API, hosted service, configuration summary, training log, demo site or partial weights cannot fully reproduce the Training Result, Path B is not satisfied. Section 4.2(C) and its closing paragraph provide that where the Work's substantive contribution is inseparable from base-model weights, indices, model service environments or other components that cannot lawfully be provided and are necessary to load, run or modify the result, the obligation is not performed; the distributor may not distribute or provide the Training Result externally under Path B or continue the relevant Training or model processing; it must obtain the necessary third-party authorizations, provide lawful substitute materials, or take Section 3.1. The Licensor has no obligation to clear third-party rights for the licensee, and the absence of those rights neither reduces nor excuses the licensee's obligations. Section 1.1's statement that the Licensor grants only within the scope of its rights limits only the Licensor's grant and does not reduce the licensee's obligations; Section 6.6's deemed license remains limited to the Work rights the Licensor can license and does not affect third parties' rights in their models, data, patents, trademarks, personal information or trade secrets.

**Affiliates, contractors and cloud providers cannot serve as a firewall (filled in by the 0.2 draft).** Section 1.3 expands "You" to include Affiliates that control, are controlled by, or are under common control with you (with "Control" defined in Section 1.13), and employees, agents, contractors, subcontractors, cloud service providers and other parties acting for your benefit; Training, fine-tuning, distillation, evaluation, retrieval augmentation, indexing, deployment, caching, distribution or service provision by these parties is deemed your act; you must ensure their compliance, bear responsibility for their acts, and cause Affiliates to accept this License or obtain a written license under Section 3.1 before using the Work in their own name. Section 3.7 prohibits arrangements through affiliates, subsidiaries, parents, subcontracting, joint ventures, cloud services, model hosting, API resale, asset transfers or corporate reorganization that cause the actual trainer, controlling party, beneficiary or service provider to escape this License; normal downstream distribution under Section 5 to recipients bound by the License is excluded. Privity must be acknowledged: an Affiliate that has not accepted the License does not become a party merely because its parent adopted AICPL, so the clause bites on the party that is bound — the parent bears contractual liability for the acts of entities it controls, its service providers and its beneficial arrangements; an Affiliate using the Work on its own must itself accept this License or sign a separate commercial license. Section 3.1 also sets a default rule: unless expressly agreed, a written commercial license does not extend to Affiliates, contractors, subcontractors, cloud providers, sublicensing, assignment or reorganization successors, preventing the "license the parent only, let the subsidiary start afresh" structure.

### 2.2 Commercial licensing is not open-source-only: non-open works can start from the same license scope

Reserving training, RAG, knowledge bases, fixed prompts and model services from the default grant is not a mechanism available only to copyleft open-source projects. At its core it is a **copyright-property and license-scope question**: a rightsholder can separately define traditional uses such as reading, running, copying and distribution, and AI-processing uses such as training, fine-tuning, distillation, retrieval augmentation, vector indexing, knowledge-base construction, prompt injection, model services and model-purpose caching.

For open-source projects, this can create two parallel tracks:

1. **Reciprocal licensing**: accept AICPL’s disclosure, record-keeping, attribution, result flow-down and contagion obligations.
2. **Commercial licensing**: enterprises that do not want to disclose training data, weights, prompts, evaluation sets, API chains or downstream results can negotiate a separate commercial license covering fees, territory, user scale, deployment model, permitted training data, output ownership, confidentiality, audit, indemnity, SLA, retention and deletion.

Non-open projects, datasets, corpora, documentation, APIs, SaaS offerings, proprietary model weights and enterprise data can use the same logic in an EULA, data license, SaaS agreement, model license, data-processing agreement or enterprise procurement contract. For example, the contract may state that the work may not be used for training, fine-tuning, distillation, evaluation, RAG, knowledge bases, vector indexes, fixed prompts, agent context, retraining on model outputs or external model services without a separate written authorization. When authorization is granted, it may be limited to specified models, territories, users, terms, deployment environments and processing purposes.

When using a Section 3.1 commercial license, the written contract should pin down entities and the chain, so that "the contract licenses only the parent while a subsidiary or cloud environment starts afresh" cannot happen: the licensee should expressly state whether Affiliates, contractors, subcontractors, cloud providers and resellers are covered; covered uses should include Training, fine-tuning, distillation, evaluation, RAG, indexing, prompts, caching and model services; covered outputs should include adapters, checkpoints, synthetic data, outputs, APIs, SaaS, model resale and downstream distribution; and the contract should address sublicensing, assignment, corporate reorganization, bankruptcy, technical measures, data retention, audit, deletion, confidentiality, personal information, third-party-right warranties, and liability where base-model, data or third-party component rights are not obtained. Section 3.1's default rule is that a written license which does not expressly say so does not cover Affiliates, contractors, cloud providers, sublicensing, assignment or reorganization successors — a floor, not a complete checklist.

This turns AI licensing from “may the software be used” into a rights transaction covering whether content may become model capability, a retrieval system, a knowledge base or a paid API. It is therefore not only an adversarial clause for open-source communities; it is a layered licensing tool for any party holding copyright, database rights, contractual rights or data-processing authority.

There is an important difference in enforcement strength:

- **Open reciprocal texts** attempt to bind downstream recipients through license chains, result flow-down and uniform strong reciprocal obligations.
- **Ordinary commercial contracts** usually bind only the parties. Binding an unsigned model developer, affiliate, contractor, API customer or end user may still require license scope, contractual flow-down, affiliate terms, technical protection measures, platform rules, output-infringement claims, confidentiality obligations or other lawful mechanisms.

The accurate formulation is therefore not that copyright automatically creates a brand-new “training right.” Rather, **the rightsholder has not licensed the copying, storage, extraction, indexing or service provision needed for training and related model processing, and may therefore negotiate the scope, price and remedies through a license or commercial agreement.** Statutory exceptions, fair use, TDM rules, standard-form contract controls, consumer protection, data compliance, antitrust and third-party rights may still limit these arrangements; a commercial license cannot cure rights the licensor does not have.

### 2.3 Automation and RSI: attribution does not break because no one approves step by step

Imagine an RSI-style loop: the system crawls data toward a goal → automatically reproduces, parses, cleans → generates training data → automatically fine-tunes, distills → releases models, weights or services and collects revenue, with no human clicking "approve" at any step. In law this cannot be written as "AI did it on its own, nothing to do with its owner."

**Attribution does not turn on "did someone press a button," but on who hardened decisions into a process:** who designed and started the loop; who controls budget, compute and the release switch; who chose the training objective, data strategy and launch criteria; who profits from the output; who can shut it down. The subjects are model owners/operators, deployers, organizations, and the entities employing the individuals who actually performed the crawl and training. Automation only turns human decisions into a continuously running process; it does not create an ownerless zone of legal responsibility.

**But attribution and infringement are two different questions.** After "it is your act," one still asks: was protected expression reproduced without a license; was the license scope exceeded; do fair use or TDM exceptions apply; do outputs reproduce verbatim or substantially similar; is there adaptation, derivative work or communication to the public; does crawling also breach contract, platform rules or technical access rules; which jurisdiction applies. So the accurate statement is "may still bear contract, tort or other liability, but whether infringement is made out is decided by actual acts and applicable law," not "it ran autonomously, therefore infringement."

**Current law has no provision called "RSI attribution."** Three old tools are available: attribution (agency, employment, employer liability, things under your control), fault (selection, supervision, risk creation, safety duties), and benefit (nexus for damages and unjust enrichment). Section 1.3 extends "you" to "acts performed by an automated system you deploy, start or control," fixing the first tool in the text; it does not change judgments under the second, and cannot resolve a system that fully escapes control.

**An unanswered boundary**: if a system truly exceeds its design goals and cannot be foreseen or shut down, the party may argue lack of specific control. That is not an automatic shield either — who created the risk, who kept the kill switch, who profited, whether safety boundaries and oversight duties existed still matter. There is no decision on this yet, and the draft does not pretend to settle it (see open-questions #25).

---

## 3. Contagion: four hops, each with its own pivot

"Obligations travel downstream" needs to be taken apart. Each hop depends on something different:

| Hop | Mechanism | Status |
|---|---|---|
| Public knowledge → trainer | License condition | Premise: training needs a license. Viable in EU (machine-readable reservation); defeatable by fair use in US; China uses burden of proof |
| Trainer → model | Contractual promise, or derivative-work finding | A promise binds licensees; binding downstream needs a finding that the model is a derivative work (no precedent) |
| Model → fine-tune / distill | Passing obligations | Copyright follows the object, not the person; distillation breaks provenance at generation |
| Model → output / service | Reproduction right | The only link needing no new precedent: output substantially similar to the original is reproduction |

Conclusion: **contractual contagion exists today; copyright contagion waits for a judgment.** Curing "infectiousness" is not one sentence; it means building a pivot under each of the four hops.

### 3.1 One tier of rights, and no contribution tiers in the strong-obligation version

GPL's 0/1 contagion rests on a premise: a program usually contains one source (or a few under the same license), so a derivative work triggers the whole. A model's input is millions of works under mutually incompatible licenses (this one requires open source, that one forbids commercial use, a third permits research only). With 0/1 contagion the result is not "the model is all open" but "a model mixing incompatible licenses cannot be released by anyone." That is a prohibition, not copyleft.

**The other wrong cut is turning the license into tiers of rights**: a base edition granting some rights, a pro edition granting others, priced by scale or use. That falls into field-of-use discrimination (OSI criterion 6) and betrays copyleft — which never allows tiering downstream by purpose. So AICPL has one tier of rights: everyone receives the same reproduction, adaptation and distribution license.

**Obligations are not tiered inside the same strong-obligation license either.** Early drafts graded obligations in four contribution-based tiers (trace / component / substantial / dominant), escalating with contribution. The 0.2 strong-obligation version removes that grading — not because "contribution" is hard to measure, but because embedding lower-obligation tiers in the same license directly conflicts with the text: the old tier 1 required only disclosure and same-terms licensing and did not apply public release or corresponding materials; the old tier 2 did not deliver corresponding materials; yet Full Reproducibility under Section 4.2 requires every externally distributed Training Result to give recipients the weights and materials needed for all functionality. With both rules in force, a counterparty will invoke the lower tier to refuse opening, and the all-or-nothing rule collapses. The old Section 4.4 also allowed "separable parts" to be graded separately, reopening the "open only the adapter or module" gap.

So 0.2 adopts uniform obligations: every Training Result — whether the Work serves only as an evaluation set, retrieval/index corpus, training-data component or primary source, and regardless of share or whether it can be separated into independent modules — is subject to all of Section 4.2 and must satisfy Full Reproducibility under Section 1.12 when distributed or provided as a service. Internal use remains permitted (Section 4.1), subject to Path B disclosure and records. RAG, knowledge bases, evaluation sets and indices therefore no longer have a disclosure-only lower track when provided externally; where a closed base model or unavailable necessary component cannot support Full Reproducibility, only a Section 3.1 license or stopping remains. Lower-obligation versions (for example, a disclosure-and-attribution-only evaluation/RAG version) will be released separately, not as exceptions within this License.

**Costs and boundaries this choice admits.** The threshold is high: fine-tuning or RAG services on closed base models will generally be pushed to commercial licensing. That is the deliberate trade-off of the strong version, in exchange for terms that cannot be explained away by "we are tier 1" or "the modules are separable." The Licensor has no duty to clear third-party rights for the licensee; a third-party foundation model is not itself a Training Result and the License does not require opening its weights or source code, but where a service depends on it and cannot achieve Full Reproducibility, Path B is equally unavailable (Sections 1.8, 4.7). "Attributable to the Work" does not require derivative-work status or substantial similarity (Section 1.7); Full Reproducibility tolerates non-material variance from randomness, hardware, framework or quantization but not differences maintained through undisclosed server-side processing or hidden data (Section 1.12).

**Several boundaries that invite misreading (closed in 0.2).** First, evaluation reports, metric tables, leaderboards and analysis articles are not in themselves Training Results; only substantial portions, derived datasets, indices, embeddings, checkpoints, prompts, retrieval snapshots or other executable processing materials they contain are governed by the corresponding sections, and Reproducing Outputs remain under Section 4.6 (Sections 1.7, 4.4). Second, a third-party foundation model is a dependency, not automatically a copyrighted object: the License does not require opening its weights or source code, but where the index, knowledge base, adapter, checkpoint, retrieval pipeline or service you deliver cannot be fully reproduced without a base that recipients cannot lawfully obtain or whose original license does not permit the uses under this License, Path B is unavailable (Sections 1.8, 4.7). Third, Path B covers only processing that constitutes Training under Section 1.5; fixed prompts, system instructions, model context, persistent caches and other non-training processing require a separate written license under Section 3.1 (Sections 2.7, 4.7). Fourth, the output exception in Section 4.6 concerns only the output itself: providing the ability to generate Reproducing Outputs through an API, chat service or other interactive means is providing an Affected Service using a Training Result, and even if it returns only text without delivering weights or indices, it must satisfy Full Reproducibility and Section 4.2 applies; it cannot rely on "we provide only outputs" (Sections 4.6, 4.7). As for training data, original training corpora need not be opened; only derived data, indices, cleaning pipelines and the like that are loadable deliverable components or components required for Full Reproducibility must be public, failing which Path B does not hold, while other corresponding materials may be provided in redacted, summarized, banded or confidential-review form (Sections 1.10, 1.12, 4.2).

### 3.2 The reverse lever of open models: from harvest to nodes

The old position of open models was to be consumed: closed vendors used them as teachers, distilled them, evaluated with them, generated synthetic data with them — and once the capability entered closed weights, provenance stopped being asked. AICPL offers the reverse use.

**Model authors can proactively release their own newly trained weights under AICPL** (as a "Work" bound by this License, or a "Training Result" produced under Section 4, subject to the same uniform obligations), not only release data and code. From then on, if a closed vendor wants to use it as a teacher model, distill its capabilities, policies or reasoning style, absorb its adapters, delta weights or synthetic data, or call it directly as a service — under this position those acts are not merely "learning knowledge" but exploiting a result bound by the License, and fall within the License's conditions (reproduction, fine-tuning, distillation, service provision, etc.). The counterparty has three routes: **accept reciprocal obligations, negotiate a commercial license, or rebuild a clean pipeline.**

The open model thus turns from "free public material to be harvested" into **conditional public infrastructure**: you may stand on it, but you may not take everything and then close the door and charge. If several influential open models take this route, closed vendors can no longer assume they may take and distill freely; they must weigh compliance, licensing and retraining as real costs.

**But the boundary must hold:** the threshold binds only **acts that actually use the result bound by the License**. An author may release its own model under AICPL, but cannot drag in a closed model trained independently merely by invoking the word "knowledge." The threshold comes from the license terms of that result and their enforceable footing (acts falling under exclusive rights or contract — reproduction, adaptation, distillation, service), not from a general claim that "all capabilities should be shared." More fundamentally, it is unsettled whether model weights constitute copyrightable expression; if not, the reverse threshold can bind only those who actually accept this License by contract and cannot be asserted against the world. On that premise, its real strength still depends on jurisdiction (fair use, TDM exceptions), whether weights can be identified, and whether distillation can be evidenced (§5) — an offensive direction, not a realized effect.

### 3.3 A game-theoretic view: discovery, compounding, and the rising cost of staying closed

Section 3.2 covers the leverage of a single result bound by the License; zoom out to the whole ecosystem and a second force appears — **the open side's output compounds, and the cost of routing around it rises year by year**. It is slower than contagion and harder to reverse.

**Why the status quo holds.** Defection is free and appeals are cheap talk (robots.txt can be ignored); only pulling training out of the grant gives "training without authorization" consequences for the first time. That moves three things at once: the default (from "permitted" to "not granted" — the bargaining start shifts); the cost of defection (infringement risk and a result with no clean license) against the cost of compliance (a training record that already exists); and obligations that copy themselves with outputs, so every reciprocal downstream becomes a new carrier of the duty — a cooperative strategy needs both the ability to refuse and visibility of who defected. There is also second-order free riding: even if everyone wants the change, nobody wants to be first.

**New knowledge is a flow, and much of it is discovery rather than invention.** What open ecosystems keep producing is a flow of knowledge: systematic failure modes of an evaluation set, the harm a tokenizer does to low-resource languages, a schedule that halves compute, a proof, a cleaning rule, the distribution of a class of bugs. Inventions can be designed around (another implementation, a substitute, expiry); discoveries are propositional and have no design-around. Facts and ideas are not protected by copyright, and this License does not forbid "knowing"; what it conditions is the carrier through which a discovery is reached (code, dataset, documentation, benchmark) and copying done for training. So the leverage is indirect: without the work you usually do not get the discovery; with the work, the training condition comes attached. This does not conflict with the idea/expression dichotomy.

**Two loops.** On the open side: a discovery → released under AICPL → users reciprocate, pay or route around → reciprocal users' outputs stay conditioned → the pool only grows; knowledge compounds, and a bigger pool yields the next discovery faster. On the closed side: rediscovery (burning compute again, costlier the further the frontier moves), capability gap (missing validated knowledge by routing around the pool), legal risk and fees, ecosystem lag. Each AICPL-released public discovery raises at least one entry in that ledger. Patents enclose inventions and collect rent; copyleft leaves discoveries in the pool and grows by the loop.

**Four preconditions for teeth.** (1) Law: training must count as reproduction or breach locally; in fair-use or broad-TDM-exception jurisdictions the clause is a declaration only. (2) Detectability: expected cost = probability of detection × probability of enforcement × damages; disclosure is self-reported, and monitoring, provenance and weight identification decide whether this is deterrence or a paper tiger (§5). (3) Critical mass: below the threshold routing around is cheaper and the clause is a preference signal; above it, a sanction. (4) An enforcer: individual authors will not sue; coalitions, foundations or collective bodies are needed (open question 13).

**What weakens it.** Discoveries get independently rediscovered — what is bought is a time lead, not a permanent monopoly; well-resourced labs can also produce discoveries, so the leverage is strongest on discoveries that need broad, distributed observation (multilingual data, long-tail codebases, real deployment failures, evaluations), where open ecosystems are strong; volume is not value — one frontier source outweighs a hundred long-tail repositories. Add non-retroactivity (old snapshots), third-party data laundering that breaks the chain, license fragmentation (counsel defaults to "don't touch", shrinking the usable pool), the all-rights-holders consent rule for multi-contributor projects (2.5), and the "no longer open" backlash.

**Three outcomes.** Low adoption: it degrades into a preference signal in legal dress, at the price of fragmentation. One ecosystem crosses the threshold (a language's standard library, a leading open-weight family, a major-language corpus): it becomes a bargaining chip; a closed vendor must pay or open for that slice. Broad adoption plus one judgment: from private licensing and collective management to the step of collective or statutory licensing, meeting the legislative track in §4.4 — the path music copyright took. In public framing, avoid competition-law-flavoured phrases such as "raising rivals' costs" and return to "removing the default of free taking."

---

---

## 4. Three gates, three jurisdictions

Any clause of the form "training needs a separate license, or comply with this license" must pass three gates:

1. **Is training within the scope of your exclusive rights?** If not → the condition never triggers.
2. **Did the other side accept your license?** Crawlers do not click, read or sign. GPL's strength is needing no consent; this kind of clause needs the other side to actually walk in the door.
3. **Can you claim infringement remedies on breach?** Condition + automatic termination → infringement; covenant → breach of contract.

Jurisdictional status (December 2026):

| Jurisdiction | Public documents | Effect on "training needs a license" |
|---|---|---|
| US | Bartz v. Anthropic (N.D. Cal. 2025 summary judgment: training on lawfully acquired books is fair use, pirated library is not; $1.5bn settlement approved 2026-07); Kadrey v. Meta (N.D. Cal. 2025: fair use); Thomson Reuters v. Ross (3d Cir. 2026-09-29 affirmed: non-generative, competing use, fair use rejected); DOJ statement of interest (2026-09-01, NYT v. OpenAI: training is highly transformative); Copyright Office report 2025-05: partly fair, partly not | Fair use can bypass our reservation; only contract and output legs remain |
| EU | DSM Directive Art. 4 TDM exception; rightsholders may reserve rights in machine-readable form; Munich court 2026-07 (GEMA v. OpenAI, reportedly finding memorization and infringement) | **Strongest lever**: after reservation, training falls back under reproduction right and needs a license |
| China | SPC Opinions on Adjudicating AI Disputes, 法发〔2026〕10号 (2026-09-07). Art. 12: where a developer raises a non-infringement defense, order production of training data sources, training process records, model operating mode, scientific rationale; Art. 13: open-source liability considers license type, rights restrictions, degree of disclosure; Art. 17: refusal to produce controlled evidence without justification permits adverse inference | Does not directly hold training infringing, but turns "disclosure" into a mandatory gate in litigation; disclosure obligations already have a judicial hook |

Supplement: whether weights themselves are protected by copyright is unsettled; Chinese practice has used unfair competition to protect model structure and parameters (per law-firm commentary), not copyright. This again shows that "handing over results" currently rests mainly on contract, not copyright.

### 4.1 A possible US opening: the terms themselves as a distinguishing fact

The gap "can a model/machine be a legal subject that learns knowledge" does not first need to be filled in US law — once the act is attributed back to the company, what is missing is turning "beyond the license scope" from a value judgment into an identifiable fact. **Terms that differ from older licenses may themselves supply that fact.**

**What older licenses look like.** MIT, BSD, Apache, GPL, CC have no training restriction. A model company that scrapes code and docs from open-source repos can argue it faced a corpus environment where use was generally permitted: the terms reserved no training right, and industry practice was to train freely. For those works it is hard to say "knew it was beyond scope."

**An AICPL carrier is different.** The same code or document, once released under AICPL, says expressly: reproduction for training purposes is outside the grant. A user of that carrier no longer faces "open by default" but "expressly reserved." The difference can be asserted in at least three places:

1. **Infringement route (condition, not covenant).** 17 U.S.C. §106(1) reproduction right, §501 infringement action; a license is a defense, and **beyond its scope there is no defense**. If the court does not find fair use, the rightsholder need not prove what the machine "learned," only that defendant made training copies outside the granted scope. The condition sits on reproduction; this hop does not depend on a derivative-work finding.
2. **Knowledge and enhanced damages.** §504(c) statutory damages for **willful** infringement reach up to $150,000 per work (non-willful $750–$30,000). Once terms state the restriction, later copying is hard to call "innocent"; this changes compliance departments' cost calculations — exactly where "expectation" works. Old licenses cannot supply this knowledge.
3. **Fair use factor four (weaker than it looks).** Whether a licensing market exists and whether defendant's conduct harms potential license revenue is central to factor four. But Kadrey v. Meta (N.D. Cal. 2025) rejected the lost-licensing-market argument as circular: a market cannot be created by the rightsholder's own license statement. AICPL can only supply a factual basis; to hold, it needs actual concluded licenses, prices, refusals and industry adoption — not a clause in a repository or a contact email.

**But this is an argument, not a holding, and can be countered on three fronts:**

- **Fair use is a defense that contract does not automatically remove.** US courts are divided; a rightsholder cannot exclude fair use by license terms alone. If the court still finds training fair use, all three points are bypassed.
- **"The market is self-created" objection.** Kadrey already rejected deriving market harm from a license statement: a rightsholder's unilateral "no training" does not by itself create a protectable licensing market (otherwise anyone could block fair use with one sentence). So the terms difference strengthens the **factual record** but cannot complete the argument alone; it needs real license transactions, industry adoption and procurement constraints showing the market is not paper.
- **Crawlers never read your license.** For bulk crawlers, "knowledge" depends on whether they encountered the terms or received notice (robots.txt, ai.txt, license metadata, procurement documents). That is why industry contracts and procurement lists must be pursued alongside a LICENSE in the repo root.

**So the precise place of this opening**: it downgrades "I followed open-source custom" from a default to something requiring case-by-case proof, and gives factual footing to willful damages and factor four; it does not need, and does not wait for, an answer to "is AI a legal subject." Whether it suffices depends on producing real licensing-market and adoption evidence before 1.0 (see open-questions #27).

**Two kinds of opponents, two strengths of defense.** A person who obtained the work through an AICPL channel is a licensee: training is both outside the granted scope and in breach of the Section 3.1 or 3.2 conditions, so the first issue is "beyond the license scope," with fair use only as a fallback; and where the licensee knew of a free compliance path (Section 3.2: disclosure, records and reciprocity) yet chose to bypass it, that defense is hard to make convincing. Only a third party who never accepted AICPL and merely scraped the public web falls entirely back into copyright infringement and fair use; against that party the rightsholder can rely only on "express reservation + license conditions" to prove market harm and willfulness, not on the license terms directly.

**"Express refusal plus an alternative condition" is stronger than a bare statement, but still not a sure win.** The rightsholder is not "offering nothing" but saying "the conditions are on the table; comply and you may use it" — which turns the other side's position from "the rightsholder does not want to license" into "a ready path existed and was ignored," strengthening both factor four and willfulness (US content-industry lobbying pushes toward infringement, but the AI industry and the US Department of Justice's 2026 statement of interest still argue training is highly transformative fair use; neither legislation nor administration is one-sided). The limits must also be stated: as Kadrey held, a unilateral clause cannot create a licensing market by itself; and because Section 3.2 is free, monetary loss is harder to prove, so a court may still ask "where is the charged market being eroded?" Locking down fair use still requires actual Section 3.1 prices, industry adoption and precedent, not a clause in a repository. It can force the other side to explain "why not take the free compliance path," but it cannot replace market evidence.

---

### 4.2 Paths for existing GPL/MIT works to move to AICPL

**Principle first: a license change can only be initiated by the rightsholder who has authority to dispose.** A license draws the boundary of the grant the copyright holder offers; AICPL does not automatically cover any pre-existing work, and no community, downstream user or third party may re-license an existing work on its behalf. The paths below are ordered from most concentrated disposal authority to least, with feasibility falling in step.

**Path A: born under AICPL (cleanest).** Code, docs, data or models written from scratch are released under AICPL directly; no license change to an existing work is involved. A single-author project is decided by its author; an organization-held project by the organization.

**Path B: existing work with a single rightsholder, relicensed or dual-licensed.** Where copyright sits with one natural person or one company (including after a CLA copyright assignment), the holder may release later versions under AICPL, or run AICPL alongside another license as a dual track. Two cautions: first, already-published copies under the old license remain under it; relicensing generally takes effect only prospectively unless the rights text expressly covers existing stock. Second, a "GPLv2 or later" designation gives contractual room to move to a future GPL version only; it does not mean the author automatically accepts any new license — moving to AICPL still requires the holder's own express choice.

**Path C: multi-contributor project, per-person consent or an existing CLA/assignment.** Where code retains copyright with many contributors, AICPL cannot be imposed collectively by maintainers or the community; each contributor must consent, or the project must already have a CLA or copyright-assignment clause that lets one entity hold relicensing authority. The practical snag is unreachable contributors and untraceable history: portions without consent stay under the original license, or must be replaced by a clean rewrite. A GPLv2-only project with a huge, dispersed contributor base has no route to a collective AICPL upgrade under current conditions.

**Path D: combination and dependency boundaries — no cross-license contagion.** AICPL is not GPL-compatible (see Charter §2); combining an AICPL work with a GPL work for distribution creates a license conflict. That is an engineering cost to assess when choosing AICPL, not AICPL "polluting" GPL code. Whether separate processes or network-interface invocation and aggregation count as one work is a separate copyright judgment the draft does not preset; once existing GPL code is adapted, the derivative portion remains bound by the original GPL, and vice versa.

**Path E: keep the traditional license, attach an AI-use condition only (open).** For a GPL project, leave traditional distribution terms untouched and add a reservation or condition solely on "reproduction for training purposes" — whether this holds inside the GPL framework, whether it counts as an additional term permitted under GPL Section 7, and whether it conflicts with the four GPL freedoms, are unresolved; see open-questions #6. A second route that does not alter the license text is the EU-style machine-readable reservation: opt out of the TDM exception via ai.txt, robots, license metadata or a data-reservation declaration. It affects reproduction under the statutory exception only; it does not change the software license itself.

**Negative list (what cannot be done):**

- AICPL text itself, or any community or third party, cannot sweep existing GPL/MIT/BSD/Apache/CC works in automatically;
- Consent cannot be presumed from "publicly readable," nor completed by fork, mirror or silent crawl;
- Historical commits without relicensing consent cannot be merged into an AICPL project and declared bound by AICPL.

| Work situation | Who decides | Feasibility | Note |
|---|---|---|---|
| New work | Author / organization | Adopt directly, cleanest | No existing-stock change |
| Old work, single rightsholder | Rightsholder | Re-license or dual-license | Published old versions are not retroactively changed |
| Multi-contributor, CLA/assignment in place | Entity holding relicensing right | Executable | CLA text must cover AI use |
| Multi-contributor, no CLA | Per-person consent or rewrite | Hard | Unreachable contributors' portion cannot be covered |
| GPLv2-only, massive project | All rightsholders | No collective upgrade today | Community has no power to change it |
| Published historical copies | Original license | Remains in force | Only later versions may switch |

### 4.3 "Reservation" in Chinese law: Articles 29 and 24

In Chinese law the hook for "training needs a license" is not judge-made fair use but two express rules: Article 29 of the Copyright Law (rights not expressly licensed in a license contract may not be exercised by the other party without the copyright holder's consent) and Article 24 (a closed list of thirteen limitations; the catch-all reaches only "other circumstances provided by laws and administrative regulations"). They give "express reservation" normative force, each up to a point.

**What they give.** For a work released under AICPL, reproduction for training is excluded from the grant by Section 2.2. Article 29 then supports one thing: absent express permission, a defendant cannot invoke "industry custom" or "open by default" to claim an implied license; needing a license and lacking one, what remains is a statutory exception such as Article 24. Among Article 24's thirteen items, the closest — item (1) "for an individual's study, research or appreciation" (individuals only) and item (6) "for classroom teaching or scientific research ... small amounts" (small amounts, no publication or distribution) — do not readily cover commercial large-scale training; the catch-all reaches only laws and administrative regulations. So after an express reservation, China offers less of an open fair-use escape than the US.

**What they do not give, and several ways to overstate them.**
- **Article 29 does not turn an old license's express grant into a non-grant.** It addresses "rights not expressly licensed." MIT expressly grants "use, copy, modify ... without restriction"; GPL expressly grants reproduction; training copies fall within those express grants. For old licenses a defendant need not invoke implied license at all — it can say "the reproduction was licensed." "Training was an unforeseen mode of use at signing" can support narrow interpretation, but it confronts reproduction, a statutory type of right, not a newly emerged right; the result is open.
- **Article 29 does not expand the list of controlled acts.** The accurate sentence is "I have not extended my reproduction right; I simply have not licensed you to reproduce for training." Saying "the property right extends to training" invites the reply that you created a new right yourself. A license draws the scope of a grant; it cannot turn an act the law does not control into infringement.
- **Article 29 itself has a boundary.** It sits in the "license contracts" chapter of the Copyright Law and governs negotiated license contracts; whether it extends to public licenses or click-through assent is contested. This document uses it only as the norm behind "rights not expressly licensed may not be exercised," not as a general rule (see open question 28).
- **Where the claim lands: persistent copies.** In Medusa (Shanghai's first AI large-model copyright case; Jinshan District Court first instance 2025-11-03, Shanghai IP Court affirmed 2026-04-29; case number unpublished, per public reports), the appellate court anchored reproduction in "re-presentation": merely feeding images into training, where the parameters do not re-present the work, does not necessarily constitute reproduction — that arises only when the LoRA is called and generates images substantially similar to the original; capturing frames into a training pack and uploading/publishing them already infringed the reproduction right and the right of communication to the public. The claim should therefore land on **persistent copies** made in crawling and storage, dataset building, deduplication, tokenization and preprocessing, and on outputs. Section 1.4's broad definition delimits the scope of this License's grant; whether an act infringes is for a court to decide under applicable law. In litigation, lead with persistent copies; do not make parameterization or transient copies the main battlefield, and do not claim an expanded scope of exclusive rights on that basis.
- Medusa's appellate court did not decide whether training data use is fair use (having found no reproduction by training itself, it did not reach fair use); the first-instance court, by contrast, rejected the fair-use defence on commercial purpose and effect on normal exploitation. Do not conflate the two when extrapolating. The case concerned **a user fine-tuning a LoRA adapter on about twenty screenshots**, not pre-training a large model from scratch; any extension to pre-training corpora is analogy only.

---

### 4.4 The US legislative track: disclosure becoming statutory procedure

At the US federal level there are two disclosure bills (as of December 2026, introduced only, not enacted):

- **CLEAR Act (S.3813, introduced 2026-02-10 by Schiff and Curtis)**: a person that uses a training dataset to train or release a generative AI model must file notice with the Register of Copyrights not later than 30 days before commercial use or release, containing a sufficiently detailed summary of each copyrighted work in the dataset and the dataset URL; copyright owners get a private right of action; civil penalties of not less than $5,000 per failure, capped at $2.5 million per year, paid to the Register; the Register maintains a public database. Protected works are **limited to those registered under 17 U.S.C. §408** (or scheduled under §1401).
- **TRAIN Act (H.R.7209, introduced 2026-01-22 by Dean and Moran)**: a copyright owner may request the court clerk to issue an administrative subpoena to a developer for copies of, or records sufficient to identify, the owner's works used in training; failure to comply creates a rebuttable presumption that the developer made copies (proposed §514(i)). The subpoena is limited to the requester's own works, and recipients owe confidentiality.

Both tracks **address disclosure only and do not decide whether training infringes**; the substantive question stays with courts. For AICPL this means three things: first, the Section 3.3 disclosure fields (sources, versions, licenses, shares, stages, result types) can be aligned with CLEAR's notice contents and TRAIN's subpoena subject matter, so an adopter's records can serve under either bill; second, the track turns disclosure from a contractual duty into a statutory procedure — compatible with, but not a substitute for, Section 3.5 retention and Section 3.6 cure; third, CLEAR reaches only registered works, so blogs, documentation and community answers not registered under §408 fall outside it — AICPL cannot replace registration and can only build the disclosure habit contractually first. **This is currently the only real track that is moving**, and the shortest path from argument to operational template.

---

### 4.5 Existing parallel approaches: exclusion, use-restriction, derivative-work

AICPL is not the first attempt to write the training chain into a license. Three families already exist, each with a different stance and legal pivot; this section benchmarks them without adopting their terms.

| Family | Representative | Core move | Legal pivot | Relation to AICPL |
|---|---|---|---|---|
| Exclusion | MITNC-1.0 (MIT + No Claude) | Permissive grant to everyone except a named company, its affiliates and controlled systems | Reservation in grant scope + machine-readable TDM opt-out under EU DSM Art. 4(3); against non-parties it still falls back on the reproduction right | Answers "who may not enter"; does not answer "who locks the door after entering" |
| Use restriction | RAIL / OpenRAIL, CC BY-NC, Fair Source, Commons Clause | Restrictions by use, field or scenario | Mostly contractual promise; mostly source-available, not OSI | Different from AICPL's conditional reciprocity; field tiering departs from copyleft tradition |
| Derivative-work copyleft | CCAI (Contextual Copyleft AI, arXiv 2507.12713) | Treats generative models as derivatives of training data, requiring open architecture and training data | Adaptation/derivative-work finding; no precedent yet confirms weights carry expression | A different route from AICPL's landing on reproduction and substantially similar outputs, without adopting the adaptation theory |

**The exclusion sample: MITNC-1.0's structure.** Built on MIT, it grants permissive rights to all but the excluded party; the excluded party is defined in three layers — equity/control, persons acting on its behalf, and controlled crawlers and systems. It reserves all rights against the excluded party, states a machine-readable and contractual TDM opt-out, carries the exclusion downstream, voids any sublicense to the excluded party, and provides automatic termination, 30-day cure and severability. It self-describes as source-available, not an OSI-approved open-source or FSF free-software license, and not legal advice.

**Borrowable parts:**

- Hooking the TDM reservation expressly to EU DSM Directive Art. 4(3), which is more concrete than a generic "no training" clause;
- A flow-down clause voiding any sublicense to a restricted party and barring downstream knowing transfer to them;
- An affiliate definition template (control threshold, acting on behalf, controlled systems), filling the affiliate concept AICPL does not yet define;
- "Merely hosting or publishing the Work publicly does not breach this section," so that publication itself is not treated as breach;
- The `LicenseRef-` custom identifier and package metadata handling (npm/Cargo/pyproject);
- A crawler user-agent list as an optional robots/ai.txt companion layer.

**Exclusion's weak points — and the traps AICPL should avoid:**

- A named-entity exclusion collides with anti-discrimination rules (OSD criterion 5), so it can only sit as source-available; outside contractual privity, whether it binds a crawler that never read the terms is doubtful;
- The US has no corresponding statutory TDM exception to reserve; fair use remains a defense, and contractual exclusion does not bind non-parties;
- The boundary between control and "customer's own tools" versus "acting for that party" is hard to draw;
- A protest label can slide into personal attack and tribalism, diluting the legal argument; AICPL's charter states it is not a competitive tool for any company and does not judge motives — keep that distance;
- Exclusion does not solve feedback of results: after keeping people out, another closed party can still take the fruits and lock them up with no reciprocal requirement — that is where strong reciprocal obligations step in;
- Layering a named exclusion onto a GPL project, and whether that violates GPL Section 2's bar on additional restrictions, remains unresolved.

**Boundary.** AICPL is reciprocity: accept the obligations and receive a training license, with obligations traveling downstream with the Training Result. A named blacklist is an optional layer the rightsholder may choose; it should not be written into AICPL's core — once the core binds a named company, it falls into anti-discrimination and tribalism. The three families can coexist, and a single project may choose separately for different works; this project does not presume which route will ultimately hold.

## 5. Technical feasibility: what can be measured, what cannot

| Tool | Question it answers | Status |
|---|---|---|
| Data inventory / model card (the SBOM analogue) | What you claim to have used | Doable now; cost is engineering discipline, not money; self-declared, integrity unverifiable |
| Pre-training commitment hash + post-hoc audit | Whether you changed your story | Very low cost; cannot prevent a lie written in advance |
| Canary / radioactive marks in data sources | Whether this data entered this model | Works against targeted items; normal dedup, rewriting and filtering wash it out |
| Output watermarking / model fingerprinting | Which model produced this output | Partially works; removable by fine-tuning or distillation; conflicts with open weights |
| Memorization extraction / membership inference | Whether this text is in the model | Occasionally proves "present," high false positives; failure to extract does not prove non-use |
| Influence functions / datamodels | Which datum caused which behavior | Research stage; infeasible at frontier scale |

**The real gap is not detection but three missing things in the training pipeline**: modern software traceability comes from lockfiles, SBOMs and CI gates — generated and verified by force at build time. Training pipelines still lack all three: data is downloaded and filtered on the fly, mixtures live in code or nowhere, snapshots have no hashes, a tokenizer change makes runs irreproducible. So the technical landing point of "requiring disclosure" is forcing training pipelines to grow dependency management.

**Two hard boundaries:**

- **Proving "did not use" is impossible.** Detection serves deterrence and spot audits only.
- **Distillation is a bypass nobody can currently block.** Model A generates data to train model B; the provenance chain breaks at generation, at negligible compliance cost. Any disclosure obligation aimed at "training data" can be bypassed this way. **This may be harder than "must weights be open."**

Also, "disclosing raw training data" is often unlawful (personal data, purchased data, NDAs). What can land is inventory, ranges and summaries; raw-text disclosure is essentially unsolvable.

### 5.1 Why regulate the input side (Section 2.7)

Section 2.7 carves fixed prompts, knowledge bases, retrieval augmentation, vector indexing and model-purpose persistent caching out of the Section 2.1 grant. Retrieval augmentation, vector indexing, knowledge-base construction and evaluation are treated as Training under Section 1.5, so they may take a separate license or the Section 3.2 disclosure/reciprocity path; fixed prompts, model-service context and other model processing that is not Training require a separate written license under Section 3.1 only. Three motives support one another:

**First, it closes the loop.** If training is banned but injection at inference time is not, the ban is trivially bypassed: do not train — just retrieve the text and stuff it into context on every answer, then say "we did not train." That would regulate only "putting text into files," not "feeding text to a model." Section 2.7 brings that route in as well and states that retrieval augmentation, vector indexing, knowledge-base construction and evaluation are Training under Section 1.5, allowing either a separate license or disclosure plus reciprocal openness; fixed prompts, model-service context and other model processing that is not Training require a separate written license. Every route by which a work becomes model capability or model output needs authorization; only the path differs.

**Second, it raises the cost for closed models.** Turning public corpora into capability used to cost almost nothing; now fixed prompts, built-in knowledge bases and retrieval augmentation also need a license. Training may be contracted or disclose which work was used and at which stage; non-training uses such as fixed prompts require a separate agreement. It will not stop every abuse, but it turns "taking for free" from zero cost into an act with a price and a record.

**Third, it makes infringement easier to verify.** Ask a model a question and if it returns highly repetitive text, without Section 2.7 the other side can say "that was retrieved into context at inference" or "the user pasted it in the prompt," and you must rule each out. Section 2.7 first makes retrieval, knowledge bases and fixed prompts licensed and disclosed acts, and together with disclosure under Section 3.3 and records under Section 3.5, it sharply narrows that room to explain: no disclosure, no license, yet highly repetitive output — that is hard to explain away.

**Limits.** High repetition is only prima facie evidence; it does not prove "because of training." The model may have memorized another identical copy from the open web, or the work may be widely reposted. Section 2.7 compresses the space for alternative explanations and shifts the burden of explanation and proof, not turns any repetition into a verdict. This is the other side of the same coin as "failure to extract does not prove non-use" above: detection supplies leads; disclosure and records make the other side explain.

Sections 1.6 to 1.8 also separate the objects: the Work copied, indexed or cached for Training or model processing is "Model Processing Materials"; only weights, adapters, embeddings, indices, synthetic data and the like attributable to the Work are a "Training Result"; a RAG, knowledge-base, agent or model service provided to others using those materials is an "Affected Service." A third-party foundation model or system into which the Work's expression has not entered does not become a Training Result because it is evaluated or retrieved from; Section 4.7 requires only disclosure, attribution and downstream pass-through for it.

---

## 6. This draft's own weak points

Written down so the next discussion can edit directly:

- **Section 2.2** can be bypassed in fair-use jurisdictions; in the US its force may be only contract law.
- **Section 4.4 carries uniform strong obligations and a high threshold for external services.** Any evaluation, RAG or index service provided externally must fully reproduce the resulting chain (no retraining required, but at least independently loadable and runnable); where a closed base model or unavailable necessary component prevents that, only commercial licensing remains. This will push some users away — a deliberate trade-off of this version; lower-obligation versions are left for separate release later.
- **LICENSE.en.md Section 4.2** leans on "the model is a derivative work" or on contractual promise; the former has no precedent, the latter binds only signatories.
- **Section 3.3 disclosure** can only be inventory-level, not item-by-item.
- **Section 4.5** distillation clause has no verified enforcement.
- **Conflict with the OSI definition** (a license must allow any field of use); this license does not seek OSI approval and does not call itself open source.
- **Not reviewed by counsel.**

---

## 7. Sources

- SPC Opinions on Adjudicating AI-related Disputes, 法发〔2026〕10号, 2026-09-07: https://www.court.gov.cn/zixun/xiangqing/511101.html
- Bartz v. Anthropic / Kadrey v. Meta and US policy developments, CRS report LSB10922: https://www.congress.gov/crs_external_products/LSB/PDF/LSB10922/LSB10922.11.pdf
- Comparative analysis of Thomson Reuters v. Ross and Getty v. Stability (2026): https://koasas.kaist.ac.kr/bitstream/10203/347778/1/148650.pdf
- Munich court GEMA v. OpenAI and national TDM rules, NCAC report, 2026-12: https://www.ncac.gov.cn/xxfb/yjdt/202612/t20261217_1020255.html
- Medusa first instance: "Shanghai's first AI large-model copyright infringement case decided; user ordered to pay RMB 50,000," Legal Daily, 2025-11-04: https://www.legaldaily.com.cn/IT/content/2025-11/04/content_9283435.html
- Medusa appeal, on "re-presentation" and fair use: "Copyright issues in using pre-existing works for AI training," Legal Weekly (法治周末), 2026-09-03: https://www.legalweekly.cn/rwjs/2026-09/03/content_9451358.html
- CLEAR Act, S.3813, 119th Congress (introduced 2026-02-10): https://www.govinfo.gov/content/pkg/BILLS-119s3813is/html/BILLS-119s3813is.htm
- TRAIN Act, H.R.7209, 119th Congress (introduced 2026-01-22): https://www.govinfo.gov/content/pkg/BILLS-119hr7209ih/html/BILLS-119hr7209ih.htm
- Zhonglun Law Firm, Open-Source Licenses in the Age of Large Models: https://www.zhonglun.com/news/trade/56259.html
- MITNC-1.0 (MIT + No Claude) exclusion license text and notes: https://github.com/the-shop/mitnc
- CCAI (Contextual Copyleft AI) license concept, arXiv 2507.12713: https://arxiv.org/pdf/2507.12713v1
- RAIL (Responsible AI Licenses): https://www.licenses.ai/about
