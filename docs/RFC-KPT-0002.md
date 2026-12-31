# RFC-KPT-0002
## Kryptos Identity Protocol

### 1. Status

Draft

---

### 2. Purpose

Define the Kryptos identity protocol.

---

### 3. Scope

This RFC specifies the Kryptos identity protocol. 

It defines:
- the Kryptos identity model;
- identity roots and operational components;
- authenticated identity events;
- the identity journal and event graph;
- event verification and resolution;
- current state reconstruction;
- propagation and re-evaluation rules;
- multi-machine synchronization;
- conflict detection and resolution;
- trust bootstrap and trust state management;
- the responsibilities of `IdentityStore` and `TrustManager`.

This RFC does not define:
- the binary `.kpt` container format itself;
- private key storage implementation;
- transport protocols;
- user interface behavior;
- network synchronization protocols.

---

### 4. Design Principles

- No redundant information
- Upward compatibility
- Separation of concerns
- Downward compatibility where possible
- Avoid inferable information
- Objects represent the concepts in the specification

---

### 5. Terminology

| Term | Description |
|------|-------------|
| `Identity ID` | Public identifier for an identity. |
| `Root` | Cryptographic identity authority. |
| `Component` | Operational key associated with an identity. |

---

### 6. Identity Model

#### 6.1 Identity ID

An Identity ID is a public, stable, and opaque identifier for an identity. 

It:
- is public.
- is non-secret.
- is stable.
- does not change during a Root rotation.
- must not depend on the current Root.

Identity ID is not a Root ID.
Identity ID is not a Component ID.

#### 6.2 Root

An Identity Root is a cryptographic identity authority. 

It has:
- `Root ID`
- `Public Key`
- `Algorithm`
- `Private Key`

Root private key MUST be secret and MUST NOT be stored in `IdentityStore`.

#### 6.3 Component

An Identity Component is an operational key associated with an identity:
- operational role
- permissions granted by delegation
- new component for a new key
- stable Component ID

#### 6.4 Trust State

A Cryptographic State is not a Trust State. 

Trust States are: 
- `UNKNOWN`
- `PENDING`
- `TRUSTED`
- `REVOKED`

These statuses are managed by `TrustManager`, not `IdentityStore`.

#### 6.5 Trust Change Indicator

Trust change indicators are:
- `UNCHANGED`
- `CHANGED`

They are used to track and report changes in the locally recognized trust or identity state.

---

### 7. Identity Objects

Global pattern: 
- Purpose
- Fields
- References
- Authority
- Validation
- Effects

#### 7.1 RootRecord

Definition:
- `Event ID`
- `Created At`
- `Root ID`
- `Algorithm`
- `Public Key`

Established the original Root for an identity. 
`RootRecord` is not necessarily the current Root.

The initial Root of an Identity is established by a self-authenticated `RootRecord`. The Root signs the canonical representation of its own `RootRecord`. Trust in the Root is established independently through `TrustBootstrap`.

The creation of an identity does not need to be validated by a global authority.

#### 7.2 RootSuccession

```text
    ┌──── SUCCESSION_OF <───┐
    ▼                       │
ROOT_A ->  SUCCESSION   -> ROOT_B
```

Definition:
- `New Root ID`
- `New Public Key`
- `New Algorithm`
- `Succession Type`
- `Effective At`
- `Context`

A Root MAY have multiple competing succession Events in the journal, but at most one successor branch may be selected as current.

Multiple valid competing successors create a `CONFLICT`.

For a `RootSuccession`, the Issuer MUST be the predecessor Root.

Normal Root Succession is represented by `RootSuccession` Event.

Recovery Root Succession is represented by `READY` `RECOVERY_ROOT_SUCCESSION` `OperationRequest`.

A protected `OperationRequest` directly produces its protocol-defined deterministic state transition when it becomes `READY`. 

No additional transition Event is created when that transition is fully derivable from the `OperationRequest` and its dependencies. 

Normal Root succession remains represented by a `RootSuccession` Event signed by the predecessor Root, whereas Recovery Root succession is represented by a threshold-authorized `RECOVERY_ROOT_SUCCESSION` `OperationRequest`. 

Both produce a common derived Root-transition relation used for state reconstruction and conflict detection.

**Root Authority Instance and Epoch Binding — Proposed V1 Rules:**

A Root ID identifies a cryptographic Root identity but MUST NOT, by itself, be treated as sufficient proof of current Root authority.

Every Root authority instance MUST be attributable to exactly one Authority Epoch and one authenticated establishing transition.

The establishing transition is determined as follows:
- For the initial Root, the accepted `IdentityBootstrap` establishing the Root referenced by its authenticated `RootRecord`.
- For a normally succeeded Root, the applicable `RootSuccession` Event.
- For a Recovery-established Root, the applicable `RECOVERY_ROOT_SUCCESSION` `OperationRequest`.
- For an Emergency-established Root, the applicable `ESCALATED_RECOVERY` `OperationRequest`.

A normal `RootSuccession` MUST cryptographically reference the exact establishing transition of its claimed predecessor Root authority instance.

The predecessor Root's Authority Epoch MUST be deterministically derivable from that authenticated reference and its causal ancestry.

The `RootSuccession` issuer MUST correspond to the public key of the referenced predecessor Root authority instance.

A valid signature by a historical Root MUST NOT, by itself, establish the issuer's current operational authority.

Normal `RootSuccession` and Recovery Root Succession MUST NOT establish a new Authority Epoch.

Only the accepted `IdentityBootstrap` and applicable `ESCALATED_RECOVERY` operations may establish Authority Epochs.

A `RootSuccession` whose mandatory predecessor-establishment evidence is missing MUST NOT become operationally applicable until that evidence is available and validated.

A `RootSuccession` MUST NOT acquire authority in a descendant Epoch solely because its issuer's cryptographic key remains historically valid.

Mutually incompatible Root-transition candidates MUST be evaluated according to their common predecessor authority instance and the applicable Root conflict-resolution rules.

A later-discovered, historically eligible Root-transition candidate MAY cause re-evaluation of relevant conflicts or epoch-establishment dependencies.

The protocol MUST NOT infer Root authority ordering from Event reception order or untrusted timestamps.

For the initial Root, the accepted `IdentityBootstrap` establishes its Epoch scope through its authenticated reference to the `RootRecord`. The `RootRecord` MUST NOT be required to include the Event ID of the `IdentityBootstrap` that references it.

Root authority-instance identity and Epoch attribution MUST be deterministically reconstructible from authenticated Event history.

**Recovery Root Succession Target Binding — Proposed V1 Rules:**

A `RECOVERY_ROOT_SUCCESSION` `OperationRequest` MUST cryptographically identify the exact predecessor Root authority instance it proposes to replace.

The authenticated `OperationRequest` representation MUST include an unambiguous Target Root Establishment Ref.

This reference MUST identify the authenticated establishing transition of the targeted predecessor Root authority instance.

The targeted Root authority instance, owning Identity ID, and Authority Epoch MUST be deterministically reconstructible from that reference and its authenticated causal ancestry.

**Authorization Context Independence:**

The Target Root Establishment Ref and the referenced Recovery Authority Context ID serve distinct purposes.

The Target Root Establishment Ref identifies the Root authority instance being replaced.

The Recovery Authority Context ID determines the eligible Recovery authorities, required permission, and applicable authorization threshold.

The Recovery Authority Context ID MUST NOT, by itself, be interpreted as an unambiguous reference to the targeted Root authority instance.

A `RECOVERY_ROOT_SUCCESSION` MUST satisfy the protocol-defined authority-context and Epoch eligibility requirements applicable to its target.

The predecessor Root MUST NOT be required to authorize or sign the Recovery Root Succession.

**Verification and Applicability:**

Missing mandatory evidence establishing the targeted predecessor Root authority instance MUST prevent the operation from becoming operationally applicable.

A conclusively invalid target-establishment reference MUST fail the applicable mandatory verification requirement.

A Recovery Root Succession MUST NOT become `READY` solely because its authorization quorum is satisfied.

**Conflict Participation:**

A sufficiently authorized and independently eligible `RECOVERY_ROOT_SUCCESSION` MUST participate as a Root-transition candidate at the conflict locus identified by its targeted predecessor Root authority instance.

It MUST participate in the same Root conflict locus as an independently eligible normal `RootSuccession` targeting that exact predecessor instance.

Conflict detection MUST NOT require the Recovery Root Succession to have already become `READY`.

An otherwise eligible Recovery Root Succession MUST NOT be classified as obsolete solely because another competing Root transition was previously considered `READY` under an incomplete local Event Graph.

Provably causally obsolete operations MUST NOT acquire operational authority.

**Resulting Authority:**

When a `RECOVERY_ROOT_SUCCESSION` becomes `READY`, it establishes a new Root authority instance whose Establishing Transition ID is the `OperationRequest`'s Operation ID.

A Recovery Root Succession MUST NOT establish a new Authority Epoch.

The resulting Root authority instance MUST retain the applicable predecessor Authority Epoch.

No redundant `RootSuccession` Event MUST be created for this transition.

#### 7.3 KeyDelegation

Definition:
- `Component ID`
- `Permission`
- `Issued At`
- `Expires At`
- `Context`

A `KeyDelegation` may remain historically valid while becoming inactive in the current state.

A delegation issued by a historical Root does not become invalid solely because that Root is no longer current.

#### 7.4 ComponentRevocation

Definition:
- `Component ID`
- `Reason`
- `Revoked At`
- `Context`

When applicable, a `ComponentRevocation` causes the current effect state of the referenced Component to become `REVOKED`.

The `REVOKED` status applies only to the operational eligibility of the Component within the scope of the issuing Root instance.

#### 7.5 DelegationRevocation

Definition:
- `Delegation ID`
- `Reason`
- `Revoked At`
- `Context`

When applicable, a `DelegationRevocation` causes the current effect state of the referenced Delegation to become `REVOKED`.

#### 7.6 ConflictResolution

Definition:
- `Event ID`
- `Created At`
- `Conflict ID`
- `Resolution Type`
- `Selected Event ID`
- `Context`

`ConflictResolution` is a protected operation represented by an `OperationRequest` whose Operation Type is `CONFLICT_RESOLUTION`.

The `OperationRequest` identifies:
- the Conflict ID to be resolved;
- the Selected Event ID identifying the selected transition candidate;
- the applicable Authority Context ID.

The required `CONFLICT_RESOLUTION` permission and authorization threshold are deterministically derived from the referenced Authority Context.

A `ConflictResolution` `OperationRequest` does not authorize itself.

When its required authorization quorum is satisfied, its dependencies and protocol invariants are verified, and no blocking higher-level conflict applies, the operation may become `READY`.

A `READY` `ConflictResolution` produces a deterministic branch-selection effect.

No additional `ConflictResolution` transition Event is created.

The selected and non-selected branches remain preserved in the immutable Identity Journal.

#### 7.7 IdentityComponent

Definition:
- `Component ID`
- `Algorithm`
- `Public Key`
- `Role`
- `Parameters`

An ordinary `IdentityComponent` Event MUST be issued by an applicable Root.

Protected Recovery and Emergency authority credentials MAY instead be established through their respective authorized governance operations or through an applicable epoch-establishing procedure.

Such establishment uses the common Component cryptographic identity model and MUST NOT create a redundant `IdentityComponent` Event.

#### 7.8 IdentityBootstrap

`IdentityBootstrap` is a unique authenticated genesis Event establishing an Identity's initial authoritative state.

It establishes atomically:
- the Identity ID;
- the initial Root, referenced through its authenticated `RootRecord`;
- the initial Recovery Authority Context;
- the initial Emergency Authority Context.

Initial authority members MUST provide the required proofs of possession of their corresponding private keys.

The bootstrap configuration MUST satisfy all protocol-defined minimum membership, permission and threshold-policy constraints.

The bootstrap is the only procedure allowed to establish the initial protected authority contexts without authorization from pre-existing authority sets.

Once the accepted `IdentityBootstrap` becomes `READY`, this exception is permanently closed.

Subsequent Root succession, Recovery governance and Emergency governance MUST follow their respective authorization rules.

`IdentityBootstrap` authentication does not establish external trust. Trust in the accepted genesis is established separately through `TrustBootstrap`.

An Identity MUST have exactly one accepted genesis. Competing genesis Events are handled according to the Genesis Conflict rules.

#### 7.9 OperationRequest

An `OperationRequest` is an authenticated Event proposing a protocol-defined protected operation.

Its Operation ID is its own Event ID.

An `OperationRequest` identifies:
- Operation Type;
- the operation's target and required references;
- protocol-defined operation parameters;
- the applicable immutable Authority Context ID.

The creator of an `OperationRequest` does not implicitly authorize the operation.

Proposal authority is distinct from execution authority. Unless an Operation Type explicitly restricts proposal authority, proposing an operation does not require the permission necessary to authorize its execution.

The required authorization permission and threshold MUST be deterministically resolved from the Operation Type and referenced Authority Context according to protocol rules.

The operation creator MUST NOT select or override its required authorization policy.

An `OperationRequest` becomes applicable only when its authorization requirements, causal dependencies, conflict-resolution conditions and protocol invariants have been satisfied.

When the operation becomes `READY`, it produces its protocol-defined deterministic Effect.

No additional transition Event is required when that Effect is fully derivable from the `OperationRequest` and its dependencies.

A context-modifying `OperationRequest` MUST be authorized using its referenced Authority Context, never its resulting context.

#### 7.10 Authorization

An `Authorization` is an independently authenticated Event representing the authorization of exactly one protected operation by one eligible authority.

Each Authorization Event:
- identifies exactly one Operation ID;
- identifies its issuing Component through the Event's Issuer;
- carries an independently verifiable cryptographic signature;
- is evaluated against the immutable Authority Context referenced by the associated `OperationRequest`.

An Authorization Event MUST NOT be interpreted as authorization for another Operation ID.

Only distinct, eligible Components with valid Authorization Events may contribute to the authorization quorum.

Multiple Authorization Events issued by the same Component for the same operation contribute at most once.

Authorization Events remain immutable and MUST NOT be marked as consumed.

Satisfaction of an authorization quorum does not itself make an OperationRequest `READY`. All remaining applicability conditions MUST also be satisfied.

The effect of authority revocation on authorization contributions is governed by the dedicated authorization and causality rules.

#### 7.11 Authority Context

An Authority Context is an immutable, canonically representable description of the complete relevant authority state of a protected authority domain.

It is a derived state, not an autonomous transition Event.

An Authority Context defines:
- the owning Identity ID;
- the authority domain (`RECOVERY` or `EMERGENCY`);
- the set of eligible authority Components;
- the protected permissions granted to those Components;
- the applicable Threshold Policies.

Threshold Policies are represented symbolically through protocol-defined policy types, including:
- `FIXED(k)`;
- `STRICT_MAJORITY`;
- `ALL_BUT_ONE`.

The effective threshold is deterministically derived from the applicable policy and number of eligible authorities.

An Authority Context MUST satisfy all minimum membership, permission and threshold-policy invariants applicable to its domain.

**Canonical Representation:**

The canonical representation MUST be deterministic and independent of Event reception order, storage order and implementation-specific data structures.

Authority members MUST be represented in a deterministic order based on their canonical identifiers.

Protected permissions and policy entries MUST likewise be canonically ordered.

All security-relevant state required to evaluate membership and authorization policies MUST be represented.

Redundant derived values SHOULD NOT be included when they are unambiguously computable from the canonical state.

The Authority Context ID is calculated using a cryptographic hash of the canonical authority-state representation with an appropriate cryptographic domain separator.

The exact binary encoding, algorithm identifiers, serialization version and hash construction MUST be specified normatively before interoperable implementations are finalized.

An Authority Context ID identifies authority state, whereas an Event ID identifies an Event.

These identifiers MUST NOT be conflated.

When an applicable context-modifying `OperationRequest` becomes `READY`, `IdentityStore` deterministically derives the resulting authority state and its Authority Context ID without creating a redundant state-transition Event.

**Authority Epoch Binding:**

Every Authority Context MUST be cryptographically bound to exactly one Authority Epoch.

The Authority Epoch ID is derived from the Event ID of the accepted `IdentityBootstrap` or the Operation ID of the applicable `ESCALATED_RECOVERY` operation establishing that Epoch.

The Authority Context ID MUST cryptographically commit to the Authority Epoch ID and the complete canonical authority state.

Epoch-establishing Events MUST contain the complete descriptions necessary to derive their resulting authority contexts, but MUST NOT contain resulting Authority Context IDs whose computation depends on the same Event's own identifier.

Resulting Authority Context IDs MUST be deterministically derived after the Epoch-establishing Event has been identified.

Authority Context modifications that do not establish a new Epoch MUST retain the existing Authority Epoch ID.

**Authority Context Instance Identity:**

The canonical representation of an Authority Context MUST include its Establishing Transition ID.

For an initial or epoch-established Authority Context, the Establishing Transition ID is the Event ID or Operation ID establishing the corresponding Authority Epoch.

For a context established by an applicable governance operation, the Establishing Transition ID is that operation's Operation ID.

Two Authority Context instances established by distinct transitions MUST remain cryptographically distinguishable, even when their membership, permissions and policies are identical.

A resulting Authority Context ID MUST be derived without circular dependencies on the identifier of its establishing operation.

#### 7.12 Authority Epoch — Proposed

**Authority Epoch Lifecycle — Proposed V1 Rules:**

**Definition:**

An Authority Epoch is a logical boundary identifying a generation of authoritative Identity state.

An Authority Epoch is derived from an authenticated epoch-establishing operation and is not represented by a separate Event Type.

**Epoch Establishment:**

The initial Authority Epoch is established by the uniquely accepted `IdentityBootstrap`.

Its Authority Epoch ID is the accepted `IdentityBootstrap` Event ID.

Each subsequent Authority Epoch is established by an applicable `ESCALATED_RECOVERY` `OperationRequest`.

Its Authority Epoch ID is the establishing Operation ID.

The existence of an identifiable epoch-establishing operation MUST NOT, by itself, make its resulting Epoch operationally applicable.

**Epoch Lineage:**

An `ESCALATED_RECOVERY` MUST reference the Emergency Authority Context authorizing its execution.

The predecessor Authority Epoch MUST be deterministically recoverable from that referenced Authority Context.

A resulting Authority Epoch MUST be linked to its predecessor through the authenticated establishing operation.

Epoch ancestry MUST NOT be determined by timestamps, reception order or numerical ordering of identifiers.

**Epoch Authority Boundary:**

An applicable `ESCALATED_RECOVERY` establishes a new Root, Recovery Authority Context and Emergency Authority Context as one atomic authoritative-state transition.

The resulting contexts MUST be cryptographically bound to the newly established Authority Epoch ID.

Events and authority contexts belonging exclusively to a predecessor Epoch MUST NOT implicitly acquire authority in the descendant Epoch.

Historical cryptographic validity MUST remain distinct from operational applicability.

Prior-Epoch authority MUST NOT silently regain operational authority within a uniquely resolved descendant Epoch.

**Exclusive Epoch Transitions:**

An `ESCALATED_RECOVERY` and any Emergency governance transition referencing the same Emergency Authority Context MUST participate in the same exclusive authority-transition frontier.

Distinct sufficiently authorized and independently eligible competing transitions from that frontier MUST NOT be automatically merged or selected.

Distinct sufficiently authorized `ESCALATED_RECOVERY` operations originating from the same Emergency Authority Context MUST be treated as competing epoch-establishing transitions.

Such conflicts MUST follow the protocol-defined Emergency governance conflict rules.

**Late Evidence and Re-evaluation:**

A resulting Authority Epoch is operationally applicable only while its establishing transition satisfies all applicable verification, authorization, causality and resolution requirements.

When newly received evidence establishes a conflicting eligible transition, the applicability of the affected Authority Epochs MUST be deterministically re-evaluated.

An Epoch previously considered applicable MAY cease to be the uniquely resolved current Epoch if conflicting evidence is subsequently discovered.

An unresolved epoch-establishment conflict MUST cause the affected authoritative identity state to become `BLOCKED`.

A contested descendant Epoch MUST NOT cause an automatic restoration of predecessor-Epoch operational authority.

**V1 Finality Limitation:**

Kryptos V1 does not provide unconditional distributed finality for epoch-establishing transitions.

An applicable Epoch is resolved relative to the currently known and validated Event Graph.

The protocol MUST NOT represent provisional local resolution as irreversible global finality.

**Epoch-Scoped Authority — Proposed V1 Rules:**

Every authority-bearing Event MUST be attributable to an unambiguous Authority Epoch and applicable authority lineage.

Protected `OperationRequests` inherit their Epoch scope from their referenced immutable Authority Context.

Root-authorized Events MUST be cryptographically bound, directly or through unambiguous authenticated references, to the Root authority instance and Authority Epoch under which their authority is claimed.

Possession of a historically valid Root or Recovery private key MUST NOT establish authority in a descendant Authority Epoch.

A historical Event MUST NOT acquire operational effects within a descendant Epoch unless an explicit protocol-defined transition independently establishes those effects under the descendant Epoch's authority.

A newly received predecessor-Epoch Event MAY affect historical state reconstruction or the applicability of an Epoch-establishing transition when it provides evidence relevant to that transition's mandatory dependencies or conflicts.

Predecessor-Epoch Events that do not affect the applicability of the current authoritative lineage MUST NOT, solely because they are received late, invalidate or block an otherwise resolved descendant Epoch.

The protocol MUST distinguish historical cryptographic validity, historical authority eligibility, and current operational applicability.

Epoch-scoped authority and event applicability MUST be deterministically reconstructed independently of Event reception order.

---

### 8. Identity Event Model

#### 8.1 Event Structure

> **Events are immutable historical facts.**

Verification state, resolution state, and current effect are derived states and are not part of the event content.

