# AI Copyleft Charter

[中文](charter.zh.md) | **English**

Working name, provisional. Draft 0.3, December 2026.

This document sets out the intellectual roots, the practical contradiction, the value position and the goals. It is not the license text. The terms are provided in both [`Chinese`](../LICENSE.zh.md) and [`English`](../LICENSE.en.md); the note that this repository's own content is governed by the Chinese text is in the README copyright and release section. For legal and engineering constraints see [`analysis.md`](analysis.md); for open questions see [`open-questions.md`](open-questions.md).

> **Root goal: stop closed models from using public knowledge at no cost.** This is not a ban on closed models, nor on commercial use; it is making "take the public accumulation and close the door" no longer a zero-cost path. This is the first test for the charter, the license terms and every later amendment.

---

## 1. Why it is worth starting

Look at a chain that already runs.

An implementation of an open-source protocol, a blog post explaining a memory model, tens of thousands of accepted answers, tons of commit logs and issue threads, definitions in textbooks, proofs in papers. All of it is crawled, cleaned, tokenized, fed into a model, and compressed into a batch of floating-point numbers. The batch is packaged as an API and billed per token.

On this chain GPL's leverage point fails. GPL works through **distribution of copies**: if you distribute a derivative work you must hand over the corresponding source code and may not add stricter restrictions. That mechanism has run for thirty years and has real effects. But the new chain involves no distribution of copies and no delivery of source code; absorption happens at training time, delivery happens at inference time — neither end is an act GPL knows how to grab.

So the question is not "does GPL cover it," but: **when an institution built on distribution meets absorption that is not distribution, where does its spirit land?**

This will not resolve itself. No company has an incentive to keep the books; no lawsuit will hand down a reusable structure; the open-source community has no single representative to negotiate. Whoever poses the question first defines the vocabulary of the next decade.

---

## 2. What we inherit, and what we do not

Copyleft was never "free of charge." It recognizes copyright and then uses copyright to enforce one thing: **freedom may not be cut off midway.**

You may use it, modify it, sell it — but what you hand on must remain equally open; it may not become someone else's cage and then charge the people inside. In one sentence: **you may take it, but you may not turn it into someone else's cage.**

That is what we inherit, not GPL's clauses.

**This license is not GPL-compatible and does not try to be.** GPL attaches its condition to "distributing copies"; we attach the condition to "reproduction," and expressly carve "reproduction for training purposes" out of the grant. Different cut, same logic: **rights are reserved by default; a license only draws a boundary; beyond the boundary is unauthorized. A copyright claim does not depend on the other side having signed; the disclosure and pass-through obligations this License adds bind only those who accept it. Whether an act constitutes infringement is determined by applicable law.**

Incompatibility does not forbid rights holders of existing projects from choosing for themselves. A project's copyright holder may, without retroactive effect, decide to attach this License to subsequent versions (see open question 6); the project neither offers a compatibility path proactively nor decides for rights holders.

For the same reason it will not be an OSI-approved open-source license. We accept that and do not argue it away.

**This License does not apply retroactively.** It binds only works released and marked under it. Works previously released under GPL, MIT, BSD, Apache, CC or any other license do not change terms because this License exists; unless the copyright holder or an authorized successor chooses to adopt it within the scope of its authority, the old license continues to govern. A multi-contributor project adopting this License is for the rights holders able to license it to decide; an outside announcement cannot bring an existing project under this License automatically. The claim that "AI Copyleft pulls all old GPL/MIT code in" is a misreading. Paths for existing works to move to this License are in [analysis.md §4.2](analysis.md).

---

## 3. Where the core contradiction lies

**Asymmetry of visibility.** Code sits on GitHub for anyone to read line by line; what is inside the weights nobody can say; a model can recite GPL code yet cannot say where it came from or how much is there. One side fully transparent, the other fully black-boxed.

**Externalized costs.** The marginal cost of acquiring public knowledge is near zero, but its production cost is real — generations of unpaid time, research funding, low-paid maintenance. That cost never enters the model company's cost structure; the savings become gross margin.

**Reverse billing.** The sharpest layer: the people who wrote this code, this documentation, these answers now pay monthly to read what they themselves wrote, and receive nothing back. Not a metaphor — an invoice.

**The threshold moved.** Model capability is gated by compute and data scale, not by knowledge itself. Public knowledge is capitalized once, then rented out indefinitely, while its originators are permanently excluded from the rent.

**Regulatory vacuum and inflated vocabulary.** The open-source norms (attribution, derivatives, giving back) have no enforcement against models; meanwhile "open weights" is widely used as proof of openness, inflating the word "open" until it means little in commercial speech.

The contradiction is not "AI is too strong." It is that **absorption leaves no record and no one bears anything because of it**. We call it the "ledger with no owner."

---

## 4. The long-term state we want

Not "make companies hand over their results" — that is a misunderstanding. The goal is to put the transaction back on the books.

