# Universal Non-Destruction Constraint (UNDC) — Executive Summary

**Lead Architect:** Shereign Kalaukoa  
**Updated:** January 2, 2027  
**Status:** Independent research prototype; controlled demonstrations; independent validation pending.  
**Repository:** https://github.com/RootArchitect-UNDC/Universal-Non-Destruction-Constraint-UNDC

## The problem

AI-driven applications increasingly interact with operating systems, files, tools, and networks. Instructions and model-level safeguards are important, but they are not the same as technical restrictions on what the underlying process can do.

## The approach

UNDC investigates complementary OS-level controls using Linux eBPF/LSM, verifiable evidence, and human oversight. It is intended to constrain selected actions through explicit policies. The reference implementation also includes a zero-knowledge proof circuit and a framework for cryptographic timestamping; these are separate from the demonstrated runtime restrictions.

## Evidence so far

- **October 4, 2026:** A documented fixed executable-path denial returned EPERM on a WSL2 Linux kernel; issue #23 was closed.
- **December 30, 2026:** The Architect reported a controlled executable test showing normal execution, selective denial, an unaffected control, and restoration after deactivation.
- **January 1, 2027:** A controlled local TCP test showed baseline connectivity to two IPv4 loopback destinations, a successful authorized connection and an EPERM refusal of the prohibited connection while enforcement was active, then restoration. Eight local file checksum checks displayed successful results.

These are targeted, author-led tests. The January network experiment used a test cgroup and isolated network namespace. Exact source/build provenance, active attachment evidence, and independent replication are still needed. The public network reference is not established as the exact program tested.

## Value and limitations

| Research question | Current position |
|---|---|
| Can a specified OS-level restriction be observed? | Limited controlled examples documented and reported. |
| Can the results be independently reproduced? | Not yet established. |
| Does this prove complete AI alignment or prevent all harm? | No. |
| Does a matching hash prove causation or safety? | No; it supports integrity of the compared bytes. |
| Is regulatory compliance or certification established? | No; policy relevance is a research question. |

## Next milestone

Independent security review, reproducible test artifacts, explicit threat-model and coverage boundaries, accessible human oversight, and careful evaluation of false-positive restrictions. Researchers with Linux security and eBPF expertise are invited to help challenge and reproduce the results in controlled environments.

See [current coverage](COVERAGE.md), the [October demonstration record](UNDC_ENFORCEMENT_DEMONSTRATED_2026-10-04.md), the [January 1 network enforcement demonstration video](https://youtu.be/S6WrW5XNQ0s?is=AyVAXF5O7oNav2Jx), and the [press kit](PRESS_CONTACT.md).

**Contact:** shereignkalaukoa@protonmail.com (written communication only).
