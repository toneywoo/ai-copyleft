# AICPL 0.3 Draft Candidates: Data-Cleaning Chains, Derived Materials and Adversarial Enforcement

Working name, provisional. Draft 0.3 candidates, December 2026.

> This is not the license text and not legal advice. It organizes two recent discussions into candidate clauses for maintainers, contributors and external counsel. Before entering `LICENSE.en.md` or `LICENSE.zh.md`, the text needs review for jurisdictional differences, standard-form contract rules, personal information, database rights, trade secrets and dispute resolution.
>
> Note, 25 December 2026: the 0.3 draft adopted the core data-chain parts of this file (Derived Data Materials, data processors and distributors, scope of authorization, withdrawal/deletion and downstream pass-through). Suggestions on audit, burden of proof, liquidated damages, dispute resolution and multi-contributor evidence remain here for discussion and are not part of the 0.3 license text.
>
> This file does not regulate language-version selection, text-conflict rules or the language adopters use; see the README copyright and release note for this repository's own language arrangement.

---

## 1. Core conclusions

### 1. Cleaning does not automatically erase the source

Deduplication, filtering, translation, annotation, extraction, aggregation, synthesis, tokenization, vectorization, indexing, retrieval snapshots and similar processing may constitute reproduction, adaptation, extraction, database exploitation, model processing or creation of derived data.

However, "cleaned" does not automatically make the result an independent work. The analysis should distinguish:

1. **Materials still containing protected expression or substantial database content**: original text fragments, code, documents, database rows, translations, rewrites, annotations, vectors, embeddings, indexes, retrieval snapshots, prompts and synthetic samples.
2. **Mechanical filtering or aggregation results**: whether they are adaptations, database-right subject matter or other data-right subject matter depends on the jurisdiction and the data source.
3. **Unprotected facts, ideas, methods and general information**: copyright generally cannot turn these into exclusive licensing subject matter; access contracts, robots rules, API terms, confidentiality obligations, database rights, personal-information rules, data-security rules and unfair-competition rules may still apply.
4. **Independently generated content with no source relationship**: content produced without copying or extracting the Work or using its model-processing materials is not restricted merely because a model has encountered similar knowledge.

Accordingly, 0.3 should not state that every cleaned dataset is an adaptation. A more enforceable formulation is: **where derived materials contain protected expression, substantial extraction, model-processing materials, information necessary for reproduction, or content governed by contract or data rules, the corresponding obligations apply; pure facts and independently generated content should not be improperly expanded by copyright.**

### 2. Data intermediaries are a separate risk layer

Specialized cleaning, annotation, data-packaging, vector-database, RAG, retrieval, data-trading and API-resale companies may argue that they:

- are not model trainers;
- only sell copies of data;
- never saw the original license;
- made substantial transformations;
- are not responsible for the buyer's training;
- cannot clean third-party copyright, personal-information or trade-secret issues.

Version 0.3 should separately define data processors, data distributors and data-service providers, and add source lineage, downstream transfer, commercial licensing, buyer-training authorization and cessation mechanisms.

### 3. The main adversarial issue is not whether weights are derivative works

Opposing counsel is likely to attack, in this order:

1. license formation, notice and statutory exceptions such as fair use, TDM or database extraction exceptions;
2. proof of use, source, contribution proportion, derivation and damages;
3. responsibility of affiliates, contractors, cloud providers, data vendors, API resellers and reorganization successors;
4. inability to provide personal data, third-party data, trade secrets, closed base models or legally prohibited materials;
5. enforceability of automatic termination, long retention, audits, liquidated damages and jurisdiction clauses;
6. the rights chain for older GPL/MIT/BSD/Apache/CC works, multi-contributor consent and license changes.

Version 0.2 already contains substantial obligations. Version 0.3 should focus on **provability, contract chains, substitute performance, dispute resolution and adoption evidence**, rather than merely repeating anti-circumvention language.

### 4. Closed-loop test for the data-cleaning intermediary path

The test is not whether the cleaner retained the original text. It is whether eight stages connect:

