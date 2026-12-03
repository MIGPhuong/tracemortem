# TraceMortem — verification and acceptance matrix

> Living verification document for Kiroween 2026, category **Frankenstein**. This connects source code to reproducible behavior; it does not invent Kiro conversation history.

| Behavior | Implementation | Reproducible evidence |
|---|---|---|
| Normalize event records | `src/engine.js` | Valid/invalid record tests |
| Import JSON, JSONL, CSV and timestamped logs | `src/engine.js` | Parser and CSV quoting tests |
| Display explicitly synthetic cases | `src/samples.js` | Sample normalization tests |
| Graph shared trace-ID relationships | `src/engine.js`, `src/app.js` | Trace correlation test |
| Link leads to observable events | `src/engine.js` | Evidence ID consistency test |
| Provide a timestamped investigation timeline | `src/app.js` | Activity histogram tests |
| Export a defensible incident report | `src/engine.js` | Markdown escaping and source ID tests |
| Deploy static app | `scripts/build.mjs`, workflows | GitHub CI + Pages workflow success |

## Verified automated checks
- `npm run check && npm run build` completed successfully in the packaging environment: **27 tests passed**, static build succeeded (2026-12-03).
- Sample logs are fictional. "Lead scores" are deterministic heuristics, **not** root-cause probabilities.
- A Kiro IDE `Stop` hook is configured in `.kiro/hooks/verify-tests-on-stop.json` to run `npm run check`. Its **configuration is not proof it has executed in Kiro**.

## Manual acceptance run for judges
1. Open https://migphuong.github.io/tracemortem/ and choose the checkout incident.
2. Inspect the service graph, the first observed ERROR and evidence IDs.
3. Switch to Timeline, Evidence locker and the Case report.
4. Filter evidence by service and severity; inspect one raw event.
5. Load a second synthetic case or import a JSONL log; export an incident report.
6. Confirm no network upload is needed for processing.

## Kiro attribution
The entrant reports using Kiro during development. Which exact sessions, prompts and implementation changes were Kiro-assisted is not independently verifiable from these files. Do not attribute specific code, spec or test to Kiro without a real source or entrant confirmation. Specs, steering and the configured hook are concrete workspace configuration.