```text
KryptosEvent
├── Event ID
├── Event Type
├── Version
├── Identity ID
├── Created At
├── Issuer
├── Payload
└── Signature
```

- `Event ID`: identifier for an Event.
- `Event Type`: indicate the Event type.
- `Identity ID`: The ID of identity for which the event is valid.
- `Created At`: Creation timestamp.
- `Issuer`: Identifies the cryptographic authority that issued the Event.
- `Payload`: Content depends on the Event Type.
- `Signature`: Used to verify authenticity.

#### 8.2 Root-Issued Event Authority Binding — Proposed V1 Rules

Every ordinary Root-issued Identity Event MUST be cryptographically bound to an unambiguous Root authority instance.

This requirement applies to:
- `IdentityComponent`
- `KeyDelegation`
- `ComponentRevocation`
- `DelegationRevocation`

The authenticated Event representation MUST identify or unambiguously reference the establishing transition of the Root authority instance under which authority is claimed.

The issuer's cryptographic key MUST correspond to the Root established by that referenced transition.

The Authority Epoch ID of a Root-issued Event MUST be deterministically derived from its referenced Root authority instance and authenticated causal ancestry.

A Root-issued Event MUST NOT acquire authority in a descendant Authority Epoch merely because its issuer's signature is cryptographically valid.

A Root-issued Event MUST NOT use historical Root authority to modify or revoke operational state established exclusively under a descendant Authority Epoch.

Missing mandatory Root-establishment evidence MUST prevent the Event from becoming operationally applicable.

An issuer reference MUST NOT be interpreted as proof of the actual wall-clock time at which the Event was signed.

The operational persistence of ordinary Component and Delegation effects across Root succession MUST be governed by explicit protocol rules.

A Root authority-instance reference alone MUST NOT establish that an Event was issued before a competing or subsequent Root transition.

The exact authenticated reference encoding is defined by the Event serialization rules.

---

### 9. Identity Journal

#### 9.1 Event Graph

An Event Graph is a set of **immutable** authenticated events.

```text
IdentityEventGraph
├── Events
├── Dependencies
├── Dependents
├── Relations
└── Conflicts
```

The applicable dependency relationships MUST form a **Directed Acyclic Graph** (**`DAG`**). 
At least for the relationships used in causal resolution.

#### 9.2 References

References identify objects or events referenced by an Event.

References are type-specific and are defined by the Event payload.

Examples:
- `RootSuccession` references the previous Root and the new Root.
- `KeyDelegation` references the issuing Root and the delegated Component.
- `ComponentRevocation`/`DelegationRevocation` references the issuing Root and the revoked Component/Revocation.
- `ConflictResolution` references a Conflict and a selected Event.

A reference MUST identify an element belonging to the same Identity ID.

An unresolved reference does **not automatically** make an Event invalid.
If the referenced element is required but has not yet been received, the Event may remain `INCOMPLETE`.

#### 9.3 Dependencies

A dependency represents a logical prerequisite required to determine the state or applicability of an Event.

Dependencies are derived from the Event type and its references.

Examples:
- `RootSuccession` depends on the previous Root.
- `KeyDelegation` depends on the issuing Root and the referenced Component.
- `ComponentRevocation`/`DelegationRevocation` depends on the issuing Root and the referenced Component/Delegation.
- `ConflictResolution` depends on the referenced Conflict and selected Event.

A missing required dependency causes the dependent element to remain `INCOMPLETE` and/or `BLOCKED` until the required information is available.

A semantic reference does **not necessarily** imply a causal dependency.

The categories of dependencies and how they propagate are described in sections 9.4 and 15.6.

#### 9.4 Causality

**Causal Relationships:**

A causal dependency represents an authenticated prerequisite required to establish the provenance, authority, or mandatory verification of an Event.

Causal dependencies MUST be derived deterministically from authenticated Event content and protocol-defined rules.

Event reception order, local storage order, and untrusted timestamps MUST NOT establish causal ordering.

An authenticated reference to another Event MUST NOT, by itself, imply that the referenced Event was the current authoritative state when the referencing Event was actually signed.

**Reference Classification:**

The protocol MUST distinguish:
- Semantic references identifying related Events or objects.
- Mandatory causal dependencies establishing authenticated prerequisites.
- Derived resolution and applicability relationships.

A semantic reference MUST NOT automatically be interpreted as a causal dependency.

A derived resolution relationship MUST NOT be inserted into the mandatory causal dependency graph solely because an Event's current effect depends on a resolution decision.

**Dependency Verification:**

An Event whose mandatory verification dependencies are missing MUST remain `INCOMPLETE` until the necessary evidence becomes available.

An Event MUST NOT become definitively `VALID` while unresolved mandatory verification dependencies could still invalidate its causal ancestry.

A cryptographically valid signature does not, by itself, establish operational applicability.

**Derived Applicability:**

`Authorization` quorum satisfaction, conflict resolution, and revocation applicability MUST be evaluated as derived protocol conditions.

An Authorization Event MAY depend on the `OperationRequest` it authorizes, while the `OperationRequest`'s authorization state is independently derived from the set of valid applicable Authorization Events.

This relationship MUST NOT be treated as a causal cycle.

**Determinism:**

Causal ancestry and mandatory dependency validation MUST be independent of Event reception order.

For the same authenticated Event set, accepted `TrustBootstrap`, and protocol rules, conforming implementations MUST reconstruct equivalent causal relationships and derived applicability states.

#### 9.5 Branches — Proposed V1 Rules

A branch is a causally related portion of the authenticated Event Graph representing one possible line of historical or operational development.

An Event Graph MAY contain multiple branches.

The existence of multiple branches MUST NOT, by itself, constitute a protocol conflict.

Branches containing compatible ordinary Component, Delegation, or other non-exclusive operations MAY coexist, subject to their individual validity and applicability requirements.

**Authority Branches:**

Distinct Root-transition candidates referencing the same predecessor Root authority instance may establish competing Root authority branches.

A protected authority-transition branch MUST be identified through its authenticated establishing transition and applicable authority context or predecessor reference.

A descendant transition referencing the resulting authority instance or Authority Context of an earlier applicable transition is causally distinct from a competing direct successor of the same predecessor.

Historical branch membership MUST be distinguished from current operational applicability.

**Branch Resolution:**

An unresolved exclusive-authority conflict MUST prevent dependent competing branches from producing current operational effects.

Where an applicable protocol-defined resolution selects one competing Root branch, the selected branch and its dependents MUST be re-evaluated, while non-selected branches become `REJECTED` according to the applicable resolution rules.

An unselected or blocked branch MUST remain represented in the immutable Event Journal.

A later change in conflict-resolution evidence MAY cause previously selected or rejected branch effects to be re-evaluated.

**Determinism:**

Branch construction and causal ancestry MUST NOT depend on Event reception order, timestamps, or local storage order.

Branches MUST NOT be implicitly merged when the applicable protocol rules require exclusive authority-transition selection.

The same authenticated Event Graph and trust anchor MUST produce equivalent branch relationships and derived states across conforming implementations.

#### 9.6 Conflicts — Proposed V1 Rules

A conflict is a derived condition of the authenticated Event Graph in which independently eligible operations or authority-transition candidates make mutually incompatible claims over the same protocol-defined conflict locus.

A conflict is not an autonomous Identity Event.

Conflict detection MUST be derived deterministically from authenticated Events, their mandatory references, authorization evidence, and protocol-defined eligibility conditions.

The presence of multiple Events, multiple branches, or incomplete operation proposals MUST NOT, by itself, establish a conflict.

**Conflict Categories:**

Kryptos V1 distinguishes:
- `CONFLICT`: incompatible Root-transition candidates originating from the same predecessor Root authority instance;
- `GENESIS_CONFLICT`: competing `IdentityBootstrap` Events claiming to establish the same Identity ID;
- `META_CONFLICT`: incompatible sufficiently authorized `ConflictResolution` operations targeting the same Root conflict;
- `EMERGENCY_GOVERNANCE_CONFLICT`: sufficiently authorized and independently eligible competing transitions sharing the same exclusive Emergency Authority Context frontier.

Each category MUST be evaluated according to its applicable eligibility, authorization, resolution, and escalation rules.

Conflict identity and membership MUST be deterministically derived from the applicable conflict locus and authenticated evidence.

**Conflict Applicability:**

An unresolved conflict MUST block the operations and protocol effects whose applicability depends on selecting an incompatible alternative.

A conflict MUST NOT automatically invalidate the cryptographic authenticity of its participating Events.

Unrelated Events or effects MUST NOT be blocked solely because another portion of the Event Graph contains a conflict.

A conflict affecting the authoritative identity core MUST affect the Global Identity State according to the protocol's state-reconstruction rules.

**Conflict Resolution:**

Conflicts MUST NOT be resolved through Event reception order, timestamps, Event ID ordering, or arbitrary branch preference.

Only a resolution mechanism explicitly authorized for the applicable conflict category MAY select or replace its disputed authority state.

The existence of a resolution proposal or an incomplete authorization quorum MUST NOT, by itself, resolve or override a conflict.

**Re-evaluation:**

Late receipt of relevant authenticated evidence MAY introduce a newly detectable conflict or change the applicability of a previously resolved conflict.

Conflict detection, propagation, and dependent effects MUST be deterministically re-evaluated when relevant evidence changes.

A previously `READY` operation MAY become `BLOCKED` when a newly established conflict prevents its continued applicability.

Historical evidence and conflict participants MUST remain preserved in the immutable Identity Journal.

---

### 10. Verification — Proposed V1 Rules

#### 10.1 Verification States

Verification State represents the result of evaluating an Event against its mandatory structural, cryptographic, and protocol-defined verification requirements.

Verification State is distinct from Authorization State, Resolution State, Effect State, and local Trust State.

| Verification State | Description |
|---|---|
| `UNVERIFIED` | The Event has not yet undergone sufficient verification to assign a conclusive or incomplete verification result. |
| `INCOMPLETE` | No conclusive verification failure has been established, but mandatory evidence required to complete verification remains unavailable or unresolved. |
| `VALID` | All mandatory verification requirements have been successfully satisfied using the required authenticated evidence. |
| `INVALID` | At least one mandatory verification requirement has conclusively failed. |

A cryptographically valid signature MUST NOT, by itself, establish current operational authority or applicability.

An Event MAY be `VALID` while its Resolution State is `BLOCKED` or `REJECTED`.

A protected OperationRequest MAY be `VALID` while its Authorization State is `UNSATISFIED`.

An Event's Verification State MUST NOT be interpreted as a local trust decision.

#### 10.2 Verification Requirements

An Event MUST be evaluated against the mandatory verification requirements applicable to its Event Type and protocol version.

These requirements include, where applicable:

- Structural validity and canonical representation requirements;
- Event identity and authenticated content integrity;
- Cryptographic signature verification;
- Identity ID and issuer binding;
- Mandatory authenticated references and verification dependencies;
- Causal dependency validity and causal-cycle restrictions;
- Event-type-specific mandatory verification invariants.

An Event MUST NOT become `VALID` while any mandatory verification prerequisite remains unresolved.

A mandatory verification prerequisite that is conclusively `INVALID` MUST cause the dependent Event to fail verification where the applicable protocol rule requires that prerequisite to be `VALID`.

A semantic reference or derived applicability relationship MUST NOT automatically be interpreted as a mandatory verification dependency.

Verification MUST NOT require an Event to have Resolution State `READY` unless an explicit protocol rule defines a distinct mandatory verification prerequisite without introducing a circular dependency.

Authorization-quorum satisfaction, current authority-context applicability, conflict-based branch selection, operational effect, and local trust MUST NOT be inferred solely from Verification State `VALID`.

#### 10.3 Verification State Transitions

Verification State MUST be monotonic.

The permitted transitions are:

```text
UNVERIFIED → INCOMPLETE
UNVERIFIED → VALID
UNVERIFIED → INVALID

INCOMPLETE → VALID
INCOMPLETE → INVALID
```

No other Verification State transition is permitted.

Once an Event becomes `VALID`, subsequently discovered resolution conflicts or changes in current operational authority MUST NOT, by themselves, change its Verification State to `INVALID`.

An Event MUST NOT be classified as `VALID` before completing all mandatory verification dependencies whose failure could invalidate it.

Verification State transitions MUST be independent of Event reception order, local storage order, and untrusted timestamps.

#### 10.4 Incomplete Events

An Event MUST remain `INCOMPLETE` when evidence necessary for mandatory verification is unavailable and no conclusive verification failure has been established.

Missing evidence MAY include:

- An authenticated Event referenced by a mandatory verification dependency;
- A required public-key or credential-establishment record;
- Mandatory proof material needed to verify an Event-type-specific invariant.

Receiving sufficient valid evidence MAY cause an `INCOMPLETE` Event to become `VALID`.

Receiving conclusive evidence of a mandatory verification failure MUST cause the Event to become `INVALID`.

An Event MUST NOT be classified as `INVALID` solely because required evidence has not yet been received.

Missing Authorization Events required only to satisfy an `OperationRequest`'s authorization quorum MUST NOT, by themselves, cause an otherwise verifiable `OperationRequest` to become `INCOMPLETE`.

#### 10.5 Invalid Events

An Event MUST be classified as `INVALID` when a mandatory verification requirement conclusively fails.

Examples include an invalid required signature, an invalid mandatory identity binding, or a prohibited causal dependency cycle.

An `INVALID` Event MUST NOT become `VALID`.

An `INVALID` Event MUST NOT contribute a protocol-defined operational effect or satisfy an authorization quorum.

The invalidity of an Event MUST propagate only through relationships explicitly defined as mandatory verification dependencies.

An invalid Event MUST NOT, solely by referencing the same authority, target, or conflict locus, establish an otherwise unsupported protocol conflict.

Invalid Events MAY remain stored as historical or diagnostic evidence, provided they are not treated as valid authoritative Events.

#### 10.6 Verification and Derived-State Independence

Verification State MUST remain separate from current authority eligibility, Authorization State, Resolution State, and Effect State.

A change in current authority lineage, authorization-context applicability, or conflict resolution MAY require re-evaluation of an Event's derived Resolution and Effect States without changing its Verification State.

A historically authenticated Event belonging to a non-selected authority branch MAY remain `VALID` while its current Resolution State is `REJECTED`.

A historically authenticated Event depending operationally on an unresolved authority branch MAY remain `VALID` while its current Resolution State is `BLOCKED`.

The applicable rules for dependency-state propagation, causal-cycle detection, and stratified reconstruction are defined in Sections 9.4, 15.5, 15.6, and 15.7.

---

### 11. Authorization — Proposed V1 Rules

#### 11.1 Authorization State

Authorization State represents whether a protected `OperationRequest` has obtained the authorization quorum required by its protocol-defined operation type and referenced immutable Authority Context.

Authorization State is distinct from Verification State, Resolution State, Effect State, and local Trust State.

| Authorization State | Description |
|---|---|
| `UNSATISFIED` | A sufficient quorum of valid, distinct, eligible Authorization Events has not been established from the available authenticated evidence. |
| `SATISFIED` | The required quorum of valid, distinct, eligible Authorization Events has been conclusively established under the referenced immutable Authority Context. |

Authorization State applies to protected `OperationRequests` that require threshold-based authorization.

It MUST NOT be treated as an additional mandatory state for ordinary Root-signed Events or for the initial `IdentityBootstrap`, which follows its separately defined genesis rules.

An `UNSATISFIED` state MUST NOT be interpreted as proof that sufficient Authorization Events cannot exist or will never be received.

#### 11.2 Authorization Evidence

Threshold-based authorization MUST be represented by independent authenticated `Authorization` Events.

Each Authorization Event MUST:

- Reference exactly one Operation ID;
- Identify its issuing authority Component;
- Carry an independently verifiable cryptographic signature;
- Be evaluated according to the immutable Authority Context referenced by the associated `OperationRequest`.

An Authorization Event MUST NOT authorize any `OperationRequest` other than the exact operation it references.

The creator of an `OperationRequest` MUST NOT be considered an authorizing authority solely because it created the operation.

An explicit Authorization Event is required for the creator to contribute to the quorum, even when the creator is independently eligible to authorize the operation.

Authorization Events MAY be received before their associated `OperationRequest`.

When mandatory evidence needed to verify an Authorization Event is unavailable, that Event MUST follow the applicable `INCOMPLETE` verification rules.

Only valid Authorization Events issued by distinct eligible authorities MAY contribute to an operation's authorization quorum.

A cryptographically correct signature MUST NOT count toward a quorum if its issuer lacks the required permission under the referenced Authority Context.

#### 11.3 Authority Context and Authorization Policy

Every threshold-authorized `OperationRequest` MUST reference an exact immutable `Authority Context ID`.

The applicable authority domain, eligible authority set, required permission, and authorization threshold MUST be deterministically established from:

- The Operation Type;
- The referenced immutable Authority Context;
- The applicable protocol-defined authorization rules.

An `OperationRequest` creator MUST NOT select, weaken, override, or replace its required authorization policy.

Authorization MUST be evaluated against the referenced Authority Context, not against an arbitrarily selected current or descendant Authority Context.

The applicable threshold MUST be derived from the policy defined by that context, including protocol-defined policies such as `FIXED(k)`, `STRICT_MAJORITY`, and `ALL_BUT_ONE`.

The resulting threshold MUST satisfy all applicable minimum-membership and authorization-policy invariants.

A protected operation modifying an Authority Context MUST be authorized under its referenced predecessor context, never under the resulting context.

The referenced Authority Context and its mandatory establishment evidence MUST be sufficiently authenticated and reconstructible before a quorum may be conclusively classified as `SATISFIED`.

#### 11.4 Quorum Computation

An authorization quorum MUST be computed from the set of distinct eligible authority Components that have produced valid Authorization Events for the exact Operation ID.

Each eligible authority Component MUST contribute at most one unit toward the quorum of a given operation, regardless of how many Authorization Events it produces for that operation.

Authorization Events with invalid signatures, incorrect Operation ID references, or insufficient authority under the referenced context MUST NOT contribute to the quorum.

An operation's Authorization State MUST remain `UNSATISFIED` until its complete required quorum has been established.

When sufficient valid and eligible Authorization Events have been established, the operation's Authorization State MUST become `SATISFIED`.

A quorum MUST NOT be classified as `SATISFIED` on the basis of unverified mandatory evidence or provisional assumptions about authority eligibility.

Quorum computation MUST be deterministic and independent of Authorization Event reception order, local storage order, and untrusted timestamps.

#### 11.5 Authorization and Operational Applicability

An `UNSATISFIED` protected `OperationRequest` MUST NOT have Resolution State `READY`.

An Authorization State of `SATISFIED` MUST NOT, by itself, cause an `OperationRequest` to become `READY` or produce operational effects.

A sufficiently authorized operation MUST additionally satisfy its applicable:

- Verification requirements;
- Mandatory causal dependencies;
- Independent authority-context and operation eligibility requirements;
- Conflict-detection and resolution requirements;
- Protocol-defined transition and resulting-state invariants.

A protected `OperationRequest` MAY remain `VALID` and `SATISFIED` while its Resolution State is `BLOCKED` or `REJECTED`.

Authorization-quorum satisfaction MUST NOT, by itself, select a competing Root branch, resolve a Meta Conflict, override Emergency governance exclusivity, or establish a new Authority Epoch.

The operational effect of a protected operation MUST be determined separately through the applicable Resolution and Effect rules.

#### 11.6 Historical Authorization and Authority Changes

A conclusively established authorization quorum is historical evidence of sufficient authorization under the referenced immutable Authority Context.

Once legitimately established, quorum satisfaction MUST NOT be retroactively reduced solely because:

- An eligible authority is later removed from a descendant Authority Context;
- The applicable authorization policy changes in a descendant Authority Context;
- The operation's current Resolution State becomes `BLOCKED` or `REJECTED`;
- A competing independently eligible transition or resolution is subsequently discovered.

An Authorization Event authenticated under a historical Authority Context MUST NOT be interpreted as proof that its signature was created before a subsequent governance transition.

A historical quorum MUST NOT imply that the operation remains operationally applicable in a descendant Authority Context or Authority Epoch.

An operation that is provably causally obsolete MUST NOT become operationally applicable, even when its historical quorum is `SATISFIED`.

An operation whose causal relationship to an authority-context change cannot be established MUST be evaluated according to the applicable independent eligibility, concurrency, and conflict rules.

Historical authorization evidence MUST remain distinct from current authority-context applicability and resulting operational effects.

#### 11.7 Competing Authorizations and Protected Authority Rules

Authorization Events MUST remain immutable and MUST NOT be treated as consumed, retracted, or erased when an authorized operation is evaluated.

The existence of Authorization Events for competing operations MUST NOT, by itself, establish a protocol conflict.

Conflict detection MUST follow the applicable protocol-defined eligibility and quorum requirements.

Two incompatible `ConflictResolution` operations targeting the same Root Conflict ID MAY establish a `META_CONFLICT` when both are independently eligible and sufficiently authorized, including when they reference different Recovery Authority Contexts.

Detection of such a Meta Conflict MUST NOT require either resolution to have become `READY`.

The existence of distinct sufficiently authorized exclusive Emergency authority-transition candidates referencing the same Emergency Authority Context MUST be handled according to the Emergency Governance Conflict rules.

A quorum that remains incomplete MUST NOT, solely by its presence, establish an Emergency Governance Conflict.

An Emergency authority signer's prohibition against authorizing competing direct transitions, its durable commitment requirements, and the associated availability limitations are defined in Sections 20.4 through 20.8.

Authorization equivocation MUST NOT be interpreted as an automatic branch-selection rule.

#### 11.8 Determinism and Evidence Preservation

Authorization-quorum reconstruction MUST be deterministic for the same authenticated Event set, accepted `TrustBootstrap`, immutable Authority Contexts, and protocol rules.