| Stage | Required closure | 0.3 response |
|---|---|---|
| 1. Source entry | Datasets, APIs, repositories, vendors and crawls carry license, source, version, access terms and machine-readable identifiers; access breaches may also be governed by contract and data rules. | Sections 2.5, 2.6 and 2.8; manifests and data-processing agreements |
| 2. Cleaning and processing | Deduplication, filtering, translation, annotation, extraction, aggregation, synthesis, tokenization, vectorization, indexing and retrieval snapshots are identified as reproduction, extraction, adaptation, database exploitation or model processing; contractor and cloud acts are attributed. | Sections 1.4, 1.6, 1.10, 1.3, 2.7 and 2.8 |
| 3. Derived outputs | Derived datasets, vectors, indexes, snapshots, prompts, evaluation sets, synthetic samples and cleaning rules are classified by protected expression, substantial extraction, facts or independent generation; hashes, versions, lineage and processing steps are retained. | Proposed Sections 1.14, 1.15 and 3.8 |
| 4. Sale or free distribution | Sale, free transfer, sharing, hosting, APIs, RAG and retrieval services are distribution of protected derived materials or model-processing capabilities, subject to source retention, same-term transfer, no conflicting restrictions and commercial licensing where proprietary terms are sought. | Sections 2.1, 5.1 and proposed 5.4 |
| 5. Buyer training | Copy ownership, API access or retrieval results do not grant training, fine-tuning, distillation, evaluation, RAG, knowledge-base or model-service rights; the buyer must use Path A or Path B, and commercial training, resale, sublicense and affiliate scope must be express. | Sections 2.2, 2.7, 3.1, 3.2 and proposed 5.4 |
| 6. Services and outputs | API, chat, Agent, RAG and knowledge-base services that provide reproduced outputs or retrieval capabilities cannot evade obligations by returning text only, withholding weights or relying on a third-party base model; delivered indexes, knowledge bases, adapters and retrieval chains must be reproducible or commercially licensed. | Sections 1.8, 1.12, 4.6 and 4.7 |
| 7. Evidence and cessation | Cleaners, vendors and buyers retain source, training logs, data manifests, processing records, disclosures, downstream contracts, deletion and withdrawal records; after notice they stop new processing, training, indexing updates, distribution and services and isolate or delete where legally required. | Proposed Sections 3.3, 3.5, 3.8, 3.9 and 6.7 |
| 8. Non-copyrightable material | Pure facts, general methods, independent generation and information outside database rights cannot be controlled solely through copyright; access contracts, API terms, database rights, confidentiality, personal-information, data-security, unfair-competition and commercial licenses remain necessary. | Proviso to proposed Section 1.14, Section 2.8 and commercial contracts |

The closure standard is not that every cleaned result is an adaptation. It is:

> Whenever a data product or service still carries original expression, substantial extraction, reproducible derived information, model-processing materials or content governed by access and data contracts, the source, training authorization, downstream transfer, disclosure, cessation and remedies must be traceable. Pure facts and independent generation remain outside copyright, while contract and data-compliance rules handle the rest.

If a cleaner removes source identifiers, renames datasets, splits sales, provides only APIs or retrieval results, or uses affiliates and outsourcers to break the contract chain, the response should combine Derived Data Materials definitions, Data Distributor obligations, buyer-training authorization, affiliate and contractor attribution, downstream transfer, evidence preservation, cessation and compensation. A general anti-circumvention sentence is not enough.

### 5. Core path: cleaned or modified materials must continue under the same license chain

The main rule is not to prohibit all data cleaning. It is:

> **Where a dataset, vector store, index, snapshot, knowledge base, prompt, evaluation set or other model-processing material resulting from cleaning, annotation, translation, extraction, aggregation, vectorization, indexing, synthesis or another modification still contains protected expression, substantial data extraction, identifiable source information, Model Processing Materials or information necessary for reproduction, its republication, transfer, sharing, hosting, API access, RAG, knowledge-base or model-service provision must continue through the same license chain.**

The clause should close these points:

1. Within the scope it has the right to license, the Data Processor or Data Distributor grants the relevant Derived Data Materials to recipients under the same terms and retains source, version, license notices and machine-readable metadata.
2. Recipients that further clean, process, train, fine-tune, evaluate, distill, use RAG, build databases, provide APIs, host services, redistribute or sublicense remain bound by Path A/B, disclosure, complete reproduction, attribution, cessation and anti-circumvention obligations.
3. The chain cannot be broken by changing formats, removing sources, renaming datasets, splitting sales, delivering only APIs or retrieval results, imposing conflicting terms, or using affiliates, contractors, cloud providers, data intermediaries or reorganization successors.
4. Obtaining a data copy, API access or retrieval results does not grant training, fine-tuning, distillation, RAG, knowledge-base, model-service, sublicense or data-product resale rights. Without a written commercial license or full Path B compliance, “the data was cleaned” and “the buyer trained it itself” are not defenses.
5. Where third-party copyright, personal information, trade secrets, data security, access contracts, legal restrictions or technical limitations prevent source attribution, downstream transfer, disclosure, deletion, isolation or substitute materials, the processor or distributor cannot continue Path B merely by saying the data was anonymized or that the buyer is responsible. It must stop the relevant distribution, service, training or index updates, obtain necessary authorization, or obtain a separate commercial license.
6. Pure facts, general methods, independently generated content and information outside database rights are not automatically infected by copyright. But a data product that still contains protected expression, substantial extraction, identifiable sources or Model Processing Materials, or remains subject to access contracts, API terms, confidentiality, personal-information or data-compliance rules, cannot break the chain merely because it is presented as a new cleaned dataset.

