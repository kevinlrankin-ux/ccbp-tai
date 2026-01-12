# TAI Formal Conformance Checklist (Implementations)

## A. Constitutional Alignment
- [ ] CCBP authority unchanged if TAI removed
- [ ] TAI does not authorize, justify, or enforce actions

## B. Signaling Invariant
- [ ] Signals are informational-only
- [ ] No directive, prescriptive, or urgency language
- [ ] No coupling to actuators or enforced workflows

## C. Schema Compliance
- [ ] All required fields present
- [ ] No forbidden fields present
- [ ] TTL enforced; lifecycle is Emit → Observe → Expire

## D. Artifact Integrity
- [ ] Activation Record exists
- [ ] Sunset Condition defined and testable
- [ ] Deferred Visibility Ledger is append-only and durable

## E. Misuse Handling
- [ ] Misuse vectors detected and logged
- [ ] No silent suppression paths exist
- [ ] Audit trails preserved under failure

## F. Inspectability
- [ ] Guaranteed post-sunset disclosure
- [ ] Ledger references resolvable
- [ ] Forkability preserved
