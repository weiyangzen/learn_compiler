# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoD.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoD.td`

Double-precision floating-point extension file, covering standard `D` and register-integer variants `Zdinx`/RV32 `IN32X`. It defines f64-specific DAG nodes, operand/register abstractions, concrete instructions, aliases, and lowering/patterns for arithmetic, conversions, comparisons, loads/stores, and RV32 pair-move support.

Important symbols/configuration:
- DAG nodes `RISCVBuildPairF64` and `RISCVSplitF64` bridge RV32 soft-float style two-GPR transfers and have `GINodeEquiv` mappings for GlobalISel merge/unmerge.
- `ExtInfo` instances `DExt`, `ZdinxExt`, `Zdinx32Ext` parameterize the same instruction families over true FP registers vs integer-backed FP register classes (`FPR64`, `FPR64INX`, `FPR64IN32X`).
- Real instructions span `FLD`/`FSD`, FMA, arithmetic, sqrt, sign-injection, min/max, comparisons, class, int/float conversions, and RV64 `FMV_X_D`/`FMV_D_X`.
- Assembler pseudo/alias layer provides `fmv.d`, `fabs.d`, `fneg.d`, non-canonical `fgt.d`/`fge.d`, and quiet compare pseudos.

Dependencies/integration:
- Heavily depends on generic FP templates from `RISCVInstrInfoF.td`: `ExtInfo`, `FPLoad_r`, `FPStore_r`, `FPALU_rr_m`, `FPUnaryOp_r_frm_m`, `PatSetCC_m`, `PseudoFROUND`, `SelectCC_GPR_rrirr`.
- Uses base helpers like `LdPat`, `StPat`, integer extension predicates (`sexti32`, `zexti32`), and register classes from the base file.
- RV32 Zdinx loads/stores either use dedicated pseudos (`PseudoRV32ZdinxLD/SD`) or, when `Zilsd` is present, regular `LD_RV32`/`SD_RV32` patterns.

Risks:
- The same opcode families are emitted under multiple predicate/decoder namespaces; mistakes in `ExtInfo` wiring can misbind parser/register classes without obvious local errors.
- Strict/non-strict compare lowering is subtle: quiet vs signaling equality uses different synthesized sequences.
- RV32-specific pair transfer pseudos are only present under `HasStdExtD, NoStdExtZfa, IsRV32`; this indicates nontrivial custom inserter logic and compatibility constraints.

Study notes:
- Read the file by extension family (`D`, `Zdinx RV64`, `Zdinx RV32`) rather than instruction mnemonic; most patterns are duplicated systematically across those variants.
- Conversion patterns are split by XLEN because LLVM tracks sign-extension knowledge differently on RV64.
- `fcanonicalize` lowering through `FMIN_D rs, rs` is explicitly codified and worth remembering.
