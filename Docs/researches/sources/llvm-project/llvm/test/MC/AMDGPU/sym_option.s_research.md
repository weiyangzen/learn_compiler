# Research: sources/llvm-project/llvm/test/MC/AMDGPU/sym_option.s

Source group: `group-006900-d99ef589ccc9`
Grouped report: `Docs/researches/groups/group-006900-d99ef589ccc9_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/sym_option.s`
- Purpose: Tests symbolic `.option.machine_version_{major,minor,stepping}` values per selected GPU.
- Important symbols/config: Separate `RUN` lines across many pre-GFX9 targets; output is just `.byte` expansion for the option symbols.
- Dependencies: Target identification tables inside assembler.
- Integration role: Ensures machine-version symbols remain stable for source that emits target-coded metadata or conditionally assembles.
- Risks: Renaming/reclassifying targets can silently break code that depends on these numeric version fields.
- Study notes: This is target-info plumbing, not instruction encoding.
