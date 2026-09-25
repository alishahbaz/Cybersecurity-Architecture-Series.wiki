# Integrity

**Integrity** means that data, logs, and transactions are trustworthy.

If something is modified, deleted, or tampered with, the system should be able to detect it.

In short:

> The data is true to itself, and changes can be detected.

Back to [[CIA-Triad]].

---

## Why integrity matters

Confidentiality protects data from being seen by unauthorized people.

Integrity protects data from being changed in a way that breaks trust.

Examples:

- A log entry is deleted.
- A transaction amount is changed.
- A database record is edited.
- A software update is modified.
- A message in transit is altered.

If the system cannot detect these changes, it cannot trust its own records.

---

## Example 1: Tampered logs

A good user logs in, performs a transaction, and logs off.

The system writes records to a log, such as a syslog.

Then a bad actor:

1. Logs in.
2. Copies data.
3. Exfiltrates the data.
4. Elevates privileges.
5. Deletes the log records.

The problem:

> The logs no longer reflect what actually happened.

Without integrity controls, the system may falsely appear clean.

---

## Log integrity diagram

```mermaid
graph TD
G["Good user"] --> L1["Login event written to syslog"]
L1 --> T["Transaction event"]
T --> L2["Logout event"]
B["Bad user"] --> X["Exfiltrates data"]
X --> E["Elevates privileges"]
E --> D["Tries to delete logs"]
D --> H["Cryptographic hash, signature, or MAC check"]
H -->|Tamper found| Alert["Alert and do not trust the logs"]
H -->|No tamper| Trust["Logs remain trustworthy"]
```

---

## How integrity is protected

The main techniques are cryptographic functions:

- Hashing
- Digital signatures
- Message authentication codes
- Tamper-evident logging
- Immutable ledgers

---

## Hashing

A hash is a fixed-size value calculated from data.

If the data changes, the hash changes.

Example:

- Original log file produces hash `A`.
- Attacker deletes one line.
- Modified log file produces hash `B`.
- If `A` does not match `B`, tampering is detected.

Hashing helps answer:

> Has this data changed?

---

## Digital signatures

A digital signature helps prove:

- The data came from a known source.
- The data has not been changed.

This is useful for:

- Software updates
- Contracts
- Logs
- Messages
- Configuration files

---

## Message authentication codes

A message authentication code, or MAC, uses a shared secret key to check message integrity and authenticity.

It helps detect:

- Accidental corruption
- Unauthorized modification
- Message spoofing

---

## Example 2: Blockchain-style integrity

A blockchain is a distributed ledger.

Many parties hold copies of the ledger.

This makes tampering harder because:

- Everyone can verify the records.
- Changes can be detected.
- New entries can be added.
- Old entries should not be silently changed or deleted.

---

## Blockchain integrity diagram

```mermaid
graph LR
B0["Block 0"] --> B1["Block 1: Order 100 widgets"]
B1 --> B2["Block 2"]
B2 --> B3["Block 3"]
Bad["Bad actor"] -->|Tries to change the amount| B1
H["Hash and signature verification"] -->|Change detected| Stop["Reject or alert"]
```

---

## What immutability means

In the transcript, the blockchain is described as **immutable**.

That means:

- You can add new entries.
- You should not be able to change existing entries.
- You should not be able to delete existing entries.

Example:

A user records:

> Order 100 widgets.

A bad actor tries to change it to:

> Order 400,000 widgets.

Integrity controls should detect that attempt.

The bad actor might also try to delete the record entirely.

Again, integrity controls should make that detectable or impossible.

---

## Integrity vs confidentiality

| Goal | Main concern | Example question |
|---|---|---|
| Confidentiality | Preventing unauthorized viewing | Can an attacker read this? |
| Integrity | Preventing undetected changes | Has this been tampered with? |

A system can have strong confidentiality but weak integrity.

Example:

- Data is encrypted, so attackers cannot read it.
- But logs are not protected, so attackers can modify them without detection.

That is not enough.

---

## Key terms

### Tampering

Changing, deleting, or modifying data in an unauthorized way.

### Hash

A calculated fingerprint of data.

### Digital signature

A cryptographic way to verify authenticity and integrity.

### MAC

Message authentication code, used to verify message integrity and source authenticity.

### Immutable ledger

A ledger where existing records are not meant to be changed or deleted.

---

## Common mistakes

- Keeping logs only on a machine an attacker can control.
- Not detecting changes to critical files.
- Trusting data without verifying its source.
- Using logs without integrity protection.
- Thinking access control alone prevents tampering.

---

## Review questions

1. What does integrity mean?
2. Why is deleting a log entry an integrity problem?
3. How can a hash help detect tampering?
4. What is the difference between a hash and a digital signature?
5. Why does a distributed ledger help with integrity?

---

## Continue

- [[Availability]]
- [[Checklist]]
- Back to [[CIA-Triad]]
- Back to [[Home]]