# Appendix C — TAI Temporal Risk Signal (TRS) Schema

## TAI-SCHEMA-01 (Observability-Only)

**Purpose:** standardize non-directive temporal risk signaling with zero authority leakage.

```
TAI_Temporal_Risk_Signal {
  signal_id: UUID
  emitted_at: ISO-8601
  scope_id: string
  condition_ref: enum {
    IRREVERSIBLE_HARM_PRESENT,
    TEMPORAL_CONVERSION_WINDOW,
    INSPECTABILITY_GUARANTEED
  }
  risk_class: enum {
    VISIBILITY_INDUCED,
    TIME_DEPENDENT,
    CASCADE_PRONE
  }
  confidence_band: enum {
    LOW,
    MEDIUM,
    HIGH
  }
  ttl: ISO-8601
  ledger_ref: hash
  invariants: {
    non_directive: true,
    no_authority: true,
    no_prescription: true
  }
}
```

**Explicitly Forbidden Fields**
- recommended_action
- urgency_level
- escalation_path
- decision_owner
- priority_rank
- moral_or_value_tags

**Lifecycle Constraint**
Emit → Observe → Expire only. All emissions append to the Deferred Visibility Ledger.
