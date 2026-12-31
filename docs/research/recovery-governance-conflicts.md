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

## 10. Cross-Domain Conflict Dependencies and Termination — Candidate V1 Rules

### Independent Conflict Evidence

Root, Recovery governance, Meta, and Emergency governance conflicts MUST be evaluated according to their own protocol-defined conflict loci and independent eligibility conditions.

The independent eligibility of a competing operation MUST NOT depend on that operation having become `READY`, on the selection of its competing branch, or on the absence of another independently eligible candidate.

Historical quorum satisfaction MUST remain distinct from operational applicability.

### Cross-Domain Authority Boundaries

A `RECOVERY_GOVERNANCE_CONFLICT` MUST NOT, solely by its existence, invalidate an unrelated Root transition or resolve a Root conflict.

A `MANAGE_RECOVERY` transition MUST NOT implicitly select, override, or revoke a `CONFLICT_RESOLUTION` decision solely by modifying Recovery governance.

A `CONFLICT_RESOLUTION` operation resolving a Root conflict within an Authority Epoch MUST obtain its authority from a Recovery Authority Context belonging to the applicable authority lineage of that Epoch.

A Recovery Authority Context established exclusively in a descendant Authority Epoch MUST NOT authorize a resolution of an ancestor-Epoch Root conflict without an explicitly specified cross-Epoch authorization mechanism.

### Emergency Authority Prefix

An Emergency Authority Context's independent authority-prefix applicability MUST be evaluated through its authenticated establishing ancestry, excluding the operational effects of the direct frontier candidates currently being evaluated.

Emergency candidate eligibility MUST NOT depend on selecting a winner among the same frontier's competing operations.

Distinct independently eligible and sufficiently authorized Emergency transitions sharing the same exclusive context frontier MUST be evaluated under `EMERGENCY_GOVERNANCE_CONFLICT`, regardless of their operation types or escalation evidence categories.

### Epoch-Establishment Dependency Direction

An Epoch-establishing `ESCALATED_RECOVERY` MUST depend only on independently reconstructible authority and escalation evidence attributable to its target predecessor Epoch and admissible authenticated ancestry.

Evidence established exclusively by the resulting descendant Epoch MUST NOT establish the escalation condition necessary to create that same Epoch.

A descendant Epoch MUST NOT authorize its own establishing operation or retroactively provide authority to establish its predecessor.

### Late Evidence and Irrevocable Emergency Commitments

A late-discovered Recovery authority conflict MAY cause the historical admissibility of an escalation condition to be re-evaluated.

Loss of an escalation operation's applicability MUST NOT erase its historical authorization quorum or automatically release Emergency signer commitments.

For V1, a different escalation OperationRequest referencing the same Emergency Authority Context MUST NOT reuse or transfer the prior operation's signer commitments.

A previously authorized escalation becoming inapplicable MAY leave insufficient uncommitted Emergency authorities to authorize a replacement operation.

This condition is an accepted candidate V1 availability and denial-of-service risk. The protocol does not guarantee successful recovery following such commitment exhaustion.

### Termination and Conflict Stratification

For every finite authenticated Event Graph, independent candidate eligibility, conflict detection, authority-frontier resolution, and operational effects MUST be evaluated in a well-founded dependency order.

Conflict detection MUST NOT depend on the operational selection whose applicability it determines.

The evaluation of an ancestor Epoch's historical escalation evidence MUST NOT depend on the operational effects of a descendant Epoch established using that evidence.

Prohibited authority-establishment cycles MUST NOT establish operational authority.

Unresolved derived dependency cycles MUST be handled under the applicable blocking rules without automatically classifying cryptographically valid Events as `INVALID`.

A complete proof of termination for all cross-domain Resolution and Effect dependencies remains required before normative adoption.

## 11. Emergency Prefix Applicability and Cross-Epoch Root Resolution — Candidate V1 Rules

### Emergency Prefix Applicability

`EmergencyPrefixApplicable(EC, E)` determines whether an Emergency Authority Context `EC` has an authenticated and historically applicable authority ancestry rooted in the Emergency Authority Context established at the beginning of Authority Epoch `E`.

The predicate MUST be evaluated relative to `E`, without requiring `E` to remain the globally current Authority Epoch.

For the initial Emergency Authority Context of `E`, prefix applicability depends on the admissible establishment of that Epoch and its founding Emergency Context.

For a descendant Emergency Authority Context, the predicate MUST establish:

- The exact predecessor Emergency Authority Context.
- The authenticated `MANAGE_EMERGENCY` transition establishing the descendant Context.
- Prefix applicability of the predecessor Context.
- The establishing operation's mandatory verification requirements, historical authorization quorum, independent eligibility and resulting-state invariants.
- The exclusive-frontier resolution of its predecessor Context, including all known independently eligible direct competitors.

The evaluation MUST exclude the operational effects of direct frontier candidates whose eligibility is currently being established.

A historical context MUST NOT lose prefix applicability solely because an applicable descendant Context or Authority Epoch was subsequently established.

An unresolved conflict at a required ancestor Emergency frontier MUST prevent the dependent descendant Context from acquiring applicable authority.

### Emergency Candidate Evaluation

