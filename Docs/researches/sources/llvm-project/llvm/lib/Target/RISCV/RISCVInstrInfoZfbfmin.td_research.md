# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfbfmin.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfbfmin.td`
- Purpose: experimental `Zfbfmin` scalar BFloat16 conversion support.
- Important symbols/configuration: only two real instructions here, `FCVT_BF16_S` and `FCVT_S_BF16`; patterns for bf16 select, loads/stores via `FLH/FSH`, conversions to/from `f32` and optionally `f64`, and bit-move/bitconvert interactions with `Zfhmin`.
- Dependencies: requires `HasStdExtZfbfmin`; optional ties to `HasStdExtD` and `HasStdExtZfhmin`. Reuses half-precision move/load/store infrastructure from `Zfh`.
- Integration role: introduces bf16 as a codegen-visible scalar type using existing halfword memory ops and FMV helpers, rather than standalone bf16 loads/stores.
- Risks: file explicitly notes double-rounding for `f64 -> bf16`; that is a semantic limitation worth preserving in tests/documentation.
- Study notes: small but semantically important. Most behavior is pattern-driven, not encoding-heavy.