Thus, “same license chain” means that every control node at which covered derived data or model-processing materials are republished, accessed, resold, turned into a service or used for training retains source identification, authorization status, usage conditions, downstream transfer obligations and cessation mechanisms. It does not require mechanically publishing unprotected facts, unauthorized third-party data or personal information that cannot lawfully be disclosed.

---

## 2. Candidate clauses for data cleaning and derived-data chains

### 2.1 Expanded definition of derived data materials

Add or expand the following in Section 1:

> **"Derived Data Materials"** means datasets, data subsets, annotations, rules, templates, vectors, embeddings, indexes, retrieval snapshots, caches, prompts, synthetic samples, processing pipelines, configurations, metadata and source manifests formed by cleaning, filtering, deduplication, translation, rewriting, summarization, annotation, extraction, aggregation, classification, synthesis, tokenization, vectorization, embedding, indexing, retrieval-snapshot creation, knowledge-base construction, evaluation-set generation or other processing from the Work, its copies, database contents, model-processing materials or retrieval results.
>
> Derived Data Materials that contain the expression of the Work, substantial database content, identifiable source information, Model Processing Materials or information necessary for reproduction are treated as copies, adaptations, extractions, Model Processing Materials or Corresponding Materials under this License. Materials consisting only of facts, ideas, methods, general parameters or independently generated information not protected by copyright, database rights or similar rights, and not subject to breach of an access contract, confidentiality, personal-information, data-security or other legal obligations, are not treated as adaptations or protected data merely by reason of this License; this does not affect contract, data-compliance, personal-information, trade-secret, unfair-competition or other liability.

### 2.2 Data processors and data distributors

Add:

> **"Data Processor"** means a natural person, legal person or unincorporated organization that processes the Work or copies thereof through cleaning, annotation, translation, extraction, synthesis, indexing, vectorization, knowledge-base construction, retrieval-snapshot creation or other data processing, including contractors, outsourcers, cloud providers, data suppliers and their affiliates.
>
> **"Data Distributor"** means a person or organization that provides Derived Data Materials, datasets, indexes, vector stores, retrieval results or model-processing capabilities through sale, license, resale, sharing, hosting, APIs, retrieval services, knowledge-base services, model services or other means.
>
> A Data Processor or Data Distributor acting for another person's benefit is subject to Section 1.3 concerning employees, agents, contractors, outsourcers, cloud providers and other trustees. A Data Processor or Data Distributor that independently processes or distributes materials is also "You" under this License.

### 2.3 Authorization boundary for processing, distribution and model use

Add in Section 2:

> Unless separately licensed under Section 3.1 or eligible for Path B under Section 3.2, no person may copy, extract, process, store, index, embed, distribute, provide access to or sublicense Derived Data Materials for training, fine-tuning, evaluation, distillation, retrieval augmentation, knowledge bases, vector indexes, model services, fixed prompts, persistent caching or other model purposes.
>
> Providing the Work or Derived Data Materials indirectly through datasets, data products, APIs, retrieval interfaces, RAG services, knowledge bases, vector stores, hosted services or other means is not excluded merely because the distributor does not deliver model weights, raw corpora or a complete model.

This does not make all facts proprietary. It brings protected materials, database extraction, contractually restricted access and model-purpose processing within the license's scope.

### 2.4 Source lineage, machine-readable manifests and processing records

Near Sections 3.3 and 3.5, add:

> A person processing, distributing or providing Derived Data Materials under Path B must, before distribution, access provision, data-service launch or completion of the relevant model processing, provide, in a reasonable, public, free and machine-readable manner, source identification, Work version or commit, processing stages, whether synthetic data was used, index or embedding versions, retrieval-snapshot time and source manifests reasonably necessary for verification or reproduction.
>
> Where commercial secrets, personal information, third-party contracts or legal prohibitions prevent full disclosure, the person may provide hashes, ranges, statistical summaries, anonymized samples, independent third-party verification or confidential review arrangements, and explain the specific legal or contractual obstruction.
>
> Data Processors must retain records sufficient to verify source, processing pipeline, versions, timestamps, deletion or withdrawal, access entities, authorization status and downstream distribution for at least five years after the relevant processing; longer retention required by law applies.

A source manifest is not necessarily the original training corpus. Raw corpora unrelated to reproduction remain governed by Section 4.2, while derived datasets, indexes, retrieval snapshots, annotations, cleaning pipelines, synthetic samples and lineage information may be Corresponding Materials or required disclosure.

