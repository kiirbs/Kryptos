# Recovery Governance Conflicts — Candidate V1 Design

**Status:** RESEARCH — NOT YET NORMATIVE  
**Review:** Consolidated design checkpoint, 2026-11-12  
**Scope:** Recovery governance exclusivity, historical conflicts, late evidence, and candidate Emergency escalation.

> **Interpretation:** The RFC-style `MUST` and `MUST NOT` statements below express *proposed* V1 behavior only. They do not amend [RFC-KPT-0002](../RFC-KPT-0002.md) until this model is adopted and integrated consistently throughout that RFC. No implementation conformance is claimed.

## 1. Purpose and design decisions

The purpose of this research is to establish how competing Recovery Authority Context modifications are detected and how an independently authorized `ESCALATED_RECOVERY` might restore an authoritative Identity state without selecting or merging the competing Recovery branches.

The working decisions are:

- Recovery governance uses an **exclusive direct-successor frontier** for context-modifying operations.
- A conflict is a **derived graph condition**, not a new autonomous Identity Event.
- Distinct independently eligible, sufficiently authorized governance candidates referencing the same exact predecessor Recovery Authority Context are not automatically merged, even if their resulting state values are identical.
- A historical authorization quorum remains distinct from current operational applicability.
- No additional **causal-freshness exclusion rule** is introduced for V1.
- Emergency escalation is the preferred *candidate* exceptional recovery mechanism, but its exact admissibility predicate and its status as the sole V1 recovery path remain open.
- Availability loss and the possibility of late conflict discovery are explicitly accepted candidate V1 limitations; safety takes precedence over arbitrary branch selection.

## 2. Evaluation terminology and boundaries

**Recovery governance frontier:** The exclusive set of direct context-modifying transition candidates bound to one exact immutable **Recovery Authority Context instance ID**, including its establishing transition and Authority Epoch, not merely to equal membership/policy values.

**Historical authorization:** Quorum satisfaction assessed against the immutable Recovery Authority Context referenced by the operation. A legitimately established quorum does not disappear merely because a competing operation is subsequently received or the operation becomes `BLOCKED`.

**Independent candidate eligibility:** The operation satisfies mandatory Verification, applicable authorization-quorum, exact-context, Epoch-binding, operation-type, resulting-state-invariant, and independent lineage requirements **without requiring its own Resolution State `READY` or the selection of a competing candidate**. The exact independent-obsolescence predicate remains subject to the general RFC rules; causal acknowledgement alone is not such a predicate.

**Frontier relevance to an Epoch:** Whether an authenticated historical Recovery governance conflict actually affects a Recovery authority lineage relevant to the **target predecessor Epoch**. This is separate from the historical existence of the conflict and MUST NOT be inferred solely from `Global Identity State = BLOCKED`. The complete independent relevance predicate is an **open design decision**.

**Current operational applicability:** A subsequently derived Resolution/Effect outcome after eligible candidates have been assembled and the applicable conflicts evaluated. It must not be a prerequisite for establishing the same candidates' independent eligibility.

The categories `RECOVERY_GOVERNANCE_CONFLICT` and the proposed internal eligibility diagnostics do **not** introduce new Verification, Authorization, Resolution, or Effect States.

## 3. Recovery Governance Exclusive Frontier

For V1, each applicable Recovery Authority Context defines one proposed exclusive **direct governance successor frontier**. The only operations in this frontier are:

- `ADD_RECOVERY_AUTHORITY`
- `REMOVE_RECOVERY_AUTHORITY`
- `CHANGE_RECOVERY_POLICY`

These operations require `MANAGE_RECOVERY` permission under the **exact immutable predecessor Recovery Authority Context** they propose to modify.

`RECOVERY_ROOT_SUCCESSION` and `CONFLICT_RESOLUTION` MUST NOT participate in this governance frontier solely because they reference the same Recovery Authority Context. They use that context for historical authorization but have distinct operation targets and conflict loci.