Conforming implementations MUST NOT derive different quorum results from Event reception order, local iteration order, storage order, or untrusted timestamps.

Newly received valid Authorization Events MAY cause an operation to transition from `UNSATISFIED` to `SATISFIED`.

Newly received conflicting evidence MAY change Resolution and Effect States without changing a legitimately established historical authorization quorum.

Authorization Events and the immutable contexts required to interpret them MUST remain available as historical evidence according to the Identity Journal retention rules.

The separation between verification, historical authorization, conflict detection, authority resolution, and operational effects MUST follow the stratified reconstruction rules of Section 15.7.

---

### 12. Resolution — Proposed V1 Rules

#### 12.1 Resolution States

Resolution State represents the current operational applicability of an Event or protocol-defined operation under the authenticated Identity Event Graph and applicable protocol rules.

Resolution State is a derived property and MUST NOT be included in immutable Event content.

| Resolution State | Description |
|---|---|
| `BLOCKED` | The element cannot currently become applicable because one or more required resolution conditions remain unsatisfied, unresolved, or contested. |
| `READY` | All applicable verification, authorization, causal, authority-lineage, and resolution requirements necessary for the element's operational applicability have been satisfied. |
| `REJECTED` | The element belongs to a competing authority alternative that is currently not selected by an applicable protocol-defined resolution. |

Resolution State MUST remain distinct from Verification State, Authorization State, Effect State, and local Trust State.

A cryptographically `VALID` Event MAY have Resolution State `BLOCKED` or `REJECTED`.

An `OperationRequest` with historical Authorization State `SATISFIED` MAY have Resolution State `BLOCKED` or `REJECTED`.

Resolution State MUST be dynamically reconstructed and MUST NOT be treated as an immutable historical property.

A `REJECTED` Resolution State MUST NOT be interpreted as cryptographic invalidity or as a permanent prohibition against subsequent re-evaluation.

#### 12.2 Operational Applicability

An Event or `OperationRequest` MUST NOT become `READY` unless all mandatory conditions applicable to its type and authority domain are satisfied.

These conditions include, where applicable:

- Verification State `VALID`;
- Authorization State `SATISFIED` for threshold-authorized protected operations;
- Availability and validity of mandatory verification and applicability dependencies;
- Independent eligibility under the referenced authority instance, immutable Authority Context, and applicable Authority Epoch;
- Satisfaction of protocol-defined transition and resulting-state invariants;
- Absence of unresolved conflicts preventing its operational applicability;
- Satisfaction of any additional operation-specific resolution requirements.

An Event whose mandatory verification evidence remains `INCOMPLETE` MUST NOT become `READY`.

A protected `OperationRequest` whose required authorization quorum remains `UNSATISFIED` MUST NOT become `READY`.

Missing Authorization Events required only for quorum satisfaction MUST NOT, by themselves, change an otherwise verifiable `OperationRequest` to Verification State `INCOMPLETE`.

An `OperationRequest` MUST NOT become `READY` solely because its historical authorization quorum is `SATISFIED`.

The absence of a known blocking conflict MUST NOT, by itself, establish Resolution State `READY`.

An Event whose Verification State is conclusively `INVALID` MUST NOT become `READY` or produce an authoritative operational effect.

An ordinary Event that does not require threshold-based authorization MUST be evaluated under its own applicable issuer-authority and resolution rules rather than a fictitious authorization quorum.

Resolution State `READY` MUST NOT, by itself, establish local trust or irreversible distributed finality.

#### 12.3 Independent Eligibility and Conflict Detection

Independent eligibility MUST be evaluated according to the authenticated authority ancestry, required operation permissions, applicable context, and mandatory eligibility rules.

An authority-transition candidate MUST NOT be required to have Resolution State `READY` before contributing to conflict detection.

For a Root transition, the applicable conflict locus is determined by the exact predecessor Root authority instance, as specified in Section 14.5.

Independently eligible normal `RootSuccession` Events and sufficiently authorized, independently eligible `RECOVERY_ROOT_SUCCESSION` `OperationRequests` targeting the same predecessor Root authority instance MUST be evaluated as competing candidates under the same Root conflict rules.

An incomplete authorization quorum MUST NOT, solely by its presence, make a protected operation an eligible conflicting candidate.

An Event that fails a mandatory verification or independent eligibility requirement MUST NOT participate as an eligible conflicting candidate.

The existence of multiple Events, branches, or concurrent but compatible operations MUST NOT, by itself, establish a conflict.

Conflict detection MUST be performed independently of the branch-selection effects of any resolution operation intended to resolve the detected conflict.

#### 12.4 Blocking and Propagation Scope

An unresolved Root `CONFLICT` MUST prevent competing Root-transition candidates and branch-dependent operational effects from becoming applicable while a unique successor cannot be selected.

Events and effects whose applicability depends on selecting a disputed Root authority instance MUST remain `BLOCKED` until the applicable resolution requirements are satisfied.

An unresolved conflict MUST NOT automatically block unrelated Events or effects that do not depend on the disputed authority state.

The existence of a Root conflict MUST NOT, by itself, invalidate its competing Events or their historical authorization evidence.

A missing mandatory verification dependency MUST follow the applicable Verification State rules, while missing or contested operational prerequisites MUST be reflected through the applicable Resolution and Effect rules.

An Event MAY remain Verification State `VALID` while its operational applicability is `BLOCKED`.

A previously applicable Root transition becoming `BLOCKED` because of newly discovered conflict evidence MUST NOT automatically restore its predecessor Root as current authoritative state.

The applicable authoritative Root MUST be reconstructed from the complete currently known and verified authority-transition evidence.

An unresolved conflict affecting the authoritative identity core MUST cause the Global Identity State to become `BLOCKED`, according to Section 16.5.

#### 12.5 Root Conflict Resolution and Branch Selection

A Root `CONFLICT` MUST NOT be resolved by Event reception order, timestamps, arbitrary Event ID ordering, or implicit preference for a transition type.

A Root branch may be selected only through an applicable `CONFLICT_RESOLUTION` `OperationRequest` satisfying the requirements defined in Sections 14.5 and 18.

The resolution operation MUST identify the exact Root Conflict ID, selected candidate, required competing evidence, and applicable immutable Recovery Authority Context.

Its authorization quorum MUST be evaluated independently of its operational applicability.

A satisfied authorization quorum MUST NOT, by itself, establish a branch-selection effect.

When a uniquely applicable `CONFLICT_RESOLUTION` `OperationRequest` becomes `READY`, its selection MUST apply to the entire referenced Root conflict locus.

The selected Root-transition candidate and its dependents MUST be re-evaluated against all their remaining verification, authorization, causality, authority-lineage, and resolution requirements.

Selection MUST NOT automatically change every Event in the selected branch to `READY`.

A dependent Event whose own applicability requirements remain unsatisfied MUST remain `BLOCKED` or otherwise non-applicable according to the relevant protocol rules.

Competing non-selected Root-transition candidates MUST become `REJECTED` while the applicable resolution remains effective.

Events and operational effects depending exclusively on non-selected authority branches MUST be re-evaluated and MUST NOT contribute current authoritative effects.

A newly discovered independently eligible candidate at the same Root conflict locus MUST be evaluated under the existing applicable resolution.

A late candidate different from the selected transition MUST NOT, solely by its arrival, create a new Root Conflict ID or require another resolution of the same locus.

Multiple otherwise eligible resolutions selecting the same Root-transition candidate MUST NOT constitute a Meta Conflict solely because their Operation IDs, witnesses, or referenced Recovery Authority Contexts differ.

#### 12.6 Higher-Level Conflicts and Escalation

Two sufficiently authorized, independently eligible, mutually incompatible `CONFLICT_RESOLUTION` operations targeting the same Root conflict MUST establish a `META_CONFLICT`.

Detection of such a Meta Conflict MUST NOT require either conflicting resolution to have become `READY`.

An established unresolved Meta Conflict MUST prevent the competing resolution operations from producing incompatible Root branch-selection effects.

Ordinary `CONFLICT_RESOLUTION` MUST NOT recursively resolve a Meta Conflict.

A change to the Recovery Authority Context MUST NOT, by itself, select, supersede, invalidate, or revoke an already applicable Root conflict-resolution decision.

Two or more independently eligible and sufficiently authorized Emergency authority-transition candidates referencing the same exclusive Emergency Authority Context frontier MUST be evaluated under the `EMERGENCY_GOVERNANCE_CONFLICT` rules.

An unresolved Emergency Governance Conflict MUST prevent selection of the competing Emergency transitions and their dependent authority effects.

Kryptos V1 MUST NOT automatically arbitrate an Emergency Governance Conflict.

An `ESCALATED_RECOVERY` operation MUST NOT become `READY` solely because a Meta Conflict exists.

An applicable `ESCALATED_RECOVERY` MUST satisfy its own Emergency authorization quorum, escalation-condition evidence, authority-context applicability, and exclusive-frontier requirements.

An applicable `ESCALATED_RECOVERY` establishes a new Authority Epoch according to the Epoch-transition rules. It MUST NOT be interpreted as an ordinary selection of either disputed Root branch.

Historical conflict and authorization evidence MUST remain preserved after escalation.

#### 12.7 Re-evaluation and Non-Monotonic Resolution

Resolution State is non-monotonic.

A previously `READY` Event or operation MAY become `BLOCKED` when newly received authenticated evidence establishes a previously unknown applicable conflict or other blocking condition.

A previously `REJECTED` competing branch MAY require re-evaluation when the resolution that rejected it ceases to be applicable.

A previously `BLOCKED` element MAY become `READY` when its missing operational prerequisites are satisfied and no blocking conflict remains.

A previously `READY` element MAY become `REJECTED` when an applicable protocol-defined resolution selects a different competing authority branch.

Changes in Resolution State MUST trigger re-evaluation of affected dependent Resolution and Effect States.

A revocation, delegation, or other ordinary operational effect that belonged exclusively to a newly `BLOCKED` or `REJECTED` authority branch MUST NOT retain current applicability solely because it was previously applied locally.

Loss of applicability of a revocation MUST NOT automatically reactivate operational permissions while their governing authority lineage remains unresolved.

Previously rejected or blocked historical Events MUST remain preserved in the immutable Identity Journal.

The protocol MUST NOT reconstruct authority by relying on previously cached `READY` decisions instead of the currently available authenticated evidence.

#### 12.8 Resolution, Effects, and Global Identity State

Resolution State and Effect State MUST remain distinct.

An Event's historical cryptographic validity MUST NOT be inferred from its current Effect State.

The existence of a `READY` Event MUST NOT, by itself, imply that every historical or dependent operational effect is currently `ACTIVE`.

Current operational effects MUST be determined under the applicable authority lineage and the Effect rules of Section 13.

The Global Identity State MUST represent the resolution of the authoritative identity core defined in Section 16.5.

An unrelated `INCOMPLETE`, `INVALID`, `BLOCKED`, or `REJECTED` ordinary Event or Component MUST NOT, solely by its presence, cause the Global Identity State to become `BLOCKED`.

When the current authoritative Root, Recovery Authority Context, Emergency Authority Context, or Authority Epoch cannot be uniquely reconstructed, the Global Identity State MUST reflect the unresolved authoritative state.

Local Trust State MUST remain independent of Resolution State and Global Identity State.

A locally accepted TrustBootstrap MUST NOT automatically select among unresolved competing Root transitions.

#### 12.9 Deterministic Reconstruction

Resolution State MUST be deterministically derived from the currently known authenticated Event Graph, accepted `TrustBootstrap`, applicable authority contexts, and protocol rules.

Conflict detection and historical authorization eligibility MUST be evaluated without circular dependence on the operational effects of the same resolution operations.

The reconstruction engine MUST follow the stratified evaluation and termination requirements of Section 15.7.

Derived resolution dependencies MUST NOT be automatically inserted into the mandatory verification dependency graph.

A derived resolution dependency cycle MUST NOT, by itself, change cryptographically valid Events to `INVALID`.

Where an unresolved derived dependency prevents a well-founded authoritative result, the affected operational effects MUST remain `BLOCKED`.

For the same finite authenticated Event set, accepted `TrustBootstrap`, and protocol rules, conforming implementations MUST produce equivalent final Resolution States and dependent operational effects.

The final state MUST NOT depend on Event reception order, local storage order, iteration order, untrusted timestamps, or arbitrary identifier ordering.

Re-evaluation following newly discovered evidence MUST NOT be interpreted as a violation of deterministic reconstruction.

A locally `READY` authority transition MUST NOT be represented as irreversibly final merely because no competing evidence is currently known.

---

### 13. Effects — Proposed V1 Rules

#### 13.1 Effect States

Effect State represents the currently derived operational effect of an applicable protocol element or effect-bearing target.

Effect State is not immutable Event content and MUST be reconstructed from the authenticated Event Graph and applicable authority state.

| Effect State | Description |
|---|---|
| `UNKNOWN` | Available evidence is insufficient to determine the current operational effect within the evaluated authority scope. |
| `ACTIVE` | The element currently contributes its protocol-defined operational effect within the applicable authority scope. |
| `INACTIVE` | The element is determined not to contribute a current operational effect within the evaluated scope, without being directly revoked by an applicable revocation targeting that element. |
| `REVOKED` | An applicable authorized revocation explicitly revokes the target Component or Delegation within its protocol-defined authority scope. |

Effect State MUST remain distinct from Verification State, Authorization State, Resolution State, and local Trust State.

The following distinctions apply:

```text
VALID ≠ ACTIVE
READY ≠ necessarily ACTIVE
ACTIVE ≠ TRUSTED
INACTIVE ≠ INVALID
REVOKED ≠ INVALID
UNKNOWN ≠ ACTIVE
```

Effect State MUST be evaluated within the authority scope relevant to the affected element.

For ordinary Components and Delegations, this scope MUST include the applicable Root authority instance.

An ordinary Component's historical cryptographic identity MUST NOT be conflated with its current operational permissions.

An implementation MUST NOT represent Root-scoped Component revocation as an unconditional, identity-wide revocation affecting all successor Root authority instances.

Effect State MUST NOT be interpreted as proof of irreversible distributed finality.

#### 13.2 Active Effects

An operational effect MUST NOT become `ACTIVE` unless all protocol-defined conditions required for that effect are satisfied.

These conditions include, where applicable:

- Validity of the effect-producing Event;
- Operational applicability of the relevant Event or `OperationRequest`;
- An applicable and sufficiently resolved authority lineage;
- The required current Root authority instance or protected Authority Context;
- Validity and applicability of mandatory effect dependencies;
- Absence of an applicable revocation or other rule preventing the effect.

A cryptographically `VALID` Event MUST NOT produce an `ACTIVE` operational effect solely because its signature is valid.

An applicable operation MAY cease to contribute a current operational effect after an authority transition or other protocol-defined state change.

Effect State `ACTIVE` MUST NOT be treated as terminal.

An Event whose mandatory Verification State is `INVALID`, `INCOMPLETE`, or `UNVERIFIED` MUST NOT produce an authoritative active effect.

An unresolved or unknown operational state MUST NOT be interpreted as permission to use the affected authority or credential.

#### 13.3 Inactive and Unknown Effects

An effect MUST be `INACTIVE` when available authenticated evidence establishes that it does not currently contribute an operational effect within the evaluated authority scope and no applicable direct revocation requires classification as `REVOKED`.

Examples include:

- A historical `KeyDelegation` whose issuing Root authority instance is no longer the current applicable Root;
- A Delegation belonging exclusively to a rejected authority branch;
- A `KeyDelegation` whose target Component is revoked within the applicable Root authority instance, provided that the Delegation itself is not directly revoked;
- A protocol-defined operational permission that is no longer applicable after a valid authority transition.

An effect MUST NOT be classified as `ACTIVE` when evidence required to establish its operational applicability remains unresolved.

Effect State `UNKNOWN` MUST be used where the protocol cannot yet determine the applicable operational classification from the available evidence.

An `UNKNOWN` effect MUST NOT grant permissions, establish current authority, or satisfy an operational prerequisite requiring an active effect.

The absence of a currently active effect MUST NOT, by itself, imply that the underlying Event is cryptographically invalid.

#### 13.4 Revoked Effects

Effect State `REVOKED` MUST be derived only from an applicable authorized revocation having the required target and authority scope.

For ordinary Root-issued revocations:

- An applicable `ComponentRevocation` revokes the target Component's operational eligibility within the issuing Root authority instance.
- An applicable `DelegationRevocation` directly revokes the exact `KeyDelegation` it references.

A `ComponentRevocation` MUST NOT automatically classify every dependent `KeyDelegation` as directly `REVOKED`.

A dependent `KeyDelegation` that is not directly revoked MUST cease contributing active permissions while its target Component is revoked within the applicable Root authority instance.

When that `KeyDelegation`'s effect is otherwise determinable, its Effect State MUST be `INACTIVE`.

A `KeyDelegation` directly targeted by an applicable `DelegationRevocation` MUST be `REVOKED` within its applicable authority scope.

The existence of a revoked `KeyDelegation` MUST NOT, by itself, revoke other independent `KeyDelegations` issued to the same Component.

An applicable `ComponentRevocation` MUST take precedence over ordinary `KeyDelegations` within the same Root authority instance, independently of Event reception order and untrusted timestamps.

A historical revocation MUST NOT automatically transfer its operational effect into a successor Root authority instance.

If an applicable revocation loses operational applicability because of a change in authority-branch resolution, the affected target's Effect State MUST be deterministically re-evaluated.

Loss of revocation applicability MUST NOT, by itself, restore active operational permissions while the applicable authority lineage or other required conditions remain unresolved.

A revoked historical Event or target MUST remain represented through its authenticated evidence according to the Identity Journal rules.

#### 13.5 Root Succession and Operational Continuity — Proposed V1 Rules

**Explicit Reauthorization Model:**

For V1, ordinary operational permissions MUST NOT be implicitly inherited across a Root authority-instance transition.

This rule applies to both normal `RootSuccession` and `RECOVERY_ROOT_SUCCESSION`.

When an applicable Root transition establishes a new current Root authority instance, `KeyDelegations` issued under its predecessor Root authority instance MUST cease to contribute active operational permissions to the new current Root state.

Historical `KeyDelegations` MUST remain preserved in the Identity Journal. Loss of current operational applicability MUST NOT, by itself, invalidate their cryptographic authenticity.

**Component Continuity:**

A Root succession MUST NOT, solely by itself, delete the historical cryptographic identity of existing ordinary Components.

Component existence MUST remain distinct from operational authorization.

A successor Root MAY issue new `KeyDelegation` Events referencing previously established Components, subject to the protocol's Component validity, revocation and applicability requirements.

A `ComponentRevocation` issued under a predecessor Root authority instance MUST NOT, by itself, prohibit a successor Root from explicitly reauthorizing the same ordinary Component under its own authority instance.

Such reauthorization constitutes a new, independent authorization decision. It MUST NOT revive predecessor-issued `KeyDelegations`, erase historical revocations, or establish that the Component's private key remains secure.

A `ComponentRevocation` applicable within the successor Root authority instance MUST prevent the affected Component from contributing active operational permissions within that instance.

Such `KeyDelegations` MUST be independently authenticated under the successor Root authority instance.

Reauthorization MUST NOT require creating a redundant `IdentityComponent` Event when the referenced Component identity is already validly established.

**Authority Binding:**

Each new `KeyDelegation` MUST be cryptographically bound to the successor Root authority instance and its establishing transition.

A `KeyDelegation` issued by a historical predecessor Root MUST NOT be treated as an authorization issued by the successor Root.

The signature of a predecessor Root MUST NOT grant permissions within the current successor Root authority instance merely because both Roots belong to the same Authority Epoch.

**Recovery and Emergency Boundaries:**

A `RECOVERY_ROOT_SUCCESSION` MUST follow the same explicit reauthorization model.

An applicable `ESCALATED_RECOVERY` establishes a new Authority Epoch. Predecessor-Epoch operational permissions MUST NOT be implicitly carried into that Epoch.

**Resolution and Re-evaluation:**

The operational applicability of `KeyDelegations` MUST be deterministically derived from the currently resolved Root authority instance and applicable Event Graph.

If the Root transition becomes `BLOCKED` due to subsequently discovered conflicting evidence, dependent operational permissions MUST be re-evaluated.

A `KeyDelegation` MUST NOT become operationally applicable solely because its issuer's signature is valid.

**V1 Availability Limitation:**

Explicit reauthorization MAY temporarily interrupt ordinary Component permissions during Root succession.

Kryptos V1 prioritizes explicit successor authority over automatic inheritance of potentially compromised predecessor permissions.

The detailed authority scope of `ComponentRevocation` and `DelegationRevocation` is defined separately by their respective protocol rules.

#### 13.6 Root-Scoped Revocation Applicability — Proposed V1 Rules

**Revocation Authority Scope:**

For V1, ordinary Root-issued revocations MUST be evaluated within the Root authority instance under which they are issued.

Every `ComponentRevocation` and `DelegationRevocation` MUST be cryptographically bound to an unambiguous issuing Root authority instance, according to Section 8.2.

A historically valid Root signature MUST NOT, by itself, grant revocation authority over operational effects established by a successor Root authority instance.

**DelegationRevocation:**

A `DelegationRevocation` MUST identify the exact `KeyDelegation` Event that it targets.

For V1, a `DelegationRevocation` MUST be issued under the same Root authority instance as its target `KeyDelegation`.

A revocation targeting a delegation established under a different Root authority instance MUST NOT be considered authorized for that target.

A missing target delegation MAY leave the revocation `INCOMPLETE` until the required evidence is available.

Once the target is known, a violation of the mandatory authority-scope rule MUST cause the revocation to be classified as `INVALID`.

**ComponentRevocation:**

A `ComponentRevocation` MAY target an existing ordinary Component whose cryptographic identity was established by an earlier Root authority instance.

