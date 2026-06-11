# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/CodeGen/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/CodeGen/BUILD.gn`
Builds `clangCodeGen`, the C/C++/ObjC/HLSL/OpenMP-to-LLVM IR lowering layer. The source list is broad: ABI lowering, CG* emitters, debug info, coverage, PGO, target builtins, offloading, and backend utility integration; deps span most of LLVM IR/codegen/transform stacks. Integration role is the compiler’s lowering core; risk is very high surface area and target-conditional complexity.
