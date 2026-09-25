# Project Security Checklist

Use this checklist when designing, reviewing, or delivering an IT project.

The checklist is based on the CIA triad:

- **Confidentiality**
- **Integrity**
- **Availability**

Back to [[CIA-Triad]].

---

## Decision diagram

```mermaid
graph TD
P["IT project"] --> C["Confidentiality requirements met?"]
P --> I["Integrity controls in place?"]
P --> A["Availability requirements met?"]
C --> R["Decision gate"]
I --> R
A --> R
R -->|All yes| Ship["System is acceptable"]
R -->|Any no| Fix["Add controls or mitigate risk"]
```

---

## 1. Confidentiality checklist

Ask:

> Is sensitive data only available to authorized users?

Check the following:

- [ ] User identity is verified.
- [ ] Authentication is required.
- [ ] Multi-factor authentication is used for sensitive access.
- [ ] Authorization is enforced.
- [ ] Users have only the permissions they need.
- [ ] Roles are defined.
- [ ] Privileged access is restricted.
- [ ] Sensitive data is encrypted in transit.
- [ ] Sensitive data is encrypted at rest where required.
- [ ] Keys and secrets are protected.
- [ ] Access is logged.
- [ ] Access reviews are possible.

See [[Confidentiality]] for more details.

---

## 2. Integrity checklist

Ask:

> Is the system true to itself, and can tampering be detected?

Check the following:

- [ ] Important actions are logged.
- [ ] Logs are protected from unauthorized modification.
- [ ] Critical data changes are recorded.
- [ ] Hashing is used where tamper detection is needed.
- [ ] Digital signatures are used where authenticity matters.
- [ ] Message authentication codes are used where appropriate.
- [ ] Software updates are verified.
- [ ] Configuration changes are tracked.
- [ ] Database changes are audited.
- [ ] Logs are retained safely.
- [ ] Tamper detection can trigger alerts.

See [[Integrity]] for more details.

---

## 3. Availability checklist

Ask:

> Is the system available to authorized users when needed?

Check the following:

- [ ] Expected traffic volume is supported.
- [ ] Service downtime requirements are defined.
- [ ] Failover or redundancy exists where needed.
- [ ] Rate limiting is configured.
- [ ] Connection timeouts are configured.
- [ ] Denial-of-service protection is considered.
- [ ] DDoS protection is available where needed.
- [ ] Monitoring and alerting are in place.
- [ ] Recovery procedures exist.
- [ ] Public endpoints are protected.
- [ ] Scaling is possible during traffic spikes.
- [ ] Outages can be detected quickly.

See [[Availability]] for more details.

---

## Final review

Before marking a project complete, confirm:

- [ ] Confidentiality requirements are met.
- [ ] Integrity requirements are met.
- [ ] Availability requirements are met.
- [ ] Known gaps are documented.
- [ ] Residual risks are accepted.
- [ ] Controls are tested or validated.
- [ ] Operators know how to respond to incidents.

---

## Quick pass / fail summary

| Area | Question | Pass if |
|---|---|---|
| Confidentiality | Can only authorized users access sensitive data? | Access control and encryption are in place |
| Integrity | Can tampering be detected? | Logging, hashing, signing, or MACs are used |
| Availability | Can users access the system when needed? | Capacity, timeouts, monitoring, and DoS defenses are in place |

---

## Continue

- [[Confidentiality]]
- [[Integrity]]
- [[Availability]]
- Back to [[CIA-Triad]]
- Back to [[Home]]