An applicable `ComponentRevocation` MUST disable the target Component's ordinary operational eligibility within the issuing Root authority instance.

Operational delegations depending on that eligibility MUST cease contributing active permissions while the Component is revoked within that authority instance.

A `ComponentRevocation` MUST NOT erase the historical Component identity or invalidate its cryptographic public-key binding.

A `ComponentRevocation` issued under a predecessor Root authority instance MUST NOT automatically revoke operational permissions explicitly established under a successor Root authority instance.

Ordinary Component revocation MUST NOT override protected Recovery or Emergency authority-governance requirements.

**Successor Reauthorization:**

A successor Root MAY explicitly reauthorize a previously established ordinary Component by issuing a new `KeyDelegation`, subject to all applicable validation requirements.

Such reauthorization MUST NOT occur implicitly through Root succession or historical delegation inheritance.

A predecessor-issued revocation MUST remain preserved as authenticated historical evidence.

Historical revocation evidence MUST NOT be silently erased or represented as proof that the associated private key is secure.

Where reliable evidence indicates that a Component private key has been compromised, implementations SHOULD require fresh Component credentials rather than reuse the affected private key.

**Revocation Precedence Within a Root Authority Instance — Proposed V1 Rules:**

An applicable `ComponentRevocation` MUST take precedence over ordinary `KeyDelegations` issued within the same Root authority instance for the affected Component.

While such a `ComponentRevocation` remains applicable, no `KeyDelegation` issued within that same Root authority instance MAY restore the affected Component's operational eligibility.

A `KeyDelegation` whose target Component is revoked within the applicable Root authority instance MUST NOT contribute active permissions.

Such a `KeyDelegation` MAY remain cryptographically `VALID` while its current Effect State is `INACTIVE`.

The protocol MUST NOT determine precedence between `KeyDelegation` and `ComponentRevocation` Events using timestamps, Event reception order, or arbitrary Event ID ordering.

The presence of both an otherwise applicable `KeyDelegation` and an applicable `ComponentRevocation` for the same Component and Root authority instance MUST NOT, by itself, constitute a Root governance `CONFLICT`.

The resulting Component eligibility and dependent delegation effects MUST be deterministically reconstructed from the applicable Event Graph.

A late-discovered applicable `ComponentRevocation` MUST cause the affected Component and dependent `KeyDelegations` to be re-evaluated.

Kryptos V1 does not define an implicit Component unrevocation mechanism. Re-establishing operational access under the same Root authority instance after an applicable Component revocation requires new Component credentials and independently authorized `KeyDelegations`.

**Root Conflict and Revocation Applicability — Proposed V1 Rules:**

An ordinary `ComponentRevocation` or `DelegationRevocation` MUST NOT produce a current operational effect unless its issuing Root authority instance belongs to the uniquely applicable Root lineage.

A revocation issued under a Root authority instance whose establishing transition is `BLOCKED` MUST NOT impose a current revocation effect.

A revocation issued under a `REJECTED` Root branch MUST NOT modify the operational state of the selected Root branch.

An otherwise cryptographically `VALID` revocation MAY remain historically valid while its operational applicability is `BLOCKED` or `REJECTED`.

Ordinary Component and Delegation revocations MUST NOT independently select, reject, or resolve competing Root-transition branches.

When an applicable `CONFLICT_RESOLUTION` selects a Root branch, revocation and delegation effects associated with that branch MUST be deterministically re-evaluated.

Revocations associated exclusively with non-selected branches MUST NOT contribute to the current operational state.

If the applicable Root branch subsequently becomes unresolved because of newly discovered conflicting evidence, all dependent revocation and delegation effects MUST be re-evaluated.

A previously derived `REVOKED` state MUST NOT persist solely because a revocation was applicable under an earlier locally resolved Root branch.

The loss of applicability of a revocation MUST NOT automatically restore active permissions while the current authoritative Root lineage remains unresolved.

Component eligibility and revocation state MUST be evaluated within the applicable Root authority-instance scope and MUST NOT be represented as unconditional global properties independent of authority lineage.

All resulting states MUST be reconstructed deterministically from the authenticated Event Graph, independently of Event reception order.

**Derived State:**

Component revocation applicability MUST be evaluated relative to the Root authority instance governing the affected operational state.

When an applicable `ComponentRevocation` disables a Component within a Root authority instance, every dependent `KeyDelegation` MUST cease contributing active permissions in that instance.

A dependent `KeyDelegation` that is not directly targeted by an applicable `DelegationRevocation` MUST NOT be classified as `REVOKED` solely because its target Component is revoked.

Where its operational state is otherwise determinable, such a `KeyDelegation` MUST have Effect State `INACTIVE`.

A `KeyDelegation` becomes `REVOKED` only when an applicable authorized DelegationRevocation explicitly targets that delegation.

A Root authority-instance transition MUST cause affected revocation and delegation effects to be deterministically re-evaluated.

Historical revocations MAY affect reconstruction of their originating authority lineage, but MUST NOT directly transfer revocation authority into a successor Root instance.

**Accepted V1 Limitation:**

The protocol cannot reliably distinguish a predecessor Root revocation genuinely signed before succession from an otherwise identical revocation signed later using a compromised predecessor private key.

Consequently, Root-scoped revocation does not guarantee that a successor Root has knowledge of every historical Component compromise.

The successor Root is responsible for explicitly selecting which ordinary Component credentials to authorize.

Kryptos V1 does not provide an automatic, globally final Component-key compromise notification mechanism.

#### 13.7 Root-Scoped Effect Reconstruction — Proposed V1 Rules

Ordinary Component and Delegation effects MUST be reconstructed relative to the applicable Root authority instance.

A Component MAY have multiple distinct `KeyDelegations` conferring different permissions.

The revocation or inactivation of one `KeyDelegation` MUST NOT, by itself, revoke other independently applicable `KeyDelegations` of the same Component.

The effective operational permissions of a Component MUST be derived from its applicable `KeyDelegations` and the applicable Component-level eligibility restrictions.

An applicable `ComponentRevocation` MUST prevent all ordinary `KeyDelegations` of the affected Component from contributing active permissions within the issuing Root authority instance.

An applicable `DelegationRevocation` MUST prevent the exact targeted `KeyDelegation` from contributing active permissions.

A Root authority-instance transition MUST cause affected Component eligibility, Delegation effects, and revocation effects to be re-evaluated.

Permissions granted under a predecessor Root authority instance MUST NOT be implicitly inherited by its successor.

The historical existence of a Component MUST NOT be treated as proof that the Component possesses current operational permissions.

When the current authoritative Root lineage is unresolved, implementations MUST NOT grant ordinary Component permissions based solely on a previously cached applicable Root state.

Effect reconstruction MUST be deterministic for the same authenticated evidence, authority scope, and applicable evaluation conditions.

Implementations MAY optimize effect reconstruction through indexes, cached projections, or incremental updates, but such optimizations MUST preserve the result of full reconstruction under the same conditions.

---

### 14. Graph Conflict Conditions — Proposed V1 Rules

#### 14.1 Conflict Types

A protocol conflict is a derived condition of the authenticated Identity Event Graph.

A conflict is not an autonomous Identity Event, and its detection MUST NOT require the creation of an additional Event.

Kryptos V1 defines the following conflict categories:

| Conflict Type | Description |
|---|---|
| `CONFLICT` | Two or more distinct, independently eligible, mutually exclusive Root-establishing transitions claim succession from the same predecessor Root authority instance. |
| `GENESIS_CONFLICT` | Two or more distinct, authenticated and otherwise eligible `IdentityBootstrap` Events claim to establish the same Identity ID. |
| `META_CONFLICT` | Two or more independently eligible, sufficiently authorized and mutually incompatible `ConflictResolution` operations target the same Root conflict. |
| `EMERGENCY_GOVERNANCE_CONFLICT` | Two or more distinct, independently eligible and sufficiently authorized exclusive authority-transition operations reference the same Emergency Authority Context frontier. |

The conditions for each category MUST be evaluated independently according to its protocol-defined authority and eligibility rules.

The existence of multiple Events, multiple branches, or multiple `OperationRequests` MUST NOT, by itself, establish a conflict.

An incomplete authorization quorum or an `INVALID` candidate MUST NOT, solely by its presence, establish a conflict.

Conflict detection MUST be independent of Event reception order, timestamps, local storage order, and arbitrary Event ID ordering.

#### 14.2 Root Transition Conflict

Two or more distinct, independently eligible and mutually exclusive Root-establishing transitions referencing the same predecessor Root authority instance MUST constitute a `CONFLICT`.

A Root-transition candidate MAY be established by:

- A normal `RootSuccession` Event authenticated by the predecessor Root;
- A sufficiently authorized `RECOVERY_ROOT_SUCCESSION` `OperationRequest` targeting the exact predecessor Root authority instance.

Both transition types MUST participate in the same Root conflict locus when they claim succession from the same predecessor Root authority instance.

Conflict detection MUST NOT require the competing transitions to have already reached Resolution State `READY`.

Distinct establishing transitions MUST NOT be implicitly merged solely because they establish identical Root IDs, public keys, cryptographic algorithms, or successor parameters.

Repeated transmission of the same canonically identified Event MUST NOT create an additional transition candidate.

A Recovery Root Succession whose required authorization quorum is `UNSATISFIED` MUST NOT, solely by its presence, establish a Root conflict.

A transition that fails a mandatory verification or independent eligibility requirement MUST NOT contribute to conflict membership.

Two causally ordered Root transitions, where the later transition targets the authority instance established by the earlier applicable transition, MUST NOT be classified as competing direct successors of the same predecessor.

Root conflict identity and membership MUST be determined according to Section 14.5.

#### 14.3 Genesis Conflict

A `GENESIS_CONFLICT` is a derived condition involving distinct authenticated `IdentityBootstrap` Events claiming to establish the same Identity ID.

A malformed, unauthenticated, or otherwise invalid `IdentityBootstrap` MUST NOT be treated as an independently eligible competing genesis solely because it declares an existing Identity ID.

An Identity MUST have exactly one locally accepted genesis for its authoritative reconstruction.

`TrustBootstrap` MUST bind local trust to a specific authenticated genesis.

When competing eligible genesis claims are discovered, `TrustManager` MUST NOT silently replace the previously accepted `TrustBootstrap` anchor.

A local `TrustManager` decision MAY determine which genesis is accepted under the applicable local trust policy.

Such a local decision MUST NOT be interpreted as a globally agreed resolution of the competing genesis claims.

No Root succession, Recovery authorization, or Emergency authority transition originating exclusively from a non-accepted genesis may implicitly inherit authority from the locally accepted genesis.

The exact relationship between Identity ID derivation and possible competing genesis claims MUST be specified by the applicable identity and cryptographic identifier rules.

#### 14.4 Meta Conflict

A `META_CONFLICT` is established when two or more independently eligible, sufficiently authorized `CONFLICT_RESOLUTION` `OperationRequests` target the same Root Conflict ID and select mutually incompatible Root-transition candidates.

Detection of a Meta Conflict MUST NOT require either competing `ConflictResolution` operation to have become `READY`.

Each competing resolution's verification requirements, immutable Recovery Authority Context, historical authorization quorum, and independent eligibility MUST be evaluated without relying on its own branch-selection effect.

Competing resolutions MAY reference different Recovery Authority Contexts.

Each resolution's quorum MUST be evaluated against its own referenced immutable context.

Quorum intersection MUST NOT be assumed across distinct Recovery Authority Contexts.

Proof that an individual authority authorized two incompatible resolutions is not required to establish a Meta Conflict.

Multiple resolutions selecting the same Root-transition candidate MUST NOT constitute a Meta Conflict solely because their Operation IDs, authorization contexts, or conflict-evidence witnesses differ.

An incomplete authorization quorum or a provably ineligible resolution MUST NOT, solely by its presence, establish a Meta Conflict.

A `MANAGE_RECOVERY` operation MUST NOT implicitly select, supersede, or invalidate a Root conflict resolution merely by establishing a descendant Recovery Authority Context.

A Meta Conflict MUST be handled according to Section 18.5.

Ordinary `ConflictResolution` MUST NOT recursively arbitrate an established Meta Conflict.

#### 14.5 Root Conflict Identity

**Conflict Locus**

For V1, a Root conflict locus is identified by its common predecessor Root authority instance.

Its identity MUST be independent of the number, identity, and reception order of competing successor candidates.

The Root conflict locus MUST be uniquely attributable to:

- The owning Identity ID;
- The exact authenticated Establishing Transition ID of the predecessor Root authority instance;
- A protocol-defined Root-conflict domain separator.

**Conflict ID Derivation**

The Root Conflict ID MUST be derived from a domain-separated cryptographic hash of the canonical representation of its conflict locus.

Conceptually:

`ConflictID = H(CanonicalEncode(RootConflictDomain, IdentityID, PredecessorRootEstablishmentID))`

The exact canonical encoding, domain separation, and hash algorithm remain subject to the applicable cryptographic specification.

The Root Conflict ID MUST NOT depend on the set of currently known competing successors.

Distinct predecessor Root authority instances MUST produce distinct conflict loci, including when their cryptographic Root keys are identical.

The ability to calculate a conflict locus identifier MUST NOT, by itself, prove that a conflict exists.

**Conflict Membership**

Candidate membership MUST be derived from authenticated transitions and their independently verified eligibility requirements.

Late discovery of an additional eligible direct successor MUST NOT change the Root Conflict ID.

A transition targeting a different predecessor Root authority instance MUST NOT be assigned to the same Root conflict locus solely because its Root ID, Recovery Authority Context, or cryptographic key matches another candidate.

**Conflict Resolution Evidence**

A `CONFLICT_RESOLUTION` `OperationRequest` MUST identify:

- The exact Root Conflict ID;
- The selected Root-establishing transition by its authenticated Event ID or Operation ID;
- At least one distinct competing transition as authenticated conflict evidence;
- The immutable Recovery Authority Context ID governing its authorization.

The selected transition and competing witness MUST belong to the same conflict locus and satisfy the applicable independent eligibility requirements.

The authenticated `OperationRequest` representation MUST commit to the selected candidate and its mandatory conflict-evidence references.

A `ConflictResolution` MUST NOT become applicable solely because its referenced Conflict ID can be calculated.

The competing witnesses MUST NOT be interpreted as an exhaustive list of all existing or future candidates.

**Resolution Scope**

An applicable `CONFLICT_RESOLUTION` selects exactly one Root-establishing transition for the entire referenced conflict locus.

An independently eligible candidate discovered subsequently at the same locus MUST be evaluated under the existing applicable resolution.

A late-discovered candidate different from the selected transition MUST be treated as non-selected while that resolution remains applicable.

Such a candidate MUST NOT, solely by its late arrival, invalidate the existing Conflict ID or require a new `ConflictResolution` operation.

An incompatible independently eligible and sufficiently authorized resolution targeting the same locus MUST be handled under the Meta Conflict rules.

An applicable resolution MUST NOT be interpreted as proof that every possible competing transition was known to its signers.

#### 14.6 Emergency Governance Conflict

An `EMERGENCY_GOVERNANCE_CONFLICT` is established when two or more distinct, independently eligible and sufficiently authorized exclusive authority-transition candidates reference the same Emergency Authority Context.

For V1, the shared exclusive frontier includes:

- `ADD_EMERGENCY_AUTHORITY`;
- `REMOVE_EMERGENCY_AUTHORITY`;
- `REPLACE_EMERGENCY_AUTHORITY`;
- `CHANGE_EMERGENCY_POLICY`;
- `ESCALATED_RECOVERY`.

Distinct sufficiently authorized candidates sharing this frontier MUST be considered competing transitions even if their proposed resulting authority states are identical or their state modifications would otherwise be commutative.

An `ESCALATED_RECOVERY` candidate MUST satisfy its independent escalation-condition requirements before it can contribute as an eligible competing transition.

An operation with an incomplete authorization quorum MUST NOT, solely by its presence, establish an Emergency Governance Conflict.

Operations referencing applicable descendant Emergency Authority Contexts are causally distinct from competing direct successors of an ancestor context.

Competing Emergency governance candidates MUST NOT be automatically merged or selected using Event reception order, timestamps, arbitrary identifiers, or operation-type preference.

An unresolved Emergency Governance Conflict MUST be handled according to Sections 20.4 through 20.6.

Kryptos V1 does not define an internal authority capable of arbitrating sufficiently authorized conflicting Emergency governance transitions.

#### 14.7 Conflict Propagation and Operational Effects

A conflict MUST NOT alter the immutable content of participating Events.

A conflict MUST NOT, by itself, change a cryptographically `VALID` Event to `INVALID`.

An unresolved conflict MUST prevent operational application of mutually incompatible transitions and of effects whose applicability depends on selecting an unresolved alternative.

Where the authoritative Root, Authority Epoch, or Emergency Authority Context cannot be uniquely resolved, the Global Identity State MUST reflect the corresponding `BLOCKED` authoritative state.

Conflict propagation MUST follow the dependency classification and propagation rules of Sections 9.4, 15.6 and 15.7.

Events and operational effects that do not depend on the disputed authority state MUST NOT be blocked solely because an unrelated conflict exists.

When a uniquely applicable `ConflictResolution` selects a Root branch, the selected branch and its dependent effects MUST be re-evaluated.

Non-selected competing Root branches MUST be classified as `REJECTED` according to the applicable resolution rules.

A sufficiently authorized but `BLOCKED` `OperationRequest` MAY retain historical Authorization State `SATISFIED`.

Ordinary independent Component operations, delegations and applicable revocations MUST NOT be classified as Root-transition conflicts solely because their effects differ.

The protocol-defined precedence of a valid `ComponentRevocation` over applicable ordinary delegations within the same Root authority instance MUST NOT, by itself, establish a Root governance conflict.

#### 14.8 Late Evidence and Deterministic Reconstruction

Conflict detection MUST be reconstructed from authenticated evidence and protocol-defined eligibility conditions.

Reception of new evidence MAY establish a previously undetected conflict, enlarge the set of candidates belonging to an existing conflict locus, or change the current applicability of a previously resolved transition.

New evidence MUST trigger deterministic re-evaluation of affected Resolution and Effect States.

A previously `READY` transition MAY become `BLOCKED` when independently eligible conflicting evidence is discovered.

Previously `REJECTED` or `BLOCKED` branches MAY require re-evaluation when applicable conflict-resolution evidence changes.

Historical Events and their cryptographic authorization evidence MUST remain preserved even when their current operational effects cease to apply.

Historical conflict evidence MUST remain distinguishable from the conflict's current operational blocking effect.

The existence and applicability of a Meta Conflict used as escalation evidence MUST be evaluated without relying on the current operational state of the descendant Authority Epoch established by the resulting escalation.

For the same finite authenticated Event set, accepted `TrustBootstrap` and protocol rules, conforming implementations MUST derive equivalent conflict loci, eligible candidate sets, conflict classifications, Resolution States and dependent operational effects.

The protocol MUST NOT interpret a locally resolved conflict as proof of irreversible distributed finality.

The exact canonical constructions required for interoperable non-Root conflict identifiers remain to be specified separately where such identifiers are required by their referencing operations.

---

### 15. Propagation

#### 15.1 Dependency Graph

**Mandatory Causal Dependencies:**

Mandatory causal dependencies represent authenticated prerequisites required to establish an Event's provenance, cryptographic validity, or protocol-defined mandatory verification conditions.

The valid mandatory causal dependency graph MUST be a **Directed Acyclic Graph** (**`DAG`**).

Authenticated Events containing prohibited causal cycles MAY exist in the historical journal, but such Events MUST be handled according to the invalidity rules of Section 15.5 and MUST NOT participate in the valid causal `DAG`.

Mandatory causal dependencies MUST be distinguished from semantic references and derived authorization, resolution, or effect dependencies.

A semantic reference MUST NOT automatically become a mandatory causal dependency.

A derived dependency MUST NOT be added to the mandatory causal dependency graph solely because an Event's current operational applicability depends on another Event or derived state.

**Derived Dependency Relationships:**

The reconstruction engine MUST recognize protocol-defined derived relationships required to evaluate:

- Authorization-quorum satisfaction;
- Independent authority eligibility and conflict detection;
- Authority-transition and branch applicability;
- Current operational effects, including delegation and revocation effects.

Derived relationships MAY connect events or derived states without establishing mandatory causal verification dependencies between them.

The presence of a cycle involving derived relationships MUST NOT, by itself, establish an invalid mandatory causal cycle.

Mandatory causal dependencies and derived relationships MUST be reconstructible deterministically from authenticated Event content and applicable protocol rules.

#### 15.2 Reverse Dependencies and Affected-State Tracking

For efficient state propagation, `IdentityStore` MUST be able to identify the Events, authority contexts, conflict loci, and derived states potentially affected by newly received evidence or a change in an existing derived state.

Implementations MAY maintain reverse dependency indexes, dependency maps, affected-state indexes, or equivalent deterministic mechanisms.

Reverse dependency tracking MUST account for both:

- Mandatory causal verification dependencies;
- Protocol-defined derived authorization, resolution, and effect relationships.

An implementation MUST NOT assume that every operationally affected element explicitly references the Event that caused its state to change.

For example, an applicable `ComponentRevocation` MAY affect previously established `KeyDelegations` of its target Component without being referenced by those `KeyDelegations`.

A newly discovered Root-transition candidate MAY affect the resolution of an existing conflict locus and the operational applicability of previously accepted dependent branches.

An additional valid Authorization Event MAY affect the historical quorum state of its referenced `OperationRequest`.

Tracking of derived relationships MUST NOT alter the classification of mandatory causal dependencies or create artificial verification cycles.

Implementations MAY reconstruct the entire relevant graph instead of maintaining incremental reverse indexes, provided the resulting protocol states are equivalent.

#### 15.3 State Re-evaluation and Propagation

