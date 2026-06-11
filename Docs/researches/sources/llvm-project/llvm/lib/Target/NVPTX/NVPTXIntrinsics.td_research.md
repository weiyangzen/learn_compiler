# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td/chunk-6f0923248c28-00001-of-00002_research.md` |
| 2 | 262144-298325 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td/chunk-6f0923248c28-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6f0923248c28-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td`

This TableGen file defines NVPTX instruction-selection patterns and pseudo/instruction records for many NVVM/PTX intrinsics. The visible chunk covers synchronization, fences, async copies/TMA, math intrinsics, atomics, address-space conversion, texture/surface operations, special-register reads, and WMMA/MMA matrix instructions.

Important symbols and configuration:
- `AS_match` provides address-space predicates for `PatFrag` matching on `MemSDNode` address spaces: generic, shared, shared cluster, global, const, param.
- `Scope_*`, `AddrSpace_*`, and `Ordering_*` are `PatLeaf` constants that mirror NVPTX enum values used by atomic/fence lowering.
- `PTXVerXform` injects the current PTX version from `Subtarget->getPTXVersion()`.
- Reusable multiclasses generate large instruction families: `BARRIER_*`, `REDUX_SYNC`, `CP_ASYNC_*`, `TMA_*`, `MBAR_*`, `F_MATH_*`, `F_ATOMIC_*`, `TEX_*`, `SULD_*`, `SUST_*`, `WMMA_*`, `MMA_*`, `LDMATRIX`, `STMATRIX`.
- Feature gating is pervasive through `Requires`, `Predicates`, `hasPTX<N>`, `hasSM<N>`, `hasClusters`, and `callSubtarget<"...">`.

Dependencies and integration role:
- Depends on NVPTX TableGen infrastructure such as `BasicNVPTXInst`, `NVPTXInst`, `BasicFlagsNVPTXInst`, register classes like `B16/B32/B64/ADDR`, `RegTyInfo` helpers, PTX operand printers such as `AtomicCode`, `MmaCode`, `CTAGroupFlags`, and many NVVM intrinsic records.
- Integrates LLVM IR/NVVM intrinsics and target DAG nodes with emitted PTX assembly strings.
- Address-space-constrained patterns are used for overloaded load/store-like intrinsics, especially WMMA/TMA and tensormap prefetch.
- Atomics use SDNode transforms to extract memory ordering, scope, and address space from `MemSDNode`, then print PTX atomic modifiers.
- Matrix instruction generation is highly data-driven through `NVVM_MMA_OPS` and support predicates.

Risks and sharp edges:
- Many encodings rely on numeric enum alignment with `NVPTX.h`; mismatches in scope, ordering, or address-space constants would silently produce wrong PTX modifiers.
- TableGen string construction is dense. Small changes to suffixes, `!subst`, or operand order can break intrinsic name lookup or assembly emission.
- Feature predicates are correctness-critical. Several instructions require very specific PTX/SM combinations, especially Blackwell/TMA, cluster barriers, FP8/FP6/FP4 conversions, and block-scale MMA.
- Texture/surface coordinate formatting includes repeated coordinate operands in some 2D/3D array forms; these should be treated carefully before editing.
- Some instruction records have no explicit patterns for immediate-handle variants, implying selection may depend on other lowering paths.
- The visible chunk ends mid-comment after `movmatrix`, so later definitions are unavailable and should not be assumed.

Study notes:
- This file is best read as the NVPTX backend’s intrinsic-to-PTX mapping layer.
- Repeated families usually encode all register/immediate combinations to let instruction selection choose exact PTX forms.
- `let isConvergent = true` marks warp/barrier/matrix operations that cannot be freely moved across control-flow convergence boundaries.
- Math patterns often canonicalize NVVM intrinsics to existing PTX op records, including FTZ, rounding, saturation, NaN, and narrow-float variants.
- WMMA/MMA support is generated from fragment metadata: fragment register counts, PTX element types, layouts, sparse metadata, block scaling, and architecture predicates determine final instruction records.

### Chunk 2: `chunk-6f0923248c28-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIntrinsics.td`

This TableGen chunk defines NVPTX intrinsic-to-instruction lowering patterns for advanced NVIDIA PTX features, especially SM90/SM100-era tensor, cluster, WGMMA, and `tcgen05` operations. It is backend pattern/configuration source, not ordinary C++ implementation.

Purpose:
- Maps LLVM/NVVM intrinsics such as `int_nvvm_mapa`, `int_nvvm_wgmma_*`, `int_nvvm_tcgen05_*`, `int_nvvm_tensormap_replace_*`, and cluster launch control intrinsics to concrete PTX assembly strings.
- Generates large instruction families through `multiclass`, `class`, and `foreach` TableGen loops.
- Encodes feature gating through `Predicates`, including `hasSM<90>`, `hasSM<100>`, `hasPTX<78>`, `hasPTX<86>`, `hasPTX<88>`, `hasSM90a`, and target hooks like `callSubtarget<"hasTcgen05InstSupport">`.

Important symbols/configuration:
- `MMA_PAT<WMMA_INSTR wi>` builds intrinsic patterns for MMA-like instruction records by substituting operands and appending `ptx.version`.
- `MAPA` and `GETCTARANK` define `mapa*` and `getctarank*` variants for generic and `.shared::cluster` addressing.
- `SET_MAXNREG` lowers `setmaxnreg.inc/dec.sync.aligned.u32`, marked convergent.
- `WGMMA_FENCE_SYNC_ALIGNED`, `WGMMA_COMMIT_GROUP_SYNC_ALIGNED`, and `WGMMA_WAIT_GROUP_SYNC_ALIGNED` lower WGMMA synchronization intrinsics.
- `TCGEN05_*` families cover allocation, deallocation, wait, commit, copy, shift, fences, loads/stores, reductions, MMA, block scale, and warp-specialized MMA.
- `TCGEN05_LDST_REGINFO` and `TCGEN05_LDST_INST_NAME` generate operand lists, register tuples, and names for vectorized `tcgen05.ld/st`.
- `Tcgen05LdRedTypeProfile`, `Tcgen05LdRedSDNode`, and `Tcgen05LdRedInst` define custom SelectionDAG nodes and patterns for `tcgen05.ld.red`.
- `CLUSTERLAUNCHCONTROL_*` defines async try-cancel and query-cancel operations, including inline PTX blocks that marshal two `i64` values into a `.b128` handle.
- `TensormapReplaceInst_2` and `_3` define two- and three-operand `tensormap.replace.*` instruction patterns, with address-space-sensitive predicates.

Dependencies:
- Relies on NVPTX TableGen base classes such as `NVPTXInst`, `BasicNVPTXInst`, `NullaryInst`, `TImmLeaf`, `SDNode`, `SDTypeProfile`, and register classes like `B1`, `B16`, `B32`, `B64`, `ADDR`.
- Uses NVVM intrinsic records including many `int_nvvm_*` symbols.
- Uses helper records/functions visible by reference only, such as `NVVM_TCGEN05_LDST_ACCESS_SIZE`, `NVVM_TCGEN05_MMA`, `NVVM_TCGEN05_MMA_BLOCKSCALE`, `NVVM_TCGEN05_MMA_WS`, `NVVM_TCGEN05_MMA_BLOCKSCALE_SUPPORTED`, and `AS_match.*`.
- Depends on subtarget feature predicates to prevent illegal PTX emission for unsupported architectures or PTX versions.

Integration role:
- This file participates in LLVM NVPTX instruction selection by connecting IR-level NVVM intrinsics and custom DAG nodes to emitted PTX assembly.
- The generated definitions become part of the NVPTX backend’s matcher tables.
- The repeated `foreach` expansion is central: many legal opcode forms are generated from combinations of shape, type, CTA group, sparse mode, collector usage, address space, and optional operands.

Risks:
- Feature predicates are critical. A wrong `hasSM`, `hasPTX`, or `callSubtarget` gate could emit PTX unsupported by the selected target.
- Dynamic `!cast<Intrinsic>` and generated record names must exactly match intrinsic definitions elsewhere; naming drift would produce TableGen failures or missing lowering.
- Large combinatorial generation makes it easy to accidentally create unsupported instruction forms.
- `tcgen05` load/store/reduction patterns depend on `NVVM_TCGEN05_LDST_ACCESS_SIZE`; incorrect `valid` or `veclen` values would affect operand arity and assembly formatting.
- Inline PTX strings using `.b128` handles in cluster launch control are ABI/tooling-sensitive because register packing order and type width must match PTX expectations.
- The chunk begins with a lone `a`, likely a chunk boundary artifact; it should not be treated as meaningful source without checking the full file.

Study notes:
- Read this as declarative backend lowering: most logic is TableGen metaprogramming for producing instruction records.
- Track each instruction family by three things: emitted PTX string, intrinsic/custom SDNode pattern, and predicate gate.
- For `tcgen05.mma`, pay special attention to flag operands like kind, CTA group, collector usage, sparse metadata, scale input, and disable-output-lane vectors.
- For `tensormap.replace`, note how the same intrinsic pattern is specialized by address-space predicate and state-space assembly suffix.
