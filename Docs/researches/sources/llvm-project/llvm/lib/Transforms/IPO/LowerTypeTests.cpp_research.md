# Research: sources/llvm-project/llvm/lib/Transforms/IPO/LowerTypeTests.cpp

Source group: `group-006649-f700a5e9a177`
Grouped report: `Docs/researches/groups/group-006649-f700a5e9a177_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/LowerTypeTests.cpp`

Implements LLVM’s module pass for lowering type metadata, `llvm.type.test`, and `llvm.icall.branch.funnel` into concrete runtime checks and jump-table layouts used by CFI and related IPO/ThinLTO flows. It also provides companion cleanup/simplification passes: `DropTypeTestsPass` and `SimplifyTypeTestsPass`.

Purpose and core flow:
- Collects `MD_type` metadata from globals/functions, groups related type IDs and members into disjoint sets, then lowers each set either by:
  - merging global variables into a combined constant global plus bitsets, or
  - building per-architecture function jump tables and using their regular spacing for bitset/range checks.
- Rewrites `llvm.type.test` calls with concrete comparisons/range checks/bit tests via `lowerTypeTestCall`.
- Supports ThinLTO export/import of type test resolutions through `ModuleSummaryIndex`, external aliases, and synthetic `__typeid_*` symbols.

Important symbols and data structures:
- `BitSetInfo`, `BitSetBuilder`, `buildBitSet`: compact representation of valid member offsets; computes shared alignment compression and reversed bit numbering.
- `GlobalLayoutBuilder`: merges index fragments to keep related globals/functions close in layout.
- `ByteArrayBuilder`, `ByteArrayInfo`, `allocateByteArrays`: packs multiple sparse bitsets into shared byte arrays and per-user masks.
- `GlobalTypeMember`: cached `(GlobalObject + MD_type list)` wrapper with CFI/jump-table export flags.
- `ICallBranchFunnel`: records one `llvm.icall.branch.funnel` call and its target set.
- `ScopedSaveAliaseesAndUsed`: temporarily removes `llvm.used`/`llvm.compiler.used` function references and preserves aliases/ifunc resolvers so RAUW-based rewrites do not corrupt them.
- `LowerTypeTestsModule`: main driver; owns target info, summary import/export state, byte-array pool, function annotation filtering, and all lowering helpers.
- `TypeIdLowering`: lowering recipe for one type ID. Key `Kind` cases are `Unsat`, `Single`, `AllOnes`, `Inline`, and `ByteArray`.

Configuration and target-sensitive behavior:
- CLI flags:
  - `lowertypetests-avoid-reuse`: emits distinct aliases for byte-array uses to reduce backend address reuse.
  - `lowertypetests-summary-action`, `...-read-summary`, `...-write-summary`: testing hooks for summary import/export.
  - `lowertypetests-jump-table-debug-info`: controls synthetic debug info for jump tables.
- Uses module flags such as `CFI Canonical Jump Tables`, `Cross-DSO CFI`, `cf-protection-branch`, and `branch-target-enforcement`.
- Jump table entry generation is architecture-specific in `getJumpTableEntrySize` and `createJumpTableEntryAsm`; supported native targets include x86/x86_64, arm/thumb/aarch64, riscv32/64, loongarch64, and hexagon, with separate WASM handling.

Dependencies and integration role:
- Depends heavily on LLVM IR APIs (`Module`, `Function`, `GlobalAlias`, `ConstantExpr`, metadata), analyses (`TargetIRAnalysis`, dominators/loops preserved by simplifier), and ThinLTO summary infrastructure (`ModuleSummaryIndex`, YAML serialization).
- Sits in IPO/CFI lowering: after metadata/type-test production, before backend/codegen, and before/around ThinLTO backend import decisions.
- Cooperates with later cleanup: `SimplifyTypeTestsPass` recognizes lowered patterns and folds them when constant addresses become visible; `DropTypeTestsPass` removes residual intrinsics/assumes.

Notable implementation details:
- `lowerTypeTestCall` optimizes several cases:
  - `Unsat` -> `false`
  - known member via `isKnownTypeIdMember` -> `true`
  - `Single` -> pointer equality
  - `AllOnes` -> only range/alignment check
  - branch-pattern recognition to avoid unnecessary PHI/control-flow overhead
- Global-variable lowering creates a new struct global with inter-object padding tuned for compact bitsets.
- Native function lowering creates `.cfi.jumptable`, aliases entries back to public names, and rewrites non-direct-CFI uses while intentionally skipping direct calls, `NoCFIValue`, annotations, and some non-canonical cases.
- ThinLTO import/export uses hidden `__typeid_<id>_*` symbols and summary fields to reconstruct lowering without full global visibility.

Risks and edge cases visible here:
- Very target- and relocation-model-sensitive: incorrect module flags/code model/object format assumptions could break imported symbol semantics or inline asm jump tables.
- Alias/`llvm.used`/ifunc handling is deliberately intricate; regressions here would likely show up as broken symbol identity or dead-stripping behavior.
- Weak declarations require runtime initializer rewrites (`moveInitializerToModuleConstructor`), which changes initialization strategy and may be fragile around constant users.
- Several unsupported-path fatal errors exist: mixed global/function type sets, unsupported architectures, invalid metadata shape, unexpected funnel use during import.
- `SimplifyTypeTestsPass` reverse-engineers LowerTypeTests output patterns; if lowering shapes change, simplification may silently stop firing.

Study notes:
- Best entry points: `LowerTypeTestsModule::lower`, `buildBitSetsFromDisjointSet`, `buildBitSetsFromGlobalVariables`, `buildBitSetsFromFunctionsNative`, `lowerTypeTestCall`.
- For ThinLTO behavior, trace `exportTypeId`, `importTypeId`, and `importFunction`.
- For CFI symbol rewriting, focus on `replaceCfiUses`, `replaceWeakDeclarationWithJumpTablePtr`, and canonical vs non-canonical jump-table handling.
- For backend-facing ABI details, inspect `createJumpTableEntryAsm` and module-flag checks first; that is where security features like ENDBR/BTI/pacbti are threaded into emitted thunks.
