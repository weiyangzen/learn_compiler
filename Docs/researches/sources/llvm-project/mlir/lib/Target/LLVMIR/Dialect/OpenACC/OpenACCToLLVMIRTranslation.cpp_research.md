# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/OpenACC/OpenACCToLLVMIRTranslation.cpp

## Purpose

This file implements OpenACC dialect export to LLVM IR. It lowers OpenACC data-region and standalone data operations to libomptarget-style runtime calls using `llvm::OpenMPIRBuilder` through MLIR's LLVM `ModuleTranslation`.

## Important APIs/data structures

The main interface is `OpenACCDialectLLVMIRTranslationInterface`, derived from `LLVMTranslationDialectInterface`. Its `convertOperation` dispatches OpenACC operations to local lowering helpers.

Important constants model mapping flags from `omptarget.h`: create, device copyin, host copyout, present, delete, and a hold flag used for OpenACC's second reference counter. `kDefaultDevice` is `-1`.

Important helpers include `createSourceLocationInfo`, `getAssociatedFunction`, `processOperands`, three overloads of `processDataOperands` for `acc::EnterDataOp`, `acc::ExitDataOp`, and `acc::UpdateOp`, `convertDataOp`, and `convertStandaloneDataOp`. Runtime mapper state is stored in `OpenACCIRBuilder::MapperAllocas`.

## Control Flow

For each data operand, `processOperands` looks up the translated LLVM value, requires an LLVM pointer type, computes size through the OpenMP/OpenACC builder, stores base pointers, pointers, and sizes into mapper alloca arrays, records the mapping flag, creates mapping-name metadata from the operand location, and advances the shared index.

Standalone `enter_data`, `exit_data`, and `update` operations use operation-specific `processDataOperands` overloads to classify data-clause marker ops into create/copyin/delete/copyout/from/to groups. `convertStandaloneDataOp` allocates mapper arrays in the parent function entry block, builds maptypes and mapnames globals, and emits one mapper runtime call selected by `getAssociatedFunction`.

`acc::DataOp` lowering emits a target-data-begin mapper call, creates LLVM blocks for the OpenACC region, branches into the region, converts blocks in dominance order, redirects OpenACC terminators/yields to a generated end block, and emits the target-data-end mapper call. Data-clause marker operations such as create, copyin, copyout, delete, update_device, and get_device_ptr are treated as no-ops during direct conversion because their semantics are consumed by the parent data operation.

Registration inserts `acc::OpenACCDialect` and adds the translation interface.

## Dependencies

The file depends on topological/dominance sorting utilities, LLVM dialect, OpenACC dialect, OpenMP common target translation helpers, `ModuleTranslation`, LLVM type switching, and LLVM OpenMP runtime constants. It relies on `ModuleTranslation::getOpenMPBuilder()` returning an `OpenMPIRBuilder` instance capable of creating source-location descriptors, mapper allocas, offload maptype/name globals, and mapper runtime calls.

## Integration Points

The lowering uses OpenMP/libomptarget runtime entry points `__tgt_target_data_begin_mapper`, `__tgt_target_data_end_mapper`, and `__tgt_target_data_update_mapper` via `OpenMPIRBuilder`. It integrates OpenACC dialect clause marker ops with LLVM dialect pointer values and parent `LLVM::LLVMFuncOp` functions. The generated LLVM control flow is stitched into MLIR's `ModuleTranslation` block map.

## Risks

Only pointer-typed data operands are supported; non-legalized operands emit an error. Several TODOs document unsupported or approximate clauses, including create_zero, attach, detach, no_create, deviceptr, copyout zero, copyin readonly, and create zero. In `convertDataOp`, the present-clause path appears to push `createOp.getVarPtr()` while handling `presentOp`; this is suspicious because `createOp` is not the operation matched in that branch and would be invalid unless hidden by outer scope changes. This area deserves focused compilation and test coverage.

The region conversion manually creates and remaps blocks, so terminator handling and dominance ordering are sensitive. Map count and grouped operand counts must match the arrays allocated by `createMapperAllocas`; update lowering processes `from` and `to` groups with separate group sizes, which should be checked against the total allocation expectations.

## Test/build signals

Tests should cover `acc.data`, `acc.enter_data`, `acc.exit_data`, and `acc.update` with create, copyin, copyout, delete, present, host update, and device update operands. LLVM IR checks should verify mapper alloca creation in the entry block, maptypes/mapnames globals, source-location descriptors, runtime function selection, region begin/end calls, and branch structure around `acc.data`. Build coverage should catch the suspicious present-clause code path if compiled.