Ingestion of new authenticated evidence MAY change the derived states of previously known Events, protected operations, authority contexts, conflict loci, Components, or Delegations.

When relevant evidence changes, `IdentityStore` MUST re-evaluate every affected derived state whose result may depend on that evidence.

Propagation MUST follow the applicable dependency classifications and authority scopes.

**Verification State:**

Verification State MUST remain monotonic according to Section 10.

An Event MUST NOT be classified as `VALID` before all mandatory verification dependencies capable of invalidating it have been conclusively resolved.

A change in current operational authority or conflict resolution MUST NOT, by itself, invalidate an otherwise cryptographically `VALID` Event.

**Authorization State:**

Historical authorization-quorum satisfaction MUST remain monotonic once legitimately established.

Newly received valid and eligible Authorization Events MAY establish a previously `UNSATISFIED` quorum.

Changes to descendant Authority Contexts or current operational resolution MUST NOT, by themselves, erase a historically satisfied quorum.

**Resolution and Effect States:**

Resolution State and Effect State MUST be dynamically reconstructed according to the currently known authenticated evidence and applicable protocol rules.

A previously `READY` transition MAY become `BLOCKED` when new independently eligible conflicting evidence is discovered.

A previously `ACTIVE` effect MAY become `INACTIVE` or otherwise non-applicable when its governing authority lineage changes or an applicable revocation is discovered.

A previously `REJECTED` or `BLOCKED` branch MAY require re-evaluation when the resolution responsible for its current classification changes.

Changes affecting an authority lineage MUST propagate to dependent operational effects without retroactively changing historical Event content.

A loss of applicability of a previously selected authority branch MUST NOT automatically restore predecessor authority or reactivate previously cached operational permissions.

**Propagation Scope:**

Propagation MUST include all affected elements, but MUST NOT automatically invalidate or block unrelated Events and effects.

A conflict or invalid Event in one part of the graph MUST affect another part only through applicable protocol-defined dependencies and authority relationships.

#### 15.4 Fixed-Point Reconstruction

After ingesting new evidence, `IdentityStore` MUST reconstruct affected derived states until a stable result is obtained under the applicable protocol rules.

A fixed point is a reconstructed state in which further application of the relevant deterministic derivation rules, without additional input evidence or changes in defined evaluation parameters, produces no change.

The reconstruction procedure MUST follow the well-founded, stratified evaluation requirements of Section 15.7.

A fixed-point implementation MUST NOT rely solely on unrestricted repeated state updates without a defined termination argument.

Conflict detection MUST NOT depend on the `READY` state of the same competing transition whose applicability depends on the detected conflict.

Authorization-quorum satisfaction MUST NOT depend on the `READY` state of the `OperationRequest` being authorized.

Derived dependency cycles MUST NOT automatically invalidate otherwise cryptographically valid Events.

If an unresolved derived dependency prevents a well-founded applicability decision, the affected operational state MUST remain `BLOCKED` according to Section 15.7.

For the same finite authenticated Event set, accepted `TrustBootstrap`, protocol rules, and any explicitly defined evaluation parameters, conforming implementations MUST derive equivalent final states.

Incremental propagation, caching, and full-graph reconstruction MAY be used interchangeably as implementation strategies, provided they produce equivalent protocol-defined results.

Reception order, local storage order, iteration order, timestamps not explicitly authorized for the relevant decision, and arbitrary Event ID ordering MUST NOT determine the final result.

#### 15.5 Cycle Detection

Mandatory causal dependencies MUST form a **Directed Acyclic Graph** (**`DAG`**).

An authenticated Event whose mandatory causal dependencies participate in a directed causal cycle violates a protocol invariant.

Every Event participating in such a causal cycle MUST be classified as `INVALID`.

The authenticated Event Journal MAY contain Events whose declared mandatory dependencies form prohibited causal cycles.

Such Events MUST be classified according to the causal-cycle invalidity rules.

Only the valid mandatory causal dependency subgraph is required to be acyclic.

An Event MUST NOT be declared `VALID` while unresolved mandatory dependencies could reveal a prohibited causal cycle involving that Event.

Cycle invalidity MUST be determined independently of Event reception order.

An implementation MUST NOT classify only the last received Event or dependency as invalid merely because its ingestion revealed the cycle.

A self-dependency constitutes a causal cycle.

When mandatory dependency evidence is missing, affected Events MUST remain `INCOMPLETE` until sufficient evidence exists to determine their causal validity.

Events invalidated by a causal cycle MAY remain stored as immutable historical evidence, but MUST NOT participate in the valid causal `DAG` or produce protocol effects.

Semantic references and derived resolution relationships MUST NOT be treated as causal edges unless explicitly defined as mandatory causal dependencies by the protocol.

Cycle detection and classification MUST preserve the monotonic Verification State rules.

The valid causal `DAG` MUST be reconstructible deterministically from the authenticated Event Journal.

#### 15.6 Dependency-State Propagation — Proposed V1 Rules

**Dependency Classification:**

An implementation MUST distinguish mandatory verification dependencies from derived authorization, resolution, and effect dependencies.

Dependency-state propagation MUST follow the protocol-defined semantics of each dependency relationship.

**Missing Verification Dependencies:**

An Event whose mandatory verification dependencies are unavailable MUST remain `INCOMPLETE` until sufficient evidence is received.

The absence of a dependency required only for operational applicability MUST NOT, by itself, invalidate an otherwise verifiable Event.

**Invalid Verification Dependencies:**

When an Event requires another Event to be `VALID` as a mandatory verification prerequisite, and that prerequisite is conclusively `INVALID`, the dependent Event MUST fail the corresponding mandatory verification requirement.

An `INVALID` Event MUST NOT automatically invalidate every Event that references it.

Invalidity MUST propagate only where the applicable protocol rules establish a mandatory verification dependency.

**Resolution Dependencies:**

An Event MAY remain cryptographically `VALID` while its Resolution State is `BLOCKED` or `REJECTED`.

A transition from `READY` to `BLOCKED` MUST NOT, by itself, change the Event's Verification State.

Changes in authority-branch applicability MUST cause dependent Resolution and Effect States to be re-evaluated.

**Authorization Dependencies:**

A valid protected `OperationRequest` MAY remain `UNSATISFIED` while awaiting sufficient Authorization Events.

Absence of a required authorization quorum MUST NOT, by itself, cause the `OperationRequest` to become `INVALID` or `INCOMPLETE`.

A legitimately satisfied historical authorization quorum MUST remain distinct from the operation's current Resolution State.

**Propagation Scope:**

A derived-state change MUST propagate to all affected dependents whose applicability may change.

Unrelated Events and identity elements MUST NOT be blocked or invalidated solely because another graph region contains an invalid or blocked Event.

**Determinism:**

For the same authenticated Event set, accepted trust anchor, and protocol rules, dependency classification and propagated states MUST be deterministic.

Event reception order, timestamps, and local storage order MUST NOT determine dependency validity or operational applicability.

Verification State monotonicity MUST be preserved during all propagation and re-evaluation procedures.

#### 15.7 Stratified Resolution and Termination — Proposed V1 Rules

**Resolution Model:**

For V1, Identity state reconstruction MUST use a deterministic, well-founded evaluation model.

The resolution engine MUST distinguish the following logical evaluation responsibilities:
- Mandatory verification and causal ancestry;
- Historical authority eligibility and authorization-quorum evidence;
- Conflict detection from independently eligible candidates;
- Applicable authority-transition resolution;
- Current operational-effect reconstruction.

These responsibilities define logical dependency constraints and do not require a fixed number of implementation passes.

**Authority Frontier Evaluation:**

Authority transitions MUST be evaluated according to their authenticated authority ancestry.

An operation referencing a derived Authority Context MUST NOT become operationally applicable before the establishment and applicability requirements of that Context have been resolved.

For an exclusive authority-transition frontier, the engine MUST determine the set of independently eligible competing candidates before selecting an applicable successor.

Conflict detection MUST NOT depend on a competing candidate already having Resolution State `READY`.

A transition MUST NOT use its own resulting authority state to establish the validity or authorization of its predecessor.

**Historical Conflict Evidence:**

The historical evidence establishing a `META_CONFLICT` MUST be evaluated independently of the operational branch-selection effects of the conflicting `CONFLICT_RESOLUTION` operations.

An `ESCALATED_RECOVERY` MAY rely on independently verified historical escalation evidence, subject to all applicable Emergency authorization and governance requirements.

Establishment of a descendant Authority Epoch MUST NOT, by itself, invalidate the historical evidence required to justify its establishing transition.

Historical conflict evidence MUST remain distinct from its current operational blocking effects.

**Deterministic Reconstruction:**

For the same finite authenticated Event set, accepted `TrustBootstrap` and protocol rules, conforming implementations MUST produce equivalent final Verification, Authorization, Resolution, and Effect States.

The final reconstruction MUST NOT depend on Event reception order, local iteration order, storage order, or arbitrary identifier ordering.

A newly received Event MAY change previously derived Resolution and Effect States. Such re-evaluation does not constitute a failure of determinism.

**Termination and Derived Dependency Cycles:**

The resolution procedure MUST terminate for every finite input graph, either by constructing a deterministically resolved state or by identifying unresolved or invalid conditions according to protocol rules.

An implementation MUST NOT rely solely on unrestricted repeated state updates without a defined termination argument.

Mandatory causal cycles MUST be handled according to Section 15.5.

A circular dependency among derived resolution conditions MUST NOT automatically invalidate otherwise cryptographically valid Events.

Where such a circular dependency prevents a well-founded resolution, affected operational effects MUST remain blocked. The Global Identity State MUST be `BLOCKED` if the unresolved condition affects its authoritative core.

Implementations SHOULD expose an appropriate diagnostic for unresolved derived dependencies without introducing an additional Event Type or Verification State.

**Implementation Independence:**

Implementations MAY use dependency indexing, memoization, incremental recomputation, or full-graph reconstruction.

Such optimizations MUST preserve the same protocol-defined results as a complete reconstruction from the same authenticated evidence.

---

### 16. IdentityStore

#### 16.1 Responsibilities — Proposed V1 Rules

`IdentityStore` is the persistent evidence store and deterministic state-reconstruction engine for the public and verifiable state of Kryptos Identities.

Its responsibilities include:

- Receiving and identifying candidate Identity Events;
- Preserving authenticated historical Events and required authorization evidence;
- Tracking incomplete mandatory dependencies;
- Verifying Events according to their applicable verification rules;
- Reconstructing the authenticated Event Graph and authority ancestry;
- Deriving historical authorization quorums;
- Detecting protocol-defined conflicts from independently eligible candidates;
- Resolving applicable Root, Recovery, Emergency, and Epoch authority state;
- Reconstructing current operational Component, Delegation, and revocation effects;
- Propagating changes to affected derived states;
- Reporting unresolved authority conditions and available verification evidence.

`IdentityStore` MUST distinguish immutable historical evidence from derived protocol state.

`IdentityStore` MUST NOT directly establish or modify authoritative Identity state without the authenticated Events and protocol-defined authorization conditions required for the corresponding transition.

The ingestion of an Event MUST NOT be interpreted as acceptance of its proposed operational effect.

`IdentityStore` MUST NOT infer Root authority solely from possession of a valid Root private-key signature or a Root ID.

`IdentityStore` MUST NOT establish local Trust State. `TrustBootstrap` selection and local trust decisions belong to `TrustManager`.

Implementations MAY expose application-specific APIs for ingestion, evidence lookup, state reconstruction, and state queries.

Such APIs MUST NOT bypass the protocol-defined Verification, Authorization, Resolution, and Effect requirements.

The API examples included in this RFC are conceptual and do not define mandatory implementation-specific function names.

#### 16.2 Evidence Storage and Derived-State Indexes — Proposed V1 Rules

`IdentityStore` MUST preserve the authenticated historical evidence necessary to reconstruct the Identity state according to the applicable protocol rules.

The logical storage model MUST distinguish:

- Received or pending candidate Events and incomplete evidence;
- Authenticated historical Events and authorization evidence;
- Derived indexes, conflict records, authority state, and operational projections.

These categories MAY share a physical storage mechanism, provided their security and applicability semantics remain distinguishable.

The presence of a received Event MUST NOT cause that Event to be treated as authenticated or operationally authoritative before the required checks are satisfied.

An Event with missing mandatory verification evidence MAY remain pending in storage until the missing evidence is available.

An Event that conclusively fails verification MUST NOT contribute valid authority, authorization, conflict eligibility, or operational effects.

Implementations MAY retain invalid candidate data for diagnostics, subject to their storage and resource-control policies.

Such retained data MUST NOT be treated as valid authenticated evidence merely because it remains stored.

**Indexes:**

`IdentityStore` MUST support deterministic identification of the evidence and derived relationships needed for protocol reconstruction.

Implementations MAY use indexes keyed by:

- Identity ID and Event ID;
- Operation ID and associated Authorization Events;
- Root authority Establishing Transition ID;
- Authority Epoch ID and Authority Context ID;
- Root Conflict ID and competing transition candidates;
- Component ID and applicable Root authority-instance scope;
- Mandatory and derived dependency relationships.

Indexes MUST remain logically consistent with the authenticated evidence and applicable protocol rules.

An index entry MUST NOT independently establish authority or create a protocol-defined transition.

**Immutability and Retention:**

Authenticated historical Event content MUST remain immutable.

Duplicate receipt of the same canonically identified Event MUST NOT create a second logical Event.

Distinct Event content claiming the same Event ID MUST NOT be silently treated as an ordinary duplicate. The condition MUST be handled according to the applicable event-identity and integrity-verification rules.

Historical Authorization Events MUST NOT be marked as consumed when their quorums become satisfied.

Blocked, rejected, or otherwise inactive historical Events MUST NOT be discarded merely because their current operational effects are absent.

Physical compaction and derived-index rebuilding MAY be performed provided all evidence required for correct verification and state reconstruction is preserved.

Derived-state caches MAY be discarded and rebuilt without changing the authoritative result.

`IdentityStore` MUST NOT store Root private keys, protected authority private keys, or other secret signing material as part of its public identity journal.

#### 16.3 Event Ingestion and Verification — Proposed V1 Rules

Event ingestion MUST distinguish receipt, verification, historical authorization, operational resolution, and effect reconstruction.

On receiving a candidate Event, `IdentityStore` MUST identify the Event according to the applicable authenticated event-identity rules.

The Event MUST undergo its applicable structural, cryptographic, identity-binding, and mandatory verification-dependency checks.

Where mandatory verification evidence is unavailable, the Event MUST follow the `INCOMPLETE` Verification State rules.

Where a mandatory verification requirement conclusively fails, the Event MUST follow the `INVALID` Verification State rules.

An Event MUST NOT become `VALID` solely because its signature has been verified.

An Event MUST NOT become `VALID` while unresolved mandatory verification dependencies could still invalidate its causal ancestry.

Once an Event is sufficiently verified, the engine MUST update the relevant logical evidence relationships and derived-state reconstruction inputs.

For an Authorization Event, the engine MUST evaluate its contribution to the exact referenced `OperationRequest` under the applicable immutable Authority Context.

For an `OperationRequest`, quorum satisfaction MUST remain distinct from its Resolution State.

For an authority-transition candidate, independently eligible competing candidates MUST be considered before selecting an applicable exclusive successor.

Conflict detection MUST NOT depend on a competing candidate already having Resolution State `READY`.

An Event MUST NOT become `READY` solely because its signature is valid, all of its mandatory references are available, or no conflict is currently known.

An applicable operation MUST produce only its protocol-defined deterministic effects.

The engine MUST NOT create a redundant transition Event when the transition is fully derivable from the applicable `OperationRequest`.

Newly received evidence MUST trigger deterministic re-evaluation of every affected derived state.

The implementation MUST NOT expose a partially reconstructed combination of mutually inconsistent authority contexts and Root authority instances as a resolved authoritative state.

The processing sequence MAY be implemented incrementally or through full reconstruction, provided the protocol-defined results remain equivalent.

#### 16.4 Graph and Authority-State Reconstruction — Proposed V1 Rules

`IdentityStore` MUST reconstruct Identity state from authenticated Event content, mandatory causal dependencies, historical authorization evidence, and applicable protocol-defined relationships.

Reconstruction MUST distinguish:

- Mandatory verification and causal ancestry;
- Historical protected-authority eligibility and authorization-quorum evidence;
- Independently eligible conflict candidates;
- Applicable Root, Recovery, Emergency, and Epoch authority transitions;
- Current operational Component, Delegation, and revocation effects.

These responsibilities MUST follow the stratified reconstruction requirements of Section 15.7.

The reconstruction engine MUST distinguish mandatory causal dependencies from semantic references and derived state dependencies.

Derived authorization, resolution, and effect relationships MUST NOT be inserted into the mandatory causal dependency graph solely because they influence operational applicability.

Root authority instances MUST be reconstructed using their authenticated establishing transitions and applicable Authority Epochs.

Recovery and Emergency Authority Contexts MUST be reconstructed from their authenticated establishing transitions and canonical authority states.

An operation referencing a derived Authority Context MUST NOT become operationally applicable unless the establishment and applicability requirements of that context are satisfied.

Root conflicts MUST be detected using their exact predecessor Root authority-instance loci.

Protected Emergency governance conflicts MUST be detected using the applicable exclusive Emergency Authority Context frontier.

A uniquely applicable Root conflict-resolution decision MUST be applied to the entire referenced Root conflict locus.

Competing historical branches, authorization evidence, and rejected transitions MUST remain reconstructible.

A previously applicable authority transition that becomes `BLOCKED` MUST NOT cause automatic restoration of its predecessor authority.

`IdentityStore` MUST reconstruct the current authoritative Root, Recovery Authority Context, Emergency Authority Context, and Authority Epoch as a mutually consistent authoritative state.

When that authoritative state cannot be uniquely reconstructed, the Global Identity State MUST reflect the applicable unresolved condition.

Ordinary Component and Delegation effects MUST be evaluated separately within their applicable Root authority-instance scope.

An unrelated invalid, incomplete, blocked, or rejected ordinary Event MUST NOT, by itself, block the authoritative identity core.

Full-graph reconstruction and incremental reconstruction MUST produce equivalent protocol-defined results for the same finite authenticated evidence, accepted `TrustBootstrap`, protocol rules, and explicitly defined evaluation parameters.

Reconstruction MUST NOT rely on previously cached operational authority as proof of the current applicable authority state.

The reconstruction procedure MUST satisfy the termination and well-founded evaluation requirements of Section 15.7.

#### 16.5 State Reconstruction

**Global Identity State:**

The Global Identity State is a derived representation of the currently reconstructible authoritative identity state.

It MUST be determined from the applicable event graph and protocol rules, independently of event reception order.

The presence of unrelated `INCOMPLETE` or `INVALID` Events in the journal MUST NOT, by itself, prevent the Global Identity State from being `RESOLVED`.

Missing mandatory dependencies or unresolved conflicts MUST affect the Global Identity State only when they prevent reconstruction or applicability of the authoritative identity state.

A `RESOLVED` Global Identity State does not guarantee that no additional concurrent or conflicting Events exist outside the currently known journal.

The Global Identity State MUST be re-evaluated when relevant new evidence becomes available.

Trust State remains independent of Global Identity State.

**Global Identity State Scope:**

The Global Identity State MUST represent the resolution of the authoritative identity core, rather than the resolution of every Event or Component in the Identity Journal.

The authoritative identity core includes:
- the resolved Identity genesis;
- the currently applicable Root;
- the applicable Recovery Authority Context;
- the applicable Emergency Authority Context;
- the dependencies and protocol conditions required to determine these elements.
Ordinary Components, their Delegations, and their individual applicability conditions MUST be evaluated independently.

An unrelated `INCOMPLETE`, `INVALID`, `BLOCKED`, or `REJECTED` Event or Component MUST NOT, by itself, prevent the Global Identity State from being `RESOLVED`.

However, any Event or Component required to reconstruct the authoritative identity core MUST affect the Global Identity State when its unresolved condition prevents authoritative state reconstruction.

A `RESOLVED` Global Identity State does not imply that every Component is operational, that the journal is complete, or that no undiscovered conflicting Events exist.

**Authoritative Identity Core Consistency — Proposed V1 Rules:**

The authoritative identity core MUST include the uniquely applicable Authority Epoch and the Root, Recovery Authority Context, and Emergency Authority Context belonging to that applicable authoritative lineage.

The Global Identity State MUST NOT be reported as `RESOLVED` if these elements cannot be reconstructed as one mutually consistent authoritative state.

A derived current Root MUST be identified by its exact Root authority instance, not solely by its Root ID or cryptographic key.

When a previously applicable epoch-establishing or Root-establishing transition becomes blocked, `IdentityStore` MUST NOT automatically restore predecessor authority solely because the descendant transition is no longer applicable.

An authoritative-state query MUST NOT expose a partially updated mixture of incompatible Root instances, Authority Epochs, or protected Authority Contexts as a resolved state.

A `RESOLVED` Global Identity State MUST NOT be interpreted as local trust, journal completeness, or distributed finality.

---

### 17. Synchronization — Proposed V1 Rules

#### 17.1 Multi-Machine Identity State

The same Kryptos Identity MAY be represented, stored, and independently reconstructed by multiple machines.

Each machine MAY possess a different locally known subset of the authenticated Identity Event Graph.

The current authoritative state reconstructed by a machine MUST be derived from its available authenticated evidence, accepted `TrustBootstrap`, and applicable protocol rules.

A machine MUST NOT treat another machine's reported current Root, Authority Context, Authority Epoch, Resolution State, or Effect State as independently authoritative without the evidence required to verify that claim.

An Event received from another machine MUST satisfy the same Verification, Authorization, Resolution, and Effect requirements as an Event received from any other source.

