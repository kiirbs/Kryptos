# Emergency Signer — V1 Validation Requirements

**Status**: *DRAFT*

## Software V1 — Minimum Requirements

| **ID** | **Requirement** |
|--------|-----------------|
| **SG-01** | A signer **MUST** enforce one commitment per `Emergency Authority Context`. |
| **SG-02** | The commitment **MUST** be durably recorded before producing the `Authorization` signature. |
| **SG-03** | Concurrent signing requests **MUST** be serialized to prevent conflicting commitments. |
| **SG-04** | A crash or restart **MUST NOT** automatically release a durable commitment. |
| **SG-05** | An `Authorization` Event **MUST** be durably preserved before publication. |
| **SG-06** | Normal signing-key access **MUST** be mediated by the commitment-enforcement service. |
| **SG-07** | When commitment-state integrity or continuity cannot be verified, signing **MUST** fail closed. |
| **SG-08** | A software-only implementation **MUST NOT** claim strong rollback resistance without an independent trusted state anchor. |

---

## Reinforced V1 — Additional Requirements

| **ID** | **Requirement** |
|--------|-----------------|
| **RG-01** | The signing key **MUST** be protected against extraction under the declared threat model. |
| **RG-02** | Commitment-state freshness **MUST** be verified using an independent rollback-resistant mechanism. |
| **RG-03** | The signing policy **MUST NOT** be bypassable through untrusted signing interfaces. |
| **RG-04** | Rollback, concurrent signing, and fault-recovery protections **MUST** be verified by security tests. |

---

## Accepted Limitations

- Neither profile guarantees recovery from incompatible partial Emergency commitments.
- A compromised private key may invalidate assumptions about honest signing behavior.
- Hardware-backed protection does not automatically guarantee distributed finality.
- Every deployment **MUST** document the security assumptions underlying its guarantees.

---