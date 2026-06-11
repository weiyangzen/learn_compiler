# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-diags.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-diags.s`
- Purpose: large negative test suite for AArch64 assembler diagnostics across addressing modes, immediates, unpredictable cases, system instruction operand rules, relocations, and operand counts.
- Important symbols/configuration: `RUN` captures stderr and checks both some successful output and many errors; `foo:` plus numerous malformed instructions drive parser and semantic validation.
- Dependencies/integration role: stress-tests front-end validation, range checks, unpredictable-instruction diagnostics, special relocation syntax rejection, SYS/TLBI operand requirements, NEON operand counting, and conflict detection for writeback/exclusive ops.
- Risks: very diagnostic-text specific and therefore brittle; combines many unrelated failure classes in one file, making regressions noisier to isolate.
- Study notes: this is the best file for understanding LLVM’s semantic validator boundaries. The load/store “unpredictable” sections and SYS/TLBI arity rules are especially valuable.
