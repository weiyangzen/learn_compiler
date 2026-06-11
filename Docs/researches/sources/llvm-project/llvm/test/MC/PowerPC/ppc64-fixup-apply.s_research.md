# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-apply.s

Source group: `group-006932-5ac362b61d6b`
Grouped report: `Docs/researches/groups/group-006932-5ac362b61d6b_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-fixup-apply.s`
- Purpose: verifies that resolvable PowerPC fixups are applied directly into emitted object bytes when symbol values are known in the same assembly unit.
- Important symbols/config: `.set` symbols (`target`..`target7`, `v1`..`v4`), `.text` and `.data` sections, arithmetic modifier forms like `@l`, `@ha`, `@h`, `@high`, `@higher`, `@highest`, local labels `1:`/`2:`, and object inspection with `llvm-readobj -S --sd`.
- Dependencies/integration: exercises assembler expression evaluation plus relocation/fixup lowering for halfword extractors and section data emission, with BE/LE byte expectations for final object contents.
- Integration role: important ABI/tooling test because it checks not just emitted fixup records but the final applied bytes in object sections when relocation can be resolved early.
- Risks: relies on exact semantics of high/adjusted-high extraction and addend carry behavior (`+0x8000@ha` cases). These are easy places for silent regressions if fixup application logic changes.
- Study notes: the file is a compact reference for PowerPC immediate-part extractors; the paired `@l` / `@ha` and `@high` / `@higha` expectations show how carry-adjusted upper parts are meant to materialize.
