# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp/chunk-cd4af9b6672f-00001-of-00002_research.md` |
| 2 | 262144-316151 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp/chunk-cd4af9b6672f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cd4af9b6672f-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp`

**Purpose:**  
This chunk implements much of LLVM’s PowerPC SelectionDAG-to-DAG instruction selector. It converts legalized, target-independent DAG nodes into PPC machine nodes, with hand-written selection for cases TableGen patterns cannot express well or where instruction quality depends on PPC-specific ABI, subtarget, addressing, immediate, compare, branch, vector, TLS, TOC, and bit-manipulation details.

**Important symbols and configuration:**

- `PPCDAGToDAGISel`: main selector subclass of `SelectionDAGISel`.
  - Tracks `PPCTargetMachine`, current `PPCSubtarget`, `PPCTargetLowering`, and `GlobalBaseReg`.
  - `runOnMachineFunction()` initializes subtarget/lowering state and creates an 8-byte ROP-protection stack slot when `hasROPProtect()` is enabled.
  - `Select()` is the central dispatch for custom node selection before falling back to generated `SelectCode(N)` from `PPCGenDAGISel.inc`.

- `PPCDAGToDAGISelLegacy`: legacy pass wrapper registered as `ppc-isel`.

- Command-line controls:
  - `ppc-use-bit-perm-rewriter`: enables aggressive bit permutation selection.
  - `ppc-bit-perm-rewriter-stress-rotates`: disables masking shortcuts for stress testing.
  - `ppc-use-branch-hint`: enables static branch hint encoding.
  - `ppc-tls-opt`: enables TLS D-form to X-form peepholes.
  - `ppc-gpr-icmps`: controls integer compare lowering into GPR-only sequences.
  - `expose-ppc-andi-glue-bug`: temporary hidden bug exposure switch.

- Statistics track selected optimizations, including compare lowering, extension insertion, logical ops on comparison values, omitted compares, and Power9 `setb` use.

**Key implementation areas:**

- **Global base register materialization:**  
  `getGlobalBaseReg()` inserts PIC/GOT base setup into the first machine basic block. It handles 32-bit ELF secure/non-secure PLT cases, non-ELF 32-bit, and 64-bit mode. The 64-bit path disables shrink wrapping because the sequence must be dominated by the prologue.

- **Addressing-mode helpers:**  
  Numerous selector predicates wrap `PPCTargetLowering` address selection:
  - D/DS/DQ/PD/PC-relative forms.
  - X-form and forced X-form.
  - register-plus-register, register-plus-immediate, 34-bit prefixed immediates.
  - inline asm memory operands force pointer operands into a non-r0 pointer register class.

- **TLS optimization:**  
  `tryTLSXFormLoad()` and `tryTLSXFormStore()` rewrite loads/stores based on `PPCISD::ADD_TLS` into TLS-specific X-form machine instructions when safe.  
  `canOptimizeTLSDFormToXForm()` requires optimization level above `-O0`, all `ADD_TLS` users to be compatible load/store nodes with zero source offset, no local-exec materialized address operand, and evidence that the thread pointer is involved.

- **Bit manipulation and constants:**  
  The selector aggressively maps masks, shifts, rotates, and ORs into PPC rotate/mask instructions:
  - `tryAsSingleRLWINM`, `tryAsSingleRLWINM8`, `tryAsSingleRLDICL`, `tryAsSingleRLDICR`, `tryAsSingleRLDCL`, `tryAsPairOfRLDICL`, `tryAsSingleRLWIMI`, `tryAsSingleRLDIMI`.
  - `tryBitfieldInsert()` recognizes masked ORs suitable for `RLWIMI`.
  - `selectI64Imm*()` contains detailed PPC64 constant-materialization strategies, including prefixed `PLI8` paths when available.

- **BitPermutationSelector:**  
  A local class that reconstructs per-bit provenance for 32/64-bit integer expressions made from shifts, rotates, AND/OR, zero extends, truncates, assert-zext, and zero-extending loads. It groups bits by source value and rotation amount, then emits rotate/mask/insert or masking sequences. It compares early masking vs late masking by estimated instruction count.

- **IntegerCompareEliminator:**  
  A local class that replaces some `setcc` plus extension/logical-use patterns with GPR-only code, avoiding CR-logical bottlenecks. It supports:
  - zero/sign-extended `SETCC`;
  - logical operations over `i1` compare results;
  - 32-bit and 64-bit signed/unsigned comparisons;
  - special zero, one, and minus-one RHS cases;
  - extension/truncation reinterpretation through subregister operations.
  It is disabled at `-O0`, disabled for non-PPC64, and skipped by default on ISA 3.1 where set-boolean instructions are preferred unless explicitly overridden.

- **Compare and branch selection:**  
  `SelectCC()` chooses integer, floating, SPE, VSX, and f128 compare machine nodes, folding small immediates where possible.  
  `getBranchHint()` uses `BranchProbabilityInfo` for highly skewed two-way branches and returns PPC branch hint bits.  
  `trySETCC()` handles scalar setcc expansions, vector compares, strict FP setcc chains, and CR extraction through `MFOCRF` when CR bits are not used.  
  `BR_CC`, `COND_BRANCH`, `BDNZ/BDZ`, and `BRIND` are selected into PPC branch forms.

- **Power-specific idioms:**  
  Visible special cases include:
  - Power9/ISA 3.0 `SETB` selection via `mayUseP9Setb()`.
  - software divide/sqrt test branch folding in `tryFoldSWTestBRCC()`.
  - `loop_decrement` intrinsic branch selection.
  - trap intrinsic selection for `tdw`, `tw`, `trapd`, `trap`, including metadata operands for trap reason annotation.
  - BCD predicate intrinsics using CR6 and either `SETBC/SETBCR` on ISA 3.1 or `MFOCRF` plus shifts otherwise.
  - vector string isolate predicate intrinsics on ISA 3.1.
  - vector shuffle selection to `XXPERMDI` and a load-splat shortcut to `LXVDSX`.
  - Altivec load-splat fallback using `LVSL/LVSR`, `LVX`, `VPERM`, and `VSPLTB/VSPLTH`.

- **TOC/GOT handling:**  
  `PPCISD::TOC_ENTRY` selection depends on PPC32/PPC64, ELF/AIX ABI, small/medium/large code model, `toc-data` global attribute, and whether the symbol is GOT-indirect. Unsupported AIX medium code model is explicitly rejected.

**Dependencies and integration role:**

- Depends heavily on LLVM CodeGen SelectionDAG APIs, `MachineFunction`, `MachineFrameInfo`, `MachineInstrBuilder`, target lowering, target instr info, branch probability info, and PPC target metadata.
- Includes generated selector fragments from `PPCGenDAGISel.inc`, meaning this file supplies custom hand-written cases around the generated TableGen matcher.
- Uses PPC target-specific opcodes and PPCISD nodes from PPC backend headers.
- Integrates ABI-sensitive lowering decisions with subtarget features such as ELFv2, AIX, SPE, VSX, Altivec, ISA 3.0/3.1, prefixed instructions, direct move, secure PLT, and ROP protection.

**Risks and sharp edges:**

- Many transforms depend on exact DAG shapes, one-use constraints, known bits, extension provenance, and target mode. Small canonicalization changes elsewhere can affect these matches.
- Integer compare elimination is correctness-sensitive because it relies on upper-bit definedness and inserts explicit sign/zero extension only when needed.
- TLS X-form optimization requires all `ADD_TLS` users to be compatible; mixed users intentionally block the transform.
- Rotate/mask selection has many immediate and bit-index conventions; off-by-one errors would silently miscompile.
- `getGlobalBaseReg()` mutates the entry block and disables shrink wrapping in PPC64 cases, so changes here affect prologue placement and code layout.
- Inline asm memory handling avoids r0 because `0(%op)` semantics could be wrong if r0 is selected.
- The chunk ends mid-`combineToCMPB()` implementation, so CMPB idiom recognition is only partially visible here.

**Study notes:**

- Start with `Select()` to understand dispatch order: bit permutation and GPR compare rewrites run before opcode-specific custom selection and before generated TableGen selection.
- For PPC integer masking, study the rotate/mask helpers alongside PPC instruction semantics: `RLWINM`, `RLWIMI`, `RLDICL`, `RLDICR`, `RLDIC`, `RLDIMI`, and `RLDCL`.
- For ABI-sensitive behavior, focus on `getGlobalBaseReg()`, TLS load/store rewriting, and `PPCISD::TOC_ENTRY`.
- For performance-oriented lowering, focus on `BitPermutationSelector`, `IntegerCompareEliminator`, branch hinting, and Power9/Power10 predicate extraction paths.

### Chunk 2: `chunk-cd4af9b6672f-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCISelDAGToDAG.cpp`

This chunk implements late SelectionDAG preprocessing and peephole optimization for the LLVM PowerPC backend. It operates after DAG legalization / selection has exposed PowerPC machine opcodes, replacing DAG nodes with cheaper equivalent forms before scheduling.

Purpose:
- Simplifies boolean extension patterns, condition-register logic, PPC64 zero-extension idioms, VSX lane swaps, TLS/local-access address arithmetic, and memory-address folding.
- Creates the final PowerPC DAG pass via `llvm::createPPCISelDag`.

Important symbols and behavior:
- `PPCDAGToDAGISel::foldBoolExts`
  - Applies only when `Subtarget->useCRBits()` is true.
  - Folds arithmetic users of `zext/sext/anyext i1` into a `select` when both true/false folded constants are materializable as signed 16-bit immediates.
  - Avoids folding when results are `undef`.

- `PPCDAGToDAGISel::PreprocessISelDAG`
  - Walks all DAG nodes backward.
  - Currently invokes `combineToCMPB` for `ISD::OR`, then `foldBoolExts`.
  - Replaces uses and removes dead nodes if changes were made.

- `PPCDAGToDAGISel::PostprocessISelDAG`
  - Skips all peepholes at `-O0`.
  - Runs `PeepholePPC64`, `PeepholeCROps`, and `PeepholePPC64ZExt`.

- `AllUsersSelectZero` / `SwapAllSelectUsers`
  - Detects CR-producing nodes used only by integer selects where the false operand is literal zero.
  - Enables condition inversion plus select operand swapping to avoid materializing zero.

- `PPCDAGToDAGISel::PeepholeCROps`
  - Iteratively simplifies PowerPC condition-register machine opcodes:
    - `CRAND`, `CRNAND`, `CROR`, `CRXOR`, `CRNOR`, `CREQV`, `CRANDC`, `CRORC`
    - select opcodes such as `SELECT_I4`, `SELECT_I8`, `SELECT_F4`, vector selects, SPE selects
    - branches `BC` / `BCn`
  - Handles constants `CRSET` / `CRUNSET`, negations via `CRNOR x,x` or `CRNOT`, identity laws, De Morgan transformations, and select swapping.
  - Repeats until no further modification, removing dead nodes each iteration.

- `PeepholePPC64ZExtGather`
  - Recursively determines whether a 32-bit machine-op subgraph is known to produce zero in the high 32 bits.
  - Recognizes frontier ops such as `RLWINM`, `RLWNM`, `SLW`, `SRW`, `LI`, `LIS`, `LHBRX`, `LWBRX`, `CNTLZW`, `CNTTZW`.
  - Looks through selected ops including `RLWIMI`, `OR`, `SELECT_I4`, `ORI`, `ORIS`, `AND`, `ANDI_rec`, `ANDIS_rec`.

- `PPCDAGToDAGISel::PeepholePPC64ZExt`
  - PPC64-only.
  - Removes canonical `i32 -> i64` zero-extension pattern:
    - `RLDICL (INSERT_SUBREG (IMPLICIT_DEF), op32, sub_32), 0, 32`
  - Promotes qualifying 32-bit machine opcodes to 64-bit variants such as `RLWINM8`, `SLW8`, `LI8`, `OR8`, `SELECT_I8`, `AND8`.
  - Aborts if promoted nodes have uses outside the promoted subgraph, except the original `INSERT_SUBREG`.

- `isVSXSwap`, `isLaneInsensitive`, `reduceVSXSwap`
  - Detects VSX lane swaps expressed as `XXPERMDIs`, `XXPERMDI`, or `XXSLDWI` with immediate `2`.
  - Removes redundant swap pairs around lane-insensitive vector operations.
  - Lane-insensitive op list includes vector add/sub, avg, min/max, bitwise ops, and `VMULUWM`.

- `hasAIXSmallTLSAttr`, `isEligibleToFoldADDIForFasterLocalAccesses`, `foldADDIForFasterLocalAccesses`
  - Implements AIX small TLS / non-TOC local-exec or local-dynamic address folding.
  - Requires `ADDI8`, appropriate subtarget TLS support or `aix-small-tls` global attribute, compatible TLS model / target flags, and thread-pointer constraints for local-exec.
  - Folds:
    - `addi rN, r13, sym@[le|ld]`
    - `addi rM, rN, imm`
    - into one `addi` with symbol offset adjusted.

- `PPCDAGToDAGISel::PeepholePPC64`
  - Walks machine DAG nodes backward.
  - Runs VSX swap reduction and TLS ADDI folding.
  - Folds add-immediate address computations into loads/stores when relocation flags, alignment, displacement, and opcode constraints permit.
  - Handles load/store families including integer, floating, and decimal floating load/store opcodes.
  - Carefully preserves relocation information using target flags such as `MO_DTPREL_LO`, `MO_TLSLD_LO`, and `MO_TOC_LO`.

Dependencies and integration:
- Heavily depends on LLVM SelectionDAG APIs: `SDNode`, `SDValue`, `SelectionDAG`, `MachineSDNode`, `SDLoc`, `EVT`, `MVT`.
- Uses PowerPC backend opcode namespaces: `PPC::...`, `PPCISD::...`, `PPCII::...`.
- Relies on target/subtarget state through `Subtarget`, `TM`, `PPCSubtarget`, ABI checks, TLS model, and pointer alignment from `DataLayout`.
- Mutates DAG nodes in place via `ReplaceUses`, `ReplaceAllUsesOfValueWith`, `UpdateNodeOperands`, `SelectNodeTo`, `RemoveDeadNode`, and `RemoveDeadNodes`.
- Final entry point visible here is `createPPCISelDag`, which returns `PPCDAGToDAGISelLegacy`.

Risks:
- These peepholes are correctness-sensitive because they rewrite machine-level DAG nodes after instruction selection.
- CR transformations depend on exact boolean identities and operand ordering; degenerate selects are explicitly avoided to prevent infinite loops.
- PPC64 zero-extension promotion temporarily creates inconsistent operand/result types during mutation, relying on the full promotion set to restore consistency.
- Address folding must preserve relocation flags and symbol addends exactly, especially for TOC, TLS, AIX ABI, and alignment-sensitive memory operations.
- `reduceVSXSwap` assumes later dead-code elimination can remove remaining swap chain uses.

Study notes:
- Read this chunk as late backend DAG cleanup, not generic IR optimization.
- The main recurring pattern is: prove a narrow machine-specific invariant, rewrite to a cheaper PowerPC opcode sequence, then remove dead DAG nodes.
- Pay special attention to one-use checks, outside-use checks, ABI gates, and alignment checks; these are the safeguards that make otherwise aggressive rewrites valid.
