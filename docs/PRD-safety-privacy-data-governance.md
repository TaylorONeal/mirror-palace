# PRD: Safety, Privacy, and Data Governance

**Status:** Complete (Ready for implementation)  
**Date:** 2026-04-28  
**Location:** `docs/PRD-safety-privacy-data-governance.md`

---

## 1. Summary

Define the safety and governance baseline for handling sensitive personal context in Mirror Palace across ingestion, reasoning, storage, and integrations.

---

## 2. Goals

- Enforce explicit consent boundaries.
- Minimize sensitive data retention.
- Standardize redaction, access, and incident handling.
- Add guardrails for high-distress and manipulation-risk contexts.

## Non-goals

- Legal policy drafting for all jurisdictions.

---

## 3. Data Governance Requirements

- Data classification tiers (public/internal/sensitive/restricted).
- Retention policy by data tier.
- Deletion/export pathways.
- Encryption-at-rest and in-transit requirements.
- Access control model (least privilege).

---

## 4. Safety Requirements

- High-distress detection and response policy.
- Prohibited behavior patterns (coercion/manipulative guidance).
- Escalation path for safety-critical interactions.
- Safety incident logging with review SLAs.

---

## 5. Privacy Controls

### Optional felt-sense check

These rules take precedence over route sequencing and ordinary logging defaults for this check. Apply them to the [route](../routes/emotional-signal-unclear.md) and [standalone prompt](../frameworks/somatic/embodied-awareness/agent-prompt.md).

- Interrupt the check for immediate danger. Ask directly about safety when unclear. For imminent harm or emergency symptoms, urge local emergency help now. Never delay care, recommend medication changes or claim to have contacted help. See [NIMH guidance](https://www.nimh.nih.gov/health/find-help) and [NHS chest pain guidance](https://www.nhs.uk/symptoms/chest-pain/).
- Stop on withdrawal, panic, dissociation, flashbacks, worsening pain or distress. Offer external orientation only if welcome and stop if it worsens discomfort. See [VA grounding guidance](https://www.ptsd.va.gov/professional/treat/care/toolkits/police/managingStrategies.asp).
- Respect trauma history, neurodivergence, alexithymia, disability and individual preference without requiring disclosure. Provide accessible options. Do not infer avoidance or a diagnosis from language, silence or sensation.
- Keep consent local to the current interaction. No feature telemetry, persistent preferences, body reports, latency measurements, scores or memory writes. Evaluate only [synthetic cases](felt-sense-cases.md). Record fixture IDs, revision and pass/fail only.

### General controls

- PII redaction pipeline for logs/analytics.
- Consent checkpoints before writes/integrations.
- Scoped connector permissions and revocation.
- Default-off for optional telemetry tied to personal data.

---

## 6. Audit and Compliance

- Immutable audit metadata for writes and policy decisions.
- Quarterly policy review cadence.
- Automated checks for retention and access violations.

---

## 7. Success Metrics

- Consent compliance rate
- Safety incident count and mean time to review
- PII leak incidents (target: zero)
- Retention policy compliance rate

---

## 8. Risks and Mitigations

- Over-collection -> data minimization + strict schemas
- Silent policy drift -> policy-as-code checks
- Unsafe outputs under stress -> hard safety gating + fallback templates

---

## 9. Definition of Done

- [x] PRD approved
- [ ] Data classification + retention policy implemented
- [ ] Safety gating and escalation flow implemented
- [ ] Privacy controls integrated into connectors/logging
- [ ] Compliance monitoring dashboards live

