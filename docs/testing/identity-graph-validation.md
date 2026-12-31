# Identity Graph — V1 Validation Requirements

**Status:** DRAFT — editorially consolidated
**Coverage:** G-001 through G-171 (171 test cases; original IDs preserved).

> **Scope.** These are specification validation scenarios and expected outcomes, not executed test results. `CORE` denotes behavior described by the available RFC draft; `RESEARCH` is a proposed design, primarily in [recovery-governance-conflicts.md](../research/recovery-governance-conflicts.md); `OPEN` identifies a rule or formal proof still unresolved; `CRYPTO` depends on details to be defined in [RFC-KPT-0003](../RFC-KPT-0003.md).

> **Terminology.** `VALID`/`INCOMPLETE`/`INVALID` concern Verification; `SATISFIED`/`UNSATISFIED` concern historical Authorization; `READY`/`BLOCKED`/`REJECTED` concern current Resolution. Independent eligibility is an evaluation predicate, not an additional public state. Statements about Recovery governance exclusivity and conflict-triggered Emergency escalation remain research assumptions until incorporated normatively.

## Contents

- [A. Verification, identity integrity and causal dependencies](#a-verification-identity-integrity-and-causal-dependencies) — 17 cases
- [B. Root authority instances, conflicts and branch selection](#b-root-authority-instances-conflicts-and-branch-selection) — 28 cases
- [C. Root conflict resolutions and META_CONFLICT](#c-root-conflict-resolutions-and-metaconflict) — 22 cases
- [D. Recovery contexts, historical authorization and cross-domain causality](#d-recovery-contexts-historical-authorization-and-cross-domain-causality) — 34 cases
- [E. Emergency authority, Epochs and protected enrollment](#e-emergency-authority-epochs-and-protected-enrollment) — 9 cases
- [F. Ordinary Components, delegations, revocations and Effects](#f-ordinary-components-delegations-revocations-and-effects) — 12 cases
- [G. Resolution engine, propagation and termination](#g-resolution-engine-propagation-and-termination) — 10 cases
- [H. Multi-machine synchronization, duplication and withholding](#h-multi-machine-synchronization-duplication-and-withholding) — 6 cases
- [I. Local Trust and genesis anchoring](#i-local-trust-and-genesis-anchoring) — 2 cases
- [J. Research — Recovery governance exclusive frontier and Emergency escalation](#j-research--recovery-governance-exclusive-frontier-and-emergency-escalation) — 31 cases

## Test cases

### A. Verification, identity integrity and causal dependencies

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-001** | An event is received without evidence required for a mandatory verification prerequisite; that evidence later arrives. | The event remains `INCOMPLETE` until it can be verified; only then can it become `VALID` or `INVALID`. | `CORE` |
| **G-002** | An event references an invalid event through a mandatory verification dependency, while another event merely references it semantically. | Invalidity propagates only when the protocol explicitly requires the referenced event to be `VALID`; a semantic reference does not automatically cause invalidity. | `CORE` |
| **G-003** | A protected `OperationRequest` passes all mandatory verification checks but lacks a complete authorization quorum. | Verification is `VALID` and Authorization is `UNSATISFIED`; it cannot become `READY`. | `CORE` |
| **G-006** | A purported competing Root transition conclusively fails a mandatory verification requirement. | It does not count as an eligible candidate and cannot create a Root `CONFLICT` merely by sharing the predecessor. | `CORE` |
| **G-007** | Two or more authenticated events form a mandatory causal dependency cycle and are received in different orders. | Every event participating in the prohibited cycle is `INVALID`; reception order does not determine which member is rejected. | `CORE` |
| **G-030** | Two differently signed encodings appear to describe identical event semantics or unsigned payload content. | Apply the protocol's canonical Event ID and signature-coverage rules; do not assume bytewise/Event ID equivalence or double-count authorizations solely from apparent semantic equality. | `CRYPTO` |
| **G-079** | An `OperationRequest` references an Event ID derivable before the referenced signature is made. | That identifier alone is not proof that the signature or a complete historical quorum existed when the request was constructed. | `CORE` |
| **G-101** | Authorization A1 has a mandatory causal reference to operation O1, while O1's quorum calculation depends on valid A1. | This verification-versus-derived-authorization dependency is not a prohibited causal cycle. | `CORE` |
| **G-104** | Three authenticated Events form a mandatory causal cycle, with the final missing link arriving last. | All cycle participants become `INVALID` once sufficient evidence exists, independently of which event revealed the cycle. | `CORE` |
| **G-105** | References form a cycle solely through semantic or derived Resolution relationships, not mandatory causal dependencies. | Do not classify the participants `INVALID` for a causal cycle; unresolved derived applicability may instead be `BLOCKED`. | `CORE` |
| **G-109** | Authorization A1 is received while mandatory evidence for `OperationRequest` O1 is unavailable. | A1 stays `INCOMPLETE` if O1 is mandatory for its verification, and is re-verified when O1 becomes available. | `CORE` |
| **G-110** | An Event's signature checks out but a mandatory referenced prerequisite has not been received. | The Event must not prematurely become `VALID`; verification remains `INCOMPLETE` absent a conclusive failure. | `CORE` |
| **G-114** | Distinct received contents assert the same Event ID. | Do not silently deduplicate or overwrite; enforce canonical identity/integrity validation and retain/report the discrepancy according to storage policy. | `CORE` |
| **G-120** | Node B receives Authorization A1 before its mandatory `OperationRequest` O1 evidence. | A1 is `INCOMPLETE` until mandatory verification evidence arrives, then is re-evaluated; node ordering alone has no effect. | `CORE` |
| **G-121** | O1 is `VALID` but lacks an Authorization Event required to complete its threshold. | O1 remains `UNSATISFIED` but is not `INCOMPLETE` solely for the missing vote. | `CORE` |
| **G-123** | Two different serialized contents claim an identical Event ID during synchronization. | Treat as an event-identity/integrity discrepancy, never as a silent identical duplicate or first-arrival winner. | `CORE` |
| **G-158** | Required evidence identifying the predecessor authority instance, context or Epoch of an operation is unavailable. | Do not establish independent eligibility from assumptions; assign verification `INCOMPLETE` if the missing evidence is mandatory for verification. | `CORE` |

### B. Root authority instances, conflicts and branch selection

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-005** | A uniquely applicable `CONFLICT_RESOLUTION` selects one of two eligible Root-transition branches. | Non-selected transitions become `REJECTED` and their branch-exclusive effects cease contributing to the current state; historical evidence remains. | `CORE` |
| **G-009** | Two independently eligible Root transitions claim exclusive succession from the same predecessor Root authority instance. | The complete candidate set is considered before selecting any current branch; neither reception order nor a provisional `READY` result is a tie-breaker. | `CORE` |
| **G-015** | Two Root successions targeting the same predecessor authority instance arrive in reverse orders. | The conflict locus and derived Conflict ID are the same regardless of reception order. | `CORE` |
| **G-016** | A third independently eligible successor to an already identified Root conflict arrives later. | The new candidate joins the existing conflict locus; the Conflict ID is not recalculated from the list or arrival order of candidates. | `CORE` |
| **G-017** | A new eligible Root candidate arrives after an applicable resolution already selects one transition at that locus. | The resolution still governs that locus; the late non-selected candidate is re-evaluated as non-selected unless new evidence changes the resolution's own applicability. | `CORE` |
| **G-018** | The same cryptographic Root key appears as different authority instances in different Authority Epochs. | The predecessor-instance binding keeps their Root conflict loci distinct. | `CORE` |
| **G-019** | Exactly one independently eligible transition references a known predecessor Root instance. | The locus is deterministically identifiable, but no `CONFLICT` exists from this candidate alone. | `CORE` |
| **G-020** | A proposed resolution lacks mandatory authenticated evidence identifying the selected candidate or its competing conflict witness. | The resolution cannot become applicable until those required references are verified; classify missing mandatory verification evidence separately from derived blocking. | `CORE` |
| **G-022** | Two distinct establishing transitions create Root authority instances using the same public key, but belong to different authenticated establishment contexts. | Preserve two distinguishable authority instances; identical key material does not merge their establishing transitions. | `CORE` |
| **G-023** | Two distinct independently eligible transitions from the same predecessor Root instance establish the same resulting Root key. | A `CONFLICT` still exists; equal proposed key material does not collapse distinct transition candidates. | `CORE` |
| **G-024** | Two `KeyDelegation` events signed using the same Root key are bound to different Root-establishing transition instances, one on an unselected branch. | Only effects from the applicable Root authority instance may contribute current permissions. | `CORE` |
| **G-025** | A previously unseen competing Root succession is received after selection of another candidate at that locus. | It cannot displace the selected branch merely by arriving later; existing resolution scope and any newly established higher-level conflicts control applicability. | `CORE` |
| **G-029** | A Root succession targets a descendant Root authority instance established by a previous transition instead of the ancestor targeted by another succession. | The two operations belong to different predecessor-instance conflict loci, subject to the descendant's applicability. | `CORE` |
| **G-031** | A normal `RootSuccession` and a sufficiently authorized, independently eligible `RECOVERY_ROOT_SUCCESSION` target the exact same predecessor Root authority instance. | Both participate in the same Root conflict locus and its derived Conflict ID. | `CORE` |
| **G-032** | A `RECOVERY_ROOT_SUCCESSION` targets a Root already targeted by a normal succession but has `UNSATISFIED` authorization. | The incomplete quorum alone does not create an eligible competing transition or block the normal succession. | `CORE` |
| **G-033** | The missing Recovery authorizations arrive and establish its quorum; its remaining independent eligibility requirements are met. | A Root conflict is detected without requiring the Recovery operation to have become `READY`. | `CORE` |
| **G-035** | An applicable resolution selects the normal succession over an independently eligible Recovery Root succession. | Recovery succession becomes `REJECTED`, but its legitimately established historical quorum remains `SATISFIED`. | `CORE` |
| **G-036** | A Recovery Root succession targets a different predecessor Root authority instance from another transition. | Do not merge their conflict loci merely because the operations are both Root changes. | `CORE` |
| **G-037** | A Recovery Root succession lacks mandatory evidence for its exact Target Root Establishment Reference. | It cannot become operationally applicable; apply `INCOMPLETE` where verification depends on the missing mandatory evidence. | `CORE` |
| **G-038** | Two transitions from one Root predecessor establish the same Root public key through different establishing Operation/Event IDs. | Preserve distinct resulting instances and the conflict at their common predecessor. | `CORE` |
| **G-039** | Two independently eligible Recovery Root successions authorized under different immutable Recovery Contexts target the same predecessor Root instance. | Evaluate their quorums independently, but include both in the same Root transition locus. | `CORE` |
| **G-062** | Two independently eligible Recovery Root successions under RC0 and RC1 target the same exact Root authority instance. | They compete in the same Root locus despite using different authorization contexts. | `CORE` |
| **G-071** | A resolution selects ROOT_B, then an applicable Recovery Root succession targets ROOT_B to establish ROOT_D. | The descendant transition is evaluated as a new Root succession and does not automatically reopen the resolved predecessor conflict. | `CORE` |
| **G-087** | An applicable Root conflict resolution selects a branch, but a downstream Event still lacks a mandatory dependency. | The downstream Event cannot become `READY`; branch selection does not automatically satisfy its own requirements. | `CORE` |
| **G-103** | A Root succession conflict appears after branch-specific permissions were previously active. | Recompute and suspend dependent effects as needed; never automatically restore the predecessor Root. | `CORE` |
| **G-112** | A competing Root transition is discovered after the current Root and dependents were computed. | Re-evaluate Root conflict status and all relevant dependent Resolution/Effect States. | `CORE` |
| **G-118** | A previously applicable Root succession loses applicability because a competing candidate becomes eligible. | No automatic predecessor restoration; reconstruct the current authority lineage. | `CORE` |
| **G-129** | Two independently eligible sufficiently authorized Root conflict resolutions choose the same candidate. | No `META_CONFLICT` arises solely from distinct resolution operations. | `CORE` |

### C. Root conflict resolutions and META_CONFLICT

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-010** | Two incompatible `CONFLICT_RESOLUTION` operations targeting one Root conflict are each sufficiently authorized and independently eligible. | A `META_CONFLICT` is detected without requiring either resolution operation to become `READY`. | `CORE` |
| **G-021** | Two `CONFLICT_RESOLUTION` operations select incompatible Root candidates at the same locus and both satisfy independent eligibility and quorums. | Establish `META_CONFLICT`; mere difference in Operation IDs without incompatible selections is insufficient. | `CORE` |
| **G-026** | Two distinct independently eligible, sufficiently authorized resolutions of the same Root conflict select the same transition. | They do not create a `META_CONFLICT` solely because their Operation IDs, witnesses or contexts differ. | `CORE` |
| **G-027** | Two distinct independently eligible, sufficiently authorized resolutions select incompatible transitions for the same Root conflict. | A `META_CONFLICT` blocks incompatible branch-selection effects. | `CORE` |
| **G-028** | A resolution references a Root conflict when only part of its candidate evidence was locally known, and further valid candidates arrive later. | Preserve the authenticated operation and its supported selection; evaluate new candidates under the same locus, without claiming signers knew every future candidate. | `CORE` |
| **G-045** | Incompatible `CONFLICT_RESOLUTION` operations under ancestor and descendant Recovery Contexts each have quorums and independent eligibility. | Detect `META_CONFLICT` across contexts; do not assume that a newer context automatically invalidates an earlier quorum. | `CORE` |
| **G-063** | A resolution under RC1 selects ROOT_B; a later-discovered independently eligible RC0 resolution selects a different candidate at that Root locus. | Detect `META_CONFLICT` if both quorums and independent eligibility are established; re-evaluate previously selected effects. | `CORE` |
| **G-064** | Two incompatible resolutions of one Root conflict reference RC0 and RC1, with distinct eligible quorums. | Establish `META_CONFLICT` when both are independently eligible; do not assume quorum intersection across contexts. | `CORE` |
| **G-065** | Two resolutions authorized under RC0 and RC1 select the same candidate at one Root locus. | Do not create `META_CONFLICT` merely from different contexts or Operation IDs. | `CORE` |
| **G-066** | A competing `CONFLICT_RESOLUTION` has an incomplete historical quorum. | It cannot contribute to `META_CONFLICT` solely by being proposed. | `CORE` |
| **G-067** | A resolution has a valid historical quorum but conclusively violates an independently specified causal/authority eligibility rule. | It does not contribute to `META_CONFLICT`; the particular obsolescence predicate must be explicitly evidenced, never inferred from age. | `OPEN` |
| **G-068** | `MANAGE_RECOVERY` references the signed evidence of a Root conflict resolution, then a different eligible resolution selects an incompatible branch. | Causal acknowledgment by governance does not give it authority to select or invalidate a Root branch; evaluate the resulting `META_CONFLICT`. | `CORE` |
| **G-069** | A compromised historical RC0 quorum publishes a previously undisclosed incompatible resolution after RC1 exists. | Preserve historical authorization; test independent eligibility and late `META_CONFLICT`/DoS without assuming the claimed signing time. | `CORE` |
| **G-070** | Cross-context incompatible resolutions create a `META_CONFLICT` and an Emergency escalation is proposed. | Verify independent historical conflict evidence, target Epoch binding, Emergency authority/quorum and exclusivity before any new Epoch applies. | `CORE` |
| **G-072** | A Recovery governance operation references a Root conflict resolution and its historical quorum. | The acknowledgment is verifiable evidence; it does not constitute a new Root-selection authorization. | `CORE` |
| **G-073** | A later incompatible sufficiently authorized and independently eligible resolution appears at the previously resolved Root locus. | A `META_CONFLICT` is reconstructed and branch-selection effects are re-evaluated. | `CORE` |
| **G-074** | An RC0 governance operation does not acknowledge any particular Root conflict resolution. | The omission is neither a veto nor a revocation or branch-selection effect. | `CORE` |
| **G-075** | A governance operation lacks an optional acknowledgment/reference unrelated to its mandatory requirements. | Do not classify the operation as `INCOMPLETE` or block governance solely because optional context is absent. | `CORE` |
| **G-088** | A later incompatible eligible conflict resolution is discovered after branch selection. | Recompute the `META_CONFLICT` and any previously `READY` or `REJECTED` dependent states. | `CORE` |
| **G-089** | A previously applicable Root-branch resolution loses applicability following new evidence. | Re-evaluate the locus and dependents; do not automatically restore the predecessor Root as current. | `CORE` |
| **G-125** | A previously unknown incompatible `CONFLICT_RESOLUTION` arrives after a Root branch was locally selected. | Detect `META_CONFLICT` only if both resolutions have verified quorums and independent eligibility; re-evaluate the branch. | `CORE` |
| **G-130** | A historical conflict-resolution quorum is `SATISFIED`, but the operation fails a conclusive independent eligibility requirement. | It does not contribute to `META_CONFLICT` despite its historical quorum. | `CORE` |

### D. Recovery contexts, historical authorization and cross-domain causality

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-040** | A Recovery Root succession is authorized under RC0 and RC1 later becomes a descendant Recovery Context. | Preserve its historical quorum under RC0; determine current applicability separately, without adopting RC1's policy retroactively. | `CORE` |
| **G-041** | Two independently eligible protected operations with completed quorums are delivered in opposite orders and claim the same exclusive locus. | Both deliveries yield the same conflict and final derived states, never first-arrival preference. | `CORE` |
| **G-042** | A Recovery operation references an ancestor Recovery Authority Context while a descendant context is locally known. | Do not infer causal obsolescence solely from the ancestor reference or receipt time. | `CORE` |
| **G-043** | An operation referencing an older Recovery Context also contains a mandatory authenticated causal relationship to a later context-changing operation. | Verify the causal relation, but do not infer *automatic* obsolescence absent an explicit operation-specific rule; record this as a cross-context eligibility question. | `OPEN` |
| **G-044** | A protected operation retains a valid quorum under RC0 after a uniquely applicable transition establishes RC1. | The RC0 quorum remains historical; the operation's current applicability must follow explicit cross-context rules, which are not yet fully specified for all operation types. | `OPEN` |
| **G-046** | A Recovery Root succession and an RC0 `MANAGE_RECOVERY` operation lack authenticated cross-causal ordering. | Treat their historical authorization order as unproven; evaluate the distinct Root and Recovery governance effects under their domain-specific rules. | `CORE` |
| **G-047** | An RC0 governance operation authentically references a Recovery Root succession and its completed authorization evidence. | Establish the documented causal acknowledgment, not a proof that the referenced Root transition was already `READY`. | `CORE` |
| **G-048** | A Recovery Root succession references an RC0 governance transition but requests authority from RC0 rather than its descendant. | Causal reference alone does not prove operational obsolescence; evaluate the separate Root permission under the still-open cross-domain rules. | `OPEN` |
| **G-049** | An operation seeks current authority by reusing keys eligible only under an ancestor Recovery Context after a context change. | Historical signatures or key possession alone do not grant authority in a descendant context; preserve historical quorums and apply context-specific eligibility. | `CORE` |
| **G-050** | A Recovery Root transition was locally applied and a relevant RC0 `MANAGE_RECOVERY` operation appears later. | Re-evaluate affected dependencies deterministically; never restore an earlier Root automatically merely because current applicability becomes contested. | `CORE` |
| **G-051** | A `MANAGE_RECOVERY` operation does not reference a historical Recovery Root succession, while another Recovery Root succession is known. | Omission does not revoke either historical quorum; a Root conflict exists only if the Root candidates independently qualify at the same predecessor-instance locus. | `CORE` |
| **G-052** | After RC1 is locally established, a compromised former RC0 quorum publishes an RC0-authorized Recovery Root succession. | The historical quorum alone cannot silently establish a current Root; assess independent eligibility, possible Root conflicts, and unresolved cross-context concurrency. | `OPEN` |
| **G-053** | The historical RC0 operation from G-052 conflicts with an otherwise healthy Root lineage. | Test whether delayed independently eligible evidence produces `BLOCKED` rather than arbitrary precedence, and document the denial-of-service risk. | `OPEN` |
| **G-054** | `MANAGE_RECOVERY` requires fewer eligible authorizations than `RECOVERY_ROOT_SUCCESSION` in the same RC0 context. | A quorum satisfying only `MANAGE_RECOVERY` MUST NOT satisfy the separate Root succession policy or permission. | `CORE` |
| **G-055** | An RC0 governance operation includes authenticated references to a Recovery Root succession and its Authorization Events. | Verify the precise causal evidence without treating historical quorum observation as proof of the Root's operational applicability. | `CORE` |
| **G-056** | A relevant Recovery governance transition is discovered after a Root transition was locally applied. | Reconstruct the affected authority effects, preserving historical quorums and forbidding automatic restoration of the predecessor Root. | `CORE` |
| **G-057** | A cross-domain RC0/RC1 concurrency dispute blocks the present Root or Recovery authority. | Determine whether any protocol-defined authorized recovery path is available; do not manufacture a path or treat `READY` as guaranteed. | `OPEN` |
| **G-058** | A valid RC0-to-RC1 `MANAGE_RECOVERY` operation is independent of an already established Root transition to ROOT_B. | The governance change alone neither revokes ROOT_B nor selects a different Root; re-evaluate only actual authority dependencies. | `CORE` |
| **G-059** | `MANAGE_RECOVERY` references an earlier Recovery Root succession and its complete quorum. | The references can establish authenticated causal acknowledgment but do not require ROOT_B to reauthorize the governance change. | `CORE` |
| **G-060** | `MANAGE_RECOVERY` does not reference a historical Recovery Root succession. | That omission does not automatically revoke, supersede or render the Root succession ineligible. | `CORE` |
| **G-061** | A later Recovery Root succession under RC1 targets the Root instance established by an earlier eligible Recovery succession. | It is a descendant Root transition, not a direct competitor at the original Root predecessor locus. | `CORE` |
| **G-076** | Two `MANAGE_RECOVERY` operations differ in authenticated commitment-bearing content but propose equal membership/policy values. | Distinct canonical Operation IDs imply distinct establishing transitions and context instances; their concurrency is handled by the candidate Recovery-exclusive model. | `RESEARCH` |
| **G-077** | Two eligible authorities issue separate Authorization Events for one exact `MANAGE_RECOVERY` Operation ID. | The same operation receives two distinct eligible quorum contributions; authorization-event identifiers do not change the Operation ID. | `CORE` |
| **G-078** | A historical RC0 quorum issues a Recovery operation that omits explicit causal acknowledgment of a later-known governance change. | Do not infer causal obsolescence from the omission or from receipt time; evaluate the correct frontier and eligibility rules. | `CORE` |
| **G-080** | One eligible authority emits several valid Authorization Events for the same operation. | Count that authority at most once in the operation's quorum. | `CORE` |
| **G-081** | A correctly signed Authorization Event comes from a Component lacking the operation's required protected permission. | The Event does not contribute to the quorum, regardless of signature validity. | `CORE` |
| **G-082** | Authorization Events arrive before the `OperationRequest` they authorize. | Retain and re-evaluate them once mandatory operation/context evidence is available; no premature quorum or verification result. | `CORE` |
| **G-083** | A protected operation references RC0 while another RC1 is locally current. | Compute required permission, population and threshold from the authenticated immutable RC0, not current RC1. | `CORE` |
| **G-084** | An authority is removed or a policy changes after an operation has legitimately satisfied its referenced-context quorum. | The already-established historical authorization remains `SATISFIED`; current applicability is evaluated separately. | `CORE` |
| **G-085** | Two incompatible protected operations both have historical quorums, and both meet the independent eligibility rules for an exclusive locus. | The applicable conflict rules block incompatible effects without retroactively reducing either quorum. | `CORE` |
| **G-086** | A protected operation is verified and uncontested, but its authorization quorum is incomplete. | It remains `UNSATISFIED` and cannot become `READY` solely because no competing operation is known. | `CORE` |
| **G-111** | Several Authorization Events from the same signer target one Operation ID. | Exactly one eligible quorum contribution is counted for that signer. | `CORE` |
| **G-155** | An RC0 `RECOVERY_ROOT_SUCCESSION` and an RC0 `MANAGE_RECOVERY` change occur in the same history. | The governance change does not automatically reduce the Root operation's historical quorum or act as implicit Root-branch selection. | `CORE` |
| **G-163** | A historical RC0-authorized `RECOVERY_ROOT_SUCCESSION` is received after RC1_A is established. | Preserve its RC0 quorum; assess independent Root target and cross-context eligibility instead of inferring obsolescence from age. | `OPEN` |

### E. Emergency authority, Epochs and protected enrollment

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-011** | An `ESCALATED_RECOVERY` is justified by independently verifiable historical `META_CONFLICT` evidence and meets all Emergency requirements. | The resulting Epoch may become applicable without erasing the historical evidence on which escalation eligibility depends. | `CORE` |
| **G-012** | A second independently eligible and sufficiently authorized Emergency-frontier operation arrives after the first was locally `READY`. | An `EMERGENCY_GOVERNANCE_CONFLICT` is reconstructed; relevant transitions and dependent effects become `BLOCKED`. | `CORE` |
| **G-091** | An eligible Emergency governance conflict blocks the current Emergency Context. | Block Emergency-dependent effects and the authoritative core as required, without invalidating unrelated authenticated Events. | `CORE` |
| **G-116** | A once-applicable `ESCALATED_RECOVERY` becomes contested by eligible Emergency evidence received later. | Re-evaluate the resulting Epoch atomically; never publish a mixture of Root/Recovery/Emergency contexts from different Epochs. | `CORE` |
| **G-126** | A predecessor-Epoch Event arrives after an applicable `ESCALATED_RECOVERY` establishes a descendant Epoch. | Do not automatically transfer predecessor authority into the descendant; re-evaluate only if the Event affects its ancestry or required applicability. | `CORE` |
| **G-134** | An Emergency Context gives `MANAGE_EMERGENCY` and `ESCALATED_RECOVERY` different eligible signer populations. | Under the proposed common-population invariant, reject the resulting context as applicable even if each permission separately has an `(N-1)-of-N` policy. | `RESEARCH` |
| **G-135** | Four Emergency authorities share one eligible population for both exclusive-frontier permissions; two distinct 3-of-4 quorums are formed. | Their intersection includes at least two signers; honest exclusive commitments cannot authorize both competing operations. | `CORE` |
| **G-136** | An enrollment operation embeds a PoP and its Operation ID is derived from authenticated content. | Cryptographic serialization must define non-circular signed inputs/IDs; exact proof construction is pending RFC-KPT-0003. | `CRYPTO` |
| **G-157** | ER1 and ER2 independently meet Emergency quorum and eligibility requirements for the same EC0 exclusive frontier. | Detect `EMERGENCY_GOVERNANCE_CONFLICT` before declaring either escalation `READY`. | `CORE` |

### F. Ordinary Components, delegations, revocations and Effects

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-093** | Component C1 has two independently applicable ordinary delegations and only one is directly revoked. | That delegation is `REVOKED`; the other remains eligible for its independent permissions unless another rule blocks it. | `CORE` |
| **G-094** | An applicable ComponentRevocation for C1 is issued under ROOT_A where C1 has several ordinary delegations. | C1 loses operational eligibility within ROOT_A's scope, preventing all those delegations from remaining active. | `CORE` |
| **G-095** | Delegation D1 becomes unusable because its Component C1 is revoked, without direct DelegationRevocation targeting D1. | D1 is `INACTIVE`, not directly `REVOKED`. | `CORE` |
| **G-096** | C1 is revoked within ROOT_A's authority scope, then ROOT_B explicitly reauthorizes the same valid Component. | ROOT_A's revocation does not automatically transfer to ROOT_B; ROOT_B must issue fresh applicable delegation(s). | `CORE` |
| **G-097** | A previously applicable Root-scoped revocation belongs to a branch later classified `REJECTED`. | Recompute the revocation's effect and dependent permissions; do not automatically reactivate permissions while their authority lineage is unresolved. | `CORE` |
| **G-098** | Current Root authority or an operational effect is unresolved and projected as `UNKNOWN`. | No credential or permission becomes usable solely from an `UNKNOWN` projection. | `CORE` |
| **G-099** | Equivalent sets of Root-issued delegations/revocations are ingested in different orders or independently reconstructed. | Final Component/Delegation Effect States are the same; ordinary Root-issued events do not require invented threshold Authorization Events. | `CORE` |
| **G-100** | One time-limited delegation is evaluated at two different evaluation times. | Determine the expected Effect States only after the V1 expiration/time-source and evaluation-time policy is specified. | `OPEN` |
| **G-102** | A ComponentRevocation for C1 is received after D1's delegation without a direct causal edge between them. | Reverse semantic/effect dependencies trigger D1's re-evaluation under the relevant Root scope. | `CORE` |
| **G-106** | Two Events have independent causal ancestries but affect the same Component. | Evaluate their shared operational effects under defined precedence and scope without inventing a causal edge. | `CORE` |
| **G-113** | A new ComponentRevocation and an existing KeyDelegation lack a direct causal link but share the affected Component and Root scope. | Reverse semantic/effect indexes cause the delegation effect to be recalculated. | `CORE` |
| **G-117** | An ordinary Component remains `INCOMPLETE` without affecting the authoritative identity core. | The Global Identity State can remain `RESOLVED`; the Component stays separately unusable. | `CORE` |

### G. Resolution engine, propagation and termination

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-004** | A previously `READY` authority transition acquires an independently eligible conflicting candidate. | Resolution can change to `BLOCKED` without changing the original event's Verification State from `VALID`. | `CORE` |
| **G-008** | Two evaluators ingest the same finite authenticated evidence in different orders with the same TrustBootstrap and protocol parameters. | Their final protocol-defined verification, authorization, resolution and effect projections are equivalent. | `CORE` |
| **G-013** | The same finite graph is reconstructed under several reception and traversal permutations. | Each run terminates and derives the same final states; the formal termination argument remains to be completed. | `OPEN` |
| **G-014** | A finite graph contains a derived-resolution dependency cycle that cannot establish a well-founded authoritative result. | The engine terminates with dependent effects `BLOCKED`, not an unbounded oscillation or arbitrary `INVALID` classification. | `OPEN` |
| **G-090** | An unrelated ordinary Component/Event is `BLOCKED`, but the accepted genesis and authoritative core are uniquely resolved. | The Global Identity State may remain `RESOLVED`; unrelated ordinary effects are tracked separately. | `CORE` |
| **G-092** | Full evidence for the same graph arrives under different permutations. | Reconstructed Resolution and Effect States match after all evidence is evaluated. | `CORE` |
| **G-107** | An incremental reverse-dependency propagation engine and a complete rebuild process the same graph after a revocation/transition. | Both derive identical final states of affected Events and Components. | `CORE` |
| **G-108** | A cycle exists only in derived resolution conditions and prevents a well-founded authoritative decision. | Block the affected operational results and terminate; preserve cryptographically valid evidence and report the unresolved dependency. | `OPEN` |
| **G-115** | Full-graph reconstruction and incremental propagation process a graph with blocked/rejected authority branches. | Both yield equivalent final authorization, resolution and operational effects under identical inputs. | `CORE` |
| **G-128** | Two machines use different conforming reconstruction implementations on the same authenticated evidence and evaluation parameters. | They yield equivalent final protocol projections. | `CORE` |

### H. Multi-machine synchronization, duplication and withholding

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-034** | Authorization events arrive before their associated Recovery `OperationRequest` and are later verifiable. | After receiving all mandatory evidence, the same quorum and final result are reconstructed as under in-order ingestion. | `CORE` |
| **G-119** | Two machines ingest the same authenticated Event set in different orders. | With the same TrustBootstrap, protocol version and parameters, they eventually reconstruct equivalent final states. | `CORE` |
| **G-122** | The same authenticated Event or Authorization Event is retransmitted repeatedly between peers. | Store one logical event and count no duplicate quorum contributions. | `CORE` |
| **G-124** | Node A knows S_B; node B knows S_B plus independently eligible S_C, both for the same Root locus. | Local states may differ; once both possess identical authenticated evidence, they converge on the same conflict/result. | `CORE` |
| **G-127** | A peer intentionally withholds an otherwise eligible conflicting transition from a machine. | That machine may locally show `RESOLVED` without proof of journal completeness or irreversible finality. | `CORE` |
| **G-164** | Nodes receive the same eligible Recovery/Emergency candidate operations in different orders. | Under identical evidence and evaluation parameters, derive the same final independent candidate sets and conflicts. | `CORE` |

### I. Local Trust and genesis anchoring

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-131** | The accepted genesis remains locally `TRUSTED`, while concurrent Root transitions make current Root resolution `BLOCKED`. | Do not automatically revoke genesis trust; operational use remains blocked. | `CORE` |
| **G-132** | A different genesis claims the same Identity ID after the local TOFU anchor was accepted. | Do not silently replace the accepted genesis or silently continue its trust. | `CORE` |

### J. Research — Recovery governance exclusive frontier and Emergency escalation

| ID | Scenario / preconditions | Expected outcome | Status |
|---|---|---|---|
| **G-133** | Two independently eligible and sufficiently authorized `ADD_RECOVERY_AUTHORITY` operations target the same RC0 frontier. | Under the proposed exclusive Recovery model, establish `RECOVERY_GOVERNANCE_CONFLICT`; no implicit merge or arrival-order choice. | `RESEARCH` |
| **G-137** | M_A and M_B add distinct Recovery members from RC0, each with valid 2-of-3 authorization and independent eligibility. | Proposed exclusive model produces `RECOVERY_GOVERNANCE_CONFLICT` and blocks both resulting contexts. | `RESEARCH` |
| **G-138** | M_A has a complete 2-of-3 quorum, while M_B has only one eligible signature under RC0. | M_B remains `UNSATISFIED` and does not create a governance conflict solely by existing. | `RESEARCH` |
| **G-139** | Two distinct eligible RC0 governance operations propose exactly the same final membership and policy state. | Their distinct establishing Operation IDs remain separate exclusive candidates; no automatic deduplication or context fusion. | `RESEARCH` |
| **G-140** | M_B references the exact resulting Recovery Context established by M_A, not their shared ancestor RC0. | If M_A is applicable, M_B is a sequential descendant transition rather than a competing RC0 direct successor. | `RESEARCH` |
| **G-141** | A former RC0 quorum releases an independently eligible RC0 change after RC1_A was locally considered current. | Recompute the RC0 frontier, block descendants if contested and never automatically restore RC0. | `RESEARCH` |
| **G-142** | Recovery governance is `BLOCKED`, but ROOT_B was previously established by an independently applicable Root transition. | Do not retroactively invalidate ROOT_B solely because Recovery is contested; the Global Identity State may still be `BLOCKED`. | `RESEARCH` |
| **G-143** | `RECOVERY_GOVERNANCE_CONFLICT` is proven and the independently applicable EC0 Emergency quorum is satisfied. | `ESCALATED_RECOVERY` may establish a new Epoch only if Recovery-conflict escalation becomes a specified V1 trigger and all other requirements are met. | `RESEARCH` |
| **G-144** | Recovery signers hold partial commitments to incompatible RC0 operations. | Evaluate liveness failure if Emergency-style non-equivocation ledgers were introduced; no such Recovery ledger is currently required. | `OPEN` |
| **G-145** | M_A/M_B establish a Recovery governance conflict in E0, EC0 is independently applicable and ER1 has its complete Emergency quorum. | Under the proposed escalation trigger, ER1 may establish a fresh Epoch E1 if target-Epoch, exclusive-frontier and all other conditions pass. | `RESEARCH` |
| **G-146** | ER1 establishes E1 from authenticated historical Recovery-conflict evidence C0 in E0. | ER1's own success does not erase its historical eligibility evidence or cause a resolution-state oscillation. | `RESEARCH` |
| **G-147** | ER2 targets E1 but cites only the earlier E0 Recovery-conflict evidence C0. | The old conflict alone does not satisfy an escalation condition for E1; do not reinterpret historical C0 as a current-Epoch trigger. | `RESEARCH` |
| **G-148** | C0 is established but ER1 lacks one or more Emergency quorum signatures. | ER1 stays `UNSATISFIED` and cannot become `READY`. | `RESEARCH` |
| **G-149** | ER1 and an independently eligible, sufficiently authorized `MANAGE_EMERGENCY` transition both reference the same EC0 exclusive frontier. | Establish `EMERGENCY_GOVERNANCE_CONFLICT`; the Recovery conflict does not authorize bypassing Emergency exclusivity. | `RESEARCH` |
| **G-150** | After ER1 establishes E1, a ROOT_A `KeyDelegation` issued exclusively in E0 arrives late. | Do not transfer E0's ordinary permissions into E1; preserve the historical event and re-evaluate any actual dependencies. | `RESEARCH` |
| **G-151** | Later authenticated evidence defeats an independent eligibility prerequisite of ER1. | Deterministically re-evaluate ER1 and its resulting Epoch; do not assume irreversible local finality or automatically restore the predecessor Epoch. | `RESEARCH` |
| **G-152** | Two independently eligible RC0 `MANAGE_RECOVERY` operations lack a causal ordering relationship. | Under the exclusive model they compete at the same predecessor frontier and cause a governance conflict when both quorums are complete. | `RESEARCH` |
| **G-153** | M_B has an authenticated mandatory causal dependency on M_A but claims a direct RC0 governance successor alongside M_A. | The causal link alone does not prove M_A was `READY` or render M_B obsolete; apply the proposed exclusive-frontier conflict rule. | `RESEARCH` |
| **G-154** | M_B references M_A only semantically while both claim the same RC0 frontier. | Do not infer mandatory causal precedence or disqualify M_B solely from that semantic reference. | `RESEARCH` |
| **G-156** | ER2 targets E1 using only Recovery conflict evidence from E0. | Under target-Epoch binding, E0 evidence alone cannot justify ER2's escalation of E1. | `RESEARCH` |
| **G-159** | M_B causally acknowledges M_A yet both seek direct governance succession from RC0 and satisfy their independent requirements. | No automatic exclusion of M_B for causal acknowledgment; the proposed exclusive-frontier conflict remains. | `RESEARCH` |
| **G-160** | M_B references a valid descendant Recovery Context RC1_A established by M_A. | M_B is a sequential RC1_A transition, not a competing direct successor of RC0; it requires RC1_A's applicability. | `RESEARCH` |
| **G-161** | New eligible RC0 evidence blocks M_A and therefore RC1_A; M_B relies on RC1_A as predecessor. | M_B and its descendant effects cannot remain operationally applicable solely due to a previously cached `READY` RC1_A. | `RESEARCH` |
| **G-162** | ER2 targets E1 but uses an Emergency Context confined to E0. | Under the proposed strict target-Epoch binding, this is insufficient to authorize an E1 escalation, regardless of historical quorum. | `RESEARCH` |
| **G-165** | Three variants: (A) M_A and M_B both have full quorums under RC0, and M_B acknowledges M_A plus its quorum; (B) M_C also has a full RC0 quorum; (C) M_A fails independent eligibility while M_B remains verifiable. | (A) Acknowledgment does not remove M_B: proposed Recovery conflict; (B) all independently eligible direct candidates share the conflict locus; (C) M_A does not disqualify M_B merely because M_B referenced it, subject to mandatory dependency rules. No V1 causal-freshness exclusion. | `RESEARCH` |
| **G-166** | M_A is locally `READY` at RC0; later M_B arrives with complete valid quorum and independent eligibility for the same RC0 frontier. | Recompute: M_A and M_B become `BLOCKED`; prior authorization and authenticated evidence remain intact. | `RESEARCH` |
| **G-167** | M_C references RC1_A established by M_A; a late RC0 candidate now blocks M_A. | RC1_A loses current applicability; M_C and its derived descendant effects become `BLOCKED`, without erasing M_C's historical quorum. | `RESEARCH` |
| **G-168** | M_B arrives late at RC0 but is `UNSATISFIED` and has no complete quorum. | Its existence alone does not establish an eligible competing Recovery transition or force M_A to `BLOCKED`. | `RESEARCH` |
| **G-169** | M_B concerns a contested Recovery frontier exclusive to E0 after E1 was independently and validly established. | The E0 conflict remains historical and does not automatically block E1 absent a relevant dependency on its establishment. | `RESEARCH` |
| **G-170** | Different nodes receive M_A, M_B and dependent M_C in distinct orders. | With identical final evidence, trust anchor and evaluation parameters they derive the same conflicts, blocked contexts and effects. | `RESEARCH` |
| **G-171** | An eligible Recovery governance conflict blocks E0 and its Emergency quorum is unavailable or stuck in incompatible commitments. | The authoritative core remains `BLOCKED`; no automatic Emergency recovery, merger, or arbitrary Recovery branch selection occurs. | `RESEARCH` |
| **G-172** | M_E and ER1 reference EC0 and have their own independent quorums and eligibility criteria. | `EMERGENCY_GOVERNANCE_CONFLICT` | `RESEARCH` |
| **G-173** | M_E establishes EC1, and then ER2 uses EC1 to target E0. | Sequential succession is permitted if EC1 applies and the other conditions are met. | `RESEARCH` |
| **G-174** | ER2 was marked as `READY`, and then ER1 was found under EC0. | Reevaluation of EC0, EC1, ER2, and dependent epochs. | `RESEARCH` |
| **G-175** | EC0 and EC1 belong to E0, but ER1 is permitted under EC0, while ER2 is permitted under EC1. | Do not treat the two operations as direct candidates from the same context simply because their Epochs are identical. | `RESEARCH` |
| **G-176** | EC1 can no longer be established after an EC0 conflict has been identified. | An escalate that was historically authorized under EC1 ceases to apply without automatically losing its quorum. | `RESEARCH` |
| **G-177** | M_E and ER1 each have a 3-of-4 quorum within the same EC0 population. | At least two authorities have signed two exclusive transitions; retain evidence of ambiguity and detect the conflict according to the applicable rules. | `RESEARCH` |
| **G-178** | C0 appears on RC0, the applicable context of E0; ER1 targets E0 under an applicable Emergency authority. | C0 may be an acceptable climbing condition. | `RESEARCH` |
| **G-179** | C1 appears on RC1_X, but the transition that sets RC1_X is disputed on RC0. | C1 is not sufficient as an independent justification. | `RESEARCH` |
| **G-180** | RC1_X was established by a valid transition; two eligible operations challenge its boundary. | C1 may be an acceptable justification for E0. | `RESEARCH` |
| **G-181** | C0 relates to E0; EC1 is an applicable Emergency descendant of EC0 in E0; ER1 uses EC1. | Climbing remains permitted, subject to its other requirements. | `RESEARCH` |
| **G-182** | ER2 targets E1 but shows only a Recovery conflict belonging to E0. | The proof does not satisfy the E1 escalation condition. | `RESEARCH` |
| **G-183** | ER1 and then ER2, both of which are eligible under EC0 and target E0, are discovered one after the other. | `EMERGENCY_GOVERNANCE_CONFLICT`, with no priority set for ER1. | `RESEARCH` |
| **G-184** | A late proof reveals a conflict involving an ancestor transition of RC1_X, while an escalation depends on C1. | Reassessment of the relevance of C1 and dependent escalation. | `RESEARCH` |
| **G-185** | ER1 references two Recovery operations and authorization identifiers, but the required signatures are not available. | No complete historical quorum can be established based solely on these references. | `RESEARCH` |
| **G-186** | ER1 establishes E1 from E0, and then ER2 establishes E2 from E1. | Dependencies follow their ancestor Epochs, without circular references. | `RESEARCH` |
| **G-187** | E2 is becoming common, but ER2 depends on historical evidence of E1. | Evidence from E1 does not become inadmissible merely because E2 exists. | `RESEARCH` |
| **G-188** | C1 affects RC2; a later operation challenges an ancestor transition from RC0 to RC1. | `PrefixApplicable(RC2,E0)` is re-evaluated and is no longer set. | `RESEARCH` |
| **G-189** | ER1 was authorized on C1; a C0 conflict further upstream was subsequently discovered. | ER1 does not automatically replace C1 with C0. | `RESEARCH` |
| **G-190** | An ER1_B climb belatedly challenges ER1 under the same Emergency classification. | Reassessment of the E1 settlement and its descendants. | `RESEARCH` |
| **G-191** | A required prefix transition is missing, with no evidence of invalidity. | Prefix not defined; no automatic `INVALID`. | `RESEARCH` |
| **G-192** | Three successive epochs—E0, E1, and E2—each have valid Recovery and Emergency lineages. | Reconstruction in the order of the ancestors, without a cycle. | `RESEARCH` |
| **G-193** | A late conflict appears on an E0 Recovery ancestor on which ER1 and ER2 depend. | Deterministic reevaluation up to E2. | `RESEARCH` |
| **G-194** | E0's Global Identity State is `BLOCKED`, but its Emergency context applies independently. | A justified escalation may still be permissible. | `RESEARCH` |
| **G-195** | ER1 claims to use a conflict that belongs exclusively to its resulting Epoch E1 to justify its creation from E0. | Inadmissible justification; no circular document. | `RESEARCH` |
| **G-196** | Two independently eligible climbs claim the same Emergency boundary. | Conflict detected before an Epoch was selected. | `RESEARCH` |
| **G-197** | A required dependency on the Recovery prefix is missing. | Prefix not established; no automatic cryptographic invalidity. | `RESEARCH` |
| **G-198** | The same graph is reconstructed both in its entirety and incrementally, with different reception orders. | The same final result for the same evidence and parameters. | `RESEARCH` |
| **G-199** | ER1 loses its historical justification; another acceptable justification is discovered earlier in the process. | No automatic substitution of justification or implicit restoration of authority. | `RESEARCH` |
| **G-200** | A Recovery conflict and a Root conflict coexist in E0. | No implied invalidation or mutual termination. | `RESEARCH` |
| **G-201** | Two incompatible resolutions under separate Recovery Contexts of E0 are independently eligible. | `META_CONFLICT` without waiting for `READY`. | `RESEARCH` |
| **G-202** | A resolution under an E1 Recovery Context claims to resolve an E0 Root conflict. | Denial of this inter-Epoch authorization based on the candidate rule. | `RESEARCH` |
| **G-203** | ER_A is caused by a Recovery conflict, and ER_B by a `META_CONFLICT`; both are eligible under EC0. | `EMERGENCY_GOVERNANCE_CONFLICT` | `RESEARCH` |
| **G-204** | ER_A and M_E are claiming EC0; determining their eligibility requires knowledge of the current emergency context. | Avoiding circular dependency: evaluate the EC0 prefix before the boundary conflict. | `RESEARCH` |
| **G-205** | Three out of four authorities have signed ER1; the fact that this evidence was submitted late renders its justification inadmissible. | Commits retained; a new climb under EC0 may remain `UNSATISFIED`. | `RESEARCH` |
| **G-206** | A `CONFLICT_RESOLUTION` loses an eligibility condition after its Recovery context is contested. | Historical quorum maintained; dependent conflicts and escalations reassessed. | `RESEARCH` |
| **G-207** | Complete and incremental reconstruction of a graph containing Root, Recovery, Meta, and Emergency conflicts. | The same final result for the same evidence and rules. | `RESEARCH` |
| **G-208** | EC0, EC1, and EC2, followed by ER1 permitted under EC2 in E0. | Emergency prefix established prior to the ER1 assessment. | `RESEARCH` |
| **G-209** | A late operation challenges the EC0/EC1 transition. | EC1 and EC2 are no longer applicable; ER1 is being reassessed. | `RESEARCH` |
| **G-210** | M_E and ER1 are eligible under EC0. | `EMERGENCY_GOVERNANCE_CONFLICT`, with no operational priority. | `RESEARCH` |
| **G-211** | The E0 Recovery kernel is `BLOCKED`, but the E0 Emergency branch is independently applicable. | A Recovery hold is not enough to disqualify a climb. | `RESEARCH` |
| **G-212** | CR_A under RC0 of E0 and CR_B under RC1 of E0 are eligible and choose incompatible Root branches. | `META_CONFLICT`, despite the different contexts. | `RESEARCH` |
| **G-213** | CR_B under RC_NEW in E1 is attempting to resolve a Root conflict belonging to E0. | Inter-Epoch authorization denied. | `RESEARCH` |
| **G-214** | RC1 becomes contested after a resolution under RC1 was deemed applicable. | Reassessment of his lineage and eligibility, with the historical quorum maintained. | `RESEARCH` |
| **G-215** | An inter-Epoch resolution attempts to provide justification for escalation to the Epoch that authorizes it. | Circular dependency prohibited; no authority established. | `RESEARCH` |
| **G-216** | A Root `CONFLICT` and a Recovery governance conflict coexist in E0. | Distinct loci; no implicit cross-resolution or cross-invalidation. | `RESEARCH` |
| **G-217** | A Recovery context used by a Meta resolution is contested belatedly. | Reevaluation of the resolution and the Meta Conflict; historical quorum retained. | `RESEARCH` |
| **G-218** | Two escalations use the same EC; one is justified by Recovery, and the other by Meta. | `EMERGENCY_GOVERNANCE_CONFLICT` if both are independently eligible. | `RESEARCH` |
| **G-219** | K1 is established on a Root branch whose predecessor is still contested by K0. | K1 does not automatically constitute an independent justification for escalation. | `RESEARCH` |
| **G-220** | K0 is resolved by an enforceable decision, and then a Root K1 conflict appears under the selected branch. | The relevance of K1 is reassessed based on the applicable ancestry. | `RESEARCH` |
| **G-221** | A Root resolution for E0 references a Recovery context that belongs exclusively to E1. | Inter-epoch invariant failed; `INVALID` according to the candidate classification. | `RESEARCH` |
| **G-222** | The evidence needed to determine the Epoch of the Recovery context for a resolution is missing. | `INCOMPLETE`, without jumping to the conclusion that it is `INVALID`. | `RESEARCH` |
| **G-223** | The Epochs match, but the Recovery ancestor of the authorization context is blocked. | No automatic cryptographic invalidation; applicability and eligibility reassessed. | `RESEARCH` |
| **G-224** | An ER1 escalation based on a Meta Conflict loses its justification after the arrival of a parent Recovery conflict. | ER1 and its re-evaluated descendants; Emergency commitments not released.  | `RESEARCH` |
| **G-225** | Root, Recovery, Meta, and Emergency conflicts coexist in E0. | No implicit cross-domain arbitration; propagation is limited to dependencies. | `RESEARCH` |
| **G-226** | The same complex graph received in multiple orders and reconstructed either entirely or incrementally. | Identical results for the same evidence, rules, and parameters. | `RESEARCH` |
| **G-227** | K1 is located under ROOT_B, the establishment of which is contested by an unresolved K0. | `RootPrefixApplicable(ROOT_B,E0)` is not established; K1 does not independently justify an escalation. | `RESEARCH` |
| **G-228** | CR0 selects ROOT_B from K0 without a meta-conflict; K1 becomes eligible under ROOT_B. | The ROOT_B prefix can be established; a relevant Meta Conflict on K1 may justify an escalation. | `RESEARCH` |
| **G-229** | A late resolution that is incompatible with CR0 creates a Meta Conflict on K0. | The ROOT_B prefix and its descendant justifications have been reevaluated; historical quorums have been retained. | `RESEARCH` |
| **G-230** | A third Root sequence is discovered in K0, but CR0 remains applicable and selects ROOT_B. | No automatic blocking of ROOT_B; the existing resolution covers the entire K0 locus. | `RESEARCH` |
| **G-231** | ROOT_A, ROOT_B, and ROOT_C through admissible, non-overlapping successions. | Root prefixes are established sequentially. | `RESEARCH` |
| **G-232** | ROOT_B is established by `RECOVERY_ROOT_SUCCESSION`; its Recovery context then becomes invalid. | Reevaluation of the Root prefix and related effects; no automatic invalidation of the historical quorum. | `RESEARCH` |
| **G-233** | Two root entities use the same public key but originate from different transitions. | Lineage identities and distinct conflict loci. | `RESEARCH` |
| **G-234** | E1 replaces E0, even though a historical Root prefix for E0 was in use. | The replacement of the Epoch does not, in and of itself, make this prefix historically unacceptable. | `RESEARCH` |
| **G-235** | A CR0 resolution selects S_A from K0; a motor waits for S_A to be `READY` before evaluating CR0. | This circular dependency is not allowed; the independent eligibility of S_A must be sufficient to evaluate CR0. | `RESEARCH` |
| **G-236** | Eligible Recovery, Root, and Meta conflicts are present in E0 and provide Emergency justifications. | Evidence from the lower domains is evaluated before the dependent Emergency boundaries are resolved. | `RESEARCH` |
| **G-237** | M_E derives EC1 from EC0; ER1 is a competing candidate under EC0, but its Meta justification requires several reconstruction steps. | The engine does not mark EC1 as applicable until it has determined the eligibility of ER1. | `RESEARCH` |
| **G-238** | CR0 selects a Root transition that is independently eligible but not yet `READY`. | The resolution can be evaluated without requiring that the Root it is intended to establish be applicable beforehand. | `RESEARCH` |
| **G-239** | A late proof creates an ancestor Meta Conflict and affects two descendant Epochs. | Deterministic reconstruction of dependencies, without circular references back to downstream effects. | `RESEARCH` |
| **G-240** | A finite graph contains a cyclic component only in its derived dependencies, with no rule that allows for a sound resolution. | Termination with blocking of the affected effects, without arbitrary cryptographic invalidation. | `RESEARCH` |
| **G-241** | A graph combines Recovery, Root, Meta, and Emergency boundaries, revocation events, and late proofs. | Equivalent full and incremental reconstructions for the same set of evidence and the same parameters. | `RESEARCH` |
| **G-242** | D1 is delegated, then immediately revoked by V1 under the same root. | D1 `REVOKED`; V1 does not require D1 to be `ACTIVE`. | `RESEARCH` |
| **G-243** | C1 has D1 and D2; a Component revocation targets C1. | C1 `REVOKED`; D1 and D2 `INACTIVE` without direct revocation. | `RESEARCH` |
| **G-244** | A Component revocation and a direct revocation target C1 and D1, respectively. | D1 `REVOKED`; the other C1 delegations are `INACTIVE`. | `RESEARCH` |
| **G-245** | ROOT_B reauthorizes C1 after a revocation issued by ROOT_A. | The revocation of ROOT_A does not automatically apply to D2 issued by ROOT_B. | `RESEARCH` |
| **G-246** | ROOT_A becomes inapplicable after a late submission of evidence. | Effects recalculated; no permissions were automatically re-enabled. | `RESEARCH` |
| **G-247** | A Component that was historically `VALID` loses its current Root after succession. | Its identity remains historically valid; its permissions are reevaluated. | `RESEARCH` |
| **G-248** | Two events have a cyclic semantic relationship without a mandatory causal dependency. | No `INVALID` classification based solely on the semantic cycle. | `RESEARCH` |
| **G-249** | One implementation makes the applicability of a revocation dependent on the `ACTIVE` status of its target. | Non-compliant circular dependency; the implementation must use layered reconstruction. | `RESEARCH` |
| **G-250** | Two operations are mutually dependent on each other's `READY` status, with no independent justification. | Applicability blocked; no automatic `INVALID`. | `RESEARCH` |
| **G-251** | An SCC has sufficient independent grounds to establish its findings of fact. | Do not block the entire SCC solely because of its cyclic structure. | `RESEARCH` |
| **G-252** | Two incompatible authoritative assignments satisfy a system of derived dependencies. | No arbitrary selection; unresolved result. | `RESEARCH` |
| **G-253** | A cycle involves only semantic references. | No `INVALID` errors or lockups caused solely by the cycle. | `RESEARCH` |
| **G-254** | An unresolved SCC affects a regular delegation, but not the authoritative core. | Non-active effect; Global Identity State may remain `RESOLVED`. | `RESEARCH` |
| **G-255** | Several SCCs and dependent components are being rebuilt under different acceptance orders. | Deterministic results for the same inputs. | `RESEARCH` |
| **G-256** | RR_X is authorized under RC0; M1 then establishes RC1. | RC0 quorum maintained; Root applicability subject to the cross-context policy to be defined (`OPEN`). | `RESEARCH` |
| **G-257** | A member who has retired in RC1 signs a Root succession in RC0. | Verify that the selected V1 policy does not inadvertently allow the dangerous reuse of legacy permissions (`OPEN`). | `RESEARCH` |
| **G-258** | RR_X under RC0 and S1 target the same ROOT_A instance. | Same Root locus if both are independently eligible. | `RESEARCH` |
| **G-259** | RR_X reference RC0 on a Recovery branch whose establishment is disputed. | The historical quorum is not sufficient to establish ROOT_X. | `RESEARCH` |
| **G-260** | RR_X has a quorum under RC0 and is targeting a Root instance established on an inapplicable Root branch. | No subordinate root authority is established by this quorum alone. | `RESEARCH` |
| **G-261** | An explicit continuity policy recognizes a legacy Root succession. | Check the cryptographic commitment, ancestry, conflicts, and the absence of circular authorization (`OPEN`). | `RESEARCH` |
| **G-262** | RR_X has a valid RC0 quorum; RC1 takes effect and removes one signatory. | RC0 quorum maintained; no root authority was acquired by this quorum alone. | `RESEARCH` |
| **G-263** | M1 references RR_X without having proof of a full quorum. | The identifier alone does not prove historical authorization. | `RESEARCH` |
| **G-264** | A continuity authorization has a valid `ROOT_SUCCESSION` quorum under RC1. | RR_X can satisfy this additional condition without automatically becoming `READY`. | `RESEARCH` |
| **G-265** | A continuity plan is approved only with `MANAGE_RECOVERY`. | No circumvention of the `ROOT_SUCCESSION` permission. | `RESEARCH` |
| **G-266** | A continuity authorization depends on an RC1 whose validity is being contested. | Authorization not applicable; this evidence does not establish root access. | `RESEARCH` |
| **G-267** | RR_X and S1 target the same Root; RR_X has a valid continuity. | Both eligible candidates are involved in the same `CONFLICT`. | `RESEARCH` |
| **G-268** | RC1 approves RR_X, and then RC2 is established. | Check the selected durability rule; currently `OPEN`. | `RESEARCH` |
| **G-269** | A previous CR_A resolution under RC0 contradicts a CR_B resolution under RC1. | Verify operational admission and participation in `META_CONFLICT`; `OPEN`. | `RESEARCH` |
| **G-270** | A ratification requires a lower permission level or management quorum than the target Root decision. | Insufficient ratification; no implied elevation. | `RESEARCH` |
| **G-271** | A Root sequence that is already applicable loses a continuity condition after a Recovery modification. | Rebuild the dependencies without invalidating their historical quorum or arbitrarily restoring the previous root. | `RESEARCH` |
| **G-272** | RR_X under RC0, ratified under RC1 and then RC2. | A continuity chain is established if all quorums, prefixes, and invariants are satisfied. | `RESEARCH` |
| **G-273** | RC2 takes effect without CONT2. | RR_X retains its historical quorum; RC2 admission is not specified in the strict model. | `RESEARCH` |
| **G-274** | A former, retired authority creates RR_Y under RC0 after M1. | RR_Y cannot establish the Root using only its RC0 quorum. | `RESEARCH` |
| **G-275** | CONT2 has only `MANAGE_RECOVERY`. | Insufficient ratification. | `RESEARCH` |
| **G-276** | New evidence challenges the determination of RC1. | CONT1 and CONT2 re-evaluated; no unfounded dependent effects. | `RESEARCH` |
| **G-277** | Two distinct Root successions are correctly ratified under the applicable context. | They are subject to the standard Root conflict rules. | `RESEARCH` |
| **G-278** | A normal `RootSuccession`, independent of Recovery, precedes M1 and then M2. | Recovery changes alone do not require ratification of this succession. | `RESEARCH` |
| **G-279** | RR_X was applicable; M2 takes effect before its new ratification. | Test the suspension of ROOT_B and propagation, without automatic restoration of ROOT_A. | `RESEARCH` |
| **G-280** | CR_A under RC0 and CR_B under RC1 select different roots. | Check historical eligibility, current admission, and `META_CONFLICT` — `OPEN` separately. | `RESEARCH` |
| **G-281** | M2 references only the Operation ID of RR_X, without proof of quorum or proper ratification. | No authoritative continuity can be inferred from the reference alone. | `RESEARCH` |
| **G-282** | From RC0 to RC1 with continuity from ROOT_B, without a new root. | ROOT_B remains applicable when there is sufficient evidence of continuity. | `RESEARCH` |
| **G-283** | RR_X, which is permitted under RC0, occurs after RC1 and competes with ROOT_B. | No former candidate may acquire a Root effect or a blocking ability without meeting the selected admission policy. | `RESEARCH` |
| **G-284** | A combined transition modifies RC0 and establishes ROOT_B, but a concurrent ordinary Root succession occurs. | Both conflict boundaries are handled correctly, without any implicit selection. | `RESEARCH` |
| **G-285** | M1 is permitted with `MANAGE_RECOVERY`, but not with `ROOT_SUCCESSION`. | M1 cannot use continuity to create or select a Root. | `RESEARCH` |
| **G-286** | ROOT_B has been established historically; any subsequent modification to Recovery is disputed. | Historical evidence remains, and the propagation does not arbitrarily restore ROOT_A. | `RESEARCH` |
| **G-287** | A CR_A root resolution under RC0 and an incompatible CR_B resolution under RC1 are discovered. | Consistency in the detection of `META_CONFLICT`, admissions, and Emergency justifications. | `RESEARCH` |
| **G-288** | The M1 removes a Recovery member without requiring additional root access. | M1 cannot replace or select ROOT_B. | `RESEARCH` |
| **G-289** | A checkpoint is allowed only with `MANAGE_RECOVERY`. | He has no root selection privileges. | `RESEARCH` |
| **G-290** | ROOT_B has a properly authorized Root checkpoint; RR_X appears late. | Check whether RR_X can be excluded based on an explicit rule, without affecting its historical verification. | `RESEARCH` |
| **G-291** | Two incompatible checkpoints are claiming the same root lineage. | No arbitrary choice; define the applicable conflict. | `RESEARCH` |
| **G-292** | A checkpoint protects ROOT_B, and then its original Recovery context becomes disputed. | Deterministic reevaluation of ROOT_B without artificial preservation. | `RESEARCH` |
| **G-293** | An already applicable `CONFLICT_RESOLUTION` selects ROOT_B; RR_X appears later. | The existing resolution continues to apply to the same matter, unless new evidence emerges that affects its applicability. | `RESEARCH` |
| **G-294** | M1 is attempting to modify RC0 without having the Root selection quorum required for the handover. | No applicable coordinated passage. | `RESEARCH` |
| **G-295** | H1 has both of its quorums and protects S1, establishing ROOT_B. | H1 has both of its quorums and protects S1, establishing ROOT_B. | `RESEARCH` |
| **G-296** | RR_X under RC0 arrives after H1 and claims ROOT_A. | Historical quorum maintained; applicable H1 selection covers the locus. | `RESEARCH` |
| **G-297** | CR_X, which is independently eligible, selects RR_X over H1. | Detect competition between Root decisions; do not let H1 win implicitly. | `RESEARCH` |
| **G-298** | Two different handovers claim RC0 with incompatible root checkpoints. | Apply the Recovery Only rule; no first come, first served policy. | `RESEARCH` |
| **G-299** | RC2 is established after H1, with no new Root decision. | Examine the historical persistence of H1 without systematic ratification. | `RESEARCH` |
| **G-300** | New evidence challenges the determination of RC1. | Re-evaluate H1, RC1, ROOT_B, and their dependencies. | `RESEARCH` |
| **G-301** | H1 selects a Root transition whose eligibility depends exclusively on the RC1 created by H1. | Reject circular dependency. | `RESEARCH` |
| **G-302** | H1 contains only the identifier for S1, without the necessary evidence of its independent authorization. | Do not automatically infer S1's eligibility. | `RESEARCH` |
| **G-303** | Two machines receive M1, the checkpoint permissions, and RR_X in different orders. | Same root selection and same final states, with identical proofs. | `RESEARCH` |
| **G-304** | A revocation or delegation under ROOT_B is evaluated after a change in the applicability of H1. | Reconstruction of dependent effects, without arbitrary reactivation. | `RESEARCH` |

## Review notes and unresolved decisions

- **No automatic causal freshness (G-043, G-048, G-153, G-159, G-165).** A candidate that causally acknowledges another candidate or its historical quorum is not automatically obsolete. Any stronger exclusion rule would require a separate normative decision.
- **Recovery governance frontier (G-133, G-137–G-143, G-152–G-154, G-159–G-161, G-165–G-171).** `RECOVERY_GOVERNANCE_CONFLICT` and its propagation remain a proposed V1 mechanism in the research note; the current mainstream RFC does not yet normatively define this conflict category.
- **Recovery/Emergency cross-Epoch escalation (G-143, G-145–G-151, G-156, G-162).** An exact target-Epoch binding and independent Emergency-context applicability are candidate rules; the admissibility predicate and termination proof require adoption/verification.
- **Cross-context Recovery Root succession (G-043, G-044, G-048, G-052, G-053, G-057, G-067, G-163).** Historical quorum satisfaction is not current applicability. The complete independent obsolescence/eligibility predicate remains incompletely specified; do not invent one.
- **Emergency authorization population (G-134, G-135).** The user has adopted a common signer population as a candidate V1 rule. Check its placement in the latest main RFC before treating G-134 as a conformance test.
- **Formal termination (G-013, G-014, G-108).** The draft specifies termination but the proof for finite derived-state graphs remains pending.
- **Cryptographic encoding and PoP (G-030, G-136).** Exact canonical Event IDs, signature coverage and non-circular proof-of-possession construction require RFC-KPT-0003.
- **Temporal semantics (G-100).** `KeyDelegation.Expires At` needs an explicit evaluation-time/clock trust policy before expected results can be asserted.
- **Overlap intentionally retained for traceability.** G-007/G-104 (cycles), G-080/G-111 (one authorization contribution per signer), G-109/G-120 (authorization before request), G-107/G-115/G-128 (reconstruction equivalence), G-114/G-123 (Event ID discrepancy), G-147/G-156 (old conflict evidence reused) and G-156/G-162 (distinct Epoch binding failures). They should share fixtures where possible; their IDs are retained.
- **Source limitation.** This editorial consolidation uses the earlier provided [RFC-KPT-0002](../RFC-KPT-0002.md) draft. It does not verify the separate research note because that file was not attached in this turn.

## Suggested implementation record

For automated execution, a test record may additionally include fixture IDs, asserted state projections, the set of authenticated evidence, `TrustBootstrap` identifier, Authority Epoch IDs, and evaluation parameters. Test IDs should remain stable when fixtures are added.