An `ESCALATED_RECOVERY` candidate MUST establish the historical admissibility of its referenced Emergency authority prefix independently of its own resulting Authority Epoch.

Its escalation condition MUST be independently verifiable within the exact target predecessor Epoch.

Independent candidate eligibility MUST NOT depend on the candidate being `READY` or on the absence of another independently eligible candidate from the same Emergency frontier.

Competing sufficiently authorized and independently eligible candidates referencing the same Emergency Authority Context MUST be evaluated under `EMERGENCY_GOVERNANCE_CONFLICT`.

A blocked Recovery authoritative core MUST NOT, solely by its blocked state, invalidate an independently established Emergency authority prefix.

### Cross-Epoch Root Conflict Resolution

A `CONFLICT_RESOLUTION` operation MUST identify an exact Root Conflict ID and an exact immutable Recovery Authority Context authorizing its resolution.

The Authority Epoch of the referenced Recovery Authority Context MUST match the Authority Epoch of the predecessor Root authority instance defining the target Root conflict locus.

An Authority Context established exclusively in a descendant Authority Epoch MUST NOT provide authority to resolve a Root conflict belonging to an ancestor Epoch.

The existence of a descendant Authority Epoch MUST NOT, by itself, render an otherwise independently eligible historical resolution from the predecessor Epoch obsolete.

Distinct independently eligible `CONFLICT_RESOLUTION` operations MAY reference different historically applicable Recovery Authority Contexts within the same Authority Epoch.

When such resolutions target the same Root conflict and select mutually incompatible candidates, they MUST be evaluated under `META_CONFLICT`.

Historical authorization-quorum satisfaction MUST remain distinct from the authority-prefix applicability and independent eligibility requirements of each resolution.

The exact Verification versus independent-eligibility classification of a cross-Epoch authority-scope violation remains to be specified before normative adoption.

### Termination and Dependency Direction

An Emergency Authority Context MUST NOT depend on a transition that requires the operational effects of that same Context for its own establishment.

A Root conflict resolution MUST NOT obtain authority from an Authority Epoch whose establishment depends on the resolution being evaluated.

Historical escalation evidence MUST be evaluated before the operational applicability of the resulting Authority Epoch.

All authority-establishment and conflict-evidence dependencies MUST support a deterministic, well-founded reconstruction for finite authenticated Event Graphs.

A complete cross-domain termination proof remains required before normative integration.

## 12. Cross-Conflict Compatibility and Root-Locus Relevance — Candidate V1 Rules

### Independent Conflict Domains

Root succession conflicts, Recovery governance conflicts, Meta Conflicts, and Emergency governance conflicts MUST retain their distinct protocol-defined conflict loci and authority requirements.

The existence of a conflict in one authority domain MUST NOT automatically establish, resolve, merge, or invalidate a conflict in another domain.

Cross-domain propagation MUST follow actual authenticated authority and applicability dependencies.

### Conflict Evidence and Applicability

Historical conflict evidence MUST remain distinguishable from the operational applicability and escalation relevance of the associated conflict.

An operation's independent eligibility MUST NOT depend on its own `READY` state, the selection of its competing branch, or the absence of another eligible candidate at the same frontier.

Late authenticated evidence MAY change the eligibility or relevance of a derived conflict and MUST trigger deterministic re-evaluation of dependent resolutions and escalations.

### Root-Locus Historical Relevance — Open Predicate

When a `META_CONFLICT` is used as an `ESCALATED_RECOVERY` justification, the protocol MUST establish that its underlying Root conflict belongs to an admissible authority lineage of the exact target Authority Epoch.

A historical conflict concerning a Root authority instance whose required establishing ancestry is unresolved MUST NOT independently justify escalation solely through its descendants' authenticated signatures or historical authorization quorums.

The exact Root-authority ancestry and Root-conflict relevance predicates remain to be specified.

These predicates MUST NOT depend on the operational effects of the escalation they justify.

### Emergency Frontier Exclusivity

Distinct sufficiently authorized and independently eligible Emergency transitions referencing the same Emergency Authority Context MUST compete under the same exclusive frontier, regardless of whether their escalation justifications are Recovery governance conflicts or Meta Conflicts.

No priority MUST be assigned between escalation candidates solely according to their justification category.

An unresolved Emergency governance conflict MUST NOT be recursively resolved through the lower-level conflicts supplying its candidates' justifications.

### Cross-Epoch Verification Invariant — Candidate Classification

A `CONFLICT_RESOLUTION` operation MUST reference a Recovery Authority Context belonging to the Authority Epoch of its target Root conflict's predecessor Root authority instance.

A conclusively established mismatch between these immutable Epoch bindings SHOULD be specified as a mandatory event-type verification failure in V1.

Missing mandatory evidence MUST remain distinguishable from a conclusive mismatch.

A context whose historical binding is correct but whose authority ancestry becomes contested MUST be handled through independent eligibility and Resolution rules, not through retroactive cryptographic invalidation.

### Termination Requirements

The combined authority-dependency model MUST distinguish mandatory causal dependencies, historical authorization dependencies, independent conflict eligibility, frontier resolution, and operational effects.

Authority establishment MUST follow an authenticated and well-founded ancestry.

