# UNDC — Press Kit & Media Contact

**Lead Architect:** Shereign Kalaukoa  
**Updated:** January 2, 2027  
**Status:** Independent research prototype; controlled runtime demonstrations; independent replication invited.  
**Repository:** https://github.com/RootArchitect-UNDC/Universal-Non-Destruction-Constraint-UNDC

## The story

The Universal Non-Destruction Constraint (UNDC) explores a complementary approach to AI safety: constrain selected actions of AI-driven applications at the operating-system boundary rather than relying only on a model's instructions. Founded and led by Shereign Kalaukoa, an independent researcher and disability advocate, the project uses AI-assisted research and development under human direction. Its goal is to advance technically enforceable safeguards while preserving human agency and accessible oversight.

## Recent technical milestones

| Date | Demonstration | Scope |
|---|---|---|
| October 4, 2026 | A designated executable was refused with EPERM by a Linux eBPF/LSM hook. Issue #23 was closed. | One fixed executable path on the documented WSL2 kernel. |
| December 30, 2026 | The Lead Architect reported selective executable denial, an unaffected control, and restored execution after policy deactivation. | Controlled execution demonstration, not independent replication. |
| January 1, 2027 | A controlled local TCP experiment showed both loopback destinations accessible at baseline, one allowed and one refused with EPERM while enforcement was active, and both accessible after cleanup. Eight recorded files passed the displayed post-test checksum checks. | Local IPv4 loopback test in an isolated namespace and test cgroup; evidence does not establish unrestricted network coverage. |

The December and January demonstrations are distinct. They illustrate the difference between asking an application to comply and testing whether a defined OS-level policy can constrain it. Full reproduction, attribution to the exact loaded network program, broader coverage, and independent verification remain pending.

## Why it matters

- Selective enforcement can complement model-level safeguards and human oversight.
- A controlled allow/deny/restore sequence makes the intended boundary observable.
- Evidence integrity, accessible controls, and transparent reporting of failures are integral research objectives.

The prototype does **not** establish universal AI safety, zero bypass risk, comprehensive harm prevention, or regulatory compliance. The architecture includes a zero-knowledge proof component; a verifying proof concerns a defined Merkle-membership statement, not proof of real-world safety. A timestamp or checksum can support artifact integrity, but does not independently establish the truth of an associated claim.

## Collaboration invited

The next milestone is independent technical validation. We welcome Linux kernel security and eBPF/LSM researchers who can reproduce the controlled results, challenge assumptions, and identify limitations. Evaluation should occur in a disposable, authorized environment, not in production.

## Reference materials

- [Repository and current implementation status](README.md)
- [Covered kernel paths and limitations](COVERAGE.md)
- [October 4 execution demonstration](UNDC_ENFORCEMENT_DEMONSTRATED_2026-10-04.md)
- [Issue #23 (closed)](https://github.com/RootArchitect-UNDC/Universal-Non-Destruction-Constraint-UNDC/issues/23)
- [January 1, 2027 network enforcement demonstration video](https://youtu.be/S6WrW5XNQ0s?is=AyVAXF5O7oNav2Jx) (separate from the December 30 executable test; independent replication pending)
- [Network reference source](technical/code/undc_lsm_net.c) (not yet verified as the exact tested binary)
- [Technical whitepaper](UNDC_WHITEPAPER_TECHNICAL.md)
- [Executive summary for policymakers and journalists](EXECUTIVE_SUMMARY_UNDC.md)

## Media contact

**Shereign Kalaukoa — Lead Architect, UNDC**  
Email: shereignkalaukoa@protonmail.com  
Secondary: RootArchitect_UNDC@protonmail.com

Written communications and interviews only (accessibility accommodation); no telephone calls or in-person interviews. Please allow time for a written response.

— Shereign Kalaukoa, Lead Architect, UNDC
