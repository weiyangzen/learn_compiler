# Research: sources/llvm-project/mlir/lib/Analysis/SliceWalk.cpp

## Purpose

`SliceWalk.cpp` implements value-oriented backward slice walking helpers. It provides a generic worklist walk over values and a control-flow predecessor query that maps values through select-like operations, structured region branches, and block predecessor branch operands.

This complements operation-based slicing by allowing clients to drive traversal at the value level with a callback-controlled continuation.

## Important APIs/data structures

- `walkSlice(ValueRange rootValues, WalkCallback walkCallback)` performs a backward value walk from root values.
- `WalkContinuation` communicates whether to interrupt, skip, or advance to a supplied next-value range.
- `getControlFlowPredecessors(Value value)` returns predecessor values for supported control-flow-like value definitions.
- Internal `getBlockPredecessorOperands(BlockArgument)` gathers branch operands corresponding to a block argument from all predecessor terminators.
- MLIR interfaces used here include `SelectLikeOpInterface`, `RegionBranchOpInterface`, `BranchOpInterface`, `RegionSuccessor`, and `SuccessorOperands`.

## Control Flow

`walkSlice()` initializes a worklist with root values and a set of seen values. It pops values until the worklist is empty, skips already-seen values, calls the user callback, returns immediately on interrupt, skips expansion on skip, and appends callback-provided next values on advance. When the traversal finishes, it returns `WalkContinuation::skip()`.

`getControlFlowPredecessors()` first handles operation results. For select-like defining operations, it returns the true and false values. For region-branch operations, it asks the interface for predecessor values from the parent successor to the result number. If neither interface applies, it returns `std::nullopt`.

For block arguments, entry-block arguments of region-branch operations query `RegionBranchOpInterface` for predecessor values into that region. Entry blocks without the interface return `std::nullopt`. Non-entry block arguments use `getBlockPredecessorOperands()`, which requires every predecessor terminator to implement `BranchOpInterface`; otherwise the result is `std::nullopt`.

## Dependencies

- `SliceWalk.h` declares the public walk and predecessor APIs plus `WalkContinuation`.
- `ControlFlowInterfaces.h` supplies select, branch, and region-branch interfaces.
- MLIR IR types provide `Value`, `ValueRange`, `OpResult`, `BlockArgument`, `Block`, and predecessor iteration.
- LLVM ADTs provide `SmallVector` and `SmallDenseSet`.

## Integration Points

- Value-slice clients can combine `walkSlice()` with `getControlFlowPredecessors()` to traverse through data and control-flow value origins.
- Structured control-flow dialects integrate through `RegionBranchOpInterface`.
- CFG-style branch dialects integrate through `BranchOpInterface` successor operands.
- Select-like operations expose both possible data predecessors via `SelectLikeOpInterface`.

## Risks

- `std::nullopt` means unsupported or incomplete predecessor information, not necessarily no predecessors.
- TODO comments note assumptions that there are no non-successor inputs before op results or block arguments in region-branch predecessor queries.
- For block predecessors, one terminator without `BranchOpInterface` invalidates the entire predecessor result.
- `walkSlice()` only follows values supplied by the callback; correctness of actual slice semantics is caller-defined.

## Test/build signals

- Tests should cover callback interrupt, skip, duplicate-value suppression, and advance behavior.
- Control-flow predecessor tests should include select-like results, region branch op results, region entry block arguments, non-entry block arguments with branch operands, and unsupported terminators returning `nullopt`.
- Build coverage comes from MLIR Analysis components including `SliceWalk.h` and control-flow interface users.