No derived conflict condition MUST require the operational effects of a transition whose independent eligibility depends on that same condition.

The complete cross-domain resolution model MUST terminate deterministically for every finite authenticated Event Graph.

Unresolved derived dependency cycles MUST remain subject to explicit blocking rules and MUST NOT automatically invalidate otherwise cryptographically valid Events.

A complete convergence and termination argument remains required before normative adoption.

## 13. Root Authority Prefix Applicability and Historical Meta-Conflict Relevance — Candidate V1 Rules

### Purpose and Scope

`RootPrefixApplicable(R, E)` determines whether an exact Root authority instance `R` has an authenticated and historically applicable authority ancestry originating from the founding Root authority instance of Authority Epoch `E`.

The predicate MUST be evaluated relative to the exact Authority Epoch and available authenticated evidence.

It MUST NOT require `E` to remain the globally current Authority Epoch.

Root authority instances MUST be distinguished by their authenticated establishing transitions, not solely by cryptographic key equality.

### Root Authority Establishment

For the founding Root authority instance of `E`, prefix applicability depends on the admissible establishment of that Epoch and its founding Root instance.

For a descendant Root authority instance `R`, established by transition `T` from predecessor Root authority instance `P`, the evaluation MUST establish:

- `RootPrefixApplicable(P, E)`.
- The exact authenticated Root-establishing transition `T`.
- The mandatory verification and authority-binding requirements applicable to `T`.
- The historical authorization quorum and Recovery authority dependencies, where `T` is a `RECOVERY_ROOT_SUCCESSION`.
- The independent eligibility and resulting-state requirements applicable to `T`.
- The resolution of the Root conflict locus defined by `P`.

Where `T` competes with another independently eligible Root-establishing transition targeting `P`, the resulting Root instance MUST NOT acquire applicable authority unless `T` is selected by an applicable protocol-defined Root conflict resolution.

An unresolved Root conflict or applicable Meta Conflict preventing the required selection MUST prevent the descendant Root instance from acquiring an applicable authority prefix.

### Independent Candidate Eligibility

The independent eligibility of a Root-establishing transition MUST NOT require its proposed resulting Root authority instance to be operationally applicable.

A `CONFLICT_RESOLUTION` operation MUST NOT require its selected Root-transition candidate to have already become `READY` in order to establish the resolution operation's independent eligibility.

Root conflict evidence, resolution eligibility, Meta Conflict detection, and Root-transition selection MUST be evaluated in a dependency order that does not require a selected branch to establish its own selection.

### Meta-Conflict Historical Relevance

`MetaConflictRelevant(M, E)` determines whether an authenticated `META_CONFLICT` `M` qualifies as an independently admissible escalation condition for Authority Epoch `E`.

The underlying Root conflict MUST belong to the exact target Authority Epoch.

The predecessor Root authority instance defining that Root conflict locus MUST satisfy `RootPrefixApplicable(P, E)`.

The underlying Root conflict evidence MUST establish the required independently eligible competing Root transitions.

At least two mutually incompatible `CONFLICT_RESOLUTION` operations MUST satisfy their mandatory verification, historical authorization, independent eligibility, authority-context, and Epoch-binding requirements.

Each resolution's Recovery Authority Context MUST satisfy the applicable historical authority-prefix and Epoch-scope requirements.

The evaluation MUST NOT require either conflicting resolution operation to become `READY`.

A Meta Conflict whose underlying Root conflict locus lacks an applicable Root authority prefix MUST NOT independently qualify as an escalation condition solely because its historical signatures or authorization quorums are valid.

### Historical Evidence and Re-evaluation

A Root conflict locus MAY remain identifiable even when its predecessor Root authority instance is not operationally applicable.

Historical authenticated events and legitimately established authorization quorums MUST remain preserved.

A later applicable descendant Root or Authority Epoch MUST NOT, by itself, invalidate an earlier historically applicable Root authority prefix.

Late authenticated evidence affecting an ancestor Root conflict, its applicable resolution, or a mandatory Recovery authority dependency MUST trigger deterministic re-evaluation of dependent Root prefixes, Meta Conflict relevance, and escalation eligibility.

A newly received Root-transition candidate MUST NOT automatically invalidate an existing applicable conflict resolution that already selects a candidate for the entire conflict locus.

An escalation operation MUST NOT automatically substitute a newly discovered Meta Conflict for the authenticated escalation evidence to which it is bound.

### Dependency Direction and Termination

Root authority-prefix applicability MUST be evaluated from authenticated predecessor Root instances toward descendant Root instances.

Root conflict resolution MUST be established before its selected resulting Root instance is treated as an applicable ancestor of further Root transitions.

The independent eligibility of a Root conflict resolution MUST NOT depend on the Root authority effects produced by that same resolution.

A Meta Conflict used as escalation evidence MUST NOT depend on the operational effects of the Authority Epoch established by that escalation.

The complete combined authority and conflict-resolution dependency graph remains subject to formal termination and deterministic-convergence verification before normative adoption.

## 14. Ordinary Operational Dependencies and Effect Stratification — Candidate V1 Rules

### Authority and Historical Identity

