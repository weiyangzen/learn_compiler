# Research: sources/llvm-project/llvm/unittests/TargetParser/RISCVTargetParserTest.cpp

Source group: `group-007266-8f08c51c0fdd`
Grouped report: `Docs/researches/groups/group-007266-8f08c51c0fdd_research.md`

## `sources/llvm-project/llvm/unittests/TargetParser/RISCVTargetParserTest.cpp`
- Purpose: targeted tests for RISC-V target-parser utilities outside ISA-string parsing, mainly vector `vtype` encoding helpers and tune-feature parsing/validation.
- Important symbols:
  - `RISCVVType::getSameRatioLMUL`, `getSEWLMULRatio`, `encodeVTYPE`.
  - `RISCVVType::IME::*` helpers validate lambda encoding/decoding and extra VTYPE bitfield packing for RV32/RV64.
  - `RISCV::getAllTuneFeatures`, `parseTuneFeatureString`, `getCPUConfigurableTuneFeatures`.
- Dependencies/configuration:
  - Uses `SmallVector`/`StringRef` utilities and `is_contained`.
  - Error checking mixes `errorToBool(...)`, `toString(...)`, and type checks like `Err.isA<RISCV::ParserWarning>()`.
- Integration role:
  - Protects ABI/encoding-sensitive logic for VTYPE bit layouts, including exact expected encoded constants such as `0x3c0000d0ULL` and `0x7e000000000000d0ULL`.
  - Validates tune-feature directive parsing used by processor-specific optimization configuration, including implications, inverses, alias directive names, warnings, and per-CPU allowlists.
- Risks:
  - Hard-coded encoded VTYPE constants will fail on any bit assignment/layout refactor, even if semantically intended.
  - Tune-feature tests assume exact inventory counts (`20U`) and exact implication sets; adding/removing TableGen-marked features or changing implication graphs will break them.
  - Warning-vs-error behavior is part of the contract here; parser severity changes will be visible.
- Study notes:
  - `IME` tests imply `Lambda=0` is a special “dynamic”/absent encoding case.
  - Tune-feature parsing distinguishes plain features, inverse directives, and custom directive spellings like `enable-default-unroll`.
  - CPU configurability is explicit: `sifive-x280/x390/x180` expose only `single-element-vec-fp64` and `full-vec-fp64`, while `rocket` exposes none.
