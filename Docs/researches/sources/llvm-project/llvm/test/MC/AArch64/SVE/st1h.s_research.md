# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/st1h.s`
Main encode/decode regression for generic `st1h`, accepted with either `+sve` or `+sme`; dependencies are `llvm-mc`, `llvm-objdump`, and `FileCheck` prefixes for instruction text, encoding bytes, missing-feature errors, and unknown decode. It exercises alias normalization from bare `zN.{h,s,d}` to `{ zN.* }`, VL-scaled immediates, and register-offset forms requiring `lsl #1`; study note: compare against `st1h-sve-only.s` to separate universally legal forms from SVE-only non-streaming ones.
