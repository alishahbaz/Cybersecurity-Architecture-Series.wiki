# Availability

**Availability** means that authorized users can access the system when they need it.

In short:

> The system is up, responsive, and reachable for legitimate users.

Back to [[CIA-Triad]].

---

## What availability looks like in practice

Example:

A customer opens a banking website.

The system:

- Accepts the connection.
- Authenticates the user.
- Lets the user check their balance.
- Returns the result.

That is available behavior.

---

## Availability problem

Now an attacker sends many requests to the same system.

The system becomes overwhelmed.

Legitimate users can no longer get service.

This is a denial-of-service problem.

---

## Basic denial of service

A **denial of service**, or DoS, attack tries to make a system unavailable.

The simplest idea:

> Flood the system with more requests than it can handle.

---

## DoS diagram

```mermaid
graph LR
L["Legitimate user"] --> W["Web server"]
B["Bad actor"] -->|Many requests| W
W -->|Cannot keep up| D["Denial of Service"]
```

---

## Distributed denial of service

A **distributed denial of service**, or DDoS, attack uses many machines to attack one target.

The attacker may control a group of infected systems.

These infected systems are often called a **botnet**.

---

## DDoS diagram

```mermaid
graph TD
Att["Attacker"] -->|Controls| Bot1["Infected host 1"]
Att -->|Controls| Bot2["Infected host 2"]
Att -->|Controls| Bot3["Infected host 3"]
Bot1 -->|Traffic| T["Target web server"]
Bot2 -->|Traffic| T
Bot3 -->|Traffic| T
T -->|Overwhelmed| DOS["Distributed DoS"]
```

---

## Why DDoS is more dangerous

A single attacker may have limited bandwidth.

But many infected hosts can create a much larger amount of traffic.

This acts as a **force multiplier**.

The target may go down faster because the traffic is coming from many sources.

---

## SYN flood

A **SYN flood** is a common denial-of-service technique.

It exploits the TCP three-way handshake.

---

## Normal TCP connection

A normal TCP connection uses a three-way handshake:

1. Client sends **SYN**.
2. Server responds with **SYN-ACK**.
3. Client sends **ACK**.

After that, the connection is established.

---

## SYN flood attack

In a SYN flood:

1. Attacker sends **SYN**.
2. Server responds with **SYN-ACK**.
3. Server reserves a session resource.
4. Attacker does not send the final **ACK**.
5. Attacker repeats this many times.

The server keeps holding resources for unfinished connections.

Eventually, there are no resources left for legitimate users.

---

## SYN flood diagram

```mermaid
sequenceDiagram
participant A as Attacker
participant S as Server
participant L as Legitimate user
A->>S: SYN
S->>A: SYN-ACK
Note right of S: Session resource reserved
Note over A: Attacker does not send final ACK
A->>S: SYN again
S->>A: SYN-ACK
Note right of S: Another session resource reserved
Note over A: Attacker does not send final ACK
L->>S: SYN
Note over S: No free resources, legitimate user is blocked
```

---

## Door analogy

Imagine a door:

- Someone knocks.
- You open the door.
- You wait for them to come in.
- They never come in.
- You keep the door open waiting.
- The next person knocks.
- You open the door for them too.
- Everyone waits at the doorway.
- Eventually, nobody can get in.

That is similar to what happens with a SYN flood.

---

## Simple SYN flood defense

One defense is a timeout.

The server should only hold a half-open connection for a limited amount of time.

In other words:

> I will wait at the door for a little while, but then I close it.

Other defenses can include:

- SYN cookies
- Rate limiting
- Connection limits
- Better network filtering
- DDoS protection services
- Scaling capacity

---

## Reflection attacks

Another DoS technique is a **reflection attack**.

The attacker sends a packet with a spoofed source address.

The responding server sends its answer to the victim instead.

If the response is larger than the original request, the effect can be amplified.

---

## Reflection diagram

```mermaid
graph LR
A["Attacker"] -->|Spoofed packet| V["Reflection server"]
V -->|Large response| T["Target"]
```

---

## Availability design goals

A system should aim to remain available by:

- Handling expected traffic.
- Detecting abnormal traffic.
- Limiting abuse.
- Scaling where possible.
- Failing gracefully.
- Protecting critical entry points.
- Using timeouts for incomplete sessions.

---

## Key terms

### Denial of service

An attack that makes a system unavailable to legitimate users.

### DDoS

A denial-of-service attack using many systems.

### Botnet

A network of infected systems controlled by an attacker.

### SYN flood

An attack that exhausts server connection resources by starting many TCP connections but not completing them.

### Reflection attack

An attack that causes a third party to send traffic to the victim.

---

## Common mistakes

- Assuming the system can handle unlimited traffic.
- No rate limiting on public endpoints.
- No timeout for incomplete connections.
- No monitoring for traffic spikes.
- No plan for distributed attacks.
- Treating availability as only an infrastructure problem.

---

## Review questions

1. What does availability mean?
2. What is the difference between DoS and DDoS?
3. What is a botnet?
4. What happens during a SYN flood?
5. Why can a simple timeout help protect against SYN floods?
6. What is a reflection attack?

---

## Continue

- [[Checklist]]
- Back to [[CIA-Triad]]
- Back to [[Home]]