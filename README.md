# CrossingKey Open Specifications

**Public conventions and interoperability-oriented technical specifications from CrossingKey Intelligence.**

This repository is the standards layer of the CrossingKey public surface. It publishes interfaces, terminology, behavioral contracts, and governance patterns where openness improves review, portability, or interoperability.

It does **not** imply that every specification is deployed in production.

## Governing principle

> **Capability does not imply authority.**

Specifications involving tools, agents, external actions, money movement, data access, publication, or irreversible operations should distinguish technical capability from granted authority.

## Execution evidence model

Specifications for consequential execution should make enough state explicit to answer:

1. What operation was requested?
2. What authority permitted it?
3. What relevant state existed before execution?
4. What side effect was attempted?
5. What external acknowledgement or settlement evidence exists?
6. What relevant state exists afterward?
7. Was the intended postcondition verified?
8. Is repeating the operation safe?
9. If the outcome is ambiguous, what stops or reconciliation rules apply?

This model is informed by CrossingKey's public [HAAR research](https://github.com/crossingkey-holdings/crossingkey-public-research/blob/main/research/HAAR.md). It is a specification pattern, not a claim that every CrossingKey system implements HAAR.

## Specification discipline

Every normative specification should state:

- status and version;
- scope and non-goals;
- normative requirements;
- security or authority boundaries where relevant;
- idempotency/retry expectations when side effects exist;
- compatibility expectations;
- verification or evidence expectations;
- examples that are clearly identified as informative;
- change history.

## Versioning

Specifications use **MAJOR.MINOR**.

- **MAJOR** changes a normative requirement incompatibly.
- **MINOR** adds a backward-compatible requirement, clarification, or extension.

Normative language uses **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** deliberately.

## Production reference

CrossingKey MCP provides a separately versioned public implementation surface for governed machine commerce:

https://github.com/crossingkey-holdings/crossingkey-mcp

Its source/release state remains authoritative for what that runtime actually exposes.

## Publication boundary

Open specifications may describe intended interfaces, data shapes, terminology, or exchange conventions. They do not expose credentials, production secrets, customer data, private source, or exploit-enabling operational detail.

## Start here

- [docs/SPECIFICATION_STANDARD.md](docs/SPECIFICATION_STANDARD.md)
- [docs/AUTHORITY_BOUNDARY.md](docs/AUTHORITY_BOUNDARY.md)

## Related public surfaces

- Professional evidence: https://github.com/crossingkey-holdings/experience
- Developer documentation: https://github.com/crossingkey-holdings/crossingkey-developer-documentation
- Public research: https://github.com/crossingkey-holdings/crossingkey-public-research
- Company: https://crossingkeyintelligence.com

## Contact

Technical, implementation, or standards inquiries: **founder@crossingkeyintelligence.com**

## .xkey Specification

> **Working-branch status:** Staging/working-branch draft for review. Do not treat unmerged branch changes as a completed default-branch release.

`.xkey` is a CrossingKey machine-readable capability and execution format, not a bare token, prompt convention, or decorative file extension. It connects capability manifests, machine identity, authorization boundaries, agent interoperability, and High-Agency Agentic Runtime (HAAR) enforcement. Its historical provenance must remain distinct from schemas and field layouts reconstructed later.

### Provenance and chronology

The following chronology records the dates and milestones established in the CrossingKey historical record. These dates are retained as stated; they are not inferred from the date of a later repository commit.

- **2024–2025 | Precursor foundations.** Early CrossingKey Intelligence and EdgeNode-X groundwork alongside the broader capability-security and governance lineage, including Macaroons, OpenTimestamps, and MCP v1.0. This is historical context; it does not mean the `.xkey` file format already existed.
- **December 2025 | Early concept threads.** Broader CrossingKey memory and orchestration concepts appear in historical notes.
- **January 2026 | Initial establishment.** The `.xkey` concept, capability manifest standard, and technical direction were established alongside CrossingKey Intelligence and EdgeNode-X formation. This milestone is referenced in LinkedIn-linked recovery notes and the founder's historical record.
- **April 22, 2026 | Adjacent specification.** The CrossingKey Constellation Technical Manifest is recorded in Drive.
- **May 10, 2026 | Adjacent specification.** CK-PA-2026-05-10-ALPHA is recorded in Drive.
- **June 20, 2026 | HAAR formalization.** `.xkey` is formally anchored inside High-Agency Agentic Runtime (HAAR) authorization logic.
- **October 2–5, 2026 | MCP and compendium indexing.** CrossingKey MCP v3.0.1 is recorded on GitHub on October 2. `.xkey` capability tokens and manifests are documented across the CrossingKey 19 Deliverables Compendium, the CrossingKey Human–AI Co-Evolution Archive, and registry indexing.
- **October 21, 2026 | Recovery and draft standard.** The `crossingkey-xkey-standard` Drive folders, including `SPECIFICATION.md` and `RECOVERY_EDITION.md`, and `CrossingKey_Intelligence_Complete_IP_Recovery_2026-10-21.zip` are logged as draft reconstructions while primary-source schema recovery remains outstanding.
- **December 2026 | Format and cross-reference.** `.xkey` is reiterated as a machine-readable capability and execution format and distinguished from external systems such as Anthropic's Rattle, which operates at the proof-carrying compiler layer rather than as a runtime capability-manifest format.

