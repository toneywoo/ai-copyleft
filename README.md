# AI Copyleft

**Bringing the spirit of copyleft into the age of models.**

Working name, provisional. This is Draft 0.3, December 2026.
Languages: [中文](README.zh.md) | **English**

Everything in this repository is released under the [AI Copyleft Public License 0.3 (draft)](LICENSE.zh.md). The license is provided in a [Chinese text](LICENSE.zh.md) and an [English text](LICENSE.en.md); for this repository's own grant the Chinese text governs and the English text is a reference translation. Adopters may choose either language version for their own projects.

> **Root goal: stop closed models from using public knowledge at no cost.** This is not a ban on closed models, nor on commercial use; it is making "take the public accumulation and close the door" no longer a zero-cost path. Every clause, amendment or proposal is judged first by whether it makes that zero-cost path more expensive.

---

## In one sentence

Traditional copyleft dealt with "code gets taken, modified, closed, and sold back." A new chain has appeared: **public code, documentation, community knowledge and human learning are read at scale, compressed into models, and turned into closed weights, commercial capabilities and paid services.**

On this chain, the input end is public, the output end is private, and nothing in between keeps a ledger.

This project exists to put a ledger back on that chain.

---

## A word for the ordinary author

> You do not need a lawyer or an organization. Put AICPL on your work: training on it is allowed only if you say what you used, keep the source, and pass the terms on — or come and talk. Taking it silently is not allowed.

---

## What this is

It is not an "anti-AI license," not a gate for one company to shut out rivals, and not a finished scheme.

It is a project that **poses a question**: it turns "public accumulation gets absorbed and nobody keeps account" into a license condition that can be discussed, adopted and litigated — then waits for reality to revise it.

The drafter is not a lawyer, only common sense. The value of this text is in posing the question and marking the blanks; legal precision is left to the lawyers, maintainers and engineers willing to take it on.

**This is a reference implementation, not the only version.** Its purpose is to show that "this path can be written as a text." Anyone may take one clause and write their own version for their own work, jurisdiction and enforcement capacity — the license text may be freely copied, distributed, cited and modified under Section 8.2. For the choices you have to make yourself, see [design-space.md](docs/design-space.md).

---

## Document map

| File | Contents |
|---|---|
| [`docs/charter.md`](docs/charter.md) | **Charter**: why we start, what we inherit, the core contradiction, long-term goals, the attribution chain, automation and RSI, non-goals, boundaries we admit, manifesto |
| [`LICENSE.zh.md`](LICENSE.zh.md) | **AI Copyleft Public License 0.3 draft** (Chinese text; governs this repository) |
| [`LICENSE.en.md`](LICENSE.en.md) | **AI Copyleft Public License 0.3 draft** (English text; reference translation) |
| [`docs/analysis.md`](docs/analysis.md) | **Legal and engineering analysis**: condition vs. covenant, why reproduction, the four hops of contagion, three jurisdictions, the US opening, paths for existing works to move over, technical feasibility, weaknesses |
| [`docs/comparison-aicl.md`](docs/comparison-aicl.md) | **Comparison with AICL**: input-side authorization vs. post-deployment weights/data choice, stage lineage, RAG/evaluation and cure mechanics |
| [`docs/draft-0.3-candidates.md`](docs/draft-0.3-candidates.md) | **0.3 candidate archive**: data-cleaning chains, derived data and intermediaries were adopted; audit, proof, damages, disputes and contributor-chain details remain unadopted commercial/legal discussion |
| [`docs/design-space.md`](docs/design-space.md) | **Design space**: the trade-offs you must decide if writing your own version |
| [`docs/open-questions.md`](docs/open-questions.md) | **Open questions** (36 items) for lawyers, maintainers and engineers |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to take part |

Chinese: [README.zh.md](README.zh.md) · [charter.zh.md](docs/charter.zh.md) · [analysis.zh.md](docs/analysis.zh.md) · [comparison-aicl.zh.md](docs/comparison-aicl.zh.md) · [draft-0.3-candidates.zh.md](docs/draft-0.3-candidates.zh.md) · [design-space.zh.md](docs/design-space.zh.md) · [open-questions.zh.md](docs/open-questions.zh.md)

