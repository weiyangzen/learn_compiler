# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelLowering.cpp`
This is the main XCore `TargetLowering` implementation. It defines legal/expand/custom actions, calling convention lowering, misaligned access lowering, address materialization, custom DAG combines, and known-bits reasoning.

Major behaviors:
- Constructor configures the target as a 32-bit integer-only core with many custom/expanded ops, no native atomics, inline jump tables, special trampolines, and custom handling for misaligned `i32` loads/stores.
- Address lowering distinguishes PC-relative function refs, CP-relative constants/local const globals, DP-relative general globals, and large-object constant-pool indirection.
- `LowerLOAD`/`LowerSTORE` split aligned-by-2 cases into halfword ops, use paired aligned word loads when possible, otherwise call `__misaligned_load`/`__misaligned_store`.
- Call/return lowering uses generated `CC_XCore` / `RetCC_XCore`, reserves one callee stack slot for LR, handles varargs by saving unused arg regs to a fixed frame area, and supports return-in-memory for non-vararg cases.
- EH lowering uses `FRAME_TO_ARGS_OFFSET`, fixed exception regs `R0/R1`, and a target-specific `EH_RETURN`.
- DAG combines recognize XCore long-arithmetic nodes (`LADD`, `LSUB`, `LMUL`) and combine multiply-add forms into `LMUL`/`MACC*`.
- `computeKnownBitsForTargetNode` exposes narrow-result facts for long-arithmetic carry/borrow and several XCore intrinsics.

Dependencies are broad: SelectionDAG, calling-convention lowering, machine frame/function info, jump tables, XCore intrinsics/ISD nodes, and `XCoreFrameLowering`. Integration role: this file is the semantic center of lowering from legalized LLVM IR DAG operations to XCore-specific DAG operations.

Risks/study notes: there are many ABI-sensitive assumptions here, especially the LR save slot on function entry and fixed varargs layout. Misaligned-access lowering can generate libcalls, so runtime support is required. The file mixes legalization, ABI rules, and optimization hooks, making it high-value but dense study material.