### 2.5 Downstream transfer for data intermediaries

Add the following core transfer rule in Section 5:

> **Core transfer rule:** Where a Data Processor or Data Distributor publishes, transfers, shares, hosts, provides access to or makes available as a service Derived Data Materials covered by this License, the recipient's processing, training, fine-tuning, evaluation, distillation, retrieval augmentation, knowledge-base construction, redistribution, sublicensing or model-service use of those materials and resulting Model Processing Materials remains subject to the same terms of this License. Cleaning, format conversion, merging, splitting, annotation, translation, vectorization, indexing, synthesis, generation of retrieval results, or provision only through an API, retrieval interface, RAG, knowledge base or hosted service does not break the license chain, change the license scope or remove downstream obligations. Where legal prohibition, third-party rights, personal information, data security, access contracts, confidentiality or lack of necessary authorization prevents source attribution, downstream transfer, disclosure, deletion, isolation or substitute provision, the relevant entity may not continue distribution, access provision, training or related services under Path B; it must obtain a written commercial license or other necessary authorization, or stop the relevant conduct and bear liability under applicable law.

In addition, a Data Processor or Data Distributor that distributes Derived Data Materials, datasets, indexes, vector stores, retrieval snapshots, knowledge bases, prompts, evaluation sets or other Model Processing Materials must:
>
> (a) retain original copyright notices, license notices, source identifiers and necessary machine-readable license metadata;
>
> (b) license the materials it has the right to license to recipients under the same terms, and cause subsequent processing, distribution, training, RAG, evaluation, model services and sublicensing to remain subject to this License;
>
> (c) not evade source identification, disclosure, downstream transfer or training-authorization conditions by changing file formats, removing source metadata, renaming datasets, splitting sales, providing only APIs or retrieval results, or requiring recipients to sign conflicting terms;
>
> (d) understand that obtaining a data copy or access right does not itself grant training, fine-tuning, distillation, RAG, knowledge-base, model-service, sublicensing, API-resale or third-party data-product rights; those uses require a written license under Section 3.1 or full Path B compliance under Section 3.2.

A data intermediary that wants a closed data product, prohibited downstream training, restricted redistribution, training-license fees or independent commercial terms must obtain a written commercial license. Whether that license covers affiliates, contractors, cloud providers, API customers, sublicensees, assignees and reorganization successors should be expressly listed; absent express agreement, Section 3.1's default limitations apply.

### 2.6 Ordinary open-source distribution, corresponding materials and permissively licensed components

Section 5.1 already contains GPL-style transfer obligations for ordinary distribution: a distributor of the Work or an adaptation must license recipients under this License, retain copyright and license notices, provide the license text or a stable link, and cannot add conflicting or stricter restrictions. Section 1.9 also treats network provision of interactive use as distribution. Code, documentation, datasets, model cards, metadata, container images, installers, APIs, hosted services and RAG or knowledge-base services therefore cannot escape Section 5 merely because they are not source code or training results.

Version 0.3 should clarify corresponding materials and network service availability:

> When distributing the source code, datasets, binaries, container images, firmware, installers, models, indexes, knowledge bases, retrieval snapshots, interfaces or other executable or accessible forms of the Work or an adaptation, the distributor should also provide, or make lawfully obtainable, the source code, data formats and samples, build scripts, dependency versions, configuration instructions, API documentation, model or index materials and access routes reasonably necessary for recipients to modify, rebuild, run, verify or reproduce their functionality. Keys, credentials, personal information, trade secrets, third-party data and data restricted by law may be handled through redaction, substitution, confidential review, independent verification or lawful alternative materials. Where legal prohibition, third-party rights, personal-information rules, data security, trade secrets, technical limitations or inability to obtain authorization prevent provision, there is no exemption; the distributor must obtain necessary authorization or alternative materials under Sections 3.4 and 4.2, or stop the relevant distribution, service and model processing.
>
> Providing network services, APIs, SaaS, hosted datasets, retrieval interfaces, RAG or model services to the public or to customers constitutes distribution or provision of access under Section 1.9. The provider should make the relevant materials or lawful access routes available through the service interface, documentation, download page or stable address. Temporary copies necessary for internal use, personal use, one-time questions, normal transmission, browsing, security, billing, logging, failure recovery or backup do not automatically trigger this paragraph; provision of access to affiliates, contractors, customers, third parties or the public does.

This should not require disclosure of every backend configuration, credential, customer dataset or third-party proprietary model. The test is whether a recipient can lawfully obtain the components and data needed to understand, modify, rebuild, run, verify and exercise the license. Undisclosed materials should be handled through lawful alternatives, confidential verification, a commercial license or cessation of the service, rather than allowing continued use merely because of trade secrets, personal information or a third-party base model.

