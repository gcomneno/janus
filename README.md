# JANUS8664

**HABEMUS JANUS — December 25, 2026**

JANUS8664 0.1.0 is the first technically qualified software
implementation emerging from JANUS, an independent research
initiative by GiadaWare.

## Research motivation

JANUS investigates reversible representations of information
through duality, complementarity, symmetry and informational
equivalence.

Its foundational question is whether intrinsic reversible
relationships can expose less redundant representations.

## Architecture

- Native C++20 implementation.
- Reversible complementary context normalization.
- 8-bit symbols and 6-bit contextual memory.
- Independent 65,536-byte blocks.
- Exact enumerative coding using GMP.
- RAW fallback when compression is not beneficial.
- Versioned .jan container format.
- SHA-256 content integrity verification.
- Independent Python reference implementation.

## Qualification results

| Metric | Result |
|---|---:|
| Native regression suites | 10/10 |
| Python reference tests | 16/16 |
| Permanent evidence files verified | 287/287 |
| Independent corpus roundtrip cases | 36/36 |
| JANUS byte-exact roundtrips | 9/9 |
| Production executable | 122,888 bytes |

### Musical DSD64 corpus

Aggregate physical file size reduction across two distinct
musical recordings:

| Compressor | Size reduction |
|---|---:|
| JANUS8664 | 36.9154% |
| WavPack Default | 35.9461% |
| WavPack High | 46.5499% |
| WavPack Very High | 46.5499% |

JANUS achieved a modest compression advantage over default
WavPack on this specific corpus, but not over its high modes.

JANUS compression was approximately 340–354 times slower
than default WavPack on these two recordings.

The complete independent campaign used three distinct files,
including one synthetic sample, with three repetitions per
compressor configuration.

These results do not establish universal superiority.
The underlying qualification records are retained privately.

## Release status

- Version: 0.1.0.
- Container format: 1.
- Platform: Linux x86_64.
- Technical qualification: PASS.
- Private release candidate: QUALIFIED.
- Public binary distribution: [AVAILABLE — v0.1.0](https://github.com/gcomneno/janus/releases/tag/v0.1.0).
- Distribution model: proprietary freeware.

The operational scope is offline lossless compression of
regular files. Real-time suitability, cross-distribution
compatibility, crash durability and cryptographic authenticity
are not established.

This repository documents the JANUS research initiative.
The proprietary implementation is not published.
The qualified executable is available through GitHub Releases.

## Download

[JANUS8664 v0.1.0 — Linux x86_64](https://github.com/gcomneno/janus/releases/tag/v0.1.0)

The binary distribution is freeware for personal, educational,
research, professional and commercial use, subject to the
accompanying terms and third-party licenses.

Download the archive and SHA256SUMS, verify the checksum,
extract the archive and consult its README.md.

Public distribution began on December 25, 2026.
Anonymous download and package integrity have been verified.
Technical qualification is not independent legal certification.

## Research continuity

Further research will proceed independently of the
qualified JANUS8664 architecture.

Research is driven by evidence, not by the obligation
to confirm an intuition.

## Editorial reflection

[HABEMUS JANUS — Quando un'intuizione diventa un prodotto](https://giadaware-portal.giancarlo-cicellyn.workers.dev/riflessioni/habemus-janus/) (Italian)

## Author

Giancarlo Cicellyn Comneno — GiadaWare Research

[GiadaWare](https://giadaware-portal.giancarlo-cicellyn.workers.dev/)

Copyright (c) 2026 Giancarlo Cicellyn Comneno.
All rights reserved.