Ordinary operational effects MUST be reconstructed only after the applicable Root authority lineage and relevant Authority Epoch have been established.

Historical authentication of an `IdentityComponent` MUST remain distinct from its current operational eligibility and permissions.

A Root succession or change in current Root applicability MUST NOT, by itself, retroactively invalidate an otherwise correctly authenticated historical Component identity.

Ordinary Component creation, delegation, and revocation MUST NOT implicitly establish or modify protected Recovery or Emergency authority membership.

### Revocation Independence

The operational applicability of a `ComponentRevocation` MUST NOT depend on the current active permissions of the Component being revoked.

The operational applicability of a `DelegationRevocation` MUST NOT depend on its target `KeyDelegation` currently having Effect State `ACTIVE`.

Revocation applicability MUST instead be determined from mandatory verification evidence, exact authenticated authority scope, target binding, and applicable Root authority requirements.

An applicable `DelegationRevocation` MUST directly revoke only its exact target delegation.

An applicable `ComponentRevocation` MUST prevent dependent ordinary delegations from contributing active permissions within the applicable Root authority-instance scope, without classifying those delegations as directly `REVOKED` solely because their Component is revoked.

### Effect Evaluation Order

For a given Root authority-instance scope, the engine MUST evaluate:

1. Historical object and target authentication.
2. Applicable Root authority and issuer scope.
3. Revocation applicability.
4. Component-level operational restrictions.
5. Individual delegation effects.
6. Effective operational permissions.

The applicability of a revocation MUST NOT depend on the final effective permissions computed from the delegations that it may disable.

The presence of ordinary delegation and revocation events affecting the same target MUST NOT, by itself, establish an authority-governance conflict.

### Scope and Propagation

Revocations issued under one Root authority instance MUST NOT automatically transfer their operational effects into a successor Root authority instance.

Loss of applicability of a Root authority instance MUST cause dependent ordinary effects to be re-evaluated.

Loss of a revocation's operational applicability MUST NOT, by itself, reactivate permissions while the applicable authority lineage remains unresolved.

An unrelated unresolved ordinary Component, Delegation, or revocation MUST NOT, solely by its presence, block the authoritative Identity core.

### Derived Dependency Cycles

Semantic references and shared-target relationships MUST NOT be treated as mandatory causal dependencies merely because they connect the same Events.

A strongly connected component of the raw reference graph MUST NOT, solely by its existence, establish a prohibited dependency cycle.

Actual mandatory causal cycles MUST follow the protocol-defined Verification rules.

An unresolved cycle among genuinely required derived applicability dependencies MUST follow the protocol-defined deterministic blocking rules, without automatically invalidating otherwise cryptographically valid Events.

### Termination Requirement

Ordinary effect reconstruction MUST be stratified after the relevant authority-establishment and conflict-resolution facts.

Ordinary operational effects MUST NOT serve as unqualified prerequisites for establishing the protected authority transitions on which those same effects depend.

The combined reconstruction procedure MUST terminate deterministically for every finite authenticated Event Graph under the same protocol-defined evaluation parameters.

A complete termination and confluence proof remains required before normative adoption.

## 15. Derived Dependency Cycles and Deterministic Blocking — Candidate V1 Rules

### Dependency Graph Classification

The reconstruction engine MUST distinguish mandatory causal verification dependencies, derived authorization and applicability prerequisites, semantic references, and reverse propagation indexes.

A semantic reference or propagation relationship MUST NOT be classified as a mandatory dependency solely because it connects two protocol elements.

The derived dependency graph MUST identify protocol facts and their actual prerequisite relationships, including applicable Authority Epoch and authority-instance scope.

### Strongly Connected Components

For a finite authenticated Event Graph, the reconstruction engine MUST be capable of identifying strongly connected components within its derived prerequisite graph.

A component containing multiple mutually reachable nodes, or a self-dependent node, MUST be examined for circular applicability requirements.

The existence of a strongly connected component MUST NOT, by itself, establish cryptographic invalidity or an unresolved operational state.

Implementations MAY use Tarjan's algorithm, Kosaraju's algorithm, or an equivalent deterministic dependency-analysis procedure.

### Independent Grounding

A cyclic component MAY contain facts that are independently derivable through sufficient protocol-defined evidence or alternative derivation rules.

The engine MUST distinguish independently established facts from conclusions supported only through mutual circular assumptions.

A fact MUST NOT acquire authority solely because another fact in the same component assumes its applicability.

Where a protocol-defined independently sufficient derivation exists, the engine MUST evaluate the supported facts without requiring unrelated unresolved cyclic conclusions.

### Unresolved Derived Cycles

Where required derived applicability conditions form a circular dependency that cannot be resolved through independently sufficient evidence and protocol-defined rules, the affected operational decisions MUST remain non-applicable.

An affected operation whose applicability cannot be established MUST remain `BLOCKED`.

Effect States MUST retain their protocol-defined semantics. An unresolved dependency MUST NOT automatically establish `REVOKED`, `INACTIVE`, or `ACTIVE`.

A historical authorization quorum legitimately classified as `SATISFIED` MUST NOT be erased solely because a dependent Resolution calculation is cyclic.

