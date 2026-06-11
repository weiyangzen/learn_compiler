# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-zero-lat-movs.s

Source group: `group-007054-85d80590435a`
Grouped report: `Docs/researches/groups/group-007054-85d80590435a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Neoverse/V3AE-zero-lat-movs.s`
- Purpose: verifies that a set of zeroing and plain move instructions are modeled as zero-latency on Neoverse V3AE.
- Important symbols/config: `RUN:` uses `llvm-mca -instruction-tables`, so the test checks static instruction properties instead of timeline simulation. The instruction list spans integer zeroing (`mov x1, #0`, `mov x1, xzr`, `mov w1, wzr`), FP/SIMD zero moves (`fmov`, `movi`), and plain register copies (`mov w1, w2`, `mov x1, x2`).
- Dependencies: relies on the V3AE instruction scheduling/resource tables exposed by `llvm-mca` and on `FileCheck` exact matching of table rows.
- Integration role: this protects the microarchitecture model’s move-elimination / zero-latency treatment. The checks require `#uOps = 1`, `Latency = 0`, `RThroughput = 0.10`, and no pressure on any listed execution resource.
- Risks: these are highly model-specific expectations. If the backend starts accounting such moves differently, this will fail immediately. The “no resource pressure anywhere” checks are especially strict.
- Study notes: the interesting part is breadth: the test is not limited to zero-register sources, it also asserts plain GP register-to-register `mov` is zero-latency in the model. That makes this file a compact summary of which move-like instructions V3AE treats as effectively free in dependency chains.
