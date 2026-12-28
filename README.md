# mncs-math

<!-- MNCS:generated:begin -->
## Project entry

Machine-native scientific mathematics for MNCS in MNCS Language: exact tiers, concrete-shape linear algebra, tensors, intervals, autodiff, numerical methods, optimization, statistics, reproducible randomness, and binary64 floats -- every expectation oracle-derived and frozen into corpora.

```bash
bin/mncs-math scalar --backend mncs-research-bytecode --output-dir target/conformance/scalar/mncs-research-bytecode
```

Declared capabilities (declarations do not establish execution health):

- `math-library/0.1` — mncs-library (experimental)

Semantic sources and ownership: `.mncs/projections.json`.
<!-- MNCS:generated:end -->

Machine-native scientific mathematics for MNCS, written in MNCS
Language: exact integer/rational/fixed-point tiers, concrete-shape
linear algebra (through 6x6), index-map tensors plus data kernels,
interval arithmetic, dual-number autodiff with exact Halley steps,
exact numerical methods, lattice optimization, exact statistics
with covariance, reproducible randomness, and a binary64 float
tier — every expectation derived by an independent oracle and
frozen into self-contained corpora.

## Layout

- `src/math/` — 27 modules (`error`, `internal`, `scalar`,
  `rational`, `bigint`, `fixed`, `complex`, `vector`, `matrix`,
  `linalg`, `tensor`, `interval`, `autodiff`, `deterministic`,
  `statistics`, `numerical`, `optimize`, plus the wave-2 science
  push: `float`, `poly`, `modular`, `ntt`, `sparse`, `linalg5`,
  `tdata`, `bigintx`, `ode`, and the native-testing campaign's
  `approx` tolerance policy).
- `tests/corpora/` — frozen schema 0.2 expectations, including explicit
  `runtime_failure` cases. Independent tables and calculations live in the
  [Math reference](https://github.com/epi13/mncs-reference-studies/tree/main/experimental/native-oracles/mncs-math).
- `tests/native/` — native `mncs-test` property suites (profile
  0.18 `test` declarations over the 0.6–0.12 library): identities,
  commutativity, inverses, boundary reasons, float discipline,
  determinism, and fixed-seed generative sweeps. Expected traps stay
  in `*-traps` corpora (native tests cannot assert traps). See
  `docs/native-testing.md`.
- `examples/` — runnable programs with frozen corpora.
- `repro/` — minimal language/backend pressure reproducers, each
  with `case.mncs`, `corpus.json`, `README.md`, and `expected.md`.
- `rfcs/` — accepted design records; `docs/` — capability notes,
  `docs/error-model.md`, `docs/performance.md`,
  `docs/generics.md` (measured per-size copy costs), and
  `docs/language-pressure.md` (the evidence-backed roadmap for the
  next language run).

## Verify

With sibling `mncs-test` and `mncs-stdlib` checkouts, run `bin/mncs-math scalar-properties --format text` on Linux. On Windows use `mncs-gen10.exe run-launcher bin/mncs-math scalar-properties --format text` with drive-letter library resolution. CI pins the toolchain and both libraries.

The project entry runs a scalar smoke check. The full command inventory in
`.mncs/project.json` includes 27 source studies, two native property suites
and 34 corpora on each of five backends. Each experiment reports per-case
steps and expectation results. Keep unresolved compiler obligations visible
as UNKNOWN even when all cases match.

See `docs/native-testing.md` for the two-layer verification model
(frozen corpora for exact values and expected traps; native suites
for laws and properties).

Language profiles 0.6–0.12 per module (float tier needs 0.12);
toolchain `mncs-language` is external and read-only. Only this
repository is modified by this work.