- **Predictable ex ante**: a company choosing data sources and release strategy can foresee that "if I use public accumulation, some obligation follows." It need not know the exact shape, only that the number is not zero.
- **Questionable ex post**: when a model shows systematic dependence on a body of public knowledge, society can pose the question and get an answer, not "the training data is confidential."
- **Attributable responsibility**: those who capture the benefit and those who bear the cost are structurally linked, not connected by voluntary donations and PR.
- **A sustainable commons**: the people who write documentation, label data and maintain open-source projects are not erased from this chain.
- **Terms restored**: "trained on public data" no longer automatically means "I owe no one"; "open weights" no longer automatically means "open."

One bottom line: **copyleft never forbids commercial use.** We do not block commercial use of public knowledge; we block the act of "use it up and cut the connection." The former is freedom; the latter is extraction.

---

## 5. Chain of attribution: don't look at the model, look at who acted

A model does not act; it is a tool and a carrier of results. What law must reconstruct is not "what the model learned" but:

```
rightsholder holds copyright → sets license conditions for specific uses
        ↓
a person or organization decides to obtain, reproduce, process and train
        ↓
a person or organization operates, controls, releases and exploits results
        ↓
whether the scope was exceeded falls on those subjects
```

This chain does not rest on "AI cannot learn." If AI someday became a legal subject, it could logically learn; but who owns, controls, deploys and benefits from the model still pulls the answer back to people (see Section 8).

So "the model learned" decomposes into five questions: who reproduced the work; who processed the expression; who decided to include it in training; who released the weights or service; who derived benefit from later use.

"Does using what it learned infringe" stops hanging in the air. We do not ask whether AI learned; we ask three things: what authorization the people behind it obtained; what copyright-controlled act was actually performed; whether outputs or results fall within the license conditions, statutory exceptions, or infringement.

**Three corrections must be made together, or the chain will fail:**

1. The landing point is **exceeding scope**, not breach of contract. Written as a covenant, remedies drop from infringement to contract — no injunction, no statutory damages, and you must prove loss.
2. **A chain of attribution is not a chain of liability.** It answers "whom to sue," not "will we win." Winning depends on two things: whether the training reproduction falls within fair use or a TDM exception; whether weights or outputs can be identified as reproduction or adaptation (outputs can; weights currently cannot).
3. **"The model is only a tool" describes current law, not an essence.** Corporations are legal fictions too; subjecthood has always been a legislative choice.

**A possible opening in US law: the terms themselves as a distinguishing fact.** Earlier open-source licenses never contained a training restriction; a knowledge carrier published under AICPL is a different carrier in its terms. Whether that difference can support the rights chain in US law (reproduction beyond scope, willful damages, and a licensing market under fair use factor four) deserves further argument — see [`analysis.md`](analysis.md) §4.1. This is a line of argument, not a conclusion.

**We want possibility, not certainty.** The chain need not win any lawsuit to hold; it only needs "using public accumulation" to become a non-zero cost in negotiation, procurement, option pricing and litigation risk. Deterrence comes from probability, not certainty — that is how GPL has lived too.

---

## 6. Automation, RSI and attribution

If a system, given preset goals, crawls data, parses and cleans it, synthesizes training data, runs fine-tuning and distillation, releases models, weights or services, and collects revenue — with no human clicking "approve" at any step — this does not create a responsibility-free zone.

**Automation merely hardens human decisions into a running process.** The questions remain: who designed and started the loop; who controls budget, compute and the release switch; who chose the training objective, data strategy and launch criteria; who benefits from the output; who has the power to stop it. The answers fall on model owners or operators, deployers, organizations, and the entities employing the people who actually ran the crawl and training.

So "it did it itself" is not a line that cuts responsibility. More precisely: **if you design, start, control and benefit from this automated exploitation mechanism, you cannot deny attribution by pointing to unattended operation.** Section 1.3 of the license says exactly this: acts performed by an automated system you deploy, start or control are deemed your acts, and the absence of step-by-step human approval does not change attribution.

**But attribution is not liability.** Whether infringement exists still depends on actual acts and applicable law: whether a protected expression was reproduced without permission; whether the scope of the license was exceeded; whether fair use or TDM exceptions apply; whether outputs reproduce or are substantially similar; whether adaptation, derivative work or communication to the public is made out; whether crawling also breaches contract, platform rules or technical access rules; in which jurisdiction the act occurred.