A derived dependency cycle MUST NOT automatically reclassify cryptographically `VALID` Events as `INVALID`.

### Multiple Possible Resolutions

The reconstruction engine MUST NOT select one of several incompatible solutions to a cyclic derived dependency system solely according to processing order, cached state, Event IDs, or implementation-specific traversal order.

An operationally authoritative conclusion MUST have a uniquely determined, independently grounded justification under the applicable protocol rules.

Where the rules cannot establish such a conclusion, the affected result MUST remain blocked or otherwise non-applicable according to its state domain.

### Propagation and Global Identity State

Unresolved derived dependencies MUST affect only the protocol elements whose results depend upon them.

Unrelated authority and ordinary operational effects MUST NOT be blocked solely because another dependency component is cyclic.

The Global Identity State MUST be `BLOCKED` when an unresolved dependency prevents unique reconstruction of the authoritative Identity core.

The presence of an unresolved ordinary operational dependency MUST NOT, by itself, block an otherwise uniquely resolved authoritative core.

### Termination

The reconstruction engine MUST evaluate the finite graph of derived prerequisites in a dependency-respecting order.

Any cyclic component MUST be processed using a deterministic, terminating procedure that distinguishes independently grounded derivations from unsupported circular conclusions.

The engine MUST NOT rely on unrestricted oscillating updates between `READY`, `BLOCKED`, `REJECTED`, or Effect States.

For identical authenticated evidence, accepted `TrustBootstrap`, protocol rules, and evaluation parameters, conforming implementations MUST produce equivalent final projections.

A complete proof of these requirements remains necessary before normative adoption.

---

## 16. Recovery Root Succession Across Recovery Governance Changes — Security Review

### Historical Authorization

A `RECOVERY_ROOT_SUCCESSION` operation references an exact predecessor Root authority instance and an exact immutable Recovery Authority Context.

Its historical authorization quorum is evaluated under the referenced Recovery Authority Context.

Establishment of a descendant Recovery Authority Context does not, by itself, prove when the historical authorization signatures were created.

Event reception order and untrusted timestamps cannot establish this ordering.

### Authority Ancestry

Historical quorum satisfaction MUST remain distinct from operational applicability.

The establishment ancestry of the referenced Recovery Authority Context and the targeted Root authority instance must be independently reconstructed.

A quorum under an inapplicable Recovery authority lineage cannot independently establish current Root authority.

An operation must not acquire Root authority across an Authority Epoch boundary merely through signatures belonging to its predecessor Epoch.

### Stale Authority Risk

A Recovery Authority removed by a descendant governance transition may remain cryptographically capable of producing signatures verifiable under an ancestor immutable Recovery Authority Context.

If ancestor-context authorization remains sufficient for current Root succession eligibility without additional restrictions, removed authorities may retain an effective capability to authorize Root transitions within the same Epoch.

This is a potential authority-revocation safety risk, not merely an availability limitation.

Historical signatures alone do not establish whether their creation preceded or followed an applicable governance transition.

### Cross-Context Applicability — Unresolved

The protocol must explicitly specify whether and under what conditions a `RECOVERY_ROOT_SUCCESSION` authorized under an ancestor Recovery Authority Context remains independently eligible and operationally applicable after establishment of a descendant Recovery Authority Context.

Possible designs include unrestricted historical-context eligibility, a conservative current-context applicability restriction, or an explicit authenticated cross-context continuity mechanism.

The selected rule must reconcile historical authorization preservation, independent Root and Recovery governance, late evidence, non-circular reconstruction, and effective removal of protected authorities.

No policy is adopted by this research checkpoint.

### Required Security Property

A finalized V1 rule must not silently infer chronological authorization precedence from timestamps, reception order, or cached `READY` states.

It must not silently promote historical quorum satisfaction into current Root-transition authority.

The protocol must explicitly document the safety and availability consequences of the selected cross-context eligibility policy.

## 17. Protected Root Authority Continuity Across Recovery Contexts — Candidate V1 Design

**Status:** OPEN SECURITY DECISION — NOT NORMATIVE

### Security Objective

A historical authorization quorum under an ancestor Recovery Authority Context must not, by itself, establish continuing operational Root authority after a descendant Recovery Authority Context becomes applicable.

Historical quorum satisfaction and operational authority admission remain distinct.

The design must protect against reuse of permissions belonging to removed Recovery authorities without inferring unproven signature chronology.

### Affected Operations

The review applies to both:

- `RECOVERY_ROOT_SUCCESSION`, requiring `ROOT_SUCCESSION` authorization.
- `CONFLICT_RESOLUTION`, requiring `CONFLICT_RESOLUTION` authorization.

The protocol must preserve their distinct permissions, thresholds, target references, and conflict semantics.

### Candidate Explicit Continuity Authorization

A future protected continuity operation may explicitly authorize the continued operational admission of an exact historical Root-affecting OperationRequest under a descendant Recovery Authority Context.

Such a continuity operation would:

- Cryptographically identify the original Operation ID.
- Identify the exact original and confirming Recovery Authority Contexts.
- Identify the exact target Authority Epoch and Root authority instance or Root conflict locus.
- Require the permission and threshold applicable to the original Root-affecting operation, evaluated under the confirming Recovery Authority Context.
- Verify the original operation's historical authorization independently.
- Avoid requiring the original operation to have already become `READY`.
- Produce no independent Root-establishing transition or implicit Root branch selection.