---

## What AICPL 0.3 says

1. **No license for training by default.** The license grants copying, adaptation and distribution, but "reproduction for the purpose of training" falls outside the grant.
2. **Two paths.** Either sign a separate written license with the licensor, or choose Path B and fully perform the license's obligations (disclosure + records + full reproducible public release upon distribution + downstream pass-through), obtaining a training license subject to full performance. This version has no lower-obligation tier.
3. **Three legs of obligation.** Disclose what was used, which version, what share range, at which stage; **whenever you distribute a training result or provide services externally**, license it under the same terms, release a fully reproducible result publicly (including weights, parameters and other materials needed for all functionality) and provide corresponding materials; downstream recipients stay bound by the same terms. Distributing a training result presupposes that recipients can **fully reproduce** it (all functionality of the training result, without splitting off weight modules or contributions): adapters, incremental weights, APIs, hosted services, demo sites or training logs alone do not satisfy this, and where the contribution is inseparable from a closed base model Path B is unavailable; you may not narrow your obligations by invoking rights in only part of the result or the absence of third-party authorization — if you cannot meet the condition, you should not take this license; negotiate separately. Affiliates, contractors, subcontractors and cloud service providers are included in "you", so swapping entities does not help; a commercial license does not cover affiliates, sublicensing or assignment by default.
4. **Uniform obligations, no tiers.** This version carries the strong obligations: every training result — whether the work serves only as an evaluation set, retrieval/index corpus, training-data component, significant source or primary source of capability, and regardless of share or whether modules can be separated — is subject to the same downstream obligations. Internal use is permitted; external distribution or service requires reproducible weights, parameters and necessary materials for the full result, failing which a separate license is required. Lower-obligation versions will be released separately, not as exceptions inside this License. The boundaries are now explicit: evaluation reports, metric tables, leaderboards and analysis articles are not themselves training results, but substantial fragments, indices, datasets or reproducing outputs they contain remain governed accordingly; a third-party base model is a dependency, not a result whose weights must be opened, but Path B is unavailable where the delivered artifact cannot be reproduced without it; fixed prompts and caches require a separate license; an API returning only text does not evade full reproducibility; and raw training corpora unrelated to reproduction need not be opened, while derived data, indices and cleaning pipelines required for reproduction must be publicly provided, and other corresponding materials may be provided in redacted, summarized, banded or confidential-review form. Full Reproducibility is outcome-level: it does not require re-running training from the original corpus, but at minimum requires deliverable weights and components sufficient for recipients to independently load, run and modify all functionality.
5. **The data chain survives cleaning and resale (new in 0.3).** Derived data materials formed by cleaning, annotation, translation, extraction, aggregation, synthesis, tokenization, vectorization, indexing or retrieval snapshots remain subject to this License where they are produced using the Work, its copies or Model Processing Materials, regardless of whether they constitute derivative works. Obtaining a data copy, API access or retrieval results does not by itself grant rights to Training, model services or resale; processing, distributing or providing data for Training requires Path A or the stricter Path B, and where the result cannot be fully reproduced or its dependencies lawfully provided, you must stop or sign a separate license. Renaming, changing formats, splitting sales, or providing only an API or retrieval results cannot cut off source attribution or downstream obligations.
6. **Breach means out.** The license terminates automatically; whether subsequent use infringes is determined by copyright law, without notice.

The same rule also works in reverse: a model author may release its own newly trained weights under AICPL, bringing anyone who uses them as a teacher, distills their capabilities, absorbs their adapters or calls them as a service into the same reciprocal relation — but it cannot drag in an independently trained closed model merely by saying "knowledge."

