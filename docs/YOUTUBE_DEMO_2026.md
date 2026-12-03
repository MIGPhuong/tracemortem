# TraceMortem — real YouTube demo recording script (about 100 seconds)

Use a **real screen recording of the running web app**, not a sequence of still images. The provided visual walkthrough draft is a storyboard only.

- 00:00–00:12 — The problem: incident logs are fragmented. TraceMortem combines observability with evidence-board investigation (Frankenstein).
- 00:12–00:30 — Open https://migphuong.github.io/tracemortem/ and select the synthetic checkout outage; point to total events, errors and services.
- 00:30–00:49 — Inspect trace-ID service connections and the earliest recorded ERROR. Clarify that links mean trace correlation, not causal proof.
- 00:49–01:09 — Switch to Timeline, select a time bucket; navigate to Evidence locker and filter by severity/service.
- 01:09–01:28 — Open a raw event; return to overview and switch to one of the other *synthetic* cases. The app recalculates metrics.
- 01:28–01:42 — Open Case report and download Markdown; show event ID references.
- 01:42–01:55 — Show public GitHub, root .kiro Specs/Steering/Hook and CI checks. Describe Kiro's *actual* contributions truthfully using the entrant's experience; do not imply that unverified hooks ran or that heuristic scores are AI probabilities.

Video: MP4 with English narration or readable captions, ideally under three minutes, uploaded publicly to YouTube as required for Kiroween. This project's incident data is synthetic, not real production customer logs.
