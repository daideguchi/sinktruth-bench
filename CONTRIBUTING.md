# Contributing to `sinktruth-bench`

Thank you for helping grow this open, detector-free benchmark corpus!

## Rules
1. **No detectors, scanners, or exploit code.** Cases must be declarative JSON describing a harmless synthetic input, a naive declared check, and the expected resolver verdict (`DRIFT`, `TRUE`, `HINT`, or `REJECT`).
2. **Use harmless synthetic markers only** (e.g., `ST_CANARY_*`, `*.invalid`, `alice_synth` / `bob_synth`). Never submit real credentials, private URLs, or live targets.
3. **Include near-miss / patched twins** so benchmark users can measure false-positive restraint, not only recall.
4. **Conform to `schema/bench_case.schema.json`** with a unique ID and a public CVE/GHSA/RFC reference where applicable.
5. **License**: Contributions are submitted under the repository's [MIT License](LICENSE).