### Technical position

The established architectural position is that `.xkey` concerns the representation and handling of capabilities in an execution environment. It should be understood in relation to these distinct concerns:

- **Capability manifest:** machine-readable declaration of a capability and its relevant attributes.
- **Machine identity:** identification of the machine, agent, or execution principal to which a capability context applies.
- **Authorization boundary:** the rules and constraints that determine whether a declared capability may be exercised.
- **Agent interoperability:** a structured basis for communicating capability information across compatible components.
- **HAAR enforcement:** the runtime authorization context in which capability use is evaluated and constrained.

These terms describe the established conceptual and architectural framing. They do not, by themselves, assert a particular serialization, cryptographic construction, field name, token encoding, validation algorithm, or wire protocol. Those details require an authoritative specification and supporting evidence.

### Established provenance versus reconstructed schema

The January 2026 establishment and June 20, 2026 HAAR anchoring are historical milestones. The October 2026 recovery materials are explicitly draft reconstructions.

Accordingly:

1. Do not present an October reconstruction as the original January 2026 schema.
2. Do not imply that every field, encoding, validation rule, or behavior was finalized in January unless primary evidence establishes it.
3. Label reconstructed examples, field layouts, and schemas as draft or recovered material.
4. Preserve source provenance and the distinction between contemporaneous records, later indexing, and retrospective reconstruction.
5. Do not silently promote a draft reconstruction to a normative requirement.
6. Where primary-source evidence is unavailable, state that the detail remains unverified rather than filling the gap with an invented design.

### Scope and non-goals

This repository is the public specification surface. It can establish terminology, architectural boundaries, normative requirements when supported, and interoperability expectations. It is not, by itself, proof that a particular implementation is deployed, complete, secure, or conformant.

`.xkey` should not be conflated with:
- a prompt format or natural-language instruction;
- an identity credential alone;
- a proof-carrying compiler or static proof artifact;
- a generic API key or bearer token;
- a claim that possession of a manifest automatically grants authority.

**A declared capability is not permission to exercise it.** Authorization remains bounded by the applicable identity, policy, runtime context, and enforcement decision.

### Specification maturity and conformance

Until the primary-source schema and normative requirements are recovered and reviewed, this README establishes the historical and conceptual framing only. It does not define a complete wire format or claim implementation conformance.

A future normative `.xkey` specification should explicitly define, with evidence and versioning:

- document and manifest structure;
- required and optional fields, types, and canonicalization;
- identity and issuer/subject semantics;
- capability naming, scope, constraints, and delegation rules;
- authorization evaluation and denial behavior;
- integrity, authenticity, expiry, revocation, and replay considerations where applicable;
- interoperability and compatibility behavior;
- validation, error handling, and conformance tests;
- security considerations and threat model;
- provenance, version history, and migration rules.

No field names or algorithms are prescribed here in advance of that specification work.

### Relationship to the CrossingKey architecture

`.xkey` is part of the broader CrossingKey capability and execution architecture. Its relationship to HAAR is specifically recorded as formalized on **June 20, 2026**. The wider architecture includes CrossingKey Intelligence and EdgeNode-X foundations, capability-security concepts, agent orchestration, and MCP-facing interoperability.

MCP is an integration and tool-interaction surface; it should not be treated as interchangeable with the `.xkey` capability-manifest format. Likewise, HAAR is the runtime authorization and enforcement context, not merely another name for a manifest or token.

### Publication and change control

Changes to this section must preserve the chronology above unless new primary evidence warrants a clearly documented correction. Historical dates must not be shifted to match publication, recovery, or commit dates. Draft reconstructions must remain visibly marked as drafts until validated.

For normative changes, follow the repository's [Specification Standard](docs/SPECIFICATION_STANDARD.md), identify compatibility impact, and provide verification evidence. Avoid claims of production deployment or conformance unless supported by inspectable implementation and test evidence.

