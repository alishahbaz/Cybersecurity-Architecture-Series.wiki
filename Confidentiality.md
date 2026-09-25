# Confidentiality

**Confidentiality** means that sensitive information is only available to people or systems that are allowed to access it.

In short:

> Authorized users can see it. Unauthorized users cannot.

Confidentiality is mainly protected by two types of controls:

1. **Access control**
2. **Encryption**

Back to [[CIA-Triad]].

---

## 1. Access control

Access control answers two questions:

### Authentication

> Who are you?

Authentication verifies identity.

Examples:

- Username and password
- Multi-factor authentication
- Biometrics
- Security token
- Certificate

Something you know:

- Password
- PIN

Something you have:

- Phone
- Security key
- Token

Something you are:

- Fingerprint
- Face
- Voice

---

### Authorization

> Are you allowed to do this?

Authorization checks permissions.

Knowing who someone is is not enough. The system also needs to know what they are allowed to do.

Example:

- A user is successfully authenticated.
- The user is not an administrator.
- The user tries to access admin settings.
- The request is denied.

This is often called **RBAC**, or role-based access control.

---

## Access control diagram

```mermaid
graph LR
U["User or Request"] --> A["Authentication: Who are you?"]
A -->|Invalid identity| B1["Block access"]
A -->|Valid identity| R["Authorization or RBAC: Are you allowed?"]
R -->|Not allowed| B2["Block access"]
R -->|Allowed| G["Grant access"]
G --> D["Data, Device, or Server"]
```

---

## Positive case

A good user tries to access a system.

1. The user provides credentials.
2. The system authenticates the user.
3. The system checks the user’s permissions.
4. The permissions match the requested action.
5. Access is allowed.

Example:

- Alice logs in.
- Alice is a support agent.
- Alice requests a customer’s support ticket.
- The system checks that support agents can view tickets.
- Alice is allowed access.

---

## Negative case

An unauthorized user tries to access the system.

There are two common failure points:

### Failure 1: Authentication fails

- Wrong password
- Expired token
- Invalid biometric
- Invalid certificate

Result:

> Access is blocked immediately.

### Failure 2: Authorization fails

The user proves who they are, but they do not have permission.

Example:

- Bob logs in successfully.
- Bob is a regular user.
- Bob tries to access admin tools.
- The system denies the request.

---

## 2. Encryption

Encryption protects data by making it unreadable to anyone without the correct key.

This is especially useful when data moves across a network.

---

## Symmetric encryption example

In the transcript, the example uses **symmetric encryption**.

That means:

- The sender and receiver share the same key.
- The key is used to encrypt the message.
- The same key is used to decrypt the message.

This is also called a **pre-shared key**.

Important note:

> The hard part is often getting the key safely to both sides.

---

## Encryption diagram

```mermaid
sequenceDiagram
participant S as Sender
participant N as Network
participant R as Receiver
participant E as Eavesdropper
S->>S: Encrypt message with shared key
S->>N: Send ciphertext
N->>E: Eavesdropper observes ciphertext
Note over E: Cannot decrypt without the key
N->>R: Ciphertext delivered
R->>R: Decrypt with same shared key
R->>R: Read original message
```

---

## What the eavesdropper sees

An attacker observing the network may see:

- Scrambled data
- Encrypted messages
- Useless ciphertext

Without the key, the attacker cannot easily read the original message.

---

## What encryption does not do by itself

Encryption helps confidentiality, but it does not replace access control.

Example:

- A file may be encrypted.
- But if the attacker steals the key, the file can be decrypted.
- If the attacker has permission to access the system, encryption alone may not stop them.

So use both:

- Access control to manage who can act.
- Encryption to protect data in transit or at rest.

---

## Key terms

### Authentication

Verifying identity.

> Who are you?

### Authorization

Checking permissions.

> Are you allowed to do this?

### RBAC

Role-based access control.

Users are assigned roles, and roles are assigned permissions.

### Symmetric encryption

Encryption where the same key is used to encrypt and decrypt.

### Pre-shared key

A key that both parties already have.

---

## Common mistakes

- Allowing access based only on username, without checking permissions.
- Not enforcing multi-factor authentication for sensitive systems.
- Sending sensitive data in plain text.
- Storing passwords without proper hashing.
- Thinking encryption alone solves all confidentiality problems.

---

## Review questions

1. What question does authentication answer?
2. What question does authorization answer?
3. Why is authentication alone not enough?
4. What is the difference between authentication and encryption?
5. In symmetric encryption, what do the sender and receiver share?

---

## Continue

- [[Integrity]]
- [[Availability]]
- [[Checklist]]
- Back to [[CIA-Triad]]
- Back to [[Home]]