# Home

Welcome to the **Cybersecurity Architecture Series — CIA Triad Wiki**.

This wiki covers the three foundational goals of information security:

- **Confidentiality**
- **Integrity**
- **Availability**

Together, they are called the **CIA triad**.

---

## Start here

If you are new to the topic, read in this order:

1. [[CIA-Triad]]
2. [[Confidentiality]]
3. [[Integrity]]
4. [[Availability]]
5. [[Checklist]]

---

## One-sentence summary

The CIA triad says that a secure system should:

- Keep sensitive information secret from unauthorized users.
- Keep data and records trustworthy and tamper-evident.
- Remain available to authorized users when needed.

---

## Diagram

```mermaid
graph TD
T["CIA Triad"]
C["Confidentiality"] --> T
I["Integrity"] --> T
A["Availability"] --> T
```

---

## What you will learn

### Confidentiality

How access control and encryption protect data from unauthorized access.

See [[Confidentiality]].

### Integrity

How logging, hashing, signatures, and blockchain-style ledgers help detect tampering.

See [[Integrity]].

### Availability

How denial-of-service attacks threaten availability and how systems can defend against them.

See [[Availability]].

---

## Project checklist

Use this when designing or reviewing a system:

- [ ] Confidentiality requirements are met.
- [ ] Integrity controls are in place.
- [ ] Availability requirements are met.

See [[Checklist]] for the full version.

Back to [[README]].