The synchronization of authenticated evidence MUST NOT bypass the authority rules applicable to the underlying Events.

Local Trust State MUST remain separately governed by `TrustManager`.

The existence of multiple local representations of an Identity MUST NOT be interpreted as a guarantee that those representations are synchronized or contain complete evidence.

#### 17.2 Out-of-Order Event Reception

Authenticated Events MAY be received in any order, including before Events or authority contexts required to verify or apply them.

Event reception order MUST NOT determine causal ordering, authority succession, conflict priority, or operational precedence.

Logical causal ordering MUST be derived exclusively from authenticated dependencies and applicable protocol rules.

Two Events that are not causally ordered by such evidence MUST NOT be assigned an artificial causal order based on their reception times, local storage positions, timestamps, or Event IDs.

An Event received before a mandatory verification prerequisite MAY remain `INCOMPLETE` until the required evidence becomes available.

Receiving additional authenticated evidence MUST trigger re-evaluation of the affected states according to Section 15.

Intermediate locally reconstructed states MAY differ between machines possessing different evidence.

For the same finite authenticated Event set, accepted `TrustBootstrap`, protocol rules, and explicitly defined evaluation parameters, conforming implementations MUST derive equivalent final protocol states independently of reception order.

#### 17.3 Duplicate Events and Event Identity

Repeated reception of the same canonically identified Event MUST NOT create an additional logical Event or an independent authority-transition candidate.

An Event ID MUST NOT be treated as sufficient evidence of content equivalence before the applicable event-identity and integrity requirements have been satisfied.

If distinct received contents claim the same Event ID, the implementation MUST NOT silently discard the discrepancy as an ordinary duplicate.

Such a discrepancy MUST be handled according to the applicable cryptographic event-identity and integrity rules.

The implementation MUST NOT select one of the inconsistent contents as authoritative solely on the basis of reception order or storage order.

Retransmission of an identical Authorization Event MUST NOT increase its contribution to a quorum.

Distinct Authorization Events from the same eligible Component for the same `OperationRequest` MUST contribute at most once, according to Section 11.

Event deduplication MUST NOT implicitly merge distinct authenticated Root transitions or protected governance operations merely because they propose identical resulting state.

The exact canonical Event ID construction and content-equivalence rules remain subject to the applicable cryptographic specification.

#### 17.4 Missing Evidence and Dependency Recovery

A missing mandatory verification dependency MUST cause the affected Event to remain `INCOMPLETE` unless a conclusive mandatory verification failure has already been established.

An Event MUST NOT become `VALID` while unresolved mandatory verification dependencies could still invalidate its causal ancestry.

Missing evidence required only for operational authorization, resolution, or effect reconstruction MUST be handled according to the corresponding derived-state rules.

A valid `OperationRequest` lacking sufficient Authorization Events MUST remain `UNSATISFIED` without becoming `INCOMPLETE` solely because its quorum is unfinished.

A `VALID` Event whose operational prerequisites are missing or unresolved MAY remain `BLOCKED` without changing its Verification State.

A missing semantic reference MUST NOT automatically be interpreted as a missing mandatory causal verification dependency.

Implementations MAY request, retrieve, or otherwise acquire missing evidence through implementation-defined synchronization mechanisms.

Such mechanisms MUST NOT alter the meaning of the authenticated dependencies or substitute unverified remote state assertions for the required evidence.

When missing evidence becomes available, affected Verification, Authorization, Resolution, and Effect States MUST be re-evaluated according to their respective rules.

Unrelated Events and operational effects MUST NOT be blocked solely because evidence required by an independent graph region is missing.

#### 17.5 Concurrent Events and Conflict Detection

The existence of concurrent Events MUST NOT, by itself, establish a protocol conflict.

Concurrently received or independently created Events MAY coexist when their protocol-defined effects are compatible and their authority requirements are satisfied.

A protocol conflict MUST be detected only when the applicable independently eligible candidates satisfy the conditions of a conflict category defined in Section 14.

Such categories include:
- `CONFLICT`, involving competing Root-establishing transitions;
- `GENESIS_CONFLICT`, involving competing eligible `IdentityBootstrap` claims;
- `META_CONFLICT`, involving incompatible sufficiently authorized Root conflict resolutions;
- `EMERGENCY_GOVERNANCE_CONFLICT`, involving competing exclusive Emergency authority transitions.

Conflict detection MUST NOT require the competing candidates to have become `READY`.

An incomplete protected-operation authorization quorum MUST NOT, solely by its presence, establish an eligible competing transition.

Different Recovery Authority Contexts MAY authorize historical operations whose effects become mutually incompatible.

A descendant Recovery Authority Context MUST NOT, solely by its existence, invalidate a historical authorization quorum or automatically select a competing Root branch.

Concurrent ordinary Component and Delegation operations MUST follow their own applicability, revocation, and precedence rules rather than being automatically classified as Root governance conflicts.

The applicable conflict and authority-resolution rules MUST determine whether concurrent evidence blocks a current operational effect.

#### 17.6 Deterministic State Convergence

For a fixed finite authenticated Event set, accepted `TrustBootstrap`, protocol rules, and explicitly defined evaluation parameters, conforming implementations MUST reconstruct equivalent:
- Mandatory causal dependencies and Verification States;
- Historical Authorization States;
- Independently eligible authority-transition candidates and conflict classifications;
- Applicable Authority Epoch, Root, Recovery Context, and Emergency Context;
- Resolution States, Effect States, and the Global Identity State.

Equivalent final reconstruction MUST NOT depend on Event reception order, local storage order, local iteration order, or implementation-specific indexing strategies.

A machine MAY reconstruct state incrementally, while another MAY perform full-graph reconstruction, provided their results are equivalent for the same inputs.

Differences in locally available evidence MAY legitimately produce different intermediate or current authoritative-state projections.

Convergence for identical evidence MUST NOT be interpreted as a guarantee that independently synchronized machines will eventually receive identical evidence.

Synchronizing a reported derived-state snapshot MUST NOT replace verification and reconstruction of the authenticated evidence on which that state depends.

An implementation MAY use verified snapshots, checkpoints, indexes, or caches as optimizations, provided they preserve the required verification and reconstruction guarantees.

#### 17.7 Late Evidence and State Re-evaluation

Receiving previously unknown authenticated evidence MAY change the applicability of previously reconstructed authority transitions and operational effects.

A late-discovered independently eligible Root-transition candidate MAY establish a previously unknown Root conflict.

A previously `READY` Root transition MAY become `BLOCKED` when a competing eligible transition is discovered.

A late-discovered independently eligible incompatible ConflictResolution operation MAY establish a `META_CONFLICT` and suspend a previously applicable branch-selection effect.

An applicable Emergency authority-transition candidate MAY become contested when another independently eligible competing candidate is discovered at the same exclusive authority frontier.

When new evidence affects the authoritative identity core, the Global Identity State MUST be re-evaluated.

Previously cached current authority or operational permissions MUST NOT remain authoritative solely because they were previously derived from a smaller local Event set.

Late evidence belonging to a predecessor Authority Epoch MUST NOT automatically acquire operational authority in a descendant Epoch.

Predecessor-Epoch evidence MUST affect descendant Epoch applicability only when the applicable protocol rules establish a relevant verification, authorization, conflict, or authority-lineage relationship.

Previously applicable authority MUST NOT be automatically restored solely because a successor authority transition becomes blocked.

Historical Event content and authorization evidence MUST remain distinguishable from their current operational effects.

#### 17.8 Selective Withholding and Local Completeness

Kryptos V1 does not guarantee that a machine has received every authenticated Event that exists or may later become available for an Identity.

A malicious or unavailable peer MAY withhold otherwise valid Events, Authorization Events, conflicting authority transitions, or conflict-resolution evidence.

The absence of an Event from a locally known journal MUST NOT, by itself, be interpreted as cryptographic proof that the Event does not exist.

The absence of known conflicting evidence MUST NOT be interpreted as proof of irreversible distributed finality.

Global Identity State `RESOLVED` means that the authoritative identity core is resolved relative to the currently known authenticated evidence and applicable protocol rules.

Global Identity State `RESOLVED` MUST NOT be interpreted as proof of journal completeness, absence of hidden conflicts, or agreement among all machines representing the Identity.

The disclosure of additional authenticated evidence MAY cause a previously `RESOLVED` authoritative identity state to become `BLOCKED`.

A local implementation MUST NOT claim stronger completeness or finality guarantees than are established by its actual evidence and the applicable protocol rules.

Selective withholding, stale-state acceptance, and delayed conflict discovery are accepted limitations of Kryptos V1.

#### 17.9 Synchronization Mechanisms and Future Extensions

This RFC defines the protocol semantics of multi-machine evidence reconstruction but does not prescribe a network transport, peer-discovery protocol, gossip algorithm, or anti-entropy protocol.

Implementations MAY exchange authenticated Events, dependency evidence, Authorization Events, and protocol-defined supporting evidence using independently specified transport mechanisms.

Transport mechanisms MUST NOT introduce alternative authority rules or use arrival order as an authoritative tie-breaker.

Implementations MAY use content-addressed structures, Merkle indexes, or other authenticated synchronization optimizations, provided those mechanisms do not alter the protocol-defined Identity Event Graph semantics.

A Merkle inclusion proof MUST NOT, by itself, be interpreted as proof that all relevant Identity Events have been disclosed.

Kryptos V1 does not define a general distributed-finality mechanism for Root succession, Recovery governance, Emergency governance, or conflict-resolution decisions.

Future protocol versions MAY define authenticated evidence commitments, consistency proofs, independent witnesses, or distributed-finality mechanisms.

Such extensions MUST specify their additional security assumptions and MUST NOT silently redefine the historical authorization and authority rules of V1.

---

### 18. Conflict Resolution

#### 18.1 Conflict Identification

A Root `CONFLICT` is established when two or more distinct, independently eligible Root-establishing transitions claim exclusive succession from the same predecessor Root authority instance.

Normal `RootSuccession` Events and sufficiently authorized, independently eligible `RECOVERY_ROOT_SUCCESSION` `OperationRequests` MUST participate in the same conflict locus when they target that exact predecessor instance.

Conflict detection MUST NOT require the candidates to have already become `READY`.

#### 18.2 Resolution Authority

`ConflictResolution` is authorized by Components eligible for the `CONFLICT_RESOLUTION` permission within the applicable Authority Context.

The authorization threshold is a strict majority:
- `floor(N / 2) + 1`
with at least three eligible Conflict Resolution Authorities.

Conflict Resolution Authorities SHOULD be cryptographically independent from Root Succession Authorities.

#### 18.3 Conflict Resolution Representation — Proposed V1 Rules

A `CONFLICT` is a derived condition of the authenticated Event Graph. It is not an autonomous Identity Event.

A proposed resolution of a Root transition conflict MUST be represented by an `OperationRequest` whose Operation Type is `CONFLICT_RESOLUTION`.

The `OperationRequest` MUST identify:
- the exact Conflict ID;
- the selected Root-transition candidate by its authenticated Event ID or Operation ID, as applicable;
- the immutable Recovery Authority Context ID governing the resolution;
- all additional operation parameters and references required by the protocol.

A `CONFLICT_RESOLUTION` `OperationRequest` MUST NOT authorize itself.

A `CONFLICT_RESOLUTION` `OperationRequest` MUST identify or unambiguously reference at least one distinct, independently eligible competing Root-transition candidate as authenticated conflict evidence, in addition to its Conflict ID and selected candidate.

The referenced competing evidence MUST NOT be interpreted as an exhaustive enumeration of every existing or future candidate.

Authorization MUST be represented by independent Authorization Events referencing the exact Operation ID.

The applicable authorization threshold and eligible authorities MUST be derived from the referenced immutable Recovery Authority Context.

Satisfaction of the required authorization quorum MUST NOT, by itself, establish an applicable branch-selection effect.

A resolution operation produces its branch-selection effect only when its verification, authorization, eligibility, causal dependency, and conflict-resolution requirements are satisfied and its Resolution State is `READY`.

A `READY` resolution operation MUST produce a deterministic branch-selection effect without creating a redundant transition Event.

The original competing transitions, the resolution `OperationRequest`, and its Authorization Events MUST remain preserved in the immutable Identity Journal.

Multiple incompatible sufficiently authorized and independently eligible resolutions targeting the same Conflict ID MUST be evaluated according to the `META_CONFLICT` rules and MUST NOT be automatically selected or recursively resolved by ordinary `CONFLICT_RESOLUTION`.

#### 18.4 Branch Selection

A competing Root transition branch MUST NOT be selected solely on the basis of Event reception order, timestamps, Event ID ordering, or any other arbitrary tie-breaking rule.

Branch selection MUST be authorized through a `CONFLICT_RESOLUTION` `OperationRequest` referencing the exact Conflict ID, selected transition candidate, and applicable immutable Recovery Authority Context.

The selected branch MUST be identified explicitly by the `OperationRequest`.

A `CONFLICT_RESOLUTION` `OperationRequest` MUST NOT select a branch solely because its authorization quorum is satisfied. All mandatory verification, causality, eligibility, and conflict-resolution requirements MUST also be satisfied.

When a uniquely applicable `CONFLICT_RESOLUTION` `OperationRequest` becomes `READY`, its branch-selection effect MUST be applied deterministically.

The selected branch and its dependents MUST be re-evaluated for applicability. Competing non-selected branches MUST become `REJECTED` according to the applicable resolution rules.

Two or more sufficiently authorized and independently eligible ConflictResolution operations selecting mutually incompatible Root-transition candidates for the same Conflict ID MUST establish a `META_CONFLICT`.

Historical authorization-quorum satisfaction alone MUST NOT establish a Meta Conflict without independent eligibility.

Multiple independently eligible ConflictResolution operations selecting the same Root-transition candidate MUST NOT constitute a Meta Conflict solely because the operations, their witnesses, or their referenced Recovery Authority Contexts differ.

Where the applicable resolutions establish a single compatible Root-branch selection and no higher-level blocking condition applies, the branch-selection effect MUST be evaluated according to the applicable Resolution rules.

The existence of several compatible resolution operations MUST NOT, by itself, prevent their shared branch-selection result.

An incompatible independently eligible resolution discovered later MUST cause deterministic re-evaluation of the previously derived selection and dependent effects.

The protocol MUST NOT automatically arbitrate such a `META_CONFLICT` through ordinary `ConflictResolution`.

Human review and coordination MAY be used to prepare or approve proposed resolutions, but a separate local user action MUST NOT substitute for the required cryptographic authorization.

A newly discovered conflicting resolution MUST cause deterministic re-evaluation of previously derived branch selection and dependent operational effects.

#### 18.5 Meta-Conflict Evidence and Escalation — Proposed V1 Rules

**Meta-Conflict Evidence:**

A `META_CONFLICT` is a derived condition established by authenticated evidence of two or more mutually incompatible, sufficiently authorized, and independently eligible `CONFLICT_RESOLUTION` operations targeting the same Root conflict.

A `META_CONFLICT` is not an autonomous Identity Event.

Detection of a `META_CONFLICT` MUST NOT require the competing `CONFLICT_RESOLUTION` operations to have become `READY`.

Each competing resolution's mandatory verification requirements, referenced authority context, authorization quorum, and independent eligibility conditions MUST be evaluated without relying on the branch-selection effect of that resolution.

An incomplete authorization quorum MUST NOT, by itself, establish a `META_CONFLICT`.

**Escalation Evidence:**

An `ESCALATED_RECOVERY` operation using a `META_CONFLICT` as its escalation condition MUST identify or unambiguously reference sufficient authenticated evidence to reconstruct that condition.

Such evidence MUST include the disputed Root conflict, the incompatible resolution operations, and the authorization evidence required to establish their respective quorums.

The escalation condition MUST be verifiable independently of the resulting Authority Epoch and Root established by the `ESCALATED_RECOVERY`.

The Emergency Authority Context authorizing the escalation MUST be independently reconstructible and applicable according to the protocol's protected authority-governance rules.

**Non-Circular Resolution:**

The derived existence of a historical `META_CONFLICT` MUST NOT depend on the current operational applicability of an Authority Epoch established to recover from that conflict.

A successful `ESCALATED_RECOVERY` MUST NOT erase, invalidate, or suppress the authenticated historical evidence establishing its escalation condition.

The operation MUST NOT select either of the conflicting Root-resolution branches.

An `ESCALATED_RECOVERY` MUST NOT become `READY` solely because a `META_CONFLICT` exists. Its Emergency authorization quorum, authority-context applicability, exclusive-frontier rules, and all remaining protocol conditions MUST also be satisfied.

**Re-evaluation:**

Missing mandatory escalation evidence MUST prevent the escalation operation from becoming applicable.

When newly received evidence changes the applicability of a mandatory escalation prerequisite, the affected derived states MUST be deterministically re-evaluated.

Historical conflict evidence MUST remain distinguishable from its current operational blocking effect.

Conflict detection and recovery MUST NOT introduce a mandatory causal dependency from an escalation prerequisite to the operational effects of the escalation that relies upon it.

**Cross-Context Conflict Resolutions — Proposed V1 Rules:**

Two mutually incompatible `CONFLICT_RESOLUTION` operations targeting the same Root Conflict ID MAY reference distinct immutable Recovery Authority Contexts.

Each operation's authorization quorum MUST be independently verified against its own referenced Recovery Authority Context.

Historical quorum satisfaction MUST remain distinct from independent eligibility and current Resolution State.

The existence of a descendant Recovery Authority Context MUST NOT, by itself, invalidate a historically satisfied resolution quorum or revoke an already applicable Root branch-selection effect.

A `MANAGE_RECOVERY` operation MUST NOT implicitly select, supersede, or invalidate a Root conflict-resolution decision solely by modifying Recovery Authority membership or policies.

Two sufficiently authorized and independently eligible incompatible resolutions targeting the same Root conflict MUST be treated as a `META_CONFLICT`, even when their Recovery Authority Contexts differ.

Such a `META_CONFLICT` MUST NOT require proof of individual authority equivocation.

Quorum intersection MUST NOT be assumed between authorization quorums belonging to distinct Recovery Authority Contexts.

If one resolution is provably causally obsolete or otherwise independently ineligible under the applicable protocol rules, it MUST NOT contribute to a `META_CONFLICT` solely because its historical authorization quorum was satisfied.

Where a `META_CONFLICT` is established, ordinary `CONFLICT_RESOLUTION` MUST NOT automatically select one of the incompatible resolutions.

The affected Root branch-selection effects MUST remain blocked until an applicable higher-level recovery mechanism resolves the condition.

A subsequent Recovery Root Succession MAY replace an already established and applicable Root authority instance without reopening an unrelated previously resolved Root conflict, provided that the new succession satisfies its own authorization, causality, and applicability requirements.

---

### 19. Trust — Proposed V1 Rules

#### 19.1 TrustManager

`TrustManager` is responsible for establishing, maintaining, and evaluating local trust decisions concerning Kryptos Identities.

Cryptographic Verification State, Authorization State, Resolution State, Effect State, and Global Identity State MUST remain distinct from local Trust State.

`TrustManager` MUST NOT replace protocol-defined cryptographic authorization or conflict-resolution requirements.

A locally trusted Identity MUST NOT be treated as operationally usable when its required authoritative state is unresolved.

#### 19.2 TrustRecord

A `TrustRecord` represents a local trust decision concerning a specific Kryptos Identity and its accepted authenticated genesis.

A `TrustRecord` MUST identify the exact Identity ID and accepted `IdentityBootstrap` Event.

It MUST preserve sufficient information to distinguish the accepted genesis from a different genesis claiming the same Identity ID.

The local trust decision, its applicable bootstrap method, and its current Trust State MUST remain distinguishable from the authenticated Identity Journal.

A `TrustRecord` MUST NOT, by itself, establish protocol authority over Root, Recovery, or Emergency transitions.

#### 19.3 TrustBootstrap

`TrustBootstrap` establishes the initial local trust relationship by accepting a specific authenticated Identity genesis according to the applicable local trust policy.

The authenticated genesis MUST be verified before its acceptance as a trust anchor.

Accepting a genesis MUST NOT imply that every subsequently received Event or authority transition is applicable.

A conflicting genesis claim MUST NOT silently replace the accepted trust anchor.

#### 19.4 Trust States and Change Indicators

The local Trust States are `UNKNOWN`, `PENDING`, `TRUSTED`, and `REVOKED`, as defined by Section 6.4.

These states describe local trust decisions and MUST NOT be interpreted as cryptographic Verification or operational Resolution States.

Local trust revocation MUST NOT be confused with `ComponentRevocation` or `DelegationRevocation`.

A transition to Trust State `REVOKED` MUST NOT be inferred solely from an unresolved Root conflict.

Trust Change Indicators MUST remain distinct from Trust States.

An unexpected genesis substitution or other change relevant to the accepted local trust relationship MUST NOT be silently accepted.

The exact local approval, revocation, and trust-state transition policies require separate specification.

#### 19.5 TrustBootstrap Methods

`PRECONFIGURED`, `FINGERPRINT`, and `TOFU` identify distinct methods of establishing an initial local trust decision.

`PRECONFIGURED` trust MUST be bound to the expected authenticated identity information established by the applicable configuration.

`FINGERPRINT` trust MUST require verification against an independently authenticated expected identity fingerprint or equivalent authenticated reference.

A fingerprint received exclusively from the same untrusted source as the identity being verified MUST NOT, by itself, establish independent trust.

`TOFU` MAY establish a trust anchor on first observation according to the applicable local policy.

TOFU MUST NOT be represented as protection against substitution during an untrusted first encounter.

A subsequent unexpected genesis mismatch MUST NOT silently replace the previously accepted TOFU anchor.

#### 19.6 Trust Continuity

Trust continuity MUST be evaluated relative to the accepted Identity genesis and its authenticated authority lineage.

