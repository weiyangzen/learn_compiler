# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/XeVMAttachTarget.cpp

## Purpose
Implements the pass that attaches `#xevm.target` attributes to matching GPU modules for Intel XeVM compilation.

## Important APIs/data structures
Defines `XeVMAttachTarget`, generated from `GpuXeVMAttachTargetBase`. It builds `xevm::XeVMTargetAttr` with optimization level, triple, chip, command-option flags, and link libraries.

## Control Flow
`getFlags` tokenizes optional command-line options into a `cmd-options` array attribute. `runOnOperation` creates the target, scans GPU modules in regions, filters by optional regex, appends the target, uniquifies adjacent duplicates, and updates `targets`.

## Dependencies
Depends on GPU dialect, XeVM dialect and target support, pass infrastructure, builders, and LLVM regex.

## Integration Points
Prepares GPU modules for XeVM serialization by `gpu-module-to-binary`. It declares `xevm::XeVMDialect` as a dependent dialect.

## Risks
Only command options are encoded in the flags dictionary; other semantics live in the target attribute fields. Regex filtering can skip modules, and adjacent-only duplicate removal may not eliminate separated duplicates.

## Test/build signals
Tests should verify command option tokenization, link libraries, target fields, module matching, duplicate handling, and dialect dependency registration.
