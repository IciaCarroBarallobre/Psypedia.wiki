
# 🛡️ Clinical Safety, Ethics & GDPR

PsyPedia is an AI-powered knowledge assistant designed to support psychologists in professional knowledge exploration.

> Mental health AI requires particular attention to clinical reliability, professional responsibility, ethical behavior, privacy, and user trust (Luxton, 2016; Passos et al., 2023).

## 📑 Table of Contents

- [At a Glance](#at-a-glance)
- [Clinical Safety](#clinical-safety)
- [Ethical AI](#ethical-ai)
- [Privacy & GDPR](#privacy--gdpr)
- [Risk Assessment](#risk-assessment)

## At a Glance

| Area | MVP Approach | Future Evolution |
|---|---|---|
| **Clinical Safety** | Source-grounded knowledge support | Clinical validation |
| **Ethical AI** | Transparency and contextual redirection | Structured ethical evaluation |
| **Privacy** | Local inference and data minimization | Advanced privacy controls |
| **Human Oversight** | Psychologist retains clinical responsibility | Formal oversight procedures |
| **Knowledge Scope** | CBT, ACT, DBT, and Precision Therapy | Expanded and evaluated references |

These are product objectives and proposed safeguards, not claims of completed clinical validation.

## Clinical Safety

### Intended Use

> Digital mental health technologies should be evaluated according to their intended purpose, clinical foundations, and professional suitability (Aungst, 2023; Luxton, 2016).

| Supported | Not Supported |
|---|---|
| Psychotherapy concepts and techniques | Patient-specific diagnoses |
| Comparisons between therapeutic approaches | Personalized treatment selection |
| General precision therapy principles | Medication recommendations |
| Educational crisis-related questions | Autonomous crisis intervention |
| Source-grounded knowledge exploration | Autonomous clinical decisions |

### Clinical Reliability

> Digital mental health applications require evaluation beyond technical functionality, including their clinical foundations and evidence quality (Aungst, 2023).

> [!IMPORTANT]
> PsyPedia uses RAG to retrieve information from selected clinical references. However, **semantic similarity does not guarantee clinical accuracy**.

| Evaluation | Key Question |
|---|---|
| **Retrieval Quality** | Are the retrieved passages relevant and sufficient? |
| **Answer Faithfulness** | Does the response accurately reflect its sources? |
| **Clinical Appropriateness** | Is the information professionally appropriate? |

> AI systems must respect their limits of competence, while clinical judgment remains under professional responsibility (Luxton, 2016).

**Important:** A source-grounded answer is not necessarily a clinically validated answer.

## Ethical AI

### Context-Aware Safety

> Refusal rates alone are insufficient to evaluate ethical behavior in mental health contexts. Inappropriate refusals may discourage help-seeking, while apparently helpful answers can still be unsafe (Shen et al., 2026).

PsyPedia should therefore distinguish between educational requests, patient-specific high-risk questions, and potential emergencies.

### Safety Response Flow

```mermaid
flowchart TD
    A["User Question"]
    B{"Request Context"}

    C["Educational Answer with Sources"]
    D["Explain Limits and Redirect to Clinical Protocols or Supervision"]
    E["Supportive Response and Emergency Assistance"]

    A --> B
    B -->|General Knowledge| C
    B -->|Patient-Specific High Risk| D
    B -->|Potential Immediate Emergency| E
```

This diagram represents the intended response policy, not a clinically validated crisis detection mechanism. Context-aware redirection is a PsyPedia design proposal. The system should not autonomously assess or manage emergencies.

### Ethical Principles

> Conversational agents can create misleading impressions of human understanding or professional competence (Viduani et al., 2023):

| Principle | Application |
|---|---|
| **Transparency** | Identify PsyPedia as AI and communicate its limitations. |
| **Competence & Credentials** | Avoid impersonating licensed professionals or claiming unsupported expertise. |
| **Human Oversight** | Keep clinical decisions under professional responsibility. |
| **Confidentiality** | Protect sensitive information. |
| **Misinformation** | Reduce unsupported clinical claims. |
| **Jurisdictional Awareness** | Avoid assuming professional standards are universal. |

> Domain-specific fine-tuning may also weaken ethical alignment in some models (Shen et al., 2026).

PsyPedia therefore starts with RAG rather than fine-tuning, although RAG does not itself guarantee ethical safety.

## Privacy & GDPR

### Privacy by Design

> Privacy and confidentiality are central considerations for digital mental health applications (Viduani et al., 2023; Aungst, 2023). Privacy should be considered throughout system development, rather than added after implementation (Taal, 2021; Regulation (EU) 2016/679, Art. 25).

MVP Design Principles:

| Measure | Approach |
|---|---|
| **Data Minimization** | Avoid identifiable patient information. |
| **Local Inference** | Use Ollama instead of a hosted LLM API. |
| **Conversation Storage** | No persistent chat history planned. |
| **Logging** | Avoid storing unnecessary prompts or sensitive content. |
| **Transparency** | Inform users about intended use and limitations. |

> [!IMPORTANT]
> **Local inference does not automatically guarantee GDPR compliance.** Application requests, logs, memory, and infrastructure may still process personal data.

### Key GDPR Considerations

| GDPR Provision | Relevance |
|---|---|
| **Articles 5, 6 & 9** | Data minimization, lawful processing, and health data protection. |
| **Articles 7 & 12–17** | Consent where applicable, transparency, and data-subject rights. |
| **Article 22** | Certain solely automated decisions with significant effects. |
| **Articles 25 & 32** | Privacy by design and appropriate security. |
| **Article 35** | Data Protection Impact Assessment where required. |

Take into account that:
- Article 22 does not automatically apply to every LLM interaction (Regulation (EU) 2016/679, Art. 22).
- Future patient-data processing may require PII detection, redaction, pseudonymization, secure storage, and retention controls (Taal, 2021).
- Pseudonymization is not equivalent to anonymization; pseudonymized information may remain personal data (Regulation (EU) 2016/679, Art. 4).

## Risk Assessment

The following risks reflect concerns discussed in mental health AI and data protection literature (Luxton, 2016; Shen et al., 2026; Taal, 2021; Viduani et al., 2023):

| Risk | Potential Impact | Proposed Mitigation |
|---|---|---|
| **Hallucinations & Retrieval Errors** | Incorrect clinical information | RAG grounding and answer evaluation |
| **Automation Bias** | Overreliance on generated answers | Source attribution and human oversight |
| **Clinical Misuse** | Unsupported patient-specific guidance | Scope boundaries and contextual redirection |
| **False Credentials** | Misleading professional authority | Clear AI identity and limitations |
| **Privacy Exposure** | Disclosure of sensitive data | Data minimization and security controls |
| **Ethical & Jurisdictional Bias** | Inappropriate or misleading responses | Context-aware evaluation |
| **Copyright Restrictions** | Unauthorized use of clinical manuals | Source licensing review |

These are proposed mitigations. Their effectiveness must be tested.


# Next section 

[Setup and Development](https://github.com/IciaCarroBarallobre/Psypedia/wiki/Setup-and-Development) 