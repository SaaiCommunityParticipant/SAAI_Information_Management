# SAAI Architecture Manifest

**Semantic and AI-enabled Information Architecture**

- **Version:** 0.2, Draft
- **Date:** 10 December 2026
- **Track:** A, Build
- **Status:** Proposed

## 1. Purpose

SAAI provides a shared semantic foundation for describing, understanding and reasoning about organizations, their structures, activities, information and operational environments. Its purpose is not to establish one universal interpretation of organizational reality, but to make different interpretations explicit, contextualized and traceable. Organizations describe their activities and resources through many different systems, models and vocabularies. These descriptions often overlap without sharing the same definitions, structures or assumptions. SAAI addresses this challenge by establishing relationships between:

- The structures used to describe organizational reality
- The concepts through which those structures acquire meaning
- The information representations through which organizational knowledge is recorded
- The operational data through which actual organizational circumstances can be described and examined

SAAI aims to preserve the relationships necessary to recover, compare and apply meaning across organizational contexts.

## 2. Architectural principles

### P01. Separation of concerns

Structural, conceptual, informational and operational descriptions represent different architectural concerns. They must remain distinguishable, even when connected through explicit semantic relationships. A structural class is not identical to the concept explaining its meaning. An information representation is not identical to the thing it represents.

### P02. Explicit semantic relationships

Relationships between architectural elements must be explicitly defined. SAAI uses properties such as `hasConcept` and `representedBy` to connect different modeling concerns without collapsing them into a single undifferentiated model.

### P03. Reuse before specialization

Common structures should be defined once and reused across domains where their semantics remain applicable. Domain-specific requirements should extend the foundation rather than unnecessarily duplicate foundational definitions.

### P04. Contextual meaning

The meaning of organizational concepts may vary between contexts. SAAI accommodates this variation through explicit conceptual definitions and relationships rather than assuming that identical terminology necessarily expresses identical meaning.

### P05. Evidence and traceability

Architectural descriptions, decisions and operational assertions should be traceable to their supporting sources. The architecture must distinguish between documented facts, interpretations, hypotheses and recommendations.

### P06. Incremental development

SAAI develops through concrete competency questions and operational use cases. New classes, properties, restrictions and modeling layers should be introduced when their necessity can be demonstrated.

### P07. Separation of knowledge authority and interaction

Authoritative semantic models and architectural decisions must remain independent of the technologies used to explore and interpret them. AI-based interfaces may support reasoning, explanation and navigation, but generated interpretations do not automatically become authoritative knowledge.

## 3. Architectural structure

SAAI organizes its semantic architecture into five principal modeling areas, complemented by an AI architecture that uses and acts upon the shared knowledge foundation. The AI architecture is a distinct architectural concern, not an additional TBox layer.

### 3.1 Foundation

The foundation contains reusable structural ontologies.

| Ontology | Responsibility |
| --- | --- |
| FND_Core | Fundamental structural categories and relationships |
| FND_Governance | Governance roles, responsibilities, mandates and related structures |
| FND_Process | Processes and their structural descriptions |
| FND_Architecture | Architectural structures and relationships |
| FND_Quality | Quality-related structures and descriptions |

Foundation ontologies establish reusable structures without assuming that every organizational domain must use all available concepts. Dependencies between foundation modules must be explicit. The foundation is expressed primarily through OWL TBox definitions.

### 3.2 Vocabulary

The vocabulary contains concepts and their definitions. It supports shared understanding of the meaning assigned to structural elements. The annotation property `hasConcept` connects modeled elements to their corresponding vocabulary concepts. This connection does not establish identity between the structural element and the concept. Vocabulary concepts may have preferred labels, alternative labels, definitions and semantic relationships. The vocabulary provides a conceptual reference for both human interpretation and machine-assisted reasoning.

### 3.3 Information

The information ontology describes structures associated with information representations. SAAI distinguishes between organizational things and information representing those things. The annotation property `representedBy` supports traceability between modeled elements and their information representations. This separation allows multiple representations to exist without requiring them to be treated as identical to the things they describe. The information ontology belongs to the TBox layer.

### 3.4 Domains

Domain ontologies describe structures relevant to particular organizational contexts. Examples include:

- Identity and Access Management (IAM)
- Application Lifecycle Management (ALM)
- HR Management (HRM)
- Facilities and physical environments

Domain ontologies reuse and specialize foundation structures. They may introduce domain-specific classes, properties and restrictions where required by competency questions. Domain ontologies belong to the TBox layer.

### 3.5 Instances

Instance descriptions represent particular individuals and their relationships. They form the ABox component of SAAI knowledge graphs. Instances may originate from two sources:

**Directly maintained instances**

Individuals are created and maintained directly as RDF descriptions.

**Operationally derived instances**

Individuals and relationships are generated from operational data through explicit mappings.

Both approaches contribute to knowledge graphs using the same underlying semantic structures.

