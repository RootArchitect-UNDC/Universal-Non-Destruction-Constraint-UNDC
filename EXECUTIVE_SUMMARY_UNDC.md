# Executive Summary — Universal Non-Destruction Constraint (UNDC)

**Lead Architect:** Shereign Kalaukoa  
**Updated:** January 2, 2027  
**Purpose:** Plain-language technical overview for researchers, policymakers, standards bodies, journalists, and other inquirers.

## 1. What is UNDC?

The Universal Non-Destruction Constraint is an independent research framework exploring how AI-driven applications can be constrained at the operating-system boundary. It is complementary to model-level alignment and safety measures, not a replacement for them. Its research objectives include human agency, accessibility, clearly bounded enforcement, and verifiable evidence.

## 2. Reference architecture

- **Runtime:** Linux eBPF/LSM hooks that intercept defined kernel paths.
- **Witnessing:** Userspace event collection for the demonstrated execution hook; independent audit and complete event coverage remain future work.
- **Proofs:** A Groth16/Circom circuit that verifies a specific blinded Merkle-membership statement; compilation and proof verification are reported by repository CI. This is not a proof that the runtime or AI system is safe.
- **Evidence:** Cryptographic fingerprints and OpenTimestamps receipts can support integrity and existence-by-time claims. They do not prove an event occurred as described or establish causation.

## 3. Evidence and current implementation

| Component or experiment | Status |
|---|---|
| Fixed executable-path denial | October 4, 2026 documented on Ubuntu 26.04 WSL2, kernel 6.18.40.1-microsoft-standard-WSL2; issue #23 closed after a fixed path comparison replaced the unresolved lookup. |
| December 30 executable test | Architect-reported controlled allow/deny/control/restore demonstration; recording not currently public. |
| January 1 network test | Local IPv4 TCP loopback test: both destinations accessible before enforcement; authorized destination succeeded, prohibited destination returned EPERM; both succeeded after cleanup. Eight checksum comparisons displayed OK. |
| Public network reference | Source contains a socket_connect LSM hook; exact test-only source, object, loader and policy provenance for January 1 require confirmation. |
| Dynamic policy, broader syscall coverage and fail-closed behavior | Not established by these demonstrations; evaluate separately. |
| Live per-event ZK verification / on-chain contract | Integration and deployment not demonstrated by the controlled tests. |
| Independent replication | Pending. |

## 4. Boundaries and evaluation

The January 1 test was performed in an isolated network namespace and test cgroup with local connections. It is not evidence of comprehensive IPv4/IPv6 network coverage, production readiness, resistance to every alternate path, universal safety, or regulatory certification. The observable EPERM alone does not identify the exact enforcing component. A complete evidence bundle should pin the source and object hashes, loader configuration, kernel/toolchain versions, attach/detach records, policy state, actual syscall observations, and controlled restoration. Failure modes and legitimate workflows must be measured, including accessibility-related false positives.

## 5. Independent review invitation

The Lead Architect welcomes an independent Linux kernel and eBPF security researcher to reproduce and challenge the narrow test outcomes under authorized conditions. Findings should identify what was observed, what was inferred, what remains untested, and which evidence supports each claim. Deployment to real workloads should follow controlled independent review, not precede it.

## 6. Reference materials

- [Repository](https://github.com/RootArchitect-UNDC/Universal-Non-Destruction-Constraint-UNDC)
- [Current README](README.md)
- [Coverage statement](COVERAGE.md)
- [October 4 demonstration](UNDC_ENFORCEMENT_DEMONSTRATED_2026-10-04.md)
- [Issue #23](https://github.com/RootArchitect-UNDC/Universal-Non-Destruction-Constraint-UNDC/issues/23)
- [January 1, 2027 network enforcement demonstration video](https://youtu.be/S6WrW5XNQ0s?is=AyVAXF5O7oNav2Jx)
- [Network reference source](technical/code/undc_lsm_net.c)
- [Technical whitepaper](UNDC_WHITEPAPER_TECHNICAL.md)
- [Press contact](PRESS_CONTACT.md)

For inquiries, contact Shereign Kalaukoa at shereignkalaukoa@protonmail.com. Written communication only; no calls or in-person interviews.

— Shereign Kalaukoa, Lead Architect, UNDC
