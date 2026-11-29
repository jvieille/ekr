# Enterprise Knowledge Representation (EKR)

**Open research and practical knowledge workspace for Enterprise Knowledge Representation in industrial enterprises.**

This repository supports the practical adoption of governed knowledge representation in industry through open discussion, comparative research, worked cases, implementation experience, methods, evidence and learning resources. It builds on established principles, standards and technologies, including Data Mesh, enterprise knowledge graphs (EKG) and relevant industrial standards where appropriate.

## Canonical public definition

The canonical public anchor for EKR is:

**Jean Vieille, _Enterprise Knowledge Representation — Working Definition V0.1_ (14 August 2026).**  
DOI: https://doi.org/10.5281/zenodo.21914714

The English V0.1 archived at that DOI is the canonical text. This GitHub repository is **not** an editable replacement for the Working Definition and does not silently redefine it.

## What EKR is

EKR is a technology-independent enterprise-capability framing concerned with how purposeful representations of selected operational knowledge are created, related, governed and evolved across enterprise boundaries.

EKR is not defined by one product, platform, database, ontology, knowledge graph, Unified Namespace architecture or universal enterprise model. Existing technologies, standards, information models and semantic approaches may contribute to an EKR architecture according to the responsibilities they fulfil.

## Published research

Published research develops and challenges the EKR framing without automatically changing canonical EKR positions or conferring Guidance status.

- **Article 1 — _Beyond Data: Why Knowledge Representation Is an Enterprise Architecture Concern_** (2026). DOI: https://doi.org/10.5281/zenodo.22918368
- **Article 2 — _Distributed Knowledge Representations, Shared Foundation and Semantic Interfaces_**, Version 1.1. DOI: https://doi.org/10.5281/zenodo.24492835 (earlier Version 1.0: https://doi.org/10.5281/zenodo.24284087)
- **FCP-PILOT-01 — _Candidate Foundation Conformance Profile — Investigation V0.4_** (16 November 2026). Experimental, non-normative research note. DOI: https://doi.org/10.5281/zenodo.24284040

Article 2 and FCP-PILOT-01 introduce candidate architectural material for public review. Their publication does not itself revise the Working Definition, create a released FCP, or make their proposals Draft or Released Guidance.

## Purpose of this repository

The repository exists to make EKR development visible, challengeable and evidence-driven while keeping the status and role of every contribution explicit.

The present research direction is to start from industrial needs, reuse existing mechanisms where suitable, evaluate their combinations in practice, and share justified contributions with the relevant communities. EKR-specific specifications are not a predetermined outcome. Documentary convergence does not establish functional equivalence or successful implementation.

It provides routes to:

- ask questions, flag errors, suggest references or propose small clarifications without learning Git;
- submit structured scientific and practitioner contributions for maintainer review;
- contribute worked examples and non-canonical reader aids;
- optionally propose direct file changes through pull requests;
- compare existing approaches and document practical patterns, cases and experimental results;
- challenge and reuse the existing Draft Guidance; develop new guidance only when justified by practical needs and evidence;
- record public decisions that materially affect canonical EKR propositions.

A contribution does **not** become **Released Guidance** or **Canonical** merely by being posted, discussed, accepted for investigation or merged. A maintainer may accept a reviewed change into **Draft Guidance** through the governed pull-request workflow.

## Public status model

| Status | Meaning |
|---|---|
| **Canonical** | Published, versioned and formally designated as a canonical EKR anchor. Changes require separate canonical governance, not an ordinary pull request. |
| **Released Guidance** | Versioned EKR guidance accepted for public use at a stated maturity. It remains evolvable and is not a standard or certification scheme. |
| **Draft Guidance** | Guidance under controlled development. It may change materially and is not yet an accepted EKR recommendation. |
| **Proposal** | A structured suggestion, alternative, pattern or change request submitted for evaluation. |
| **Example** | A non-normative illustration, implementation experience or case used to test guidance. |
| **Discussion** | A conversation, question, challenge or exploration with no acquired EKR status. |

Status belongs to artefacts and decisions, not to people, popularity or contributor count. Reader aids are a document type, not an additional EKR status.

## How to participate

You do **not** need to know Git, create a branch or open a pull request to contribute to EKR.

### Open an Issue

Open a [GitHub Issue](https://github.com/jvieille/ekr/issues/new) for any useful contribution, including:

- a question;
- an error or ambiguity;
- a suggested reference;
- an analysis or comparison;
- a counterexample or challenge;
- implementation experience;
- a clarification or proposed development;
- a reader aid or documentation improvement.

Write the contribution in your own words and add links, sources or context when useful. **You do not need to classify it.** The maintainer will handle labels, routing, release targeting, canonical-impact screening and any repository-integration work.

### Direct edit — optional technical path

If you are comfortable with GitHub and want to edit repository files directly, you may open a pull request. This is optional and carries no greater scientific authority than an Issue contribution.

GitHub Discussions remain available for broader conversations, but they are not required as part of the EKR contribution process.

For detailed contribution rules, see [CONTRIBUTING.md](CONTRIBUTING.md). Repository decision rights remain defined in [GOVERNANCE.md](GOVERNANCE.md) and the public [Canonicality Policy](governance/CANONICAL-POLICY.md).

## Current development path

The Working Definition V0.1 is published and remains canonical. An initial [EKR Architectural Guidance Working Draft V0.1](guidance/ARCHITECTURAL-GUIDANCE.md) is live in the repository with **Draft Guidance** status and is open to challenge and improvement.

Article 2 and FCP-PILOT-01 provide candidate research material for comparison and practical evaluation. Development of a distinct EKR framework is no longer the active research priority; the existing Guidance working draft remains available with its original Draft Guidance status, without an active release target.

The next steps are to consolidate comparative findings, extend the [reference landscape](references/landscape/README.md), develop [industrial cases](examples/README.md), and evaluate existing mechanisms through bounded experiments. Results, limitations, methods and learning resources will be added progressively as reviewed material becomes available.

The near-term sequence is described in [ROADMAP.md](ROADMAP.md).

The protected `main` branch carries the current public development state. Draft/Released/Canonical are artefact statuses rather than branch names: versioned Guidance releases are fixed by Git tags and GitHub Releases, while new draft work continues through pull requests to `main`.

## Boundaries

This repository is intentionally neutral and independent of any particular commercial offer, implementation provider or proprietary technology. It welcomes practical contributions without requiring adoption of an EKR-specific framework. It does not constitute:

- a product or commercial offer;
- a reference implementation;
- a mandatory technology stack;
- a universal ontology or enterprise model;
- a certification or conformance scheme;
- an automatic source of canonical EKR changes.

Material that has not been authorised for public release under applicable publication, protection, confidentiality, security or intellectual-property controls is outside the current scope of this repository.

## Licence

Unless otherwise stated, original documentation and text published in this repository are made available under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** licence. See [LICENSE](LICENSE) for scope and exclusions.