### 3.6 AI architecture

The AI architecture is part of the complete SAAI architecture. It describes how AI systems and agents can use semantic models, organizational knowledge and operational evidence to support interpretation, decisions and authorized action.

It is not a replacement for the foundation, vocabulary, information, domain or instance models. It provides a controlled **interaction and reasoning architecture** that draws on those resources while preserving their authority, provenance and access restrictions.

SAAI distinguishes three complementary AI-related capabilities:

1. **Correlation and generation:** Language models can recognize patterns and generate plausible relationships and responses. These outputs are hypotheses or interpretations unless grounded and verified.
2. **Contextual interpretation and organizational memory:** Retrieval, knowledge graphs, semantic models, records and contextual instructions provide evidence and meaning against which generated interpretations can be assessed.
3. **Organizational intelligence and action:** Agents can assist decisions and carry out permitted operations within defined roles, responsibilities, policies and human accountability.

These capabilities are an architectural interpretation of the distinction between correlation, organizational memory and organizational intelligence. They do not imply that an LLM alone constitutes organizational intelligence.

#### 3.6.1 Reusable agent structure

An AI agent or assistant should be described through separable concerns:

| Component | Question answered | Intended contents |
| --- | --- | --- |
| `Models/` | What can the agent reason with? | Authoritative ontologies, reference models, vocabulary, graph views and their documented semantics; read-only by default |
| `Who-are-you/` | What is the agent for? | Functional role, purpose, scope, target audiences and supported questions |
| `Who-am-I/` | Whose perspective or working context is relevant? | Explicit persona or contextual preferences; never an assertion that the agent is the person |
| `Guardrails/` | What may the agent access and do? | Access boundaries, confidentiality, permitted actions, approval requirements and escalation rules |
| `How-you-work/` | How should the agent reason and respond? | Evidence hierarchy, working method, uncertainty handling, stop rules and quality criteria |
| `Memory/` | What should be retained across interactions? | Curated, scoped, versioned memory records with provenance and retention rules |
| `Common-knowledge/` | Which organizational context applies? | Shared strategies, policies, catalogues and reference material, scoped to the deployment |
| `Calibration/` | How is drift detected? | Test prompts, expected behavior, evaluation cases and periodic review results |

The first five components form the core agent configuration. Memory, common knowledge and calibration support continuity, organizational context and assurance. Their existence as separate folders is an implementation pattern, not a requirement to create corresponding OWL classes.

#### 3.6.2 Knowledge access and grounding

AI access may combine:

- Retrieval from documents and records (RAG), with source identification and access control.
- Queries against RDF knowledge graphs (for example SPARQL) to obtain explicit entities, relationships and evidence.
- Vocabulary and ontology references to interpret terms and constrain the meaning of responses.
- Tools, skills and operational APIs to perform defined tasks, subject to authorization.

Retrieval results, logical inferences, model-generated hypotheses and authorized actions must remain distinguishable. A retrieved statement does not become true merely because it was retrieved; an inferred statement must be traceable to its premises and rules.

#### 3.6.3 Agency, governance and execution

An AI agent may be modeled as an actor in an appropriate domain ontology when a competency question requires it. Its functional role, technical identity, assigned permissions, tool capabilities and the human or organizational responsibility for its operation are distinct concerns.

Agents must not infer authority to act from their ability to generate a recommendation. Execution requires an applicable authorization context and, where appropriate, explicit human approval. Actions should produce auditable records of requests, decisions, tool invocations and outcomes.

The architecture should distinguish:

- **Advice:** generating an explanation or recommendation.
- **Decision support:** presenting evidence and alternatives to an accountable decision-maker.
- **Delegated execution:** carrying out an authorized action within specified constraints.

#### 3.6.4 Quality, assurance and lifecycle

AI-supported use cases should be evaluated for grounding accuracy, semantic consistency, completeness, access compliance, operational usefulness and unintended actions. Evaluation cases should connect to competency questions and relevant SHACL/SPARQL checks where appropriate.

Changes to models, prompts, skills, retrieval sources or permissions may affect agent behavior. They should therefore be versioned, tested and reviewed independently of the authoritative ontology definitions.

## 4. Operational data integration

SAAI distinguishes operational data sources from the RDF assertions derived from them. Operational datasets and their distributions may be described using DCAT. Mappings between operational data structures and RDF may be expressed using R2RML or other appropriate transformation technologies. This enables SAAI to connect operational information with semantic structures while preserving the distinction between:

1. The operational source
2. The dataset and its distributions
3. The transformation or mapping
4. The resulting RDF assertions
5. The provenance of those assertions

Operational systems remain authoritative for the data they own unless responsibility is explicitly assigned elsewhere. Knowledge graphs provide integrated semantic descriptions without necessarily replacing the operational systems supplying their information.

## 5. Validation and quality

