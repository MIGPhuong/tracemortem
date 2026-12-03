# Implementation tasks and Kiro backlog

## Functionality implemented in the initial working prototype
- [x] Three clearly labeled synthetic incident datasets
- [x] Event normalization and multi-format import
- [x] Correlation map from shared trace IDs
- [x] Deterministic investigative lead scoring with evidence references
- [x] Timeline, severity filters, evidence search, event inspector
- [x] Markdown incident report export
- [x] Responsive interface and Node unit tests
- [x] Static deployable distribution

## Additional Kiro tasks / attribution to be verified
- [ ] Review this spec inside Kiro and capture actual revisions/implementation steps
- [ ] Implement a substantial meaningful improvement (e.g. HAR/OTLP adapter or competing hypothesis viewer)
- [ ] Add browser automation and/or property-based test cases through Kiro
- [x] Configure a Kiro `Stop` hook to run `npm run check` (`.kiro/hooks/verify-tests-on-stop.json`).
- [ ] Verify that the hook actually triggered during a Kiro session and record its output
- [ ] Document specific Kiro features actually used and the changes produced; the entrant reports Kiro usage, but the exact edits/sessions are not independently attributable from this repository
- [ ] Validate public HTTPS app and record truthful demo video
