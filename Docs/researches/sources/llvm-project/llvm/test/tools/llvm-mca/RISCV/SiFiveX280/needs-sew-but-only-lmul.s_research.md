# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/needs-sew-but-only-lmul.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/needs-sew-but-only-lmul.s`
- Purpose: verifies that specifying LMUL without SEW falls back to worst-case SEW for SEW-sensitive ops.
- Important symbols/config: comment says exactly that; first `vdiv.vv` follows `LMUL M1` only, second adds `SEW E8`; both remain `128/128`.
- Dependencies/integration: fallback logic inside the RISCV instrumentation layer.
- Risks/study notes: documents intended policy clearly; if backend later infers SEW from preceding `vsetvli`, this test would need deliberate revision.
