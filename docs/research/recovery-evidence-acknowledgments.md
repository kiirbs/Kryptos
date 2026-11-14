# Identity Graph — V1 Validation Requirements

**Status**: *DEFERRED — Future Protocol Version*

## Purpose

Authenticating evidence observed by individual Recovery authorities.

## Candidate design

Optional evidence commitments in `Authorization` Events.

## Limitations

No guarantee of completeness, chronology of hidden events, or distributed finality.

## Related tests

`G-072` to `G-079`

## Recovery Evidence Acknowledgments — Proposed Design Note

A Recovery evidence acknowledgment is a cryptographically authenticated commitment to a specified set of Recovery operation evidence known to its signer.

Such acknowledgments are evidentiary only. They do not constitute an additional Recovery authorization, Root succession, conflict-resolution decision, or proof of distributed finality.

An acknowledgment of an authorized `CONFLICT_RESOLUTION` does not independently establish that the corresponding Root branch is currently applicable.

The presence of an acknowledgment MUST NOT grant priority to the acknowledged operation over another independently eligible conflicting operation.

The absence of an acknowledgment MUST NOT, by itself, invalidate an otherwise valid historical Recovery operation, revoke a Root authority instance, or establish causal obsolescence.

An acknowledgment MUST NOT be interpreted as proof that all existing or subsequently discoverable Recovery evidence was known to its signer.

If a future protocol extension supports optional evidence commitments in Authorization Events, the commitments MUST be cryptographically bound to their respective signed Authorization Events and MUST NOT alter the Operation ID being authorized.

Unavailability of optional acknowledged evidence MUST NOT, by itself, prevent the underlying governance operation from satisfying its independent authorization and applicability requirements.

The exact commitment format, signed-evidence representation, domain separation, and verification procedure remain to be defined in a future specification.

---