Two or more **distinct**, sufficiently authorized and independently eligible direct governance candidates referencing the same predecessor Recovery Authority Context constitute a proposed `RECOVERY_GOVERNANCE_CONFLICT`.

Candidate eligibility and conflict detection MUST NOT require the candidates to have already become `READY`.

A candidate with an incomplete quorum, a conclusively invalid mandatory verification prerequisite, or a failed independent eligibility requirement MUST NOT, solely by its presence, establish this conflict.

The resulting contexts MUST NOT be automatically merged or chosen by Event reception order, timestamps, Event ID ordering, equivalent resulting membership/policy values, or a cached earlier `READY` decision.

A valid governance operation referencing the **resulting context established by an applicable predecessor operation** is a separate sequential transition, not a competing direct successor of that predecessor's context.

A blocked or contested resulting context MUST NOT become authoritative merely because a descendant operation referencing it has itself obtained a historical quorum.

## 4. Conflict identity and authenticated evidence

`RECOVERY_GOVERNANCE_CONFLICT` is a derived condition of the authenticated Identity Event Graph, not an autonomous Event Type.

**Candidate conflict-locus rule:** Its identity SHOULD be deterministically derived from the conflict category, owning Identity ID, exact predecessor Recovery Authority Context instance ID, and the Epoch to which that context belongs. It MUST NOT depend on the order of arrival or on an exhaustive list of known competing Operation IDs. The exact canonical encoding/hash construction is **not yet specified**.

The evidence establishing a particular conflict MUST identify or unambiguously reference:

- the exact predecessor Recovery Authority Context and its authenticated establishment evidence;
- at least two distinct, qualifying context-modifying Operation IDs;
- the required Authorization Events proving each operation's quorum under that exact context;
- the mandatory verification, authority-binding, and independent-eligibility evidence for each candidate;
- the owning Identity ID and predecessor Authority Epoch, derivable through authenticated references.

Adding a third independently eligible candidate to an existing conflict locus MUST NOT, by itself, generate a new conflict identity.

Evidence that a conflict historically existed MUST be distinguishable from evidence that the conflict **currently affects** the authoritative Recovery lineage of the target Epoch. A conflict in a rejected, blocked, or unrelated ancestor branch MUST NOT automatically justify an escalation of an otherwise independently resolved descendant Epoch.

**Open:** Specify a non-circular, deterministic predicate for the historical conflict's relevance to the targeted predecessor Epoch, including cases in which the conflicted predecessor context was itself established on a disputed branch.

## 5. Causal acknowledgement — no causal-freshness rule (G-165)

An authenticated reference by a Recovery context-modifying operation to another governance operation, including references to its Authorization Events, does not by itself establish that the referenced operation was operationally applicable.

For V1, causal acknowledgement alone MUST NOT disqualify an otherwise independently eligible Recovery governance candidate from its explicitly referenced predecessor Authority Context.

Distinct sufficiently authorized and independently eligible context-modifying operations referencing the same exclusive predecessor Recovery Authority Context remain competing direct governance candidates, regardless of authenticated causal acknowledgement between them.

An operation referencing an applicable resulting descendant Recovery Authority Context is evaluated as a separate sequential governance transition under that descendant context.

An operation that fails its independent eligibility requirements MUST NOT make another candidate obsolete merely because that candidate references it.

A semantic reference MUST NOT be silently promoted to a mandatory causal dependency. Genuine mandatory verification dependencies retain their protocol-defined invalidity or incompleteness propagation.

**V1 decision candidate:** Do not introduce a separate causal-freshness exclusion rule. Knowledge of an authorized proposal is not proof that the proposal became `READY` or established an authoritative successor context.

## 6. Late Recovery governance evidence and propagation

A previously applicable Recovery context-modifying transition MAY become `BLOCKED` when newly received authenticated evidence establishes a second sufficiently authorized and independently eligible direct successor of the same exclusive frontier.

Conflict evaluation MUST be independent of Event reception order, local storage order, and cached `READY` decisions.

An unresolved `RECOVERY_GOVERNANCE_CONFLICT` MUST block the competing governance transitions and all authority effects whose applicability depends upon selecting one of their resulting Recovery contexts.