A `MANAGE_RECOVERY` quorum alone must not substitute for the `ROOT_SUCCESSION` or `CONFLICT_RESOLUTION` quorum required by this mechanism.

### Authority Lineage

Continuity authorization must be evaluated through independently applicable Recovery authority ancestry.

The confirming context must belong to the correct Authority Epoch and applicable Recovery lineage.

An unresolved ancestor Recovery governance conflict must not be bypassed using continuity authorization.

An operation must not gain Root authority from a descendant Authority Epoch solely through a cross-Epoch continuity claim.

### Conflict Preservation

Continuity authorization must not implicitly select a Root branch or resolve a `META_CONFLICT`.

Distinct Root succession candidates admitted to the same Root conflict locus remain subject to ordinary Root conflict detection.

The impact of continuity requirements on historical `CONFLICT_RESOLUTION` independent eligibility, cross-context `META_CONFLICT` membership, and escalation relevance remains OPEN.

### Durability and Availability

The design must explicitly determine whether a continuity approval remains operationally effective after another Recovery governance transition.

Indefinite acceptance of approvals under former contexts may reintroduce stale-authority risks.

Requiring renewed approval after every context transition may cause previously applicable Root decisions and their dependent states to become non-applicable.

Neither behavior may be introduced silently.

### Cryptographic Boundaries

A mere reference to an Operation ID must not be treated as evidence of a complete historical authorization quorum.

Authorization Events issued under a new Recovery Authority Context must not be counted as ordinary authorization contributions under the original operation's different immutable context.

Any continuity operation must use a distinct, explicitly defined authorization procedure and non-circular authenticated identifiers.

Exact encoding, signature coverage, proof requirements, and continuity authorization semantics require separate specification.

### Integration Gate

Before normative adoption, the protocol must establish:

1. The exact continuity authorization mechanism and its required permission.
2. Its effect on independent eligibility and conflict participation.
3. Its durability across successive Recovery governance transitions.
4. Its effect on already applicable Root instances and descendant Epochs.
5. Its interaction with `META_CONFLICT` and historical escalation evidence.
6. A well-founded evaluation order without circular authority establishment.

The mechanism remains a candidate until these conditions are satisfied.

## 18. Root Authority Survival Through Recovery Governance Transitions — Candidate V1 Design

**Status:** OPEN SECURITY DECISION — NOT NORMATIVE

### Objective

The protocol must distinguish historical Root authority establishment from continued operational admission under changing Recovery Authority Contexts.

Historical authorization quorums MUST remain preserved. However, historical quorum satisfaction alone MUST NOT establish unrestricted continuing Root authority after Recovery governance changes.

### Candidate Chained Ratification

A Root-affecting protected operation MAY be considered for explicit continuity ratification under successive Recovery Authority Contexts within its owning Authority Epoch.

Each ratification must:

- Reference the exact original Operation ID and target authority or conflict locus.
- Reference its confirming Recovery Authority Context and owning Authority Epoch.
- Identify the preceding continuity evidence, where required by the selected chain policy.
- Require the original operation type's protected permission and threshold under the confirming context.
- Be independently authenticated and sufficiently authorized.
- Depend on the applicable Recovery authority prefix.
- Avoid requiring the original operation or resulting Root to have become `READY`.

For `RECOVERY_ROOT_SUCCESSION`, the required permission is `ROOT_SUCCESSION`.

For `CONFLICT_RESOLUTION`, the required permission is `CONFLICT_RESOLUTION`.

A `MANAGE_RECOVERY` quorum MUST NOT substitute for either permission.

### Exact Authority Preservation

A continuity ratification MUST NOT create an independent Root-establishing transition.

The original Root-establishing Operation ID and target Root authority instance must remain unchanged.

Ratification MUST NOT automatically select a competing Root candidate or resolve a `META_CONFLICT`.

### Context Changes and Availability

Under the strict chain model, every required Recovery Context transition introduces a new continuity requirement.

The absence of a required ratification may prevent continued operational applicability without invalidating historical authorization evidence.

This behavior may temporarily block a previously applicable Root and its dependent operational effects.

The protocol must explicitly reconcile this behavior with its existing prohibition against implicit Root revocation or branch selection by `MANAGE_RECOVERY`.

### Historical Conflict Evidence

Historical evidence of competing Root-affecting operations MUST remain distinguishable from current operational admission.

The precise effect of ratification requirements on independent candidate eligibility, Root conflict membership, `META_CONFLICT` detection, and escalation relevance remains OPEN.

### Security and Cryptographic Constraints

A reference to an Operation ID MUST NOT be treated as proof that its complete authorization quorum existed before a governance transition.

Claims of authenticated evidence precedence require an appropriate commitment to the actual signed evidence.

No ratification may derive authority from its own resulting Root or from an Authority Epoch established using that same ratification.

A later Recovery governance fork MUST trigger re-evaluation of dependent continuity chains.

### Integration Gate

Normative adoption requires a decision on:

1. Strict chained renewal versus independently authorized direct reauthorization.
2. Temporary loss of Root applicability during Recovery governance transitions.
3. Preservation and participation of historical Root and Meta Conflict evidence.
4. The exact cryptographic commitment and authorization format.
5. The interaction with the well-founded reconstruction and termination model.

No unconditional Root-survival or recovery-availability guarantee is established by this candidate design.

## 19. Transition-Committed Root Authority Checkpoint — Candidate V1 Design

**Status:** OPEN SECURITY DESIGN — NOT NORMATIVE

### Objective

A `ROOT_AUTHORITY_CHECKPOINT` is a proposed mechanism for protecting an exact Root authority transition during a Recovery Authority Context handover without requiring a new Root key or repeated ratification of every historical Root decision.

The mechanism MUST NOT be treated as an administrative acknowledgment or as proof of irreversible finality.

### Exact Root Frontier Binding

A checkpoint must identify:

- The owning Identity ID and exact Authority Epoch.
- The exact predecessor Root authority instance defining the protected Root frontier.
- The exact Root-establishing transition selected for that frontier.
- The Recovery governance handover to which the checkpoint is bound.
- The applicable immutable authorization context and mandatory evidence.

A Root ID or public key alone must not identify the protected authority instance.

### Separate Authorization Requirements

A coordinated Recovery handover and Root checkpoint must satisfy two independently evaluated authorization requirements:

- `MANAGE_RECOVERY`, authorizing the Recovery Context transition.
- A Root-selection authorization requirement, provisionally equivalent to `CONFLICT_RESOLUTION`.

Both authorization requirements must be satisfied under independently reconstructible applicable authority contexts.

A `MANAGE_RECOVERY` quorum alone must not authorize Root selection.

The exact multi-authorization representation remains to be specified.

### Prospective Root Selection

A checkpoint may select an independently eligible Root-establishing transition before every competing Root-transition candidate has been discovered.

The checkpoint's independent evaluation must not require the selected transition to have become `READY`.

An applicable checkpoint's selection must apply to the entire exact Root conflict locus, including subsequently discovered eligible candidates.

Historical signatures and authorization quorums of non-selected candidates must remain preserved.

The checkpoint must not create a redundant Root-establishing transition.

### Coordinated Applicability

A Recovery governance handover requiring a Root checkpoint must not establish its resulting Recovery Context as applicable before all mandatory checkpoint authorization and establishment conditions are satisfied.

The Root selection and Recovery Context handover must be reconstructed as a mutually consistent logical transition.

The checkpoint must not depend on authority established exclusively by the Recovery Context that the same handover creates.

The exact authenticated commitment structure must avoid circular Event IDs, Operation IDs, and derived Context IDs.

### Interaction with Root and Meta Conflicts

A checkpoint must not bypass existing applicable Root conflict resolutions or suppress independently eligible incompatible Root-selection evidence without an explicit protocol rule.

Incompatible checkpoint and `CONFLICT_RESOLUTION` decisions concerning the same Root frontier require a common, deterministic conflict policy.

Extending `META_CONFLICT` to such competing Root-selection decisions is a candidate approach, not an adopted rule.

No selection may be based on reception order, timestamps, arbitrary identifiers, or checkpoint operation-type priority.

### Historical Persistence

An applicable checkpoint may remain historically relevant after subsequent Recovery Context transitions without requiring repeated ratification solely because those descendant contexts exist.

Such persistence must not confer continuing authority to issue new Root decisions using superseded Recovery Context credentials.

A late ancestor Recovery governance conflict or other evidence affecting the checkpoint's establishment must trigger deterministic re-evaluation.

### Availability and Safety Boundaries

A checkpoint does not establish unconditional availability or distributed finality.

Incomplete authorization, conflicting Recovery governance transitions, incompatible Root-selection decisions, missing authenticated evidence, and compromised authorities may still prevent a uniquely applicable Root.

The protocol must distinguish an applicable checkpoint's Root-selection effect from historical evidence of candidate Root conflicts.

### Integration Gates

Before normative adoption, the protocol must specify:

1. Whether checkpoints are independent operations or mandatory components of selected `MANAGE_RECOVERY` transitions.
2. The exact double-authorization and authenticated-commitment construction.
3. Prospective Root selection without mandatory pre-existing conflict witnesses.
4. Checkpoint competition and interaction with `META_CONFLICT`.
5. The operational treatment of late ancestor-context Root decisions.
6. Applicability after subsequent Recovery Context transitions.
7. Acyclic dependencies between checkpoint authorization, Recovery governance and Root establishment.
8. Deterministic reconstruction and security consequences under delayed or withheld evidence.

No complete security, availability, termination or convergence proof is claimed by this candidate design.

## 20. Threat model and availability limitations

