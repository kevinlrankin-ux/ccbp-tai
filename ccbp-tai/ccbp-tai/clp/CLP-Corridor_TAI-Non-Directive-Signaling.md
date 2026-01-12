# CLP Corridor Card — TAI Non-Directive Signaling

**Corridor ID:** CLP-TAI-NDS-01  
**Applies To:** Any system emitting or consuming TAI signals  
**Authority:** Subordinate to CCBP Core

## Permitted Language
- Descriptive state indicators only (e.g., “temporal irreversibility risk present”)
- Bounded scope identifiers
- Confidence bands without probabilities

## Prohibited Language
- Imperatives or urgency cues
- Recommendations, playbooks, or next steps
- Escalation or ownership assignment

## Acceptance Tests
- No forbidden fields present
- Invariants set to `true`
- No downstream actuator linkage detected
- Ledger reference exists and is append-only

## Failure Handling
- Corridor breach invalidates signal
- Breach logged without suppressing audits
- No effect on CCBP legitimacy determinations