Operations under a previously applicable descendant Recovery context MUST be re-evaluated if that context loses applicability. Their historical Verification and legitimately established Authorization States MUST remain separately preserved.

Blocking a transition MUST NOT automatically restore its contested predecessor context as current authority.

The conflict MUST NOT, by itself, invalidate an otherwise authenticated Root transition, revoke local trust, or invalidate unrelated Events. Nevertheless, where the **current target Epoch's** authoritative Recovery context cannot be uniquely reconstructed, the Global Identity State MUST be `BLOCKED`.

A historical Recovery conflict belonging exclusively to a predecessor Epoch MUST NOT, by itself, block an independently applicable descendant Epoch. If it undermines a mandatory establishment dependency of that descendant Epoch, the dependent states MUST be re-evaluated.

Previously executed external actions cannot necessarily be undone through graph reconstruction. V1 does not provide irreversible distributed finality.

## 7. Emergency escalation for Recovery governance conflict — candidate V1 design

### 7.1 Objective and boundary

An authenticated and relevant `RECOVERY_GOVERNANCE_CONFLICT` is a **proposed additional escalation condition** for `ESCALATED_RECOVERY`.

The escalation mechanism MUST NOT select M_A or M_B, merge their resulting contexts, or automatically validate previously blocked Recovery authority. It instead proposes a **new Authority Epoch**, with a new Root, Recovery Context, and Emergency Context established atomically while retaining the same Identity ID.

The operation MUST satisfy the existing Emergency quorum, exclusive-frontier, authority-context, Epoch, and resulting-state requirements. The existence of a historical Recovery fork does not authorize an escalation by itself.

### 7.2 Evidence and exact Epoch binding

A proposed Recovery-conflict escalation MUST cryptographically commit to an exact **target predecessor Authority Epoch** and the relevant Recovery conflict evidence.

The following must be independently reconstructible:

- the target predecessor Epoch and its owning Identity ID;
- the exact conflicting Recovery Authority Context instance and qualifying competing operations;
- the historical authorization and independent-eligibility proofs establishing the conflict;
- the relevance of that conflict to the target predecessor Epoch;
- the exact Emergency Authority Context whose quorum authorizes the escalation, including its establishing transition and Epoch attribution.

The Recovery conflict's predecessor Epoch, the Emergency authorization context's Epoch, and the escalation's target predecessor Epoch MUST agree. An ancestor-Epoch conflict MUST NOT independently authorize escalation of a different descendant Epoch.

**Important limitation:** Equal Epoch IDs alone are **not sufficient proof** that a referenced Emergency Authority Context is the uniquely applicable authorization frontier. Emergency governance transitions can establish a new Emergency Context *within the same Epoch*.

A proposed escalation from an ancestor Emergency Context and a separately sufficiently authorized `MANAGE_EMERGENCY` transition from that same context MUST be assessed under the existing exclusive Emergency governance frontier; the former MUST NOT be silently chosen or dismissed based merely on observed arrival order or a cached current context.

The full rule for independently establishing the applicable Emergency authorization lineage **prior to applying the candidate escalation's effects**, including same-Epoch Emergency context changes and concurrent candidates, remains an **open design decision**.

### 7.3 Independent Emergency authorization

A Recovery conflict MUST NOT, solely because it blocks the Global Identity State, prevent use of an Emergency Authority Context whose authority and relevant predecessor-Epoch lineage are independently established under the protocol.

However, Emergency applicability MUST NOT be assumed merely because an Emergency context is cryptographically well formed or historically authenticated.

The proposed escalation MUST establish its historical quorum under the exact referenced Emergency Authority Context and satisfy all applicable independent eligibility and exclusive-frontier requirements.

A sufficiently authorized competing Emergency transition MAY establish an `EMERGENCY_GOVERNANCE_CONFLICT`, preventing either transition from independently establishing the current authoritative result.

An unresolved Emergency governance conflict MUST NOT be bypassed by citing a Recovery governance conflict.

