# Research: sources/llvm-project/llvm/test/MC/WebAssembly/data-section-combined.s

Source group: `group-006950-d619a330aa71`
Grouped report: `Docs/researches/groups/group-006950-d619a330aa71_research.md`

## `sources/llvm-project/llvm/test/MC/WebAssembly/data-section-combined.s`
Purpose: verifies multiple data symbols can share one custom data section and still produce correct code/data relocations. Important symbols are `test0`, `a`, `b`, and section `mysec`; the second RUN uses `llvm-objdump -d -t -r` to confirm `i32.const` immediates relocate to offsets `0` and `8` with `R_WASM_MEMORY_ADDR_SLEB`. Risk: relocation offsets are layout-sensitive. Study note: good example of how `.size` boundaries define symbol addresses within one segment.
