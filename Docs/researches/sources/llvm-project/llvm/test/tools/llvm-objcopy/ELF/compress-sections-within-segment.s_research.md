# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/compress-sections-within-segment.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/ELF/compress-sections-within-segment.s`
Purpose: negative test forbidding section compression/decompression for ELF sections inside a loadable segment. Important symbols/configuration: ET_EXEC with `PT_LOAD` covering `.text` and already-compressed `foo`; three failing `--compress-sections` invocations checked. Dependencies/integration: policy enforcement in `llvm-objcopy` to avoid mutating segment-contained contents. Risks/study notes: even “no-op” format requests on an already-compressed in-segment section must fail.
