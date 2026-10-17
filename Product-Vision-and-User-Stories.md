# 🎯 Product Vision & User Stories

PsyPedia is an AI-assisted educational platform designed to help psychology professionals explore psychological knowledge through a conversational interface.

## 📑 Table of Contents

- [Product Vision](#product-vision)
- [Target Users & Value Proposition](#target-users--value-proposition)
- [Knowledge Scope](#knowledge-scope)
- [User Journey](#user-journey)
- [User Stories](#user-stories)
- [MVP Scope & Prioritization](#mvp-scope--prioritization)
- [From User Stories to Development](#from-user-stories-to-development)
- [Clinical Risks & Mitigations](#clinical-risks--mitigations)

---

## 🌟 Product Vision

**PsyPedia helps psychologists explore, understand, and compare psychological concepts through accessible, conversational AI.**

Its long-term vision is to provide educational answers grounded in curated professional literature, with transparent references and clear limitations.

> [!IMPORTANT]
> PsyPedia supports professional knowledge exploration. It does not replace clinical judgment, diagnose patients, or recommend individual treatments.

Following a value-driven product approach (Cagan, 2017), development prioritizes a useful end-to-end experience before adding technical complexity.

### Current Prototype vs. Product Vision

| Current Prototype | Product Vision |
|---|---|
| Educational knowledge cards | Curated clinical literature |
| Lexical topic matching | Semantic retrieval (RAG) |
| Card-level source references | Traceable supporting passages |
| Local Ollama or mock provider | Evaluated, source-grounded AI responses |
| Basic clinical and privacy boundaries | Systematic safety and clinical evaluation |

The current implementation demonstrates the interaction model. It is **not a clinically validated knowledge system**.

---

## 👩‍⚕️ Target Users & Value Proposition

**Primary users:** Practicing psychologists and mental health professionals.

**Problem hypothesis:** Professionals may benefit from a conversational way to explore psychological concepts, compare approaches, and find relevant information without repeatedly navigating separate resources.

**Value proposition:** Faster, more intuitive educational exploration while preserving transparency and professional autonomy.

> [!NOTE]
> These are product hypotheses. Their usefulness must be validated with real users before claiming demonstrated product value.

---

## 📚 Knowledge Scope

PsyPedia initially focuses on four areas of psychological knowledge:

| Area | Focus |
|---|---|
| **CBT — Cognitive Behavioral Therapy** | Relationships between thoughts, emotions, and behavior. |
| **ACT — Acceptance and Commitment Therapy** | Psychological flexibility, acceptance, and values-guided action. |
| **DBT — Dialectical Behavior Therapy** | Acceptance and change, emotional regulation, and skills development. |
| **Precision Psychology** | Individual differences, contextual factors, and psychological research. |

CBT, ACT, and DBT are psychotherapeutic approaches. **Precision Psychology is a broader research field**, not an equivalent psychotherapy modality.

### Supported Educational Questions

- What are the main principles of each approach?
- How do CBT, ACT, and DBT differ?
- What concepts or foundations do they share?
- How does Precision Psychology relate to psychotherapy research?
- What information is available to support an explanation?

The initial prototype uses educational summaries with source metadata. It does not ingest or retrieve passages from clinical manuals.

---

## 🧭 User Journey

The product experience follows a simple sequence: **explore, understand, verify, and continue responsibly**.

```mermaid
flowchart TD
    A["Psychologist opens PsyPedia"]
    B["Understands AI and privacy limitations"]
    C{"Knows what to explore?"}
    D["Selects a suggested topic"]
    E["Asks a psychological question"]
    F["Receives an educational explanation"]
    G{"Wants to go further?"}
    H["Asks a follow-up"]
    I["Checks available references"]
    J["Understands evidence limitations"]

    A --> B --> C
    C -->|No| D --> E
    C -->|Yes| E
    E --> F --> G
    G -->|Explore further| H --> F
    G -->|Verify information| I --> J
```

This journey informs the user stories and prioritization rather than prescribing a particular technical implementation (Patton, 2014).

---

## 📖 User Stories

### US-01 — Explore and Deepen Knowledge

**As a** psychologist,  
**I want to** ask questions and explore follow-up explanations,  
**So that** I can understand psychological concepts without repeatedly providing context.

**Acceptance Criteria**

- [ ] I can submit a question and receive a relevant educational explanation.
- [ ] Follow-up questions use the available conversation context.
- [ ] PsyPedia responds in my language.
- [ ] Loading states and technical errors are communicated clearly.
- [ ] Missing information is acknowledged rather than guessed.

**User value:** A continuous, accessible learning experience.

### US-02 — Verify Information

**As a** psychologist,  
**I want to** understand what information supports an answer,  
**So that** I can assess its relevance and limitations.

**Acceptance Criteria**

- [ ] I can access the available references associated with knowledge cards.
- [ ] PsyPedia does not invent publications, statistics, or citations.
- [ ] The assistant acknowledges when the available information is insufficient.
- [ ] Demonstration summaries are not presented as clinically validated evidence.

**Future acceptance criteria**

- [ ] I can inspect supporting passages retrieved from authorized clinical documents.
- [ ] Generated claims can be evaluated against their retrieved sources.

**User value:** Transparency and informed professional judgment.

### US-03 — Use PsyPedia Responsibly

**As a** psychologist,  
**I want to** understand the assistant's capabilities and limitations,  
**So that** I can use it appropriately.

**Acceptance Criteria**

- [ ] PsyPedia is identified as an educational AI prototype.
- [ ] The interface discourages sharing identifiable patient information.
- [ ] The assistant does not make individual diagnoses or treatment decisions.
- [ ] Educational discussion is distinguished from requests involving immediate danger.
- [ ] Explicit high-risk situations receive appropriate human or emergency redirection.
- [ ] PsyPedia does not claim to perform clinical risk assessment.

**User value:** Clear expectations and reduced risk of misuse.

### US-04 — Discover Knowledge

**As a** psychologist,  
**I want to** explore available topics without knowing what to ask,  
**So that** I can discover relevant areas of knowledge.

**Acceptance Criteria**

- [ ] I can identify the available knowledge areas.
- [ ] PsyPedia suggests a starting point when I am unsure.
- [ ] I can continue exploring a suggested topic through follow-up questions.

**User value:** Easier onboarding and guided exploration.

**Priority:** UX improvement. This story builds on the conversational experience established in US-01.

---

## 🚀 MVP Scope & Prioritization

The MVP prioritizes the **smallest complete experience that delivers educational value**.

The product is developed incrementally rather than treating each technical component as an isolated feature (Patton, 2014).

### Product Increments

| Increment | User Value | Stories | Priority |
|---|---|---|---|
| **Core MVP** | Ask questions, receive explanations, and understand limitations. | US-01, US-03 | P0 |
| **Knowledge Transparency** | See available references and recognize missing information. | US-02 | P0 |
| **Guided Discovery** | Explore topics without a predefined question. | US-04 | P1 |
| **Evidence-Grounded RAG** | Inspect supporting passages from authorized documents. | US-02 | P1 |
| **Clinical Evaluation** | Assess reliability and appropriateness before broader use. | US-02, US-03 | Future |

### ✅ In Scope — Current Prototype

- Responsive conversational interface.
- Flask API with `POST /api/chat`.
- Configurable local Ollama and mock providers.
- Recent conversational context without persistent history.
- Educational knowledge cards and lexical topic matching.
- Available source metadata and information-limitation responses.
- Loading states, error handling, and basic privacy guidance.
- Prototype-level clinical boundaries and safety redirection.

### 🔜 Planned Improvements

- Authorized clinical document ingestion.
- Semantic retrieval and passage-level references.
- Retrieval relevance and answer faithfulness evaluation.
- Broader and systematically reviewed knowledge coverage.
- Expert evaluation of clinical and ethical behavior.

### ❌ Outside the MVP

- Patient-specific diagnosis or treatment selection.
- Medication recommendations.
- Clinical risk assessment or autonomous crisis intervention.
- Real patient records.
- Authentication and persistent chat history.
- Production deployment and comprehensive regulatory compliance assessment.
- Claims of clinical validation.

---

## 🛠️ From User Stories to Development

User stories describe **what value the psychologist needs**. Technical tasks describe **how PsyPedia delivers it**.

```mermaid
flowchart TD
    V["Product Vision"]

    V --> US1["US-01: Explore Knowledge"]
    V --> US2["US-02: Verify Information"]
    V --> US3["US-03: Responsible Use"]
    V --> US4["US-04: Discover Topics"]

    US1 --> T1["Vue Chat + Flask API + Ollama"]
    US2 --> T2["Knowledge Cards + References"]
    US3 --> T3["Privacy + Safety Boundaries"]
    US4 --> T4["Topic Suggestions"]

    T2 -. "Future" .-> R["Semantic RAG + Evidence Evaluation"]
```

| User Story | Main Development Work |
|---|---|
| **US-01** | Chat interface, API integration, Ollama, conversation context, loading and errors. |
| **US-02** | Knowledge cards, references, missing-information handling, future RAG. |
| **US-03** | Disclaimers, privacy controls, safety routing, and behavioral tests. |
| **US-04** | Topic discovery, suggestions, and conversational onboarding. |

Infrastructure, CI, testing, and documentation are supporting engineering tasks.

They enable delivery but are not user stories themselves.

See the GitHub Project for the implementation backlog.

---

## 🛡️ Clinical Risks & Mitigations

PsyPedia's safeguards address foreseeable risks, but they do not establish clinical safety.

| Risk | Current Mitigation | Future Improvement |
|---|---|---|
| **Hallucinations** | Constrain clinical claims to available knowledge cards; acknowledge missing information. | Retrieval evaluation, answer faithfulness testing, and expert review. |
| **Misleading References** | Display references from card metadata, not invented model citations. | Passage-level traceability and citation verification. |
| **Privacy Exposure** | Synthetic-only use, visible privacy guidance, and no application-level chat persistence. | Access controls, retention policies, and data protection assessment. |
| **Overreliance** | Identify PsyPedia as educational AI and preserve professional decision-making. | User research and clinical evaluation. |
| **High-Risk Requests** | Narrow phrase-based redirection toward human support. | Systematic assessment of false positives and missed risks. |

### Research-Informed Principles

Mental health AI requires clear professional boundaries and human oversight (Luxton, 2016). Ethical evaluation should go beyond simple refusal rates (Shen et al., 2026), while conversational systems require transparency about their limitations (Viduani et al., 2023).

Privacy by design and data minimization inform the prototype's approach to information handling (Taal, 2021; Regulation (EU) 2016/679, Arts. 5 and 25).

The specific safeguards are **PsyPedia engineering decisions**, not clinically validated mechanisms.

> [!IMPORTANT]
> Local inference, educational knowledge cards, and passing synthetic tests do not guarantee factual accuracy, clinical safety, or GDPR compliance.

---

# What's Next?

Explore [🏗️ Architecture & Tech Stack](Architecture-and-Tech-Stack) to see how the product requirements are implemented.