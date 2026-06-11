# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrSPE.td

Source group: `group-006553-044e60b221ac`
Grouped report: `Docs/researches/groups/group-006553-044e60b221ac_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCInstrSPE.td`

- Purpose: defines the SPE extension instruction set, including scalar SPE floating-point ops, SPE vector ops, SPE-specific loads/stores, and selection pseudos/patterns.
- Important symbols:
  - Instruction forms: `EFXForm_*` for SPE FP-style ops, `EVXForm_*` for SPE vector ops, `EVXForm_D` for SPE displacement memory forms.
  - Predicate scope `HasSPE` and `DecoderNamespace = "SPE"` isolate this subtarget.
  - Representative instruction groups:
    - Double FP: `EFD*` family (`EFDADD`, `EFDMUL`, `EFDDIV`, conversions, compares).
    - Single FP: `EFS*` family (`EFSADD`, `EFSMUL`, `EFSDIV`, conversions, compares).
    - SPE vector/integer: `EVADDW`, `EVAND`, `EVOR`, `EVXOR`, `EVRLW`, `EVSLW`, many multiply-accumulate variants, `EVSEL`.
    - Memory ops: `EVLD*`, `EVST*`, plus asm-parser-only `SPELWZ`/`SPESTW*` shims for float register classes.
  - Selection pseudos after the main block: `SELECT_CC_SPE4`, `SELECT_CC_SPE`, `SELECT_SPE4`, `SELECT_SPE`.
- Dependencies visible here:
  - Uses generic PowerPC base classes and memory operands (`I`, `DForm_1`, `XForm_1`, `memrr`, `spe8dis`, `spe4dis`, etc.) plus SPE register classes `sperc` and `spe4rc`.
  - Relies on CR-bit combiners like `CRANDC`, `CRORC`, `CREQV`, `CRXOR` for select lowering.
- Integration role:
  - Provides direct instruction-selection patterns for many SPE scalar FP conversions/arithmetic ops.
  - Supplies custom/pseudo selection paths for SPE conditional select over `f32`/`f64`.
  - Encodes SPE-specific vector memory and arithmetic instructions needed by the subtarget backend.
- Risks:
  - Coverage is uneven: many ops have explicit DAG patterns, many others are encoding-only. It is easy to assume semantic lowering exists when it does not.
  - Several mnemonics/patterns look copy-paste sensitive; example: `EVFSCTUF`/`EVFSCTUIZ` assembly strings mirror neighboring names and deserve scrutiny when debugging assembler behavior.
  - Compare/select lowering depends on exact CR logical combinations; reversed operands change semantics.
- Study notes:
  - The file is organized by feature families: double FP, single FP, SPE vector ops, memory ops, then select/build/extract patterns.
  - `EFXForm_*` and `EVXForm_*` are nearly parallel; learning those layouts makes the rest of the file much easier to scan.
  - The bottom `PPCbuild_spe64`/`PPCextract_spe` patterns show how SPE 64-bit packed values are assembled and unpacked using `EVMERGE*`.