The candidate should also clarify aggregation and permissive components:

> This License does not automatically apply to independent works merely aggregated with the Work without copying, extraction, adaptation or substantial functional dependence. The Work, adaptations, Derived Data Materials, indexes, knowledge bases and service chains included in the aggregation remain subject to this License, and the chain cannot be avoided by splitting directories, separate sales, API isolation, layered containers, proxy forwarding, data cleaning or service packaging.
>
> Pre-existing works released under MIT, BSD, Apache, ISC or similar permissive licenses are not automatically changed by this License. Until their copyright holders, contributors or authorized successors choose adoption, they remain usable, copyable, modifiable and distributable under their original licenses. When permissively licensed components are incorporated into an AICPL work, required copyright notices, license notices, disclaimers, patent grants or NOTICE files must be retained. The AICPL applies to the adaptation and to portions the AICPL licensor has the right to license, but does not change the rights independently available in the original permissively licensed components.
>
> If the same version is released by the rights holder under both AICPL and a permissive license such as MIT, a recipient choosing MIT for that copy is not bound by AICPL training restrictions or same-term transfer obligations. To keep AI-use, data-cleaning, model-service and downstream-transfer constraints effective, the same release should not be dual-licensed as a selectable AICPL/MIT option. The alternatives are AICPL-only release, a commercial license, parallel AICPL and commercial licensing, or retaining permissive terms only for clearly independent third-party components.

MIT and similar licenses are not automatic loopholes for an AICPL chain. They remain effective for code and data still governed by the original permissive license. Once a particular version, modification, dataset, model-processing material or service chain is licensed by an AICPL rights holder under AICPL, the recipient cannot redistribute that covered portion under MIT, BSD or conflicting terms without a commercial license or full Path B compliance. But AICPL cannot retroactively impose itself on upstream MIT works, and it cannot prevent original MIT recipients from continuing under MIT.

### 2.7 Independent-facts exception and other legal liability

Add in Section 1 or 2:

> This License does not restrict use of facts, ideas, methods, algorithms, general parameters or independently generated information not protected by copyright, database rights or similar rights. This exception does not affect:
>
> (a) access contracts, API terms, robots rules or other usage restrictions;
>
> (b) trade secrets, confidentiality, personal-information protection, data security, cross-border data transfer, antitrust, unfair competition or other legal liability;
>
> (c) rights in specific copies, substantial database extraction, derived expression, indexes, embeddings, prompts, retrieval snapshots or identifiable source information.
>
> A Data Processor may not avoid liability merely by stating that content consists of facts, was cleaned, was generated by a model or lost its original format, where contract, confidentiality, data-compliance, personal-information or third-party-right obligations remain applicable.

This limits overbroad claims that would attempt to monopolize facts, ideas and general model capabilities.

### 2.8 Withdrawal, deletion, cessation and downstream notice

Near Sections 3.2 and 6.1, add:

> Where a rights holder or data source requests deletion, withdrawal, cessation of processing or cessation of a particular dataset, index, vector store, knowledge base, retrieval result or model service, the relevant entity must, to the extent legally permitted and technically feasible, stop new processing, distribution, training, index updates, cache use and external services, and delete, isolate or return the relevant materials. Backups, logs, forensic materials and legally required retention are excepted.
>
> Where deletion, anonymization, substitute data, complete reproduction or cessation is impossible because of law, third-party rights, personal information, data security or technical limitations, the obstruction does not create an exemption. The entity must stop the relevant Path B conduct, obtain necessary authorization, use lawful substitute materials or obtain a written license under Section 3.1, and otherwise bear responsibility under applicable law.

---

## 3. Adversarial enforcement and remedies

> **Maintainer position, 25 December 2026:** AICPL is not designed to guarantee winning every case, nor is it a litigation manual. Deterrence primarily comes from the default absence of a license, Training and data-chain conditions, disclosure and records, cessation and deletion, automatic termination, same-term downstream transfer and commercial licensing. Detailed litigation or arbitration mechanics—such as audits, burden-of-proof shifts, liquidated damages, interim measures, governing law, arbitration, jurisdiction or service of process—should not be imposed as uniform license terms on every open-source adopter. Where needed, they belong in separate commercial contracts, data-processing agreements or a future legally reviewed version. Items 3.2, 3.3, 3.6, 3.7 and 3.8 below are retained only as discussion history and are not adopted in the 0.3 license text. The substantive rules in 3.4 and 3.5 concerning entity attribution, cessation, deletion and substitute performance have partly entered 0.3; contract lists, indemnities, audits and dispute resolution remain for commercial agreements.

### 3.1 License formation, notice and adoption evidence