SAAI distinguishes logical semantics from operational validation. OWL provides formal definitions and supports logical inference. SHACL provides constraints for validating RDF data against specified expectations. Competency questions establish what a model must be capable of describing or answering. Validation should therefore address three complementary concerns:

**Logical consistency**

Are the ontology definitions logically compatible?

**Structural conformity**

Do instance descriptions satisfy the applicable constraints?

**Operational usefulness**

Can the knowledge graph answer the competency questions motivating its development?

Validation results should be documented and traceable to the relevant model versions and data sources.

## 6. Architectural knowledge and decisions

SAAI maintains documentation explaining not only the resulting models but also the reasoning behind them. Architectural decision records should capture:

- The problem or competency question
- The relevant architectural context
- The decision
- The alternatives considered
- The rationale
- The implications
- The consequences
- The decision status
- References to relevant model artifacts

Decisions may be proposed, deferred, accepted or superseded. Deferred decisions should remain visible so that later modeling work can distinguish intentional omissions from missing analysis.

## 7. Knowledge environment

SAAI supports a shared knowledge environment through which architects, domain experts and other stakeholders can explore its semantic structures. The environment should provide access to:

- Ontology definitions and relationships
- Vocabulary concepts and explanations
- Architectural decisions, their rationale and implications
- Competency questions
- Instance descriptions and operational evidence
- Validation results
- Relevant source artifacts

The knowledge environment may use AI-based interfaces to support navigation, explanation and reasoning. However, answers must remain grounded in identifiable sources, and the authority of those sources must be preserved. The knowledge environment is an interface to SAAI knowledge, not an independent source of semantic authority.

### 7.1 Shared AI-enabled knowledge interaction

The shared SAAI knowledge environment should expose the same authoritative sources to different audiences through appropriate interfaces. A domain expert may need a vocabulary definition; an architect may need the relevant decision rationale; an ontology engineer may need the exact triples and validation constraints.

An AI interface should disclose which source and version supports an answer, distinguish formal assertions from explanatory synthesis, and indicate when no sufficient evidence is available. Shared notebooks and assistants are interfaces and curated working contexts, not substitutes for ontology repositories or source-system records.

## 8. Development approach

SAAI develops through two complementary tracks.

### Track A: Build

Track A establishes operationally useful semantic structures and knowledge graphs. Development proceeds incrementally through:

1. Identifying competency questions
2. Reusing or extending the relevant ontologies
3. Establishing necessary governance responsibilities
4. Describing relevant information representations
5. Connecting instance data
6. Validating the resulting knowledge graph
7. Demonstrating operational value

The initial implementation focuses on ALM-related, Identity & Access and HR-related competency questions, beginning with foundation structures and progressing toward governance and the domains.

### Track B: Theory and hypotheses

Track B investigates the theoretical implications of the architecture. It examines how semantic representations, organizational memory, shared meaning and AI-supported reasoning relate to one another. Insights from Track A may provide evidence relevant to Track B. Theoretical hypotheses do not become architectural requirements merely because they appear promising. Likewise, successful technical implementation does not by itself establish the validity of broader theoretical claims.

## 9. Evolution and governance

SAAI is intended to evolve as new domains, competency questions and operational requirements emerge. Changes should preserve the distinction between foundational structures and domain-specific extensions. The architecture should favor explicit dependencies, stable identifiers, documented decisions and traceable changes. AI configurations, skills, source references, access rules and evaluation results should be versioned and governed alongside, but separately from, the semantic models. Model evolution must consider the consequences for existing ontologies, instance descriptions, mappings and validation rules. The objective is not to prevent change, but to make change understandable and manageable.

## 10. Architectural commitment

SAAI establishes a common semantic foundation through which organizational structures, concepts, information representations and operational descriptions can be connected. It does not require all organizational knowledge to be centralized, nor does it require every domain to adopt identical terminology. Instead, it provides the means to make differences explicit and relationships traceable.

**The fundamental architectural commitment of SAAI is to preserve the structures and relationships through which organizational meaning can be established, recovered and applied.**

## Appendix A. AI architecture implementation pattern (illustrative)

```text
AI/
  Models/                 # References to authoritative semantic models
  Who-are-you/            # Role.md, Target-personas.md
  Who-am-I/               # My-Persona.md (only where appropriate)
  Guardrails/             # Access.md, Domain-scope.md
  How-you-work/           # Principles.md, Reasoning-style.md, Stop-rules.md
  Memory/                 # Curated MEM-*.md or MEM-*.json records
  Common-knowledge/       # Shared organizational context
  Calibration/            # QA cases and expected behaviors
  Sources/                # Source registry, versions, provenance
  Skills-and-tools/       # Approved tool and action specifications
```

This is a proposed packaging convention for agent configurations. The semantic models remain in their authoritative repositories. The folders should contain references or approved read-only exports rather than uncontrolled copies.

