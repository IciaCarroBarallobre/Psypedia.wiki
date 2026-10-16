
# 🎯 Product Vision & User Stories

## 📑 Table of Contents

- 🌟 Product Vision
- 👩‍⚕️ Target
- 🚀 MVP Scope & 📚 Clinical Knowledge Scope
- 📖 MVP User Stories
- 🗺️ Prioritization & Roadmap
- 🛡️ Clinical Risks & Mitigations

## 🌟 Product Vision

**PsyPedia** is an AI-powered conversational assistant designed to help psychologists explore established psychotherapeutic approaches through a curated collection of clinical reference manuals.

> [!NOTE]
> The psychotherapeutic approaches were chosen for delimiting the MVP. 

Powered by a local LLM through Ollama and Retrieval-Augmented Generation (RAG), PsyPedia aims to retrieve and summarize information from a small, curated collection of clinical guidelines, providing traceable source references.

>[!IMPORTANT]
> Our vision is to make clinical knowledge more accessible through an intuitive conversational experience while preserving **professional autonomy, clinical safety, and human oversight**.

Following Cagan (2017), the MVP focuses on validating user value before expanding technical capabilities.

## 👩‍⚕️ Target

- **Primary user:** Practicing psychologists.
- **Problem hypothesis:** Mental health professionals may benefit from a faster and more accessible way to explore clinical questions than a conventional searching engine consultation.
- **Value proposition:** A conversational interface that simplifies access to information while keeping clinical decisions under professional control.

>[!IMPORTANT]
> These hypotheses require validation with real users.


## 🚀 MVP Scope & 📚 Clinical Knowledge Scope

**Goal:** Deliver a functional end-to-end prototype that enables psychologists to explore established psychotherapeutic approaches through a conversational interface, using a local LLM and a small, curated clinical knowledge base.

### 📚 Clinical Knowledge Scope

The MVP focuses on psychotherapeutic approaches like CBT (Cognitive Behavioral Therapy), ACT (Acceptance and Commitment Therapy), DBT (Dialectical Behavior Therapy) and precision therapy. The initial knowledge base contains **one selected reference manual per approach**.

Supported questions cover:
- Core therapeutic principles and theoretical foundations.
- Common techniques and their general purposes.
- Similarities and differences between approaches, where supported by the sources.

### ✅ In Scope

- Conversational interface for asking questions about the selected therapies.
- Backend exposing `POST /api/chat`.
- Local response generation using Ollama.
- Basic RAG pipeline retrieving passages from the curated manuals.
- Source attribution for retrieved information.
- Loading states, error handling, and clear feedback.
- Visible clinical limitations and privacy guidance.
- Maintainable frontend and backend structure.

### ❌ Out of Scope

- Patient-specific diagnoses or treatment recommendations.
- Patient records or identifiable clinical data.
- Authentication and persistent conversation history.
- Crisis assessment and emergency decision support.
- Medication recommendations.
- Comprehensive clinical validation of generated responses.
- Production-grade RAG evaluation, monitoring, and security.

## 📖 MVP User Stories

The stories follow a coherent user journey, prioritizing a complete, usable experience over isolated features (Patton, 2014):

```mermaid

flowchart LR
    P1["Phase 1: Foundation"]
    P2["Phase 2: Functional Chat"]
    P3["Phase 3: RAG Integration"]
    P4["Phase 4: Safety & Validation"]
    P5["Phase 5: Future Evolution"]

    P1 --> P2 --> P3 --> P4 --> P5

    P1 -.- A["Vue + Flask Setup"]
    P2 -.- B["US-01: Chat + Ollama + Mock RAG"]
    P3 -.- C["US-02: Clinical Sources + Retrieval"]
    P4 -.- D["US-03: Safeguards + Testing"]
    P5 -.- E["Clinical Evaluation + Privacy + Scaling"]
```

### US-01 — Explore Psychotherapeutic Knowledge (Mocking RAG)

**As a** psychologist,  
**I want to** ask questions about CBT, ACT, precision therapy and DBT,  
**So that** I can quickly explore their principles and techniques.

**Acceptance Criteria**
- [ ] The user can submit a non-empty question through the chat interface.
- [ ] The submitted question appears in the conversation.
- [ ] The question is sent to `POST /api/chat`.
- [ ] The user receives a response generated through Ollama.
- [ ] The response is displayed within the conversation.

### US-02 — Consult Curated Clinical Sources (RAG)

**As a** psychologist,  
**I want to** receive answers grounded in selected psychotherapy manuals,  
**So that** I can understand where the information comes from.

**Acceptance Criteria**
- [ ] The backend retrieves relevant passages from the curated knowledge base.
- [ ] Retrieved context is provided to the LLM during response generation.
- [ ] The response identifies the supporting manual or source.
- [ ] If the available sources do not support an answer, the system communicates this limitation rather than inventing a reference.

### US-03 — Use PsyPedia Responsibly

**As a** psychologist,  
**I want to** understand the system's clinical and privacy limitations,  
**So that** I can use its information appropriately.

**Acceptance Criteria**
- [ ] PsyPedia is clearly identified as an AI-powered prototype.
- [ ] A visible disclaimer states that responses do not replace professional clinical judgment.
- [ ] The interface discourages entering identifiable patient information.
- [ ] The system communicates when a question falls outside its supported knowledge scope.

## 🗺️ Prioritization & Roadmap

| Phase | Priority | Focus | Rationale |
|---|---|---|---|
| MVP | P0 | Chat UI, API, Ollama, minimal RAG, basic source attribution and safeguards | Validate the complete user journey and technical feasibility |
| Iteration 1 | P1 | Retrieval evaluation, better source traceability, out-of-scope handling | Improve reliability and reduce unsupported answers |
| Iteration 2 | P2 | Clinical expert review, systematic safety testing, privacy and security hardening | Establish whether the system is suitable for more realistic professional use |
| Iteration 3 | P3 | Expanded therapy coverage, authentication, optional conversation history | Extend value only after core reliability and privacy requirements are addressed |

**Prioritization rationale:** Following a value-driven approach (Cagan, 2017), the MVP prioritizes the smallest coherent experience that can demonstrate user value and technical feasibility. Subsequent iterations address the most significant reliability and clinical safety risks before expanding functionality.

## 🛡️ Clinical Risks & Mitigations

>[!IMPORTANT] 
> Clinical safety principle: PsyPedia supports professional knowledge exploration. It does not diagnose, prescribe treatment, or replace clinical judgment.


| Risk | MVP Mitigation | Future Improvement |
|---|---|---|
| Hallucinations or unsupported claims | Retrieve from a limited corpus; instruct the model not to invent sources; communicate insufficient evidence | Automated grounding tests and clinical expert evaluation |
| Incorrect or misleading source attribution | Display source identifiers from retrieved documents rather than model-invented citations | Passage-level traceability and citation verification |
| Sensitive patient information | Discourage identifiable patient data; use fictional examples; avoid persistent chat storage | Data minimization, security review, GDPR assessment and access controls |
| Overreliance on AI | Clearly identify the prototype and preserve professional decision-making | Usability research and clinical safety evaluation |
| Questions outside the knowledge scope | Communicate limitations and avoid presenting unsupported answers as authoritative | Systematic scope detection and safety testing |

# What's next

Continue by exploring the [🏗️ Architecture & Tech Stack](Architecture-and-Tech-Stack).
