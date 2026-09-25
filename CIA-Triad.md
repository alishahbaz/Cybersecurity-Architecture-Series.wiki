# CIA Triad

The **CIA triad** is a core model for thinking about cybersecurity.

It says that a system should protect three basic qualities:

1. **Confidentiality**
2. **Integrity**
3. **Availability**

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

## What each pillar means

### Confidentiality

Confidentiality means that only authorized users can access sensitive information.

Simple question:

> Who is allowed to see this?

Example:

- Only a customer can see their own bank balance.
- Only an admin can access server configuration files.
- Only a doctor can access a patient’s medical record, according to policy.

See [[Confidentiality]] for details.

---

### Integrity

Integrity means that data, logs, and transactions are trustworthy.

If they are changed, deleted, or tampered with, the system should be able to detect it.

Simple question:

> Can this data or log be trusted?

Example:

- A login log should not be silently edited.
- A transaction amount should not be changed after it is recorded.
- A software update should not be modified in transit.

See [[Integrity]] for details.

---

### Availability

Availability means that authorized users can access the system when they need it.

Simple question:

> Is the system up and responsive when needed?

Example:

- A website should not crash under normal use.
- A database should remain reachable for legitimate applications.
- A service should not be overwhelmed by malicious traffic.

See [[Availability]] for details.

---

## How the three pillars relate

A system may satisfy one goal but fail another.

Examples:

| Situation | Confidentiality | Integrity | Availability |
|---|---:|---:|---:|
| Data is encrypted but the server is offline | Strong | Maybe | Failed |
| Logs are protected, but anyone can read the database | Failed | Strong | Maybe |
| The site is fast, but anyone can read private data | Failed | Maybe | Strong |

The point is that all three need attention.

---

## Simple checklist

When reviewing a project, ask:

- [ ] Is sensitive data only visible to authorized users?
- [ ] Can tampering be detected?
- [ ] Is the system available when needed?

See [[Checklist]] for the full project checklist.

---

## Continue

- [[Confidentiality]]
- [[Integrity]]
- [[Availability]]
- [[Checklist]]
- Back to [[Home]]