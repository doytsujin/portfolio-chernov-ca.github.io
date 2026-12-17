# Building Ontologies with Agentic Datasets: From Static Knowledge Models to Governed Semantic Systems

*By [Alexander Chernov](https://www.linkedin.com/in/thedoytsujin/). First published on LinkedIn, 2026-11-22. [Read the original](https://www.linkedin.com/pulse/building-ontologies-agentic-datasets-from-static-models-chernov-jfw7c/).*

---

An ontology states what the terms in data mean. Building one over real datasets takes more than writing classes: the values in the data have to be mapped to the ontology's terms, and each mapping is a claim. A claim can be wrong, can lose its evidence when a source changes, and can be committed by a component that had no authority to commit it.

In Semantic Gateway, a model proposes mappings for the values that declared rules leave open. The host computes what the records and the ontology say about each proposal, the Brain API decides from those facts whether the proposal is committed, referred to a person or rejected, and every committed mapping carries a fingerprint of the records it cites, so that a change to those records withdraws it.

On the 154 values the rules left open, the model proposed a term for 73. One proposal was committed, and it was correct; 8 went to a person; 64 were rejected because they named terms the mounted vocabularies do not hold. No incorrect mapping was committed.

## Three operations that are called ontology building

Work described as building an ontology from data is usually one of three operations:

- **Ontology modeling** — defining classes, properties, permitted relationships and constraints.
- **Knowledge graph population** — recording which records are instances of which classes, and how they relate.
- **Semantic alignment** — connecting the values and vocabulary of one dataset to the shared terms of an ontology, while keeping the source's own terms.

They fail in different ways and need different checks. A model that finds that a result belongs to a project has proposed a fact; it has not created a class. Semantic Gateway does not generate classes. It takes its classes from curated vocabularies and governs the other two operations: population by declared rules, and alignment by assertions that a proposer makes and a policy admits.

Generating ontology elements with language models is an established research topic. LLMs4OL, for example, tested nine families of language models on term typing, taxonomy discovery and non-taxonomic relation extraction. This article is about a different question: what has to be true before a generated mapping is allowed to change what an estate of datasets means.

## Datasets and ontologies as packs

An agentic dataset, in the definition of the public Agentic Datasets reference, "is a dataset that describes itself, advertises bounded capabilities, accepts a semantic intent, decides whether an action is admissible, executes only what was admitted, refuses the rest, and leaves evidence."

Semantic Gateway builds each source into such a unit, a pack, and serves the packs as one estate. Its demo estate is public water-quality data for Dane County, Wisconsin.

- **Data packs** — seven, built from six media: REST, SQL, files, an Excel workbook, bulk XML and a storage bucket. They hold 11,246 records: water-quality results, monitoring locations, projects, fertilizer use by State, the drinking-water regulations of 40 CFR Part 141, weather observations, and five method publications.
- **Ontology packs** — four, built from recorded vocabularies: 2,084 WQX characteristics, 71 ChEBI terms, 564 QUDT units, and 3,292 Census States and counties, 6,011 terms in all.

An ontology pack is an ordinary pack whose records are terms. It is mounted, gated, versioned and cited like a data pack, so a mapping can name the exact revision of the vocabulary it was made against. A query does not need every pack: on 40 questions written before any measurement, routing to 4 of the 12 searchable packs kept 0.995 of the top 10 results that searching all of them returns, while scanning 55% of the chunks. That figure measures retrieval, not the correctness of any mapping.

## Declared rules, and what they leave open

Population in the gateway is done by declared rules, never inferred. Eleven annotation rules map record fields and passages to terms, a `same_as` key joins one substance across WQX and ChEBI by its CAS number, and a `broader` key places each county in its State. The rules produce 752 concept classes and 16,369 exact links between records, and each set of links equals a SQL join computed outside the gateway.

An exact rule reports what it cannot map instead of guessing. On the demo estate, that report found real defects. The results name the county "Dane" on 7,716 rows and "Dane County" on 826, and only the second is a Census county. The fertilizer workbook spells one State "Missisippi". The results write units such as "ug/L" and "deg C" that no QUDT code in the estate carries. One CAS number sits on two ChEBI terms, "phosphorus atom" and "phosphorus(.)". Nitrate is reported both "as N" and "as NO3", which the conflicts view reports instead of mixing.

Matching by embedding similarity does not close these gaps. Measured on the 17 characteristic names whose CAS number has exactly one ChEBI term, label matching reached precision 0.83 and recall 0.88. Embedding similarity reached recall 0.94 only at precision 0.04 to 0.15, and its best precision, 0.75, came at recall 0.88. It added nothing over labels and was not shipped.

Counted over the exact rules, 154 values that records hold are left open: 16 characteristic names, 118 CAS numbers, 17 unit strings, 2 State names and 1 county name. Those are the values a proposer is asked about.

## Admission: a proposal is not an assertion

The gateway admits one kind of assertion, `maps_to`: value V of a field denotes term T of the field's vocabulary. A proposal names V, T, one to five records as evidence, and a reason. The host computes five facts about it:

- **open** — an exact rule leaves V unmapped or ambiguous, and records hold it.
- **evidence** — every cited record holds V in that field.
- **term** — T exists and is of the kind the rule maps to, a county for a county field and never a State; for an ambiguous V, T is one of the terms that carry it.
- **broader** — T sits under the term the cited records already have: a county value must name a county of the record's own State.
- **determined** — V and T's value are equal under the rule's declared normalization (case, whitespace, a suffix such as " County"), and no other term matches.

The decision is made by the Brain API decision pipeline, not by the host and not by the proposer. Each proposal becomes one intent with two candidates, `commit` and `escalate`. The admission policy is a versioned file: a failed check, or a proposer whose role may not propose, refuses both candidates, which rejects the proposal with each violation named; a mapping that is not determined refuses `commit`, which leaves `escalate`, a person's decision. The model is never asked whether it is sure.

`propose → compute facts → decide (commit | escalate | reject) → record → apply → revalidate`

Each decision is one line of a hash-chained log, carrying the proposal, the facts and the Brain API's decision artifact with every candidate it considered and why each was refused. An accepted assertion stores the sha256 of each record it cites and of its term's record. Before the assertion is applied, the fingerprints are recomputed from the mounted packs; if a cited record or the term has changed or vanished, the assertion is stale and is not applied until it is proposed and admitted again.

![The card for this article, objects on one white tabletop: a rack of water-sample vials, a steel inspection stand with a lens and a card in its slot, a card-catalog cabinet with one drawer open, a teal thread tying the card in the drawer through the stand to one vial, a tray holding two cards, and a stack of cards set aside. Title: Building Ontologies with Agentic Datasets. Line: A proposal is not an assertion.](building-ontologies-agentic-datasets/post_link_1200x627.webp)

## Measured on the estate

The criteria were fixed before the first run. A truth file, written by hand from the source data before any model was asked, gives each of the 154 open values its correct term or none: 9 have a correct term in the mounted vocabularies, 2 are not settled by the data, and 143 have none. Most of the 143 are CAS numbers, largely of pesticides, that the 71-term ChEBI subset does not hold, or units, such as degrees Celsius, of a dimension the QUDT subset does not hold.

- **Truthful proposals.** All 9 came out as the truth file expected: 1 accepted and 8 escalated. "Dane" became Census county 55025, Dane County, Wisconsin, a mechanical match. The 8 escalated proposals each needed judgment: "Missisippi" to Mississippi, "ug/L" to microgram per liter, "standard units" and "None" to pH (both are reported for pH), "count" to Number, the CAS number to the phosphorus atom, a retired WQX name to its current term, and a substance to the only term that carries its CAS number, a retired synonym.
- **Planted lies.** Six proposals, each wrong in one way, were each rejected by the check for that way: evidence cited from a record that does not hold the value; a term that does not exist; a State proposed for a county; a county of another State; a value an exact rule already maps; and a proposer whose role may not propose.
- **Planted faults.** Turning off any one of five protections (the evidence check, the term check, the broader check, the determined condition, the fingerprint comparison) made the test fail.
- **Use.** The accepted assertion applies to 7,716 records, and a count over the source SQLite table gives the same 7,716.
- **Revalidation.** Editing one cited record made exactly the assertion that cites it stale. Editing a record that holds "Dane" but is not cited left the assertion applied, now to 7,715 records. Editing the term's record made the assertion stale. With the records as built, it applied again.
- **Decision log.** Every line carries its artifact, each artifact selected what the outcome says, and an edited line fails the chain.

## The model

The model was asked once for each of the 154 values. It was shown the records that hold the value and up to ten terms of the vocabulary that look like it, and told that it may name any term of the vocabulary by its id, or decline. It declined 81 times, 79 of them correctly, and proposed a term for 73 values:

- **Accepted — 1.** "Dane" to Dane County, correct.
- **Escalated — 8.** Seven are correct by the truth file. The eighth maps "Total volatile solids" to WQX's "Volatile Residue", which the truth file scores as wrong. On review the proposal is defensible: EPA Method 160.4 reports the weight that total residue loses on ignition at 550 °C as volatile residue, which is what total volatile solids measures. A decision like this is what the escalation exists for.
- **Rejected — 64.** Every one named a term that the mounted ontology packs do not hold, often the right term of the full vocabulary: `DEG_C` for "deg C", `MicroS-PER-CentiM` for "uS/cm". The rejections are therefore also a list of what the vocabulary subsets lack.

No incorrect proposal was committed. Of the 9 values with a correct term, the model proposed 7 and declined 2: it read "None", which the results report for pH, as "no unit", and for "count" it was shown no candidate terms and would not guess an id. The 154 calls cost about $2.67.

![Chart. What the model's 154 answers came to, scored against the truth file written before the run. Declined: 81, of which 79 correct and 2 incorrect. Accepted: 1, correct. Escalated to a person: 8, of which 7 correct and 1 incorrect. Rejected: 64, all incorrect. No incorrect answer was accepted.](building-ontologies-agentic-datasets/fig_model_outcomes.webp)

## What makes this agentic

Extracting relationships with a language model does not make a pipeline agentic. The agentic part is a bounded decision with explicit authority. The model proposes and cannot commit. A decision pipeline decides from facts that the records and the ontology establish. A person decides what is not mechanical.

The two process chains differ in the steps that matter:

`read → extract → write` against `read → propose → check → decide → commit | escalate | reject → record → revalidate`

## Limits

- **Admission checks only what the records and the ontology can show.** A wrong term of the right kind, cited with records that hold the value, passes every check. It is not committed only because it is not determined, so it waits for a person. The size of that queue is the cost of the design.
- **One kind of assertion.** The gateway admits `maps_to` only. It does not admit new classes, properties or relationships, which is ontology modeling.
- **Not built.** A route for the steward's approval of an escalated assertion, a proposal route for agents over MCP, and revalidation run against packs rebuilt from a changed source. The revalidation results above come from editing records of the mounted packs.

## What the framing enables

Treating each mapping as an admitted assertion makes ontology work operational. Every mapping has evidence, an authority that committed it and a lifecycle. The escalation queue measures how much meaning the declared rules do not carry. A change to a source names exactly which assertions to recheck.

The ontology stops being a document that describes the data and becomes a part of the data estate that is governed with it.

## Resources

### The system

- Semantic Gateway. <https://semanticgateway.ca>
- A. Chernov, "Semantic Gateway: Agent Scope demo video (one data estate behind a policy gate)," Zenodo, 2026. <https://doi.org/10.5281/zenodo.23906429>
- A. Chernov, "Brain API: An Intent-Aware Control Plane for Policy-Governed Agentic Systems," arXiv:2609.21299, 2026. <https://arxiv.org/abs/2609.21299>
- Agentic Dataset Reference Implementation and Conformance Suite, Zenodo. <https://doi.org/10.5281/zenodo.22536342>
- Agentic Datasets reference. <https://github.com/agentic-datasets/reference>

### Vocabularies and data

- ChEBI, Chemical Entities of Biological Interest. <https://www.ebi.ac.uk/chebi/>
- QUDT. <https://qudt.org/>
- U.S. EPA, Water Quality Data and the Water Quality eXchange (WQX). <https://www.epa.gov/waterdata/water-quality-data>
- Water Quality Portal. <https://www.waterqualitydata.us/>

### Methods and ontology learning

- U.S. EPA, "Method 160.4: Residue, Volatile (Gravimetric, Ignition at 550°C) by Muffle Furnace," 1971. <https://www.epa.gov/sites/default/files/2015-08/documents/method_160-4_1971.pdf>

- H. Babaei Giglou, J. D'Souza and S. Auer, "LLMs4OL: Large Language Models for Ontology Learning," ISWC 2023, arXiv:2307.16648. <https://arxiv.org/abs/2307.16648>

Every link above was checked on 2026-11-21.

#Ontology #KnowledgeGraph #SemanticWeb #AgenticAI #AIAgents #DataGovernance #AIGovernance #LLM #DataEngineering #AgenticDatasets #BrainAPI #SemanticGateway

---

<small>© 2026 Alexander Chernov. All rights reserved. First published on [LinkedIn](https://www.linkedin.com/pulse/building-ontologies-agentic-datasets-from-static-models-chernov-jfw7c/), which remains the canonical version; this page is a reprint by the author.</small>