### 7.4 Non-circular historical evidence

The existence of the historical Recovery conflict MUST be determined from its authenticated predecessor context, candidate operations, quorum evidence, and independent eligibility without relying on either candidate becoming `READY`.

Its qualifying relevance to the targeted predecessor Epoch and the Emergency authority chain MUST be evaluated **without relying on the authoritative state produced by the same `ESCALATED_RECOVERY`**.

The escalation MUST NOT require `Global Identity State` to **remain** `BLOCKED` after it establishes the descendant Epoch.

Establishing the new Epoch MUST NOT erase the historical conflict or retroactively remove the independent evidence that justified the escalation.

The exact stratified dependency graph, including treatment of unresolved derived dependency cycles, still requires a termination/well-foundedness argument before adoption.

### 7.5 Replay and competing escalations

A retransmitted **identical** authenticated `ESCALATED_RECOVERY` OperationRequest has the same Operation ID and MUST NOT establish an additional Epoch.

An operation targeting Epoch E1 MUST NOT use a Recovery governance conflict belonging only to Epoch E0 as its sole escalation justification.

Two **distinct**, independently eligible, sufficiently authorized `ESCALATED_RECOVERY` candidates sharing an exclusive Emergency Authority Context frontier MUST be treated under `EMERGENCY_GOVERNANCE_CONFLICT` rules, even if one candidate was previously considered `READY` locally.

A previously observed descendant Epoch MUST NOT be treated as proof that a late candidate from the predecessor Emergency frontier was signed afterward. Proven causal obsolescence requires an independent protocol-defined basis, not reception time or an untrusted timestamp.

### 7.6 Resulting Epoch and historical permissions

When the escalation is operationally applicable, it MUST establish a new Authority Epoch, Root authority instance, Recovery Authority Context, and Emergency Authority Context atomically.

The Identity ID remains unchanged. Neither contested Recovery governance branch is selected or merged.

Ordinary permissions and protected memberships from the predecessor Epoch MUST NOT be implicitly inherited. New protected credentials and proof-of-possession evidence MUST satisfy the applicable enrollment and cryptographic-construction requirements.

The new Epoch's applicability remains relative to authenticated evidence currently available; it is not irrevocable distributed finality.

## 8. Emergency Authority Lineage and Concurrent Escalation

An `ESCALATED_RECOVERY` operation relying on a historical `RECOVERY_GOVERNANCE_CONFLICT` MUST identify an exact target Authority Epoch and an exact immutable Emergency Authority Context.

The referenced Emergency Authority Context MUST belong to the target Authority Epoch and MUST have independently reconstructible authenticated authority ancestry.

The existence of a valid historical Emergency Authority Context MUST NOT, by itself, establish its current operational applicability.

An Emergency Authority Context established by a descendant `MANAGE_EMERGENCY` transition MAY authorize an `ESCALATED_RECOVERY` targeting the same Authority Epoch, provided that the descendant Context is applicable and all independent escalation requirements are satisfied.

An `ESCALATED_RECOVERY` and a `MANAGE_EMERGENCY` operation referencing the same exclusive Emergency Authority Context MUST participate in the same Emergency governance frontier.

If both operations satisfy their historical authorization quorums, mandatory verification requirements, and independent eligibility conditions, they MUST contribute to an `EMERGENCY_GOVERNANCE_CONFLICT`.

A previously applicable descendant Emergency Authority Context MUST NOT, by itself, render a newly discovered candidate referencing its predecessor Context causally obsolete.

A late-discovered competing Emergency transition MUST trigger deterministic re-evaluation of the affected Emergency Authority Context lineage, descendant Epoch establishment, Resolution States, and operational effects.

The historical Recovery governance conflict used as escalation evidence MUST remain independently verifiable and MUST NOT depend on the resulting Epoch remaining operationally unresolved.

An unresolved Emergency governance conflict MUST NOT be bypassed through `ESCALATED_RECOVERY`.

No competing Emergency transition may be selected through Event reception order, timestamps, or previously cached `READY` decisions.