Expand Sections 2.5 and 2.6:

> A Work adopted under this License should carry the license name, version, source, rights holder or licensor contact in source files, datasets, model cards, README files, metadata or a stable accessible license statement. Whether downloading, cloning, API access, account registration, data-product purchase or acceptance of service terms constitutes consent depends on applicable law, the access process, contract terms and actual notice.
>
> The rights holder may prove adoption time, version, authorization scope and rights chain through repository commits, version tags, contributor agreements, procurement contracts, API agreements, access logs, machine-readable metadata or other verifiable means. Missing license version, source or rights-holder information does not affect rights held by the true rights holder under original licenses, contract or law, but may affect a recipient's good-faith understanding of scope.

Recommended machine-readable metadata includes Work identifier, version or commit hash, license name and version, source URL, training and model-processing restrictions, commercial-license contact, data source and processing date.

### 3.2 Limited audits, compliance statements and evidence preservation

Expand Section 3.5:

> Where the Licensor has a reasonable basis to suspect a violation and the request is directly related to authorization scope, use scale, disclosure accuracy or downstream transfer, it may request within a reasonable period source manifests, training or processing-log summaries, model versions, data-processing records, disclosure corrections, downstream transfer records or an independent compliance statement.
>
> Where personal information, trade secrets, confidentiality contracts, data export restrictions, security review or other legal restrictions apply, materials may be anonymized, aggregated, hash-verified, submitted under seal, reviewed by an independent third party, or submitted in court, arbitration, regulatory or other authorized proceedings. The Licensor may not request unrelated raw personal data, core customer lists or trade secrets beyond the minimum necessary scope.
>
> A licensee must, to the extent legally permitted, preserve evidence preventing deletion, overwrite or alteration of logs, checkpoints, indexes, caches, access records, training-data manifests and downstream contracts.

Unrestricted self-audit, remote model scanning or raw-data delivery should be negotiated separately. The draft should not create an unlimited audit right that may conflict with privacy, trade-secret, proportionality and cybersecurity rules.

### 3.3 Reasonable allocation of proof

Add a clause, subject to local counsel review:

> After the Licensor provides preliminary evidence of copying, extraction, training, indexing, service provision, missing source attribution or false disclosure, the licensee should provide reasonable evidence that it obtained a written license, fully complied with Path B, has a statutory exception, used lawful data sources, performed downstream transfer or did not engage in the relevant conduct.
>
> This does not change mandatory rules on infringement establishment, damages, fault, defenses, personal-information processing or burden allocation. Courts or arbitral tribunals retain authority to allocate the burden of proof under applicable law.

This is not a complete reversal of the burden of proof. It requires entities that control training logs and internal data to provide necessary explanations after the rights holder makes a preliminary showing.

### 3.4 Entity, data-vendor, outsourcing and reorganization contract chain

Expand Sections 1.3, 3.1 and 3.7:

> Commercial licenses, data licenses, SaaS agreements, API agreements, outsourcing agreements, cloud agreements, joint-development agreements, mergers, acquisitions or reorganization documents should expressly identify licensed entities, affiliates, contractors, cloud providers, Data Processors, API customers, sublicensees, assignees and reorganization successors, together with scope, territory, term, data processing, confidentiality, audit, indemnity, cessation, deletion or return, dispute resolution and transfer restrictions.
>
> Without written consent, a licensee may not assign, sublicense, resell APIs, permit third-party training, or use the Work, Derived Data Materials, indexes, model weights or service capabilities for an unauthorized entity's model training. Where control changes through merger, division, transfer, bankruptcy or entrusted operation, the successor or assignee should assume relevant obligations to the extent legally permitted or obtain a separate written license.

Open-source Path B cannot replace commercial contracts covering entity lists, data-processing agreements, indemnity, audits, termination and post-termination deletion.

### 3.5 Inability to perform, substitute performance and cessation

Sections 3.2, 3.4 and 4.2 already state that legal prohibition, third-party rights, personal information and trade secrets do not excuse failure to disclose or reproduce. Version 0.3 may add:

> Where raw corpora, full weights, indexes, retrieval snapshots, training logs, source manifests or downstream materials cannot be provided because of law, third-party rights, personal information, data security, confidentiality, technical limitations or unavailable base models, the relevant entity should within a reasonable period provide lawful substitutes, anonymized or aggregated results, confidential review arrangements, independent verification, alternative data, deletion or isolation plans. If substitution or correction is impossible, it must stop new training, distribution, external services, index updates and caching, and obtain a written license under Section 3.1 or otherwise bear responsibility.
>
> Formed models, indexes, vector stores, caches, logs and Derived Data Materials may be retained only for backup, evidence, legally required retention, deletion verification or dispute resolution, and may not be used for training, RAG, model services, distribution or other model processing.

