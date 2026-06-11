# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/zero-idioms.s

Source group: `group-007085-53dea34d179a`
Grouped report: `Docs/researches/groups/group-007085-53dea34d179a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/zero-idioms.s`
- **Purpose:** Single-iteration `llvm-mca` test for zero-idiom behavior and dependency-breaking characteristics, with timeline and register-file statistics enabled. It compares scalar self-`sub`/`xor`, MMX/SSE/AVX self-comparisons and self-subtractions, `andn`/`pandn`, and XOR-family idioms.
- **Important configuration:** `RUN` uses `-timeline -register-file-stats -iterations=1`. Checks include block totals, per-instruction metrics, register-file mapping counts, port pressure, a full timeline, and average scheduler wait metrics. The source comment explicitly frames the comparison around cases that Skylake renamer-based zeroing does **not** optimize: 16/8-bit GPRs, MMX, and `ANDN` variants.
- **Dependencies:** Depends on `llvm-mca` timeline output stability, register-file accounting, Alder Lake P scheduling/rename model behavior, and `FileCheck`.
- **Integration role:** This is a behavior test, not just a latency table dump. It verifies how `llvm-mca` models dependency breaking and rename effects for semantic zero idioms across scalar, MMX, SSE, and AVX encodings.
- **Risks:** Despite being a “zero-idiom” test, total uOps still equal total instructions (`83`), so this file is sensitive to subtle interpretation changes: the model is not simply erasing these instructions. The timeline is especially fragile because any scheduler or rename tweak changes queue wait times and retirement placement. The included non-zero-destination variants (`... , %xmm5` / `%ymm5`) are important controls and should not be conflated with self-destination zero idioms.
- **Study notes:** The scalar self-`sub`/`xor` cases are the clean baseline. SIMD/MMX compare/self-subtract forms remain ordinary executed instructions here, with visible queueing in the timeline. `ANDN` variants are included specifically because they are semantic-zero candidates but not classic rename-zero idioms. The register-file stats (`87` mappings created, max `66`) show this test is also checking rename/mapping pressure, not just throughput.
