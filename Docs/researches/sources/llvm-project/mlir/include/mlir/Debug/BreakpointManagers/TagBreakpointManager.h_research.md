# Research: sources/llvm-project/mlir/include/mlir/Debug/BreakpointManagers/TagBreakpointManager.h

## Purpose

`TagBreakpointManager.h` defines simple breakpoints that trigger on an MLIR action tag.

## Important APIs and Data Structures

`TagBreakpoint` stores a string `tag` and prints it. `TagBreakpointManager` implements `match(const Action &)` and `addBreakpoint(StringRef)`. Breakpoints are stored in an `llvm::StringMap<std::unique_ptr<TagBreakpoint>>`.

## Control Flow

Clients add a breakpoint for a tag. When an action executes, `match` looks up `action.getTag()` and returns the breakpoint only if it exists and is enabled.

## Dependencies

The header depends on breakpoint bases, execution context declarations, MLIR actions, and LLVM string-map storage.

## Integration Points

Tag breakpoints integrate with `ExecutionContext`, debugger hooks, and command-line/debug setup for action-level breakpoints that do not require IR source locations.

## Risks

Action tag names must be stable enough for users and debugger scripts. Duplicate additions return the existing breakpoint, so callers should not assume a new object is created each time.

## Test and Build Signals

Build signals include StringMap and breakpoint base compilation. Test signals include adding duplicate tags, matching enabled tags, ignoring disabled tags, and no match for absent action tags.