The exact independent eligibility and provable causal obsolescence predicates remain subject to formal specification before normative adoption.

## 9. Historical Conflict Relevance and Recovery Ancestry

### Historical Conflict Admissibility

An `ESCALATED_RECOVERY` operation relying on a `RECOVERY_GOVERNANCE_CONFLICT` MUST identify an exact target Authority Epoch and sufficient authenticated conflict evidence.

The referenced Recovery governance conflict MUST concern an exclusive Recovery Authority Context frontier belonging to the target Authority Epoch.

Membership in the same Authority Epoch MUST NOT, by itself, establish the historical relevance of the conflict.

### Recovery Authority Prefix

The predecessor Recovery Authority Context of the disputed frontier MUST have an authenticated and independently applicable authority ancestry within the target Authority Epoch.

The applicability of this authority prefix MUST be established without relying on the competing transitions at the disputed frontier or on the operational effects of the `ESCALATED_RECOVERY` operation being evaluated.

An unresolved conflict affecting an earlier mandatory authority transition in the Recovery ancestry MUST prevent a dependent descendant frontier from independently qualifying as an escalation condition solely through that descendant conflict.

Such a restriction MUST NOT erase historical events, invalidate legitimately satisfied authorization quorums, or prevent independent evaluation of an eligible conflict at an applicable ancestor frontier.

### Conflict Evidence

The escalation evidence MUST permit deterministic reconstruction of at least two distinct, sufficiently authorized and independently eligible Recovery governance candidates referencing the same exact predecessor Recovery Authority Context.

The evidence MUST include or unambiguously reference the authenticated operations, required Authorization Events, immutable Authority Context and mandatory eligibility dependencies.

References to unsigned or otherwise incomplete evidence MUST NOT be treated as proof of a completed historical authorization quorum.

The conflict evidence MUST NOT depend on either competing Recovery governance operation becoming `READY`.

A Conflict ID MUST identify the protocol-defined conflict locus deterministically. The discovery of additional eligible candidates at that locus MUST NOT, by itself, create a new Conflict ID.

### Epoch-Scoped Evaluation

Historical conflict relevance MUST be evaluated relative to the exact target Authority Epoch and its authenticated Recovery authority ancestry.

The evaluation MUST NOT depend on the target Epoch remaining the globally current Epoch after a successful escalation.

A historical conflict from an ancestor Epoch MUST NOT independently authorize escalation targeting a distinct descendant Epoch.

A distinct independently eligible escalation targeting the original predecessor Epoch MUST remain subject to the applicable Emergency exclusive-frontier conflict rules, even when a descendant Epoch was previously considered applicable.

### Re-evaluation

Late authenticated evidence affecting Recovery authority ancestry, conflict eligibility or Emergency authority applicability MUST trigger deterministic re-evaluation of dependent escalation operations and their resulting Epochs.

Historical evidence MUST remain preserved even when its eligibility as an escalation condition changes.

The evaluation MUST NOT introduce a dependency from the historical conflict predicate to the operational effects of the escalation that relies upon it.

### Formalization Requirements

Before normative adoption, the protocol MUST specify a well-founded Recovery authority-prefix applicability predicate and a deterministic conflict-relevance predicate.

These predicates MUST preserve the distinction between historical authorization, independent eligibility, conflict detection and operational applicability.

The resulting evaluation MUST terminate for every finite authenticated Event Graph.

### Recovery Authority Prefix Applicability — Candidate V1 Definition

#### Purpose and Scope

`PrefixApplicable(RC, E)` determines whether a Recovery Authority Context `RC` has an authenticated and historically applicable Recovery authority ancestry rooted in the Recovery Authority Context established by Authority Epoch `E`.

The predicate MUST be evaluated relative to the exact target Authority Epoch and the currently available authenticated Event Graph.

It MUST NOT depend solely on whether `E` is the globally current Authority Epoch.

#### Epoch Establishment

The initial Authority Epoch is rooted in the uniquely accepted and authenticated `IdentityBootstrap`.