This prevents an entity from continuing without cost merely because personal data, third-party data or a closed base model cannot be disclosed, while avoiding a requirement to publish illegal raw data.

### 3.6 Remedies, liquidated damages and interim measures

Add in Section 6:

> For a violation, the Licensor may seek cessation, deletion or return of materials, elimination of effects, damages, reasonable enforcement costs, behavioral preservation, evidence preservation, property preservation or other remedies available under law.
>
> For intentional false disclosure, concealed training sources, evasion through affiliates or data intermediaries, unauthorized training-license resale, removal of rights-management information, or continued infringing APIs or model services, parties may agree in a separate commercial license or contract on liquidated damages, damages calculation methods or staged fees for continued infringement. Liquidated damages should be proportionate to license fees, use scale, actual loss, duration and fault; excessive or insufficient amounts may be adjusted under applicable law.
>
> This does not exclude remedies under copyright, database rights, contract, unfair competition, personal-information protection, data security, trade-secret or other law. Termination does not affect liability for breaches occurring before termination.

Uniform punitive liquidated damages in every Path B scenario are not advisable. Statutory remedies belong in the license; calculable commercial fees and damages are better placed in commercial agreements.

### 3.7 Governing law, disputes, jurisdiction and service

Section 8.3 currently leaves dispute resolution and jurisdiction open. Version 0.3 can offer three options:

1. **Chinese law plus Chinese courts or arbitration**: suitable for Chinese rights holders, data processing and domestic disputes; cross-border recognition, enforcement and data transfer still need assessment.
2. **Neutral arbitration**: such as Hong Kong or Singapore, suitable for cross-border licensing, model companies and data transactions, subject to costs, interim measures and evidence preservation.
3. **Jurisdiction-specific selection**: separate governing-law and dispute terms for different entities, data sources, performance locations or commercial licenses; this may complicate uniform interpretation.

Candidate language:

> The interpretation, validity, performance, termination, liability and dispute resolution of this License are governed by 【Governing Law】. Disputes arising from or in connection with this License shall first be negotiated in good faith; if unresolved, they shall be submitted to 【Arbitration Institution / Competent Court】 under its then-effective rules. The award or judgment is final or subject to appeal as provided by law and may be recognized and enforced before competent courts.
>
> The Licensor may seek behavioral, evidence or property preservation, interim injunctions, takedown or deletion measures under applicable law without prejudice to final remedies.
>
> Parties should provide valid service addresses, email addresses, legal-document receiving methods and change-notice mechanisms in commercial contracts or adoption statements. Failure to notify a change may permit service at the original address or agreed electronic method.

Governing law, arbitration seat, language, service and cross-border enforcement require counsel familiar with the principal adopters' jurisdictions.

### 3.8 Multi-contributor rights chain and adoption evidence

Expand Sections 2.5 and 2.6:

> Before adopting this License for a multi-contributor Work, the project should obtain necessary authorization from copyright owners, successors, work-for-hire parties, co-owners or contributors. The project may prove authorization through contributor license agreements, copyright statements, commit records, signed documents, organizational authorization or other verifiable mechanisms.
>
> Contributors should warrant that they have the right to license submitted code, documents, data, models, indexes or other materials, and that submissions do not include unauthorized third-party data, personal information, trade secrets or restricted licenses. Contributors should provide source, license and data-compliance information as required by the project.
>
> This License does not automatically change versions previously released under GPL, MIT, BSD, Apache, CC or other licenses. New versions, new datasets, new model weights and new distribution acts should be assessed separately for AICPL adoption.

This does not force retroactive migration of existing open-source projects; it establishes evidence for future adoption.

---

## 4. Suggested mapping to the current clause structure