**For open source and commercial open source; purely proprietary content uses a separate commercial training license.** AICPL itself is an open-source reciprocal license, aimed primarily at works released as open source or commercial open source (for example, the community edition of an open-core project). Purely proprietary software, datasets, corpora, documentation, APIs, SaaS offerings and enterprise data are better served by a separate commercial training license, EULA, data license or service contract that reserves training, fine-tuning, distillation, RAG, knowledge-base, prompt, model-cache and model-service rights; enterprises that need those uses obtain explicit permission through a separate commercial license, data-processing agreement or service terms. When commercial software reserves training rights in its own interface, documentation or outputs, that is its own choice, handled under its own terms and not dependent on AICPL. The reciprocal open-source version and the commercial licensing track can run in parallel: the former establishes public rules, while the latter serves enterprises that do not want to disclose data, weights, prompts or training pipelines. A commercial contract need not copy AICPL's public-weight or full-chain reproduction requirements, and may set fees, term, territory, users, audit and deletion obligations separately for training, RAG, prompts, caching and model services. Where a commercial open-source project releases its open portion under AICPL, its proprietary edition or commercial training license still requires a separate agreement.

---

## Manifesto

> Public knowledge is not ownerless land.
> It is what generations wrote down, kept and accumulated, and someone paid time for every piece of it.
>
> You may use it. You may make money from it. Copyleft has never opposed either.
>
> But you may not absorb it whole, close the door, and then charge the people who wrote it — and call that needing no explanation.
>
> We are not demanding a new prohibition. We are asking about an old debt: after these works were used at scale, is their origin still on the books?
>
> We do not prescribe the shape of the answer — not a license, a contract, a statute, or an engineering convention. We insist on one thing: the question must be answered.
>
> Traditional copyleft said: you may take it, but you may not turn it into someone else's cage.
>
> In the age of AI, that sentence has not yet found its counterpart.
>
> This project is here to find it.

---

## Status and roadmap

- **0.3 (now)**: the 0.2 strong-obligation text plus Derived Data Materials, data processors and distributors, and withdrawal/deletion; audit, burden of proof, liquidated damages and dispute resolution are not written into the license. This is the strong-obligation version: Path B requires Full Reproducibility and in practice pushes closed, unlawfully unavailable or hidden-environment chains to the Path A commercial license. Full Reproducibility is outcome-level: it does not require re-running training from the original corpus, but requires at minimum deliverable weights and components sufficient to independently load, run and modify all functionality. Readable, citable, criticizable, not reliance-worthy.
- **Next**: break down [`docs/open-questions.md`](docs/open-questions.md) item by item with lawyers, open-source maintainers and ML engineers.
- **Gate to 1.0**: the rights basis confirmed in at least one jurisdiction; a text that can enter procurement; one real dispute.

## How to participate

Open an issue, or critique directly in the [RFC thread](https://github.com/toneywoo/ai-copyleft/discussions/2) under [Discussions](https://github.com/toneywoo/ai-copyleft/discussions). Dissent first, especially dissent with case law, data or engineering detail. Not welcome: taking sides, personal attacks, treating the project as a litigation tool. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

In draft 0.3 there is no enforcement body and this is not a litigation vehicle; who enforces (if anyone) is left open (open-questions #13).

---

## License of this repository

Everything here — this README and every document under `docs/` — is released under **AI Copyleft Public License 0.3 (draft)**.

That means: you may read, quote and distribute it; **if you want to train on it, it likewise falls outside Section 2** and you must go through Section 3. Using it as a fixed prompt, knowledge base, retrieval-augmented corpus, model service, or persistent index/cache/tokenization for model purposes is also addressed by Section 2.7; personal reading, retrieval and one-off questions, and temporary caching needed for transmission, browsing, security or backup, are excepted. Documents included.

The license text may be copied for adoption, citation, commentary, teaching and modification under Section 8.2, but model processing under Section 2.7 remains subject to that section. Anyone can write their own version from it, as long as a modified version says so.

### Copyright and release note

For this repository's own content, the [Chinese text](LICENSE.zh.md) is the governing text and the [English text](LICENSE.en.md) is a reference translation. This is this repository's choice as licensor for its own works, not an AICPL license term, and it does not bind adopters: adopters may choose either language version for their own projects, and where both texts are included may designate which one prevails.

**No retroactive effect.** AICPL binds only works released and marked under it. Existing works released under GPL, MIT, BSD, Apache, CC or any other license are not automatically amended or pulled into AICPL; adopting it requires the necessary consent of the rights holders (LICENSE.en.md 2.5).

This project does not seek OSI approval and does not call itself an open-source license.
