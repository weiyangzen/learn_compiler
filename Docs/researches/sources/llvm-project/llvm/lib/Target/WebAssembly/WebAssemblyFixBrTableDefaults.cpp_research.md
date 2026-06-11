# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixBrTableDefaults.cpp

Source group: `group-006604-e5c6a7b9916c`
Grouped report: `Docs/researches/groups/group-006604-e5c6a7b9916c_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyFixBrTableDefaults.cpp`
- Purpose: `WebAssemblyFixBrTableDefaults` removes redundant range-check scaffolding around `br_table` and fixes wasm64 index-width issues by rewriting pseudo `BR_TABLE_I64` uses to proper 32-bit form.
- Important symbols/configuration: `fixBrTableIndex` handles wasm64-specific `BR_TABLE_I64` by either stripping an unnecessary `I64_EXTEND_U_I32` or inserting `I32_WRAP_I64`, then changing the opcode to `BR_TABLE_I32`. `fixBrTableDefault` installs the real default target and splices the jump-table block into its header.
- Dependencies: uses machine CFG/branch analysis from target instr info, register-def lookups from `MachineRegisterInfo`, and `WebAssemblySubtarget::hasAddr64()`.
- Integration role: SelectionDAG emits range checks because many targets need them for jump tables; this pass exploits wasm `br_table`’s explicit default target to eliminate that control-flow overhead and canonicalize the final machine CFG.
- CFG rewriting: after finding the guard/header predecessor, it removes header branches, splices the `br_table` instructions into the header block, updates successor lists/PHIs, and erases the now-empty intermediate block. It renumbers blocks if anything changed.
- Risks: optimization only fires for a specific recognizable range-check shape (`GT_U_I32` feeding the branch). Anything more complex is left untouched. The pass assumes a single predecessor for the jump-table block and relies on `analyzeBranch` succeeding.
- Study notes: there are two distinct concerns in one file: semantic default-target repair and wasm64 operand-width repair. Keep them separate when reading.
