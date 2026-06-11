# Research: sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m4-targetfeatures.s

Source group: `group-007061-a4e4e1a374a2`
Grouped report: `Docs/researches/groups/group-007061-a4e4e1a374a2_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/ARM/m4-targetfeatures.s`
Purpose: verify that target features passed to `llvm-mca` affect accepted instruction coverage and scheduling output for Cortex-M4.

Important symbols/configuration: the `RUN` line adds `-mattr=+fp64`; the body contains only `vadd.f32` and `vadd.f64`. The checks assert both are accepted and modeled identically as `1` uOp, latency `1`, throughput `1.00`, using `M4Unit`.

Dependencies: `llvm-mca`, ARM/VFP parsing, Cortex-M4 model feature plumbing, `FileCheck`.

Integration role: this is a feature-toggle smoke test more than a broad scheduler test; it proves `+fp64` exposes `vadd.f64` in this environment.

Risks: small scope means high sensitivity to feature-name changes, FPU capability modeling, or mnemonic acceptance rules. If the model later distinguishes scalar FP resources from generic `M4Unit`, this file will need updates.

Study notes: the contrast between `f32` and `f64` is the point here; the expected equality in the checks confirms the test is about feature enablement, not nuanced performance differentiation.
