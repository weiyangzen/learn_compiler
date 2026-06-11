# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoQ.td

Source group: `group-006568-fc029d59e0d8`
Grouped report: `Docs/researches/groups/group-006568-fc029d59e0d8_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoQ.td`
This file defines the RISC-V `Q` quad-precision floating-point extension in TableGen. Compared with `P` and `V`, it is compact: mostly direct instantiation of generic floating-point instruction templates for `f128`/`FPR128`.

Important symbols/configuration:
- `QExt : ExtInfo<..., [HasStdExtQ], f128, FPR128, FPR32, FPR64, ?>` is the central type descriptor. `QExts` and `QExtsRV64` drive the later `foreach` expansion.
- Base load/store defs: `FLQ` and `FSQ` use `FPLoad_r`/`FPStore_r` with 128-bit scheduling classes `WriteFLD128` / `WriteFST128`.
- Arithmetic, FMA, conversion, compare, classify, and integer-conversion instructions are all emitted through generic multiclasses such as `FPFMA_rrr_frm_m`, `FPALU_rr_frm_m`, `FPUnaryOp_r_frm_m`, and `FPCmp_rr_m`.
- RV64-only integer conversions (`FCVT_L_Q`, `FCVT_LU_Q`, `FCVT_Q_L`, `FCVT_Q_LU`) are isolated in `QExtsRV64`.

Dependencies/integration role:
- Depends on generic FP TableGen templates and scheduler resources defined elsewhere. This file’s job is mostly to bind those abstractions to the `Q` extension’s type/register class and opcodes.
- Integrates asm aliases too: short forms like `fmv.q`, `fabs.q`, `fneg.q`, `fgt.q`, `fge.q`, and zero-offset `flq/fsq`.
- Pseudos `PseudoFLQ` and `PseudoFSQ` indicate interaction with later expansion/lowering stages for symbolic or nontrivial addressing cases.

Risks:
- Correctness is concentrated in generic template parameters and scheduler selection; small parameter mistakes would affect many instructions uniformly.
- `frm` vs `frmlegacy` split matters for conversions and could be easy to misuse when adding new defs.
- Alias behavior intentionally prefers canonical compare mnemonics (`flt.q`/`fle.q`), so tests must distinguish accepted aliases from printed forms.

Study notes:
- Treat `QExt` as the anchor. Most of the file is “generic FP instruction family + `QExt`”.
- The scheduling annotations are high-value: they show intended execution class differences across add/mul/div/sqrt/convert/compare even though the instruction bodies are generic.