An applicable and authorized Root transition MAY preserve trust continuity without requiring a new `TrustBootstrap`.

A normal or Recovery Root succession MUST NOT, solely because it changes the current Root key, be interpreted as creation of a new Identity.

An unresolved Root conflict MUST NOT be automatically resolved through local Trust State.

Trust in the accepted genesis MAY remain established while the Global Identity State is `BLOCKED`.

A Root or protected authority state that cannot be established through an applicable authorized lineage from the accepted genesis MUST NOT inherit that genesis's local trust.

The accepted trust anchor MUST NOT be silently replaced by an otherwise cryptographically valid but independently established genesis.

#### 19.7 Trust and Operational Availability

Local Trust State `TRUSTED` MUST NOT, by itself, establish that an Identity possesses a uniquely applicable current Root or usable operational Components.

Global Identity State `RESOLVED` MUST NOT, by itself, establish local trust.

Operational use of an Identity MUST satisfy both the applicable local trust requirements and the protocol-defined authority and operational applicability requirements.

Trust continuity MUST NOT be interpreted as evidence of complete journal synchronization or irreversible distributed finality.

---

### 20. Protected Authority Governance

#### 20.1 Recovery Authority Governance

The Recovery Authority Set is an independently governed protected authority domain.

It MUST contain at least three distinct Recovery Authorities and MUST maintain enough eligible authorities to satisfy every mandatory Recovery policy.

Recovery Authorities MAY possess different protected permissions as explicitly defined by the applicable Recovery Authority Context.

The following protected operations require `MANAGE_RECOVERY` authorization:
- `ADD_RECOVERY_AUTHORITY`
- `REMOVE_RECOVERY_AUTHORITY`
- `CHANGE_RECOVERY_POLICY`

The applicable authorization threshold MUST be configured according to the referenced Recovery Authority Context and MUST require at least two distinct eligible authorities.

`RECOVERY_ROOT_SUCCESSION` requires its separately configured `ROOT_SUCCESSION` authorization threshold, which MUST require at least two distinct eligible authorities.

`CONFLICT_RESOLUTION` requires a strict majority of eligible Conflict Resolution Authorities, with at least three such authorities.

A Recovery Authority Context modification MUST be authorized according to the previous applicable context, never the resulting context.

A resulting Recovery Authority Context MUST satisfy every membership, permission and threshold-policy invariant before becoming applicable.

The Root MUST NOT unilaterally modify Recovery Authority membership or protected permissions.

Removing an authority from the Recovery Authority Set MUST NOT implicitly revoke the underlying Component or its unrelated permissions.

**Recovery Root Succession Across Authority Context Changes — Proposed V1 Rules:**

A `RECOVERY_ROOT_SUCCESSION` `OperationRequest` MUST be independently bound to its exact target Root authority instance and its immutable Recovery Authority Context ID.

Historical authorization eligibility MUST be evaluated according to the Recovery Authority Context referenced by the `OperationRequest`.

The establishment of a descendant Recovery Authority Context MUST NOT, by itself, prove that an `OperationRequest` referencing an ancestor context was causally created or authorized after that context transition.

Event reception order and untrusted timestamps MUST NOT be used to infer such causal ordering.

A historically satisfied authorization quorum MUST remain distinct from the current operational applicability of the corresponding Root succession.

A Recovery Root Succession referencing an ancestor Recovery Authority Context MUST NOT silently modify, replace, or acquire governance authority over a descendant Recovery Authority Context.

Two independently eligible Recovery Root Succession candidates targeting the same predecessor Root authority instance MUST be evaluated under the same Root conflict locus, even if their authorization contexts differ.

Missing or invalid mandatory authority-context evidence MUST be handled according to the applicable Verification and Dependency-State Propagation rules.

The conditions under which an ancestor-context Recovery Root Succession may become operationally applicable after a descendant Recovery Authority Context has been established remain subject to the cross-domain concurrency rules.

#### 20.2 Emergency Authority Governance

The Emergency Authority Set is a separately governed protected authority domain.

It MUST contain at least four distinct Emergency Authorities.

Emergency Authorities MUST NOT possess protected permissions outside:
- `ESCALATED_RECOVERY`
- `MANAGE_EMERGENCY`

The following operations require `MANAGE_EMERGENCY` authorization:
- `ADD_EMERGENCY_AUTHORITY`
- `REMOVE_EMERGENCY_AUTHORITY`
- `CHANGE_EMERGENCY_POLICY`
- `REPLACE_EMERGENCY_AUTHORITY`

`MANAGE_EMERGENCY` and `ESCALATED_RECOVERY` MUST use a threshold of exactly `(N-1)-of-N`, where `N` is the number of eligible authorities defined by the applicable Emergency policy.

Emergency Authority membership and governance policies MUST NOT be modified unilaterally by the Root or the Recovery Authority Set.

Emergency Authority Context modifications MUST be authorized exclusively under their referenced applicable Emergency Authority Context.

The resulting Emergency Authority Context MUST preserve every mandatory Emergency invariant, including minimum membership and authorization-policy satisfiability.

Emergency governance MUST remain operationally independent of the Root and normal Recovery authorities.

**Common Emergency Authorization Population — Proposed V1 Rules:**

For a given immutable Emergency Authority Context, all operations participating in its exclusive Emergency Authority Frontier MUST use the same eligible Emergency Authority Component set for authorization-quorum computation.

Every eligible Emergency Authority in that context MUST possess both `MANAGE_EMERGENCY` and `ESCALATED_RECOVERY` permissions.

The required authorization threshold for both permissions MUST be exactly `(N-1)-of-N`, where N is the number of distinct eligible Emergency Authority Components in that common set.

Operation-specific eligibility and escalation-condition requirements MUST remain separately enforceable and MUST NOT be interpreted as a change to the common authorization population.

A resulting Emergency Authority Context that violates these requirements MUST NOT become applicable.

#### 20.3 Protected Authority Enrollment

Protected Recovery and Emergency authority credentials MAY be established through their respective authorized governance operations without requiring a signature from the current Root.

Protected authority enrollment MUST use the common Identity Component cryptographic identity model.

A protected authority enrollment operation MUST identify the new Component ID, public key, cryptographic algorithm, applicable authority domain and required key parameters.

The operation MUST include or reference a valid proof of possession (`PoP`) of the corresponding private key.

The proof of possession MUST be bound to the intended enrollment request and authority domain.

A newly enrolled protected authority MUST NOT authorize its own enrollment.

The existence of an Identity Component MUST NOT implicitly grant protected authority membership or permissions.

Protected authority membership and permissions MUST be established exclusively by an applicable Authority Context produced by an authorized governance operation.

A successful enrollment operation MUST establish the new protected credential and its authorized membership atomically.

A protected authority enrollment operation MUST NOT create ordinary operational permissions or authority in another protected domain.

Ordinary Root-issued Component creation and `ComponentRevocation` MUST NOT bypass Recovery or Emergency authority-governance requirements.

An existing Component ID MUST NOT be rebound to a different cryptographic key.

For V1, protected authorities MUST use cryptographic keys distinct from the Root and ordinary operational Components.

Removing protected authority membership MUST NOT delete the associated historical cryptographic credential.

The registration and verification of protected authority credentials MUST be deterministically reconstructible from the authenticated Event Journal.

The exact cryptographic proof-of-possession construction is defined by [RFC-KPT-0003](RFC-KPT-0003.md).

#### 20.4 Emergency Governance Conflicts — Proposed V1 Rules

**Single-Successor Rule:**

For V1, an Emergency Authority Context MUST have at most one selected direct governance successor.

Distinct context-modifying `OperationRequests` originating from the same Emergency Authority Context are competing transition candidates.

Two or more distinct exclusive Emergency authority-transition candidates referencing the same Emergency Authority Context MUST constitute an `EMERGENCY_GOVERNANCE_CONFLICT` when each satisfies its required historical authorization quorum, mandatory verification requirements, and independent eligibility conditions.

Conflict detection MUST NOT require the competing candidates to have already become `READY`.

An `ESCALATED_RECOVERY` candidate MUST additionally satisfy its applicable independent escalation-condition requirements before contributing as an eligible competing transition.

This rule applies even when the proposed modifications would otherwise be commutative or produce equivalent membership and policy values.

Conflict detection MUST NOT require the competing operations to have already become `READY`.

An `OperationRequest` that has not satisfied its required quorum MUST NOT, solely by its presence, trigger an Emergency Governance Conflict.

Governance operations referencing a valid resulting descendant Authority Context are sequential transitions and MUST NOT be classified as competing direct successors merely because they perform similar actions.

An Emergency Authority MUST NOT authorize more than one distinct direct governance-successor proposal under the same Authority Context.

Violations constitute authority equivocation and MUST be preserved as authenticated evidence.

The protocol MUST NOT automatically merge competing resulting contexts or select a competing branch using reception order, timestamps, Event IDs or other arbitrary tie-breakers.

Conflicting transitions and their dependent effects MUST remain `BLOCKED`.

**Emergency Authority Frontier — Proposed V1 Rules:**

For V1, every applicable Emergency Authority Context defines an exclusive authority-transition frontier.

The following operations participate in this frontier:
- `ADD_EMERGENCY_AUTHORITY`
- `REMOVE_EMERGENCY_AUTHORITY`
- `REPLACE_EMERGENCY_AUTHORITY`
- `CHANGE_EMERGENCY_POLICY`
- `ESCALATED_RECOVERY`

A governance operation modifies the Emergency Authority Context within the current Authority Epoch.

An `ESCALATED_RECOVERY` operation establishes a new Authority Epoch and replaces the authoritative Root, Recovery Context, and Emergency Context.

Both categories MUST participate in the same exclusive-transition rule when they reference the same Emergency Authority Context.

Two or more distinct transition candidates referencing the same Emergency Authority Context, each satisfying its required authorization quorum and independent mandatory eligibility conditions, MUST be treated as conflicting authority-transition candidates.

An `ESCALATED_RECOVERY` candidate MUST additionally satisfy its protocol-defined escalation condition before it can participate as an eligible competing transition.

No candidate MUST be selected solely because of its Operation Type, Event reception order, timestamp, or Event ID.

The resulting conflict MUST be handled as an `EMERGENCY_GOVERNANCE_CONFLICT`.

Competing transitions MUST NOT be simultaneously applied or implicitly merged.

A valid transition referencing a descendant Emergency Authority Context is a separate, causally ordered transition and MUST NOT be classified as a competing direct successor of its ancestor solely because both operations belong to the same authority lineage.

An operation that is provably causally obsolete MUST NOT become applicable.

An unresolved conflict involving an `ESCALATED_RECOVERY` MUST prevent its resulting Authority Epoch from being treated as the uniquely resolved current Epoch.

The protocol MUST deterministically re-evaluate the applicability of previously reconstructed Epochs when new conflicting evidence becomes available.

For V1, no internal authority is defined to arbitrate sufficiently authorized conflicting Emergency authority-transition candidates.

#### 20.5 Emergency Governance Conflict Resolution — Proposed V1 Rules

For V1, no internal conflict-resolution authority is defined for an unresolved `EMERGENCY_GOVERNANCE_CONFLICT`.

Such conflicts MUST NOT be resolved using ordinary `CONFLICT_RESOLUTION`, `ESCALATED_RECOVERY`, or an implicit reuse of the common ancestor Authority Context.

Root, Recovery Authorities and ordinary Components MUST NOT select or override a conflicting Emergency governance branch.

Historical validity of conflicting operations and their Authorization Events MUST be preserved.

The affected Emergency governance state MUST remain `BLOCKED` while the conflict remains unresolved.

Operations and protocol effects that do not depend on the conflicting Emergency governance state MUST NOT be blocked solely because this conflict exists.

The Global Identity State MUST be `BLOCKED` when the authoritative Emergency Context cannot be uniquely reconstructed.

The protocol MUST NOT recursively resolve an Emergency governance conflict through an undefined higher authority.

Recovery from an irreconcilable Emergency governance conflict MAY require external intervention, establishment of a new Identity, and a separate `TrustBootstrap`.

A future protocol version MAY introduce an explicitly specified Emergency governance conflict-resolution mechanism.

#### 20.6 Emergency Conflict Propagation — Proposed V1 Rules

An `EMERGENCY_GOVERNANCE_CONFLICT` MUST block the competing Emergency Authority Context transitions and all protocol effects whose applicability depends on selecting one of their resulting contexts.

A competing operation that has not satisfied its applicable authorization quorum or mandatory eligibility requirements MUST NOT, solely by its presence, cause an `EMERGENCY_GOVERNANCE_CONFLICT`.

An unresolved Emergency governance conflict MUST prevent the affected Emergency Authority Context from being selected as the unique current applicable Emergency Context.

The Global Identity State MUST be `BLOCKED` when the current authoritative Emergency Context cannot be resolved.

The conflict MUST NOT automatically invalidate unrelated Root, Recovery, or ordinary Component Events.

Operations whose applicability is independent of the conflicting Emergency state MAY remain applicable, subject to all other protocol requirements.

An `ESCALATED_RECOVERY` operation MUST NOT use a contested Emergency Authority Context to bypass or implicitly resolve an unresolved `EMERGENCY_GOVERNANCE_CONFLICT`.

When new evidence establishes an additional sufficiently authorized competing transition, the affected Resolution and Effect States MUST be deterministically re-evaluated.

The historical cryptographic validity of an Event MUST remain separate from its current operational applicability.

A blocked or rejected protected enrollment operation MUST NOT grant operational authority to its proposed new Component.

#### 20.7 Emergency Authorization Commitment — Proposed V1 Rules

An Emergency Authority MAY participate in the preparation, review, or abandonment of a proposed protected operation without issuing an Authorization Event.

Preparatory approval MUST NOT be interpreted as cryptographic authorization and MUST NOT contribute to an authorization quorum.

An Authorization Event constitutes an immutable cryptographic commitment to the exact `OperationRequest` and Authority Context referenced by that authorization.

Once an Emergency Authority has issued an Authorization Event for an exclusive authority-transition candidate, it MUST NOT authorize another distinct competing direct authority-transition candidate from the same Emergency Authority Context.

This restriction applies to Emergency governance operations and `ESCALATED_RECOVERY` operations sharing the same Emergency Authority Frontier.

An Emergency Authority MAY authorize a subsequent operation referencing a distinct, applicable descendant Authority Context.

Abandoning a proposed operation MUST NOT invalidate, erase, or retract previously issued Authorization Events.

For V1, no mechanism is defined for safely transferring an existing cryptographic authorization commitment to another competing authority-transition candidate.

An operation whose authorization quorum cannot be completed MAY remain `UNSATISFIED` indefinitely.

Such an incomplete quorum MUST NOT, solely by its presence, create an `EMERGENCY_GOVERNANCE_CONFLICT`.

An Emergency Authority MUST NOT bypass the exclusive-transition signing rule solely because its previously authorized operation has not reached the required quorum.

`Authorization` equivocation MUST be detectable from authenticated evidence and MUST NOT automatically select a competing authority-transition branch.

The inability to complete or abandon partially authorized Emergency transitions is an accepted V1 availability limitation.

A future protocol version MAY introduce explicitly specified authorization cancellation, view-change, or finality mechanisms.

**Partial Commitment Deadlock — Accepted V1 Limitation:**

Under an `(N-1)-of-N` Emergency authorization policy, distinct authorities MAY become committed to different competing authority-transition candidates without either candidate reaching its required quorum.

If at least two authorities have committed to each of two competing candidates, neither candidate can obtain the required quorum without an authority violating the exclusive-transition signing rule.

Such a condition does not, by itself, constitute an `EMERGENCY_GOVERNANCE_CONFLICT`, because the competing authorization quorums have not been satisfied.

For V1, the protocol does not guarantee progress from this condition.

Emergency implementations SHOULD provide a coordinated preparation and pre-authorization procedure intended to reduce partial-commitment deadlocks.

Such coordination MUST NOT be interpreted as distributed finality or as a mechanism for retracting existing Authorization Events.

The inability to complete a necessary `ESCALATED_RECOVERY` following incompatible partial Emergency commitments is an explicitly accepted V1 availability limitation.

#### 20.8 Emergency Commitment Ledger — Proposed V1 Rules

**Commitment Global Model — V1 Security Model:**

**Purpose:**

Every conforming Emergency Authority signer MUST maintain durable commitment state to prevent accidental authorization equivocation across competing Emergency authority-transition operations.

The commitment ledger is local signer state. It is not an Identity Event, does not constitute authorization, and does not introduce a new Event Type.

**Commitment Scope:**

Each commitment MUST bind the signing authority to exactly one Operation ID under a specific Emergency Authority Context ID.

The signer MUST verify that the Operation ID corresponds to the exact authenticated `OperationRequest` being authorized.

For a given Emergency Authority Context, the signer MUST NOT authorize a different direct authority-transition candidate after committing to an earlier candidate.

A subsequent operation referencing a distinct, applicable descendant Authority Context MAY be authorized independently.

**Durability and Signing Order:**

Before producing an `Authorization` signature, the signer MUST durably record its commitment to the associated Operation ID and Authority Context ID.

The commitment record MUST become persistent before the signing key is used.

The signer MUST NOT produce an `Authorization` signature when the required commitment record cannot be durably established.

After signing, the signer MUST durably preserve the resulting Authorization Event before releasing it for transmission.

Following a crash, the signer MAY resume or retransmit authorization for the same committed Operation ID.

A crash MUST NOT automatically release a previously established commitment.

**Commitment States:**

An implementation MAY use local states equivalent to:
- `UNCOMMITTED`
- `LOCKED`
- `SIGNED`

These states are internal to the signer and MUST NOT be interpreted as Identity Journal verification, authorization, or resolution states.

A durable `LOCKED` commitment MUST continue to restrict authorization even when no Authorization Event is known to have been successfully transmitted.

**Rollback and Recovery Protection:**

The signer MUST protect the integrity and continuity of its commitment state.

Restoring an earlier ledger snapshot MUST NOT be treated as evidence that a previous authorization commitment never existed.

When commitment-state continuity or freshness cannot be reliably established, the signer MUST refuse new Emergency authority-transition signatures until continuity has been re-established through a trusted procedure.

Absence of an Authorization Event from the locally known Identity Journal MUST NOT be treated as proof that no previous commitment exists.

**Key Access and Multiple Devices:**

Emergency signing-key access MUST be mediated by the applicable commitment-enforcement mechanism.

The signing key MUST NOT be used through an alternative signing interface that bypasses commitment checks.

For V1, a single Emergency signing key SHOULD have one authoritative active signer.

Multiple signing devices sharing the same Emergency private key MUST NOT maintain independent, unsynchronized commitment states.

**Security Limitations:**

A purely local software ledger cannot guarantee rollback resistance when both the signing key and all trusted commitment state can be restored to an earlier snapshot.

Deployments requiring this guarantee MUST rely on suitable rollback-resistant state protection, a trusted external witness, or an equivalent mechanism that prevents use of stale commitment state.

Commitment tracking prevents accidental equivocation by conforming honest signers. It does not prevent deliberate equivocation by an attacker who can bypass the signer or directly use a compromised private key.

The commitment ledger does not resolve partial-authorization deadlocks and does not provide distributed finality.

**Commitment Atomicity and Rollback Protection — V1 Security Model:**

**Commitment Safety:**

An Emergency signer MUST enforce an exclusive commitment for each Emergency Authority Context.

Commitment reservation, concurrent-request exclusion, and signing authorization MUST be coordinated so that competing operations cannot independently pass the commitment checks.

A signer MUST durably establish its commitment before producing an `Authorization` signature.

An Authorization Event MUST be durably preserved before being released for publication.

**Crash Recovery:**

A crash, restart, or interrupted signing operation MUST NOT automatically release an existing commitment.

If a signing transaction is interrupted, the signer MUST either safely resume the same committed operation or refuse further signing until its commitment continuity can be verified.

Uncertain signing state MUST NOT be interpreted as an uncommitted state.

**Software V1:**

The software profile **MUST** provide durable commitment storage, concurrency protection, controlled key access, and fail-closed recovery from detected inconsistency.

The software profile does not guarantee resistance to complete rollback of the signing key and all trusted local state.

Implementations **MUST NOT** claim strong rollback resistance without a suitable independent trust anchor.

**Reinforced V1:**

The reinforced profile MUST protect commitment-state freshness against rollback within its declared threat model.

The trusted signing mechanism MUST bind authorization decisions to the exact Authority Context ID and Operation ID.

Rollback protection MUST include protection against substitution of conflicting commitment records, not merely detection of a lower storage version.

The signing key MUST NOT be usable through an interface that bypasses the trusted commitment-enforcement mechanism.

Hardware counters, secure storage, or external witnesses MAY be used, but their presence alone MUST NOT be treated as proof that the required security properties are satisfied.

**Recovery and Failure:**

A detected rollback, inconsistent trusted anchor, or unverifiable commitment history MUST cause new Emergency signing operations to fail closed.

Recovery procedures MUST NOT erase or replace a previous commitment without a separately specified mechanism preserving non-equivocation.

Safety takes precedence over automatic progress when the signer's trusted state cannot be established.

**Security Limitations:**

These protections do not guarantee distributed finality, prevent deliberate misuse of a compromised signing authority, or resolve partial-authorization deadlocks.

The implementation MUST document the capabilities and security assumptions of its Key Provider and trusted commitment-enforcement mechanism.

---

### 21. Security Considerations

- Compromised Root private key.

- Non-secret Identity ID.

- Event immutability.

- Signature validation.

- Nonce uniqueness.

- Conflict handling.

- `TrustBootstrap` risks.

- `TOFU` first-contact risk.

- Out-of-band fingerprint trust requirement.

- Partial `Authorization` Liveness Risk:
       - An incomplete Emergency authorization quorum may prevent otherwise legitimate future authority transitions when previously committed authorities cannot safely authorize competing candidates. 

       - V1 prioritizes prevention of conflicting authority transitions over guaranteed progress.

