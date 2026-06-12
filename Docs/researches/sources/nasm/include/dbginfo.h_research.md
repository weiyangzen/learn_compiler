# Research: sources/nasm/include/dbginfo.h

## Purpose
`dbginfo.h` defines debug metadata structures for macro definitions, macro invocations, and address ranges emitted by macros. It allows debug formats to receive macro expansion information after assembly.

## Important APIs/Data Structures
- `struct debug_macro_def` records a unique macro definition name, source location, and invocation count.
- `struct debug_macro_inv` links macro invocations into parent/child invocation trees and tracks emitted address ranges.
- `struct debug_macro_addr` embeds an `rbtree` node keyed by segment and stores start/length address ranges.
- `struct debug_macro_info` groups top-level invocations and definitions for debug output.
- `debug_macro_seg()` extracts the segment key from an address node.
- `debug_macro_get_addr()` and `debug_current_macro` expose current macro emission state.

## Control Flow
The header itself only defines structures. Runtime users create definition records, push invocation records, accumulate per-segment address ranges in red-black trees, and pass the completed `debug_macro_info` to debug format callbacks.

## Dependencies
It includes `compiler.h`, `srcfile.h`, and `rbtree.h` for portability, source locations, and keyed address-range storage.

## Integration Points
`struct dfmt` in `nasm.h` has a `debug_mmacros()` callback accepting `debug_macro_info`. Macro expansion and code emission logic update `debug_current_macro` and address ranges.

## Risks
The `debug_macro_addr` comment requires `struct rbtree tree` to be first for container conversion and key use. Parent/child links can create complex ownership and lifecycle requirements. Segment keys are stored as `uint64_t` in the tree but exposed as `int32_t`.

## Test/Build Signals
Build debug formats with macro debug support and assemble files with nested macros that emit into multiple sections. Verify generated debug info preserves definitions, invocation hierarchy, and address ranges.
