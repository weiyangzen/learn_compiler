# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsMSAInstrInfo.td

Source group: `group-006537-e52be03ebd13`
Grouped report: `Docs/researches/groups/group-006537-e52be03ebd13_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsMSAInstrInfo.td`
- Purpose: Main TableGen description for MIPS MSA semantics, instruction encodings, SelectionDAG patterns, pseudos, and endian-sensitive lowering rules.
- Important symbols/configuration:
  - Defines MSA-specific SDNodes and PatFrags such as `MipsVSHF`, `MipsILVEV`, `MipsINSVE`, `MipsFMS`, `MipsVExtractSExt/ZExt`, and many splat/bitmask matchers.
  - Builds concrete instructions by pairing encoding classes with descriptor classes, e.g. `def ADDV_B : ADDV_B_ENC, ADDV_B_DESC;`.
  - Descriptor classes (`*_DESC_BASE`) capture asm syntax, operand lists, and SelectionDAG patterns; many encode tied operands via `Constraints = "$wd = $wd_in"`.
  - Extensive pseudo support exists for expansion-only ops, custom inserters, and register-class reinterpretation (`COPY_*_PSEUDO`, `FILL_*_PSEUDO`, `BSEL_*_PSEUDO`, branch pseudos, fp16 pseudos).
  - Endianness-sensitive `MSABitconvertPat` families handle the mixed-endian vector memory model explicitly.
- Dependencies/integration:
  - Depends on `MipsMSAInstrFormats.td` format classes and broader Mips TableGen infrastructure (`MipsPat`, predicates like `HasMSA`, `ASE_MSA64`, `IsLE`, `IsBE`, `IsGP64bit`).
  - Semantics are tied to LLVM SelectionDAG nodes and intrinsic nodes such as `int_mips_*`.
  - Feeds generated instruction definitions, decoder metadata, assembler syntax, and DAG instruction selection.
- Integration role:
  - This is the authoritative spec for visible MSA instruction families in the subset: arithmetic, comparisons, shifts, splats, insert/extract, loads/stores, branches, fused FP/vector forms, and support pseudos.
  - It also encodes backend policy decisions:
    - use sign-preserving extraction opcodes for forward compatibility on 32/64-bit modes
    - invert `vselect` operand order for `BSEL`/`BINSLI`/`BINSRI`-style instructions
    - implement big-endian bitcasts with shuffle sequences instead of no-ops
    - use custom inserters for variable-index and fp16-transparent operations
- Risks:
  - Very high complexity: descriptor classes, pseudo expansions, custom decoders, and target predicates interact heavily.
  - Comments flag semantic traps, especially `vselect` polarity versus `BSEL`, mixed-endian bitcast semantics, and sign-extension choices for forward compatibility.
  - Many patterns rely on exact immediate shapes (`vsplat_*`, `immZExt*`, mask matchers); small matcher changes can silently alter selected instructions.
  - Custom inserter and decoder hooks mean not all behavior is visible in this file alone.
- Study notes:
  - Best read in layers: SDNodes/PatFrags first, then descriptor base classes, then concrete `def`s, then bottom-of-file special-case patterns.
  - The visible file doubles as both ISA spec and compiler-lowering policy for MSA, not just opcode declarations.