- Single-Authority Availability Attack — Accepted V1 Limitation:
       - Under an `(N-1)-of-N` Emergency authorization policy, a single non-cooperating Emergency Authority cannot, by itself, prevent authorization when all remaining authorities are available and free to authorize the same operation.

       - However, if one honest authority has already issued an immutable Authorization Event for a competing transition from the same Emergency Authority Context, a single non-cooperating authority may prevent a subsequent emergency operation from reaching its required quorum.

       - This condition does not require conflicting authorization quorums or an `EMERGENCY_GOVERNANCE_CONFLICT`.

       - A compromised authority may attempt to exploit this limitation by inducing premature honest authorization commitments and subsequently refusing to cooperate with an urgent `ESCALATED_RECOVERY`.

       - The protocol MUST NOT interpret an incomplete authorization quorum as proof that its participants are available to authorize a different competing transition.

       - Emergency authorization procedures SHOULD coordinate the required participants and verify the exact proposed operation before irreversible Authorization Events are issued.

       - Conforming honest Emergency signers MUST prevent accidental authorization equivocation, including across process restarts, device failures, and recovery from persistent storage.

       - For V1, this availability risk is explicitly accepted. The protocol does not guarantee emergency recovery in the presence of incompatible partial authorization commitments and non-cooperating authorities.

- Selective Event Withholding and Stale-State Acceptance.

---

### 22. Invariants

- Events are immutable.

- Every event has an Event ID.

- Events belong to exactly one Identity ID.

- Reception order does not define logical order.

- `INVALID` events cannot become `VALID`.

- `INCOMPLETE` events may become `VALID`.

- A conflict MUST NOT be silently resolved.

- Conflicting branches MUST NOT be deleted.

- Dependents of unresolved conflicts are `BLOCKED`.

- `ConflictResolution` is itself an authenticated `OperationRequest`.

- Re-evaluation propagates to affected dependents.

- Causal dependencies MUST NOT form cycles.

- Trust is not inferred solely from cryptographic validity.

- Private keys MUST NOT be stored in `IdentityStore`.

- The protocol requires a **verifiable cryptographic signature** and specifies the algorithm used; the cryptographic suites and their parameters are defined in a dedicated cryptographic specification.

- The recovery capability MUST remain usable when the Root it is intended to replace is compromised, but it cannot be guaranteed when the Emergency quorum is unavailable or locked by concurrent commitments.

- Authorization state is monotonic with respect to quorum satisfaction: once an operation has satisfied its required authorization threshold, a later revocation **cannot** reduce the already satisfied authorization quorum.

- A context-modifying operation MUST be authorized exclusively according to the Authority Context referenced by the operation, never according to the resulting context.

- Every protected `OperationRequest` references exactly one immutable Authority Context.

- Authorization is always evaluated against that referenced context, never against the resulting context.

- Newly added authorities **cannot authorize** their own addition.

- Authorities removed by an operation are eligible according to the old context until that operation takes effect.

- Reaching an authorization threshold does not by itself make an operation `READY`.

- The resulting authority state MUST satisfy all protocol invariants before the operation may become `READY`.

- Authority-set membership **is distinct** from Component existence and ordinary `KeyDelegation`.

- Root **cannot** unilaterally modify Recovery membership.

- Root and Recovery **cannot** modify Emergency membership.

- Emergency Authorities possess **only** `ESCALATED_RECOVERY` and `MANAGE_EMERGENCY`.

- Emergency governance uses `N >= 4` and `(N-1)-of-N`.

- `TrustBootstrap` is outside the internal authorization matrix.

- Resolution and Effect States are derived and recomputable; event reception order MUST NOT affect their final value.

- The Global Identity State MUST reflect the resolution of the authoritative identity core. Unrelated Events or Components MUST NOT affect it solely because their individual states are unresolved.

- Authority Context IDs MUST be epoch-bound and MUST be derivable without circular dependencies.

---

### 23. Open Questions

#### OQ-001

**RESOLVED**

Initial RootRecord authority ?

*RESOLUTION:*

The initial RootRecord is self-authenticated by the private key corresponding to the Root public key contained in the RootRecord.

The initial RootRecord is referenced by the unique IdentityBootstrap that establishes the identity genesis.

Self-authentication proves control of the Root private key but does not establish external trust.

Trust in the identity genesis is established separately through TrustBootstrap and TrustManager.

---

#### OQ-002

**RESOLVED**

IdentityComponent lifecycle and authorization model ?

*RESOLUTION:*

`IdentityComponent` is an autonomous Event in the Identity Journal.

A valid `IdentityComponent` Event establishes the existence and cryptographic identity of an operational Component.

A `KeyDelegation` separately grants operational authority to the Component.

The `Issuer` of an `IdentityComponent` is a Root authorized to create Components.

A Component created by a historical Root remains historically valid, but its current operational effect is determined by the protocol's applicability rules.

The Root is authorized to create ordinary IdentityComponent Events.

Creation of an IdentityComponent establishes only its existence and cryptographic identity.

Creating a Component does not implicitly grant operational permissions or membership in a protected authority set.

Protected Recovery or Emergency authority membership is governed by the applicable authority-context rules and cannot be granted unilaterally by the Root after bootstrap.

---

#### OQ-003

**RESOLVED**

ConflictResolution authority ?

*RESOLUTION:*

ConflictResolution is authorized by Components eligible for the CONFLICT_RESOLUTION permission within the applicable Authority Context.

The authorization threshold is a strict majority:
- floor(N / 2) + 1
with at least three eligible Conflict Resolution Authorities.

Conflict Resolution Authorities SHOULD be cryptographically independent from Root Succession Authorities.

---

#### OQ-004

**RESOLVED**

How should a causal dependency cycle be classified ?

*RESOLUTION:*

Causal dependencies **MUST** form a directed acyclic graph.
If the mandatory causal dependencies of authenticated Events form a directed cycle, every Event participating in that causal cycle violates a protocol invariant and MUST be classified as `INVALID`.

`CAUSAL_CYCLE` **MAY** be recorded as the invalidity reason; it is not a separate verification state.

Classification **MUST** be independent of event reception order. The Event that happens to be received last **MUST NOT** be singled out merely because its ingestion revealed the cycle.

A self-dependency is a causal cycle and makes the Event `INVALID`.

If a required dependency is still missing, the affected Event remains `INCOMPLETE`; a cycle is classified only once the available authenticated evidence is sufficient to establish it.

Events invalidated by a causal cycle **MAY** remain stored as immutable historical evidence, but they **MUST NOT** participate in the valid causal DAG or produce protocol effects.

Semantic reference cycles are not causal cycles unless the referenced relationships are themselves causal dependencies.

An authenticated Event whose mandatory causal dependencies participate in a directed causal cycle violates a protocol invariant and **MUST** be classified as `INVALID`.

---

#### OQ-005 

**RESOLVED**

Recovery Key Revocation Authority ?

*RESOLUTION:*

`REMOVE_RECOVERY_AUTHORITY(R1)` = `MANAGE_RECOVERY` + threshold >= `2-of-N`

`REMOVE_RECOVERY_AUTHORITY(R1)` removes `R1` from the protected Recovery Authority Set.
It requires `MANAGE_RECOVERY` authorization under the referenced Recovery Authority Context, using the configured threshold, which **MUST** be at least `2-of-N`.
Removing Recovery Authority membership does not revoke the underlying IdentityComponent itself.

---

#### OQ-006 

**RESOLVED**

Recovery Authority Multiplicity ?

*RESOLUTION:*

Recovery Components are independent cryptographic Components.
Protected Recovery permissions are explicitly established by the applicable Recovery Authority Context and are not inherited or implied by Component creation or ordinary KeyDelegation.

A dedicated recovery-management permission may be used to remove the Recovery Component from the Recovery Set without relying on the Root.

Authority membership is independent from Component existence and ordinary delegation.

---

#### OQ-007

**RESOLVED**

Threshold Policy ?

*RESOLUTION:*

**Recovery Authority Set**:
- `N >= 3`

`RECOVERY_ROOT_SUCCESSION`:
- configured threshold >= `2-of-N`

`ADD_RECOVERY_AUTHORITY`, `REMOVE_RECOVERY_AUTHORITY`, `CHANGE_RECOVERY_POLICY`:
- permission = `MANAGE_RECOVERY`
- configured threshold >= `2-of-N`

`CONFLICT_RESOLUTION`:
- configured threshold >= `floor(N/2)+1`

**Emergency Authority Set**:
- `N >= 4`

`ESCALATED_RECOVERY`:
- threshold = exactly `(N-1)-of-N`

`ADD_EMERGENCY_AUTHORITY`, `REMOVE_EMERGENCY_AUTHORITY`, `CHANGE_EMERGENCY_POLICY`:
- permission = `MANAGE_EMERGENCY`
- threshold = exactly `(N-1)-of-N`

Conflict Resolution Authorities **SHOULD** be cryptographically independent from Root Succession Authorities.
A Conflict Resolution Authority **MUST NOT** authorize more than one mutually incompatible ConflictResolution operation for the same Conflict ID under the same Authorization Context.

---

#### OQ-008

**RESOLVED**

Recovery Authority Set Management ?
How is the Recovery Authority Set initialized, modified, and protected? Which authorities are eligible to add or remove Recovery Components, and what authorization threshold is required ?

*RESOLUTION:*

The initial Recovery Authority Set is established during identity bootstrap because no Recovery Authority exists yet.

Bootstrap must establish enough Recovery Authorities to satisfy all mandatory Recovery policies.

After bootstrap, Root cannot unilaterally modify the Recovery Authority Set.

Add/remove operations affecting the Recovery Authority Set require `MANAGE_RECOVERY` authorization according to the applicable threshold policy.

A Set modification must not leave the identity unable to satisfy mandatory Recovery policies.

The resulting Recovery Authority Set MUST satisfy both the minimum membership requirement and every mandatory policy defined for that Set.

Membership in the Recovery Authority Set is a protected property and is not implied by Component creation or ordinary KeyDelegation.

The Recovery Authority Set **MUST** contain enough eligible authorities to satisfy all mandatory Recovery policies and **MUST NOT** be modified into an unusable state.

---

#### OQ-009

**RESOLVED**

How should threshold-based authorization be represented in the event journal, and how are individual Authorization Events associated with the operation they authorize ?

*RESOLUTION:*

Threshold-based authorization is represented using independent Authorization Events.

Each Authorization Event:
- is signed by one authorized Component;
- references exactly one Operation ID;
- is independently verifiable;
- contributes at most once to the authorization threshold of that
  operation.

The authorization threshold is evaluated over the set of distinct, eligible authorities that have issued valid Authorization Events for the operation.

Authorization Events remain immutable and are not modified or marked as consumed when their authorization is used.

Multiple Authorization Events issued by the same authority for the same operation contribute only once to the threshold.

---

#### OQ-010

**RESOLVED**

How should an Authorization Event identify the authority set and authorization policy applicable to the operation at the time the authorization is issued ?

*RESOLUTION:*

Each threshold-based operation is bound to an immutable authorization context.

The authorization context identifies the applicable Authority Set and authorization policy.

Authorization Events must be evaluated against the authorization context of the operation and cannot implicitly adopt later changes to the authority set or authorization policy.

changes to the applicable Authority Set or its authorization policies therefore affect future operations unless explicitly defined otherwise by the protocol.

---

#### OQ-011

**RESOLVED**

How does the revocation of an authority affect previously issued Authorization Events, particularly when the authorized operation has not yet reached its required threshold?

How are concurrent authorization and revocation events handled?

*RESOLUTION:*

An `Authorization` Event is cryptographically bound to exactly one `OperationRequest`, which references an immutable `Authority Context ID`.

`Authorization` eligibility and quorum satisfaction **MUST** be evaluated against the Authority Context referenced by the operation.

A cryptographically valid `Authorization` proves authorization under the referenced historical context. It does not prove that the signature was created before a subsequent authority revocation.

The protocol **MUST NOT** infer causal ordering from Event reception order or untrusted timestamps.

Once a historical authorization quorum has been validly established, subsequent changes to authority membership **MUST NOT** retroactively reduce that historical quorum.

However, historical quorum satisfaction **MUST** remain distinct from current operational applicability.

An operation referencing an earlier Authority Context **MUST NOT** silently inherit authority or produce effects in a descendant Authority Context.

If a protected operation is provably causally obsolete, it **MUST NOT** become applicable.

If its causal ordering relative to a context transition cannot be established, an otherwise eligible operation **MAY** form a competing historical branch. Mutually incompatible branches **MUST** be handled by the applicable conflict-resolution rules.

An operation belonging to an earlier Authority Epoch **MUST NOT** regain operational authority after a successful `Emergency Re-Bootstrap`.

**Accepted V1 limitation:**

Compromised former authority keys may contribute to sufficiently authorized competing historical branches when causal ordering cannot be established.

Such branches may cause blocking conflicts. The protocol prioritizes authoritative-state integrity over guaranteed availability under these conditions.

Strong distributed finality and additional protections against malicious historical forks are deferred to future protocol extensions.

---

#### OQ-012

**RESOLVED**

Who may create an OperationRequest, and should the right to propose an operation be restricted independently from the right to authorize it ?

*RESOLUTION:*

Creating an OperationRequest does not authorize or execute the operation.

Proposal authority is distinct from authorization authority.

By default, an OperationRequest MAY be proposed without requiring the permissions necessary to authorize its execution.

The applicable protocol rules MAY restrict proposal authority for specific Operation Types where required.

The creator of an OperationRequest does not implicitly contribute an Authorization Event, even if the creator is itself an eligible authority.

Execution remains dependent on the applicable authorization policy, valid Authorization Events, required dependencies, and conflict resolution.

Resource-abuse protections such as rate limiting, storage admission, and peer filtering are implementation or transport concerns and do not replace cryptographic authorization rules.

---

#### OQ-013

**RESOLVED**

How is the immutable authorization context of an OperationRequest anchored to a specific Recovery Authority Set state and authorization policy state?

*RESOLUTION:*

An OperationRequest references an immutable Authority Context ID.

The Authority Context ID is derived from the canonical representation of the complete authority state relevant to the protected authority domain.

When a context-modifying OperationRequest becomes READY, its protocol-defined Effect is deterministically applied to the referenced authority context.

IdentityStore reconstructs the resulting authority state and computes a new Authority Context ID from its canonical representation.

No additional state-transition event is required if the resulting state is fully and deterministically derivable from the READY OperationRequest and its dependencies.

The Authority Context ID is a cryptographic hash of a canonical, deterministically ordered representation of the complete relevant authority state.

An Event ID identifies an Event or transition, whereas an Authority Context ID identifies the resulting authority state. These concepts MUST NOT be conflated.

---

#### OQ-014

**RESOLVED**

How is the authorization policy applicable to an operation determined and verified, and how is an invalid or unauthorized policy declaration handled?

*RESOLUTION:*

The authorization policy applicable to an OperationRequest is not chosen by the operation creator.

It is deterministically resolved from:
- Operation Type + referenced Authority Context

An OperationRequest does not redefine its required permission or authorization threshold.

The referenced Authority Context must itself be valid and applicable to the operation.

An operation referencing an earlier Authority Context **MUST NOT** mutate or inherit into a descendant Authority Context. If it is not provably causally obsolete, it is treated as a concurrent transition from the referenced Context. If that conflict locus has already been resolved, the existing resolution applies to the newly discovered competing transition.

An operation that demonstrably depends on a descendant Authority Context while attempting to use one of its ancestors is causally obsolete and **MUST NOT** become applicable.

Concurrent operations legitimately derived from the same applicable context may create competing context branches and are handled through the normal conflict-resolution mechanism.

A causally obsolete context cannot be reused to bypass a newer applicable policy.

Operations legitimately created concurrently from the same previously applicable context are not considered obsolete solely because another branch later becomes known.

A context-modifying operation is authorized exclusively under the Authority Context referenced by the operation.

The resulting Authority Context **MUST** satisfy all protocol invariants before the operation may become `READY`.

CHECKPOINT C2

An old Authority Context can never silently mutate a descendant/current context.

If causally obsolete:
- reject/not applicable.

If causality cannot distinguish it from genuine concurrency:
- treat it as a competing branch.

---

#### OQ-015

**RESOLVED**

How should the protocol handle multiple mutually incompatible ConflictResolution operations for the same Conflict ID, particularly when multiple resolution quorums are satisfied due to authority equivocation?

*RESOLUTION:*

ConflictResolution uses a strict-majority authorization threshold to guarantee quorum intersection.

A Conflict Resolution Authority **MUST NOT** authorize multiple mutually incompatible resolutions for the same `Conflict ID` under the same Authorization Context.

Such behavior constitutes detectable authority equivocation.

Conflicting sufficiently-authorized ConflictResolution operations **MUST NOT** be recursively resolved through ordinary ConflictResolution.
The affected state remains blocked until an explicitly defined higher-level recovery rule applies (`ESCALATED_RECOVERY`).

**Only** the Emergency Recovery Set can resolve this issue by resetting the Root using Emergency Re-Bootstrap.

---

#### OQ-016

**RESOLVED**

How should the protocol recover when the normal ConflictResolution mechanism itself produces conflicting sufficiently-authorized resolutions?

*RESOLUTION:*

Escalated Recovery is an exceptional, human-mediated re-bootstrap mechanism used when the normal ConflictResolution layer itself becomes inconsistent.

It is authorized by a cryptographically independent Emergency Authority Set using a dedicated `ESCALATED_RECOVERY` permission.

Escalated Recovery is only applicable when a protocol-defined escalation condition exists, such as conflicting sufficiently-authorized ConflictResolution operations.

A successful Escalated Recovery does not select one of the conflicting Root branches. It establishes a fresh Root and a fresh normal Recovery Authority Context while preserving the previous history as immutable evidence.

Emergency authorities **SHOULD** be maintained independently and in colder storage than normal Recovery authorities.

The default V1 Emergency Authority Set contains at least 4 independent Emergency Authorities.

ESCALATED_RECOVERY requires **exactly** `(N-1)-of-N` authorization threshold in the default V1 configuration.

A valid protocol-defined escalation condition is mandatory in addition to the authorization quorum.

A successful Escalated Recovery establishes a **fresh Root**, **fresh normal Recovery Authority Context** and **fresh Emergency Authority Context** without selecting either conflicting Root branch.

The `Identity ID` remains unchanged.

A successful Emergency Re-Bootstrap terminates the operational applicability of all authority and operational state anchored exclusively in the pre-re-bootstrap authority domain.

The exact cryptographic constructions are defined by [RFC-KPT-0003](docs/RFC-KPT-0003.md).

---

#### OQ-017

**RESOLVED**

Emergency Authority Governance ? Identity Bootstrap ?

*RESOLUTION:*

Emergency Authority Set is established during bootstrap.

After bootstrap:
- Root cannot modify it
- Recovery cannot modify it
- Emergency Set self-governs

Permissions:
- `ESCALATED_RECOVERY`
- `MANAGE_EMERGENCY` (`ADD_EMERGENCY_AUTHORITY`, `REMOVE_EMERGENCY_AUTHORITY`, `CHANGE_EMERGENCY_POLICY`)
- and nothing else

`MANAGE_EMERGENCY` = `(N-1)-of-N`
`ESCALATED_RECOVERY` = `(N-1)-of-N`
Minimum members: `N >= 4`

Identity Bootstrap is a unique genesis procedure that atomically establishes the Identity ID, initial Root, initial Recovery Authority Context, and initial Emergency Authority Context.

The bootstrap is the only phase in which these initial authority sets may be established without pre-existing Recovery or Emergency authorization.

Once the bootstrap becomes `READY`, the bootstrap exception is permanently closed. Root, Recovery, and Emergency governance subsequently follow their normal independent authorization rules.

Initial authority members must provide proof of possession of their corresponding private keys, and bootstrap configuration must satisfy protocol-defined minimum safety constraints.

IdentityBootstrap authentication does not establish external trust; TrustBootstrap remains a separate process.

Emergency Set is **self-governed**, and it's the **final trust domain**.

Root and Recovery Authorities:
- **cannot** modify Emergency Set.
- **cannot** grant Emergency membership.
- **cannot** lower Emergency policy.

**If two or more Emergency Keys become permanently unavailable, recovery becomes IMPOSSIBLE.**

---

#### OQ-018

**RESOLVED**

How should the protocol handle multiple distinct valid IdentityBootstrap events claiming the same Identity ID?

*RESOLUTION:*

An Identity ID has exactly one accepted genesis.

Multiple distinct valid IdentityBootstrap events claiming the same `Identity ID` constitute a genesis ambiguity and **MUST NOT** be resolved using Root, Recovery, ConflictResolution, or Emergency authorities derived from either competing bootstrap.

Reception order, timestamps, Event ID ordering, or other arbitrary deterministic tie-breakers MUST NOT select a genesis.

Genesis selection requires an external TrustBootstrap decision or an already-established trusted genesis.

Until a trusted genesis is established, the identity remains blocked.

Competing valid bootstraps constitute `GENESIS_CONFLICT` (or an equivalent dedicated global state).

Normal ConflictResolution and Escalated Recovery **MUST NOT** resolve a Genesis Conflict because their authority domains derive from the competing bootstraps themselves.

---

### 24. Future Extensions

Possible future extensions of the Kryptos identity protocol include:

- additional trust bootstrap mechanisms;
- additional recovery mechanisms;
- threshold or multi-party recovery;
- additional delegation models;
- additional identity event types;
- additional conflict resolution mechanisms;
- distributed or remote identity stores;
- protocol evolution for post-quantum cryptographic algorithms;
- protocol for batch reauthorization explicitly authenticated by the new root during a succession;
- external witness protocol.

These extensions are not part of the current specification.

---