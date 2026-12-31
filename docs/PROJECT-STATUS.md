# Kryptos — Project Status

**Last updated:** 2026-12-29
**Phase:** Architecture and Research
**Status:** Active

---

## 1. Project Overview

Kryptos is a personal, educational and experimental project focused on cryptography, computer security and software engineering.

The current objective is to design a cryptographic file container supported by an identity protocol and a flexible cryptographic key management system.

Kryptos is not intended for production use at its current stage.

---

## 2. Workstreams

### RFC-KPT-0001 — Kryptos File Format

**Status:** PARTIALLY IMPLEMENTED

Implemented:
- Binary KPT container.
- Parser and serialization.
- Metadata fields.
- High-level Python API.
- Educational XOR algorithm.

Pending:
- Complete CryptoChunk support.
- Format validation improvements.
- ChaCha20-Poly1305 integration.
- Authenticated data construction.
- Cryptographic key management integration.

### RFC-KPT-0002 — Kryptos Identity Protocol

**Status:** ACTIVE RESEARCH

The identity architecture is extensively documented.
Several proposed V1 rules and security mechanisms still require validation.

Current focus:
- Root authority continuity.
- Recovery governance transitions.
- ROOT_AUTHORITY_CHECKPOINT candidate design.

### RFC-KPT-0003 — Cryptographic Key Management

**Status:** PLANNED

Preliminary concepts have been studied, including:

- Cryptographic primitives.
- Session keys.
- Key derivation and wrapping.
- KeyAccessEntry.
- Classical and future post-quantum key access.

The normative cryptographic specification remains to be developed.

---

## 3. Current Research

### Root Authority Continuity

**Status:** OPEN
**Preferred candidate:** ROOT_AUTHORITY_CHECKPOINT

Objective:

Preserve legitimate Root authority across Recovery Authority Context transitions while preventing unauthorized operational reuse of historical Recovery authority.

The checkpoint mechanism remains a research proposal and has not been approved.

References:

- `docs/RFC-KPT-0002.md`
- `docs/research/recovery-governance-conflicts.md`
  Sections 16–19.
- `docs/testing/identity-graph-validation.md`
  Scenarios G-256–G-304.

---

## 4. Open Questions

- Root authority continuity across Recovery contexts.
- Recovery governance conflict resolution.
- Historical conflict relevance and escalation.
- Deterministic reconstruction and termination.
- Canonical event encoding and cryptographic identifiers.
- Cryptographic key management specification.
- Delegation expiration and temporal semantics.

---

## 5. Technical Debt

Identified during the repository review on 2026-12-23.

- Hash Chunk optionality.
- CryptoChunk uniqueness and compatibility rules.
- Cryptographic field serialization.
- CryptoChunk parsing.
- Canonical chunk ordering.
- Unknown chunk handling.
- Parser boundary and length validation.
- Unit test coverage and correctness.
- Documentation consistency.

These items remain subject to review prior to modification.

---

## 6. Validation Status

**Last verified:** 2026-12-23

| Validation | Result |
|------------|--------|
| Python unit tests | 50 passed |
| Python integration tests | 13 passed |
| Identity validation scenarios | 304 documented |
| Identity protocol automated tests | Not implemented |

Passing tests do not establish cryptographic security or complete specification conformance.

---

## 7. Next Steps

### Identity Protocol

- Resume ROOT_AUTHORITY_CHECKPOINT analysis.
- Evaluate security and operational consequences.
- Resolve outstanding design questions.
- Validate the candidate or explore alternatives.
- Integrate approved decisions into RFC-KPT-0002.

### File Format and Implementation

- Review discrepancies between RFC-KPT-0001 and the current implementation.
- Improve parser robustness and test coverage.
- Complete CryptoChunk support.
- Prepare authenticated encryption integration.

### Cryptographic Key Management

- Resume cryptographic concepts when required.
- Consolidate existing design notes.
- Develop RFC-KPT-0003.

---