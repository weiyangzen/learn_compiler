# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.td

Source group: `group-006593-ee5b811dec80`
Grouped report: `Docs/researches/groups/group-006593-ee5b811dec80_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZInstrInfo.td`

Primary TableGen source for non-system SystemZ instructions. It defines instruction forms, predicates, pseudo ops, aliases, patterns, scheduling-relevant flags, condition-code behavior, load/store classes, and many assembler/disassembler-only aliases. It is the declarative source that generates opcode enums/descriptors consumed by `SystemZInstrInfo.cpp`.

Important symbols and configuration:
- Subtarget predicates like `IsTargetXPLINK64`, `IsTargetELF`, and many `Feature*` predicates gate instruction availability.
- Pseudos with custom inserters or post-RA expansion:
  - stack/call: `ADJCALLSTACKDOWN`, `ADJCALLSTACKUP`, `ADJDYNALLOC`, `PROBED_ALLOCA`, `PROBED_STACKALLOC`, `XPLINK_STACKALLOC`
  - data-movement helpers: `PAIR128`, `ZEXT128`, `AEXT128`, `LOAD_STACK_GUARD`-related machinery via opcode definitions used in C++
  - EH/transaction/atomic pseudos such as `EH_SjLj_*`, `ATOMIC_CMP_SWAPW`, `TBEGIN_nofloat`
- Branch/call/return families:
  - raw and mnemonic conditional branches (`BRC`, `BRCL`, `BC*`, `J*`)
  - fused compare-and-branch/return/call/trap forms (`CRJ`, `CGRJ`, `CRBCall`, `CRT`, etc.)
  - ELF vs XPLink call/return differences (`CallBRASL` vs `CallBRASL_XPLINK64`, `Return` vs `Return_XPLINK`)
- Rich register/memory instruction inventory:
  - load/store and conditional load/store/select forms
  - high-word (`GRH32`) and mux pseudos (`LMux`, `LHIMux`, `RISBMux`, etc.) that the C++ file later legalizes
  - logical/arithmetic ops with explicit CC metadata and memory-foldable forms
- Critical per-instruction properties used later by C++:
  - `SimpleBDXLoad`, `SimpleBDXStore`, `Has20BitOffset`, `HasIndex`, `Is128Bit`
  - `Defs = [CC]`, `CCValues`, `CompareZeroCCMask`, `CCMaskFirst`
  - `isMoveReg`, `isMoveImm`, `isReMaterializable`, `isConvertibleToThreeAddress`, `canFoldAsLoad`
- Extensive DAG patterns and peepholes encode instruction selection preferences, including immediate forms, block ops (`MVC/NC/OC/XC`), rotate-select idioms, compare/trap fusion, and shift masking.

Dependencies and integration:
- Feeds generated files like `SystemZGenInstrInfo.inc`; the runtime C++ logic depends on opcode names, register classes, and TSFlags defined here.
- Connects SelectionDAG patterns to machine instructions and informs later machine passes through descriptor flags.

Risks and edge cases:
- Many pseudos require matching C++ expansion paths; adding/modifying a `*Mux`, `L128/ST128`, or custom-inserter pseudo without updating `expandPostRAPseudo` or custom inserters will break lowering.
- CC semantics are encoded declaratively and assumed by later combine/branch logic; incorrect `CCValues`, `CompareZeroCCMask`, or `Defs=[CC]` will mislead optimizations.
- ELF/XPLink split and feature-gated variants create target-ABI sensitivity; accidental pattern sharing across predicates could select invalid calling forms.
- Memory-fold and displacement-pair behavior rely on matching flags here with helper logic in C++.

Study notes:
- For backend behavior, correlate `.td` definitions with C++ switch statements in `expandPostRAPseudo`, `getBranchInfo`, `getLoadStoreOpcodes`, and `foldMemoryOperandImpl`.
- Focus first on mux pseudos, branch families, CC metadata, and load/store definitions; those are the main hooks used by runtime code.