A descendant Authority Epoch is rooted in the applicable epoch-establishing `ESCALATED_RECOVERY` operation.

For a descendant Epoch, the historical admissibility of its establishing operation MUST be established through the authenticated authority and escalation evidence of its predecessor Epoch.

This evaluation MUST NOT require the descendant Epoch to be globally current after subsequent Epoch transitions.

The Epoch ancestry used for this evaluation MUST be acyclic and deterministically reconstructible.

#### Recovery Context Establishment

For the initial Recovery Authority Context established by `E`, prefix applicability follows from the admissible establishment of that Epoch and its initial Recovery Context.

For any descendant Recovery Authority Context `RC` within `E`, the evaluation MUST establish:

- The exact authenticated `MANAGE_RECOVERY` operation establishing `RC`.
- The exact predecessor Recovery Authority Context `P` referenced by that operation.
- `PrefixApplicable(P, E)`.
- The establishing operation's mandatory verification requirements.
- Its historical authorization quorum under `P`.
- Its independent eligibility and resulting-state invariants.
- Its exclusive-frontier resolution relative to all currently known independently eligible competing direct successors of `P`.

An unresolved conflict at a required ancestor frontier MUST prevent the affected descendant Recovery Authority Context from having an applicable authority prefix.

A resulting Recovery Authority Context MUST NOT be used to establish the independent eligibility or authorization of its own establishing operation.

#### Conflict Frontier Boundary

When determining whether a `RECOVERY_GOVERNANCE_CONFLICT` at `RC` is an admissible escalation condition, `PrefixApplicable(RC, E)` MUST be evaluated without requiring the conflicting direct successor operations of `RC` to become `READY`.

The disputed successor operations MUST be evaluated separately for mandatory verification, historical authorization, and independent eligibility.

Their resulting Recovery Authority Contexts MUST NOT be required to become applicable in order to establish the conflict.

#### Historical Re-evaluation

The establishment of a descendant Authority Epoch MUST NOT, by itself, invalidate the historical authority prefix of its predecessor Epoch.

Late authenticated evidence affecting an ancestor Recovery or Emergency authority frontier MUST trigger deterministic re-evaluation of affected prefix applicability and dependent escalation eligibility.

A conflict whose predecessor Recovery Authority Context lacks an applicable prefix MUST NOT independently satisfy the escalation condition solely because its competing operations possess historically satisfied quorums.

An escalation operation MUST NOT automatically substitute a different historical conflict for the authenticated escalation evidence to which it is bound.

Missing mandatory prefix evidence MUST NOT, by itself, be interpreted as conclusive cryptographic invalidity.

#### Termination Requirement

The evaluation MUST follow authenticated Authority Epoch ancestry and Recovery Authority Context establishment dependencies.

Within an Epoch, a descendant Recovery Authority Context MUST depend only on previously established authority ancestry and independently evaluated transition evidence.

An Epoch-establishing escalation MUST depend on independently reconstructible evidence from its predecessor Epoch, never on the operational effects of the Epoch it establishes.

The protocol MUST prohibit circular authority-establishment dependencies.

A complete termination argument for the combined Identity resolution model remains required before normative adoption.

## 10. Threat model and availability limitations

- A compromised or poorly coordinated Recovery quorum can intentionally create a conflicting governance fork, possibly blocking the authoritative core and dependent Recovery operations.
- A fork under an ancestor Recovery context can be disclosed late. Historical quorums remain preserved even when derived Resolution States change.
- A Recovery conflict does not automatically create an Emergency quorum. Unavailable signers, incompatible Emergency commitments, compromised trusted state, or Emergency governance conflicts can prevent recovery.
- The Emergency quorum is an independent protection against unilaterally converting a Recovery governance fork into a new Epoch. Recovery-controlled keys cannot simply assume Emergency permissions.
- An Emergency recovery may replace an uncompromised Root and interrupt ordinary operational permissions; explicit reauthorization may be necessary.
- A malicious peer may selectively withhold conflict evidence. Local `RESOLVED` does not prove complete evidence dissemination or irreversible finality.
- Re-evaluation can revoke **future operational applicability**, but cannot retroactively undo all external actions already performed while a branch was locally considered applicable.

