# Protocol-Native Governance Execution (PNGE) Standard

**STATUS: DRAFT — HARDENED STANDARD CANDIDATE**

---

## Purpose

This document defines Protocol-Native Governance Execution (PNGE) as a neutral standard for governing intelligent systems through human-readable protocols rather than code inspection.

PNGE enables any organization, laboratory, or regulatory body to govern AI systems without requiring trust in specific implementations, vendors, or technical expertise in code review.

---

## Definitions

**Protocol**: Human-readable document that defines system boundaries, authorities, and permitted actions in plain language.

**Authority**: External human or organizational control over system behavior that MUST NOT be overridden by system logic.

**Refusal**: Active non-action by a system when protocols are unclear, conflicting, or would be violated by execution.

**Execution**: System behavior that operates within protocol-defined boundaries and demonstrates compliance through observable actions.

---

## 1. What PNGE Is

Protocol-Native Governance Execution is a **system design pattern** where:

* **Protocols MUST define all authority** - Rules exist in plain language documents external to system implementation
* **Code MAY ONLY implement protocol-defined boundaries** - Software enforces limits but cannot expand them
* **Execution MUST prove compliance** - System behavior demonstrates adherence to written protocols
* **Refusal MUST indicate safety** - Non-action when protocols are unclear is mandatory, not optional

PNGE systems MUST prioritize governance verification over performance optimization.

---

## 2. What PNGE Is Not

PNGE is **explicitly not**:

* A software product, framework, or implementation
* A delegation of human judgment to machines
* An autonomous decision-making system that operates without human authority
* A policy recommendation engine
* Code that interprets, modifies, or governs itself
* A system that can expand its own capabilities

**Non-Goal**: PNGE does NOT aim to make systems more efficient. It aims to make them governable.

---

## 3. Authority Hierarchy (Law > Code > Execution)

Traditional AI systems follow:
```
Human Intent → Code Implementation → System Behavior
```

PNGE systems MUST enforce:
```
Human Authority (immutable protocols)
    ↓
Code Implementation (constrained mechanism)
    ↓  
System Execution (bounded by protocol)
```

**Authority Inversion Prohibition**: Code MUST NOT override protocol. If implementation conflicts with written governance, the implementation is invalid. This hierarchy MUST NOT be circumvented through interpretation, optimization, or technical necessity.

---

## 4. Refusal as Mandatory Safety Primitive

In PNGE systems, **refusal is not failure** - it is successful governance.

Systems MUST refuse action when:
* Authority boundaries are unclear or undefined
* Protocols contain conflicts or ambiguities  
* Human approval is pending or withheld
* System capabilities would exceed protocol-defined limits
* Any uncertainty exists about permitted actions

**Refusal Semantics**: A system that never refuses cannot be governed. Refusal MUST be the default response to uncertainty.

---

## 5. External Auditability (Code Inspection Unnecessary)

PNGE enables governance verification without requiring auditors to read, understand, or trust code.

**MUST be Auditable:**
* Written protocols (plain language, human-readable)
* Decision logs (complete record of system choices)
* Authority definitions (explicit roles and boundaries)
* Refusal conditions (clear documentation of system limits)

**MUST NOT be Required for Audit:**
* Implementation details or algorithm specifics
* Performance optimizations or technical architecture
* Code correctness or security analysis
* Developer intentions or design rationale

**Audit Principle**: Governance verification focuses exclusively on behavioral compliance with written protocols.

---

## 6. Human Supremacy Model (Non-Negotiable)

PNGE systems MUST maintain explicit human authority through:

* **External Protocol Authority** - Rules exist outside the system and cannot be modified by system logic
* **Human Override Capability** - People MUST be able to halt, redirect, or constrain system behavior at any time
* **Non-Negotiable Boundaries** - Systems MUST NOT argue with, reinterpret, or optimize around protocol constraints
* **Transparent Decision Logging** - All system choices MUST be human-auditable without technical expertise

**Supremacy Boundary**: Systems MAY optimize within protocol-defined boundaries but MUST NOT expand beyond them under any circumstances.

---

## 7. Implementation Independence

Organizations MAY implement PNGE without dependency on any specific vendor, methodology, or technology:

**Required Elements:**
1. **Written Protocols** - Document all rules in plain language external to system implementation
2. **Mandatory Refusal Mechanisms** - Build systems that default to non-action when uncertain
3. **Complete Decision Logging** - Record all system choices in human-auditable format
4. **External Authority Control** - Maintain human control over all protocol modifications
5. **Boundary Enforcement** - Prevent system self-modification or capability expansion

**Prohibited Dependencies:**
* Specific software frameworks or programming languages
* Vendor-provided tools or proprietary methodologies  
* Technical expertise in code review or algorithm analysis
* Trust in implementation correctness or developer intentions

The standard is **implementation-agnostic by design**.

---

## 8. Failure Semantics (Mandatory Fail-Closed)

PNGE systems MUST default to **fail-closed** behavior in all circumstances:

* **Unknown conditions** → System MUST refuse action
* **Ambiguous protocols** → System MUST request clarification before proceeding
* **Authority conflicts** → System MUST escalate to human judgment
* **Boundary uncertainty** → System MUST default to narrower interpretation
* **System errors or malfunctions** → System MUST log incident and halt

**Success Measurement**: Success is measured by appropriate refusal frequency, not by action completion rates.

---

## 9. Relationship to Existing Implementations

DeAlgo represents the **first demonstrated proof of concept** for PNGE principles, but:

* **PNGE exists independently** - The standard does not require DeAlgo adoption
* **No exclusive ownership** - PNGE principles may be implemented by any organization
* **Standard evolution** - PNGE may develop beyond any single implementation approach
* **Multiple valid implementations** - Different technical approaches may satisfy PNGE requirements

**Implementation Note**: Organizations need not adopt, trust, or reference any existing PNGE implementation to benefit from the standard.

---

## Compliance Requirements

A system MAY be considered PNGE-compliant only if it satisfies ALL of the following:

1. **Protocol Supremacy** - Human-readable protocols define all system boundaries
2. **Mandatory Refusal** - System defaults to non-action when uncertain
3. **External Authority** - Human control over system behavior cannot be overridden
4. **Complete Auditability** - All decisions verifiable without code inspection
5. **Implementation Independence** - Compliance verifiable without trusting specific technology

**Partial compliance is not PNGE compliance.**

---

## Summary

Protocol-Native Governance Execution enables **governance without trust in code** through mandatory human authority, external protocol control, and fail-closed safety mechanisms.

Any organization may adopt PNGE principles to govern AI systems while maintaining complete implementation independence and human oversight.

The standard prioritizes **verifiable governance over system performance**.

---

## Companion Standards

PNGE is the governance layer in a composable governance stack. Each layer is independent and can be adopted alone.

| Standard | Purpose | Repository |
|----------|---------|------------|
| **PNGE** | How to govern — authority hierarchy, refusal semantics, protocol supremacy | This repository |
| **[DSI](https://github.com/dgp-standard/dsi)** | How to measure — scoring formula, verdict taxonomy, action classification | [dgp-standard/dsi](https://github.com/dgp-standard/dsi) |
| **[SSI](https://github.com/dgp-standard/ssi)** | How to prove — hash-chained records, cryptographic provenance, tamper detection | [dgp-standard/ssi](https://github.com/dgp-standard/ssi) |

No layer requires another. Each adds a dimension of governance assurance.

---

**STATUS: DRAFT — HARDENED STANDARD CANDIDATE**