# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoF.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoF.td`

Foundation for scalar single-precision FP and `Zfinx`. It defines common FP DAG nodes, the reusable `ExtInfo` abstraction used by higher FP files, rounding-mode operands, FP instruction templates, all F-extension instruction families, assembler aliases, and most generic FP codegen patterns.

Important symbols/configuration:
- Key target DAG nodes include `riscv_fclass`, `riscv_fround`, `riscv_fsgnjx`, RV64-specific move/conversion tracking nodes (`riscv_fmv_w_x_rv64`, `riscv_fmv_x_anyextw_rv64`, `riscv_fcvt_w_rv64`, `riscv_fcvt_wu_rv64`, strict variants), and semantic min/max nodes.
- `ExtInfo` is the central abstraction for parametrizing FP instruction families over standard FP registers (`FExt`) and integer-register FP (`ZfinxExt`).
- Rounding mode operands are explicit: `frmarg` and `frmarglegacy` support optional parsing/printing and legacy default-to-`rne` behavior for compatibility.
- Reusable instruction templates (`FPFMA_rrr_frm`, `FPALU_rr(_frm)`, `FPUnaryOp_r(_frm/_frmlegacy)`, `FPCmp_rr`, `PseudoFROUND`) are the backbone for F/D/Q/Zfh families.

Dependencies/integration:
- Depends on base integer/load/store machinery from `RISCVInstrInfo.td`.
- Supplies abstractions later reused by `RISCVInstrInfoD.td` and likely higher-precision/half-precision files.
- Many custom inserter/parser hooks are external: rounding mode parsing/printing/decoding, quiet compare pseudos, and `PseudoFROUND`.

Risks:
- `ExtInfo` couples predicates, decoder namespace, register classes, value types, and integer type width; errors here propagate to every FP extension file.
- The distinction between `frmarg` and `frmarglegacy` preserves old toolchain decode compatibility; changing defaults could break assembly round-tripping.
- RV64 uses target-specific nodes to preserve sign-extension facts around FP-to-int conversions; replacing them with generic nodes can cause duplicated or incorrect conversions.

Study notes:
- This file is both a concrete F-extension definition and the generic FP DSL for the rest of RISCV FP TableGen.
- Patterns are organized by semantic class: arithmetic, classification/sign ops, min/max, comparisons, moves, and conversions, each split across `F` and `Zfinx`.
- The comments around saturation, strict FP, and “anyext/signext tracking” are high-value because they explain why many target-specific DAG nodes exist at all.
