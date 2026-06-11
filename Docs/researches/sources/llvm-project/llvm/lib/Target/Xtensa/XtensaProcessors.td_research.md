# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaProcessors.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaProcessors.td`
- Declares named processors and their enabled feature sets.
- Important definitions: `Proc`, `generic`, `esp32`, `esp8266`. `esp32` enables dense/windowed/fp/mac16/atomics/TLS/div/debug/etc.; `esp8266` is a smaller subset with `extendedl32r` and without windowed/fp.
- Dependencies: feature atoms from `XtensaFeatures.td`.
- Integration role: user-facing CPU names map to concrete backend capability bundles and therefore ABI/instruction legality.
- Risks: processor feature lists define real compatibility boundaries; e.g. `esp32` enables `FeatureTHREADPTR` and `FeatureS32C1I`, which materially changes TLS/atomic lowering.
- Study notes: useful starting point when reproducing target-specific behavior, because many code paths are feature-gated rather than CPU-name-gated.