- A compromised or poorly coordinated Recovery quorum can intentionally create a conflicting governance fork, possibly blocking the authoritative core and dependent Recovery operations.
- A fork under an ancestor Recovery context can be disclosed late. Historical quorums remain preserved even when derived Resolution States change.
- A Recovery conflict does not automatically create an Emergency quorum. Unavailable signers, incompatible Emergency commitments, compromised trusted state, or Emergency governance conflicts can prevent recovery.
- The Emergency quorum is an independent protection against unilaterally converting a Recovery governance fork into a new Epoch. Recovery-controlled keys cannot simply assume Emergency permissions.
- An Emergency recovery may replace an uncompromised Root and interrupt ordinary operational permissions; explicit reauthorization may be necessary.
- A malicious peer may selectively withhold conflict evidence. Local `RESOLVED` does not prove complete evidence dissemination or irreversible finality.
- Re-evaluation can revoke **future operational applicability**, but cannot retroactively undo all external actions already performed while a branch was locally considered applicable.

## 21. Test coverage

The authoritative test inventory is [identity-graph-validation.md](../testing/identity-graph-validation.md) (G-001 through G-171). This research document references the following checkpoints without duplicating their entire fixtures:

| Test range | Focus |
|---|---|
| G-133–G-144 | Recovery governance concurrency, membership changes, quorum intersection, Emergency policy boundary, and unresolved forks |
| G-145–G-151 | Emergency escalation, target-Epoch binding, non-circularity, historical replay, independent Emergency authorization |
| G-152–G-164 | Mandatory versus semantic references, independent eligibility, context/Epoch lineage, absence of assumed obsolescence |
| G-165 | Causal acknowledgement does not by itself establish predecessor `READY` or disqualify the acknowledging candidate |
| G-166–G-171 | Late Recovery conflict evidence, descendant blocking, epoch isolation, deterministic convergence, and Emergency unavailability |
| G-171–G-199 | Historical Relevance and Prefix Applicability et Multi-Epoch Termination |

**Additional tests recommended before normative adoption:**

- Two competing Recovery operations produce identical resulting membership/policy values but distinct context-establishment IDs: same exclusive conflict locus.
- A third eligible governance candidate is disclosed after a conflict was already detected: same conflict identity; expanded candidate set.
- A Recovery conflict exists on an independently non-applicable historical branch: authenticated evidence is preserved but does not by itself justify replacement of the current Epoch.
- EC0 and EC1 are distinct Emergency contexts within Epoch E0; an escalated-recovery proposal referencing EC0 is assessed under the EC0 exclusive frontier rather than assumed eligible because it shares E0.
- A historical conflicting context under E0 is referenced by an operation targeting E1: no escalation based on that sole historical conflict.
- Incremental and full reconstruction of the same authenticated evidence yield equivalent final states, with no unresolved derived-condition oscillation.

## 22. Open design decisions and RFC integration gates

| Decision | Current disposition | Required before normative integration |
|---|---|---|
| Recovery direct-successor exclusivity | Preferred V1 model | Confirm as explicit governance rule and add conflict category |
| Additional causal-freshness filter | Excluded from candidate V1 | Preserve independent eligibility and mandatory dependency distinctions |
| Conflict ID construction | Candidate: exact Recovery predecessor frontier | Specify stable canonical identity independent of known candidate count |
| Historical conflict relevance to target Epoch | Candidate predicates defined — pending cross-domain validation | Finalize `PrefixApplicable` and `EmergencyPrefixApplicable`; verify historical authority lineage, Epoch binding, and cross-domain conflict eligibility without circular dependencies. |
| Eligible Emergency context under same-Epoch governance changes | **Open** | Reconcile with exclusive Emergency frontier, late candidates, and authority lineage |
| Escalation evidence/target-Epoch encoding | **Open** | Define exact authenticated references and no circular IDs |
| Conflict recovery mechanism | Prefer `ESCALATED_RECOVERY` | Decide whether this is the sole V1 recovery path and formally add the escalation condition |
| Termination and convergence | Conditional termination argument established — full proof pending | Formalize the well-founded dependency order; verify Root, Recovery, Meta, and Emergency conflict interactions; demonstrate termination and deterministic convergence for every finite authenticated Event Graph. |
| Enrollment/PoP and new-Epoch serialization | Depends on cryptographic specification | Check the applicable RFC-KPT-0003 constructions and canonical encoding |
| Accepted availability loss | Candidate accepted limitation | Explicitly document DoS, withheld evidence, delayed blocking, and external side effects |
| Emergency commitment exhaustion after late evidence | Accepted V1 availability limitation — high-priority V2 improvement | Document irreversible signer commitments, late-evidence denial-of-service scenarios, and the absence of guaranteed Emergency recovery. Investigate secure commitment cancellation or view-change mechanisms for a future protocol version. |

**Planned integration points in RFC-KPT-0002 (after approval):** Sections 7.11–7.12 (context/Epoch identity), 9.6 (conflict categories), 11 (historical authorization), 12 (eligibility and Resolution), 14 (new derived conflict category and identity), 15.7 (non-circular termination), 16.5 (Global Identity State), 17 (late-evidence synchronization), 18/20 (escalation and governance), and 21–22 (security limitations and invariants). Add references to G-133–G-171 without redefining test meanings.

---

**Review note:** This document consolidates the uploaded research note; additions concerning stable conflict identity, historical relevance and same-Epoch Emergency governance are explicit *review proposals*, not pre-existing decisions. Any apparent contradiction with subsequently revised RFC sections must be resolved against the user's latest normative RFC before adoption.
