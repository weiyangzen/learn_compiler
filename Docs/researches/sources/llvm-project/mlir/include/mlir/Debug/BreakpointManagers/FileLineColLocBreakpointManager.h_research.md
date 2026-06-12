# Research: sources/llvm-project/mlir/include/mlir/Debug/BreakpointManagers/FileLineColLocBreakpointManager.h

## Purpose

This header defines breakpoints that match MLIR action context locations by file, line, and column.

## Important APIs and Data Structures

`FileLineColLocBreakpoint` stores `file`, `line`, and `col`, supports `print`, and declares `parseFromString(StringRef, function_ref<void(Twine)>)`. `FileLineColLocBreakpointManager` implements `match(const Action &)`, `addBreakpoint(StringRef, int64_t, int64_t)`, and a private `matchFromLocation(Location)` helper. Breakpoints are stored in a `DenseMap<std::tuple<StringRef, int64_t, int64_t>, unique_ptr<...>>`.

## Control Flow

`match` walks the action's context IR units. For operations it checks the operation location, for blocks it checks contained operation locations, and for regions it checks region locations. `matchFromLocation` walks nested locations, matching exact file/line/column first, then any-column `(file,line,-1)`, then any-line `(file,-1,-1)`.

## Dependencies

The header depends on breakpoint bases, execution context declarations, actions, locations, operations, `DenseMap`, `memory`, and `optional`.

## Integration Points

This manager is used by debug configuration and action logging filters to stop or log actions associated with source locations.

## Risks

The constructor initializes line and column but must correctly retain the file reference; because storage uses `StringRef`, the referenced string lifetime is important. Matching blocks by scanning all contained operations can be expensive for large blocks. Wildcard ordering affects which breakpoint is reported.

## Test and Build Signals

Build signals include compilation with `Location::walk` and action context IR unit variants. Test signals include parsing breakpoint strings, exact and wildcard matches, disabled breakpoint filtering, and matching through operation, block, and region contexts.