| Topic | Proposed location | Relationship to 0.2 |
|---|---|---|
| Derived Data Materials, Data Processor, Data Distributor | New Section 1 definitions | Adopted in 0.3; expands Sections 1.4, 1.6 and 1.10 |
| Cleaning, indexing, RAG, data services and indirect distribution | Sections 2.7–2.8 | Adopted in 0.3; extends model-processing rules to data products and intermediaries |
| Data lineage, source manifests and processing records | Sections 3.3, 3.5 and 3.8 | Adopted in 0.3 through disclosure, source lists, record retention, withdrawal/deletion and cessation |
| Downstream transfer for data products | Sections 5.1–5.2 | Adopted in 0.3; covers datasets, indexes, retrieval materials and API services |
| Buyer training rights, commercial licenses and resale boundaries | Sections 3.1 and 5.2 | Adopted in 0.3; clarifies that ownership of a copy does not grant training or sublicensing rights |
| Personal data, third-party data and impossibility | Sections 3.2, 3.4, 3.8 and 4.2 | Adopted in 0.3 for cessation, deletion, isolation, lawful substitutes and commercial licensing; separate data-processing agreements remain necessary |
| Affiliates, outsourcing, cloud, data vendors and reorganization | Sections 1.3, 3.1 and 3.7 | Entity attribution, anti-circumvention and transfer restrictions are adopted; detailed entity lists, indemnities, audits and reorganization contracts remain for commercial agreements |
| Evidence preservation, limited audit and compliance statements | Section 3.5 only for reasonable record summaries | **Audit, evidence preservation, third-party verification or remote-scanning mechanics are not in 0.3**; where needed, use commercial contracts subject to privacy, data-security and proportionality limits |
| Remedies, liquidated damages and interim measures | Section 6 retains general remedies and termination | **No unified liquidated damages, damages formula, injunctive or preservation clause is added**; statutory remedies apply under applicable law, while commercial fees and compensation are separately negotiated |
| Governing law, jurisdiction, arbitration and service | Section 8.3 remains open | **0.3 chooses no governing law, forum, arbitration institution, service rule or cross-border enforcement mechanism**; adopters and commercial contracts may choose, and future license additions require legal review |
| Multi-contributor authorization and CLA evidence | Sections 2.5–2.6 retain principle-level requirements | **0.3 does not add a CLA, contributor warranty, signature process or complete evidence checklist**; rights-chain verification remains a project-level adoption process or separate CLA/document |

Numbering is provisional and should be adjusted after the table of contents and cross-references are updated.

---

## 5. Decisions for maintainers

1. **May data intermediaries sell cleaned datasets under Path B?**  
   If yes, define reproduction, source disclosure, downstream transfer, buyer-training authorization and trade-secret protection. If no, require commercial licensing or cessation.

2. **Should synthetic data be a separate category?**  
   Do not treat all synthetic data as a Training Result. Assess whether it copies, extracts, simulates or contains protected expression, source information or reproducible materials.

3. **Should unified liquidated damages or a calculation formula be set?**  
   The 0.3 decision is **not to set them**. The open-source license retains statutory remedies, automatic termination, cessation duties and necessary records; license-fee multiples, training-volume charges, API revenue shares, continuing-infringement fees or liquidated damages belong in separate commercial contracts based on deal size and parties.

4. **Court or arbitration?**  
   Version 0.3 **does not choose for all adopters**, and Section 8.3 leaves governing law and dispute resolution open. Courts, arbitration institutions, governing law, service, interim measures and cross-border enforcement may be agreed separately by adopters or in commercial contracts; any future license clause requires jurisdictional, standard-term and cross-border-enforcement review.

5. **Should machine-readable source and training restrictions be required?**  
   Yes, but allow community standards, JSON-LD, SPDX, custom manifests, model cards, data cards or other formats rather than locking into one tool.

6. **Should independent facts and statutory exceptions remain explicit?**  
   Yes. Without this boundary, AICPL may be criticized for attempting to monopolize facts, ideas and general model capabilities, weakening its legitimacy and enforceability.

---

## 6. What not to put directly into 0.3

- Do not define every cleaned dataset, statistical fact, general parameter or model output as a derivative work.
- Do not require publication of raw personal data, trade secrets, confidentially restricted data or unavailable third-party base weights.
- Do not create unlimited audit, remote-scanning or raw-data-delivery rights.
- Do not write burden-of-proof shifts, unified liquidated damages, damages formulas, jurisdiction or arbitration, service of process, evidence preservation or behavioral preservation into uniform open-source obligations; leave them to applicable law, separate commercial contracts or a legally reviewed future version.
- Do not make every minor disclosure defect immediately and permanently non-curable; the non-intentional 30-day cure mechanism in Section 6.2 remains useful.
- Do not claim that a standalone "training right" has been expressly recognized in every jurisdiction. The safer formulation is that the licensor has not granted copying, extraction, storage, indexing or service rights needed for training, and may allocate them through license scope, access terms and contracts.
- Do not describe AICPL as litigation-validated in the United States, Europe, China or any other jurisdiction.

---

## 7. Recommended next steps

1. Maintainers choose the six commercial and legal decisions above.
2. Have counsel review copyright, database rights, personal-information protection, data security, cross-border transfer, contract-format rules and dispute resolution.
3. Synchronize the Chinese and English license texts, README, analysis documents, open questions and example manifests.
4. If a formal 0.3 draft is released, preserve 0.2 and do not overwrite published versions; new versions and old versions remain valid.
5. Prepare separate commercial contract templates for data intermediaries, API vendors, enterprise training customers and open-source contributors, rather than expecting every party to use one open-source license.
