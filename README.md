# Ram Senthil-Maree

**Enterprise AI architect and operator, UK-based.** I build AI systems and I govern them — most people only do one of those.

[![AICB](https://img.shields.io/badge/AICB-aicb.cloud-111827?style=flat-square)](https://aicb.cloud)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-rammaree-0077B5?style=flat-square&logo=linkedin)](https://linkedin.com/in/rammaree)
[![Book a session](https://img.shields.io/badge/Book%20a%20session-calendar-111827?style=flat-square&logo=googlecalendar)](https://calendar.app.google/rLMhNDj6JzaP5sQH8)

---

## AI governance for financial services

SS1/23, Consumer Duty, EU AI Act — most governance content is a PDF checklist. Mine is working code that produces audit evidence. **Prove it's governed, don't just declare it.**

**[`fs-ai-governance-demo`](https://github.com/maree217/fs-ai-governance-demo)** — runtime AI governance for financial services, end to end: OPA/Rego policy enforcement → SHA-256 tamper-evident audit ledger → drift detection, mapped to FCA Consumer Duty, SM&CR, and SYSC. Runnable in minutes; the test suite proves every control does what it claims.

**[`governance-harness-v0`](https://github.com/maree217/governance-harness-v0)** — a runtime governance gateway for regulated AI agents. Four policy gates (data, tool, output, human-approval) sit in front of a mock agent across eight synthetic scenarios. Ungoverned, 14 violations slip through; governed, all 14 are redacted, blocked, or escalated — with a CI release gate that fails the build if any violation goes unmitigated or any eval score drops below threshold. Every decision is a structured, framework-mapped record (EU AI Act, PRA SS1/23, ISO/IEC 42001, NIST AI RMF, FINOS AIGF), producing a real evidence pack: audit trail, control mapping, go/no-go.

**[`iso-42001-ai-governance-pack`](https://github.com/maree217/iso-42001-ai-governance-pack)** — production infrastructure for ISO 42001 and EU AI Act compliance, deployable on AWS in under an hour. Terraform (private VPC, KMS, CloudWatch, least-privilege IAM), OPA/Rego policies enforced in CI, NeMo Guardrails for PII/jailbreak/output filtering, and a compliance report generator mapped control-by-control to ISO 42001 Annex A and EU AI Act Articles 9-15.

This is the differentiator: builders who ship agents rarely ship the control plane around them. I do both.

---

## AI for non-technical leaders

Teaching product leaders, enterprise architects, and business analysts how AI actually changes how organisations run — not slideware, working repos.

- [`copilot-architect-kb`](https://github.com/maree217/copilot-architect-kb) — production-ready AI systems and enterprise architecture patterns, Azure and beyond
- [`architecting-ai-implementations`](https://github.com/maree217/architecting-ai-implementations) — architectural patterns and best practices for enterprise AI, design through production
- [`kb-implementation-examples`](https://github.com/maree217/kb-implementation-examples) — 50+ runnable code examples from the Copilot Architect KB
- [`data-engineering-journey`](https://github.com/maree217/data-engineering-journey) — hands-on course: traditional data → modern engineering → AI-driven systems, built for engineers moving into AI
- [`ai-tools-platforms-solutions-guide`](https://github.com/maree217/ai-tools-platforms-solutions-guide) — a guide to AI tools, platforms, and enterprise solutions for architects and consultants

## Practical AI tools for founders

Small, usable tools — not platforms — for non-technical founders adopting AI.

- [`aqua-voice`](https://github.com/maree217/aqua-voice) — system-wide voice typing for macOS using Deepgram real-time transcription
- [`self-learning-browser-automation`](https://github.com/maree217/self-learning-browser-automation) — browser automation that improves from every interaction using AI memory and reinforcement learning

---

## Certifications

[![Azure Solutions Architect](https://img.shields.io/badge/Azure%20AZ--305-Solutions%20Architect%20Expert-0078D4?style=flat-square&logo=microsoft-azure)](https://learn.microsoft.com/users/rammaree)
[![TOGAF](https://img.shields.io/badge/TOGAF-Enterprise%20Architecture-orange?style=flat-square)](https://www.opengroup.org/togaf)
[![PRINCE2](https://img.shields.io/badge/PRINCE2-Practitioner%20%26%20Trainer-purple?style=flat-square)](https://www.axelos.com/certifications/propath/prince2-project-management)

---

**[Book a session →](https://calendar.app.google/rLMhNDj6JzaP5sQH8)** or reach me on [LinkedIn](https://linkedin.com/in/rammaree) / [email](mailto:2maree@gmail.com).