## 11. Test coverage

The authoritative test inventory is [identity-graph-validation](../testing/identity-graph-validation.md) (G-001 through G-171). This research document references the following checkpoints without duplicating their entire fixtures:

| Test range | Focus |
|---|---|
| G-133–G-144 | Recovery governance concurrency, membership changes, quorum intersection, Emergency policy boundary, and unresolved forks |
| G-145–G-151 | Emergency escalation, target-Epoch binding, non-circularity, historical replay, independent Emergency authorization |
| G-152–G-164 | Mandatory versus semantic references, independent eligibility, context/Epoch lineage, absence of assumed obsolescence |
| G-165 | Causal acknowledgement does not by itself establish predecessor `READY` or disqualify the acknowledging candidate |
| G-166–G-171 | Late Recovery conflict evidence, descendant blocking, epoch isolation, deterministic convergence, and Emergency unavailability |

**Additional tests recommended before normative adoption:**

- Two competing Recovery operations produce identical resulting membership/policy values but distinct context-establishment IDs: same exclusive conflict locus.
- A third eligible governance candidate is disclosed after a conflict was already detected: same conflict identity; expanded candidate set.
- A Recovery conflict exists on an independently non-applicable historical branch: authenticated evidence is preserved but does not by itself justify replacement of the current Epoch.
- EC0 and EC1 are distinct Emergency contexts within Epoch E0; an escalated-recovery proposal referencing EC0 is assessed under the EC0 exclusive frontier rather than assumed eligible because it shares E0.
- A historical conflicting context under E0 is referenced by an operation targeting E1: no escalation based on that sole historical conflict.
- Incremental and full reconstruction of the same authenticated evidence yield equivalent final states, with no unresolved derived-condition oscillation.

## 12. Open design decisions and RFC integration gates

| Decision | Current disposition | Required before normative integration |
|---|---|---|
| Recovery direct-successor exclusivity | Preferred V1 model | Confirm as explicit governance rule and add conflict category |
| Additional causal-freshness filter | Excluded from candidate V1 | Preserve independent eligibility and mandatory dependency distinctions |
| Conflict ID construction | Candidate: exact Recovery predecessor frontier | Specify stable canonical identity independent of known candidate count |
| Historical conflict relevance to target Epoch | **Open** | Formal non-circular admissibility predicate; distinguish historical evidence from operational impact |
| Eligible Emergency context under same-Epoch governance changes | **Open** | Reconcile with exclusive Emergency frontier, late candidates, and authority lineage |
| Escalation evidence/target-Epoch encoding | **Open** | Define exact authenticated references and no circular IDs |
| Conflict recovery mechanism | Prefer `ESCALATED_RECOVERY` | Decide whether this is the sole V1 recovery path and formally add the escalation condition |
| Termination and convergence | **Open** | Give well-founded evaluation argument and test derived cycles/late evidence |
| Enrollment/PoP and new-Epoch serialization | Depends on cryptographic specification | Check the applicable RFC-KPT-0003 constructions and canonical encoding |
| Accepted availability loss | Candidate accepted limitation | Explicitly document DoS, withheld evidence, delayed blocking, and external side effects |

**Planned integration points in RFC-KPT-0002 (after approval):** Sections 7.11–7.12 (context/Epoch identity), 9.6 (conflict categories), 11 (historical authorization), 12 (eligibility and Resolution), 14 (new derived conflict category and identity), 15.7 (non-circular termination), 16.5 (Global Identity State), 17 (late-evidence synchronization), 18/20 (escalation and governance), and 21–22 (security limitations and invariants). Add references to G-133–G-171 without redefining test meanings.

---

**Review note:** This document consolidates the uploaded research note; additions concerning stable conflict identity, historical relevance and same-Epoch Emergency governance are explicit *review proposals*, not pre-existing decisions. Any apparent contradiction with subsequently revised RFC sections must be resolved against the user's latest normative RFC before adoption.
