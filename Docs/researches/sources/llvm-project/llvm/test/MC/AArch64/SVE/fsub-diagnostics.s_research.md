# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsub-diagnostics.s`
Purpose: broad negative coverage for `fsub` across immediate, predicated vector, and unpredicated vector forms. Important checks: only immediates `0.5`/`1.0` are accepted, dest/source tie rules apply to predicated vector form, widths must match, predicates are restricted, and non-predicated vector `fsub` is MOVPRFX-incompatible. Integration role: documents most parser rules for this multi-form instruction family. Risks/study notes: this file is dense and sensitive to assembler normalization and MOVPRFX semantics.