**A real question left for later**: if a system truly exceeds its design goals and cannot be foreseen or shut down, the party may argue "lack of specific control." That is not an automatic shield either — who created the risk, who kept the kill switch, who profited, whether safety boundaries and oversight duties existed all matter. There is no judgment on this line yet, and the license does not pretend to settle it (see [`open-questions.md`](open-questions.md) #25).

In one sentence: **RSI does not create an ownerless zone.** No human approval does not mean no one is responsible; it only shifts "who approved" to "who designed, who controlled, who benefited."

---

## 7. On the "learning knowledge" defense

The most likely defense: "the model merely learned knowledge; learning is not infringement."

**Learning is neither a right nor a defense.** It appears only in a narrow exception: China's Copyright Law Art. 24(1) reads "for **personal** study, research or appreciation" — a natural person, private, non-commercial. An industrial training run initiated by a company over a full corpus is outside that sentence; it does not even get a ticket.

**We do not decide whether a model can "learn."** That question belongs to another project and is unnecessary here: the actor in law is the developer, and obligations attach to "you" (natural person, legal person or unincorporated organization), not to the model. Whatever one makes of "learning," the license has one subject of obligation.

**The idea/expression dichotomy protects "you learned the idea without infringing"; it does not protect "you reproduced the expression while learning the idea."** And training necessarily makes copies. "Weights are adaptation" fails too: adaptation requires recognizable original expression in the result, which weights do not contain; and if weights were adaptations, every model would be an adaptation of millions of works under mutually incompatible licenses, and no one could release anything. Our landing point is reproduction and output, not "knowledge being taken."

See [`analysis.md`](analysis.md) §2.1. This is our position, not a holding; US decisions have used the "reading like a human" analogy — we treat it as a target, not a rule.

---

## 8. Boundary statement: we take no position on AI personhood

Whether AI can "learn," whether it has legal personhood, is a separate debate involving governance and ethics, with no consensus and not a question a license can answer. **This project takes no position on whether AI has subjectivity, consciousness or rights, and does not wish to be used as an argument by any side.**

The license deals only with contracting parties: natural persons, legal persons or unincorporated organizations. It neither establishes, denies nor implies the legal status of AI. "Training" in the text describes a technical process and assumes nothing about model minds (see Section 1.5).

Any reading of this project as "pro-AI personhood" or "anti-AI personhood" is irrelevant to its position.

This also means: the project refuses to argue anything from "machines cannot learn." That is a stance; a license does not need it. A license needs only attribution: who copies, who distributes, who charges.

**Keep logic and attribution apart.** Logically, if AI can be a legal subject, it can of course be a "learner" — there is no contradiction, and this project neither denies nor needs to deny that possibility. We set the topic aside not because of logic but because of present reality: the model is owned, controlled and deployed by people, and the revenue goes to people. So "can it learn" and "who answers for this use" are two questions, and the answer to the second does not depend on the first. Even if a legislature someday confers some form of personhood on a model, ownership and control do not disappear — who controls, who benefits, who answers still stands.

**One step further back: this question eventually slides into ethical and governance review, which is not for this project to adjudicate.** We may point out where the gap is, which link in the legal chain it blocks, and why terms must rest on attribution rather than on minds; but whether AI should receive subject status is not voted on here, and no license should decide it. **We discover; we do not adjudicate.** Having found it, we state where it is and why it affects the chain of rights, then leave it where it belongs.

---

## 9. Non-goals

- Not an anti-AI project. We do not seek to depress model capability.
- Not a competitive tool for any company. We reject rules designed as gates to strike a specific rival.
- We do not claim current law already supports us, nor that it rejects us. The project is not a pre-litigation step.
- We do not lock in a technical or legal path: no presumption that weights must be open, that raw data must be disclosed, or that a particular license form must be used.
- We do not seek a one-shot grand solution. Multiple paths may coexist, be compared, refuted and recombined.
- We do not moralize. "Using AI is theft" turns discussion into team-picking, and team-picking does not keep books.
- We do not pretend to speak for the whole open-source community. The project speaks only for those willing to sign this position.

---

## 10. Boundaries we admit

Honesty is part of this draft. Every item below may be overturned:

- **Effect depends on jurisdiction.** In the US, training on lawfully acquired data is currently likely fair use; if so, our "no training license" reservation has nothing to stand on, leaving contract. The EU machine-readable reservation is the real lever. Chinese judicial practice turns disclosure into a burden of proof. One text, three effects.
- **Proving "not used" is impossible.** We can occasionally prove "used." Detection serves deterrence and audit, not as the main enforcement tool.
- **Distillation breaks the chain.** Model A generates data to train model B; provenance disappears at generation. Current clauses bite only through broad definitions and the no-downgrade rule; enforceability is untested.
- **No precedent says a model is a derivative work.** Section 4 (treatment of Training Results) walks on the contract leg, not the copyright-control leg.
- **Training data cannot be disclosed item by item.** Only as inventories and ranges.
- **The strong threshold is high.** Uniform obligations do not tier by contribution: any external evaluation, RAG or index service must fully reproduce the result (no retraining required, but at least independently loadable, runnable and modifiable); where a closed base model or unavailable necessary component cannot support that, only commercial licensing remains. This is the version's trade-off; lower-obligation versions are left for separate release later.
- **"Fully out of control" automation has no answer.** Attribution when a system exceeds design goals and cannot be stopped has no specific rule.
- **No lawyer review.** This is a 0.3 draft, not legal advice.

---

## 11. Status and roadmap

- **0.3 (now)**: draft license + charter + analysis + open questions. Readable, citable, criticizable, not reliance-worthy.
- **Next**: break down [`open-questions.md`](open-questions.md) item by item with lawyers, open-source maintainers and ML engineers.
- **Gate to 1.0**: the rights basis confirmed in at least one jurisdiction; a text that can enter procurement; one real dispute.
