# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Promotion.cpp

## Purpose

This file implements buffer promotion for Linalg ops. It promotes selected `memref.subview` operands into temporary local buffers, copies input data in, rewrites the Linalg op to use promoted buffers, copies output data back, and deallocates temporary storage when required.

## Important APIs/data structures

- `mlir::linalg::promoteSubviewsPrecondition` checks whether promotion can apply.
- `mlir::linalg::promoteSubViews` is the public rewrite entry point.
- `mlir::linalg::promoteSubviewAsNewBuffer` allocates one promoted full buffer and a partial subview for boundary tiles.
- `PromotionInfo` records the `fullLocalView` and `partialLocalView`.
- `LinalgPromotionOptions` supplies operand selection, allocation/deallocation/copy callbacks, alignment, memory space, `useAlloca`, full-tile-buffer controls, and original-subview-size behavior.
- GPU helpers include `allocateWorkgroupMemory`, `copyToWorkgroupMemory`, `allocateGPUPrivateMemory`, and their deallocation/copy variants.

## Control Flow

`LinalgOpInstancePromotionOptions` scans a buffer-semantics Linalg op, selects subview operands requested by options, decides which inputs need copy-in, and installs default callbacks when the caller provides none. The default allocation path creates an `i8` allocation sized by data layout and views it as a dense memref of the promoted element type.

Promotion allocates buffers for each selected subview, optionally fills full-tile buffers with zero for boundary padding, copies selected inputs into partial local views, replaces op operands with full or partial promoted views, emits copy-out for promoted outputs, and finally deallocates allocated buffers. GPU-specific callbacks allocate at function entry in workgroup or private address spaces and insert barriers around workgroup copies.

## Dependencies

The file depends on arith, complex, func, GPU, Linalg IR/pass declarations, memref operations, data layout, value bounds, fold utilities, and LLVM containers. It is buffer-only and uses `memref::SubViewOp`, `memref::ViewOp`, `memref::CopyOp`, `memref::AllocOp`, and `memref::AllocaOp`.

## Integration Points

Promotion is used after tiling to move tile subviews into faster or better-aligned memory. Callback hooks let pipelines target default heap/stack memory, GPU workgroup memory, or GPU private memory without changing the core rewrite.

## Risks

The transformation rejects tensor semantics. Unsupported element types cannot be zero-filled for full-tile buffers. Dynamic bounds may produce dynamic byte buffers unless value-bounds can prove constants. Callback failures abort promotion. GPU allocation requires constant size bounds and an enclosing `func.func`.

## Test/build signals

Build signals include successful linkage with GPU, memref, and Linalg transform utilities. Test signals should cover default allocation/deallocation, alloca mode, selected operands, skipped copy-in for unused generic inputs, full versus partial tile buffers, output copy-back, dynamic and static subview sizes, GPU workgroup/private callbacks, and precondition rejection on non-subview or tensor operands.
