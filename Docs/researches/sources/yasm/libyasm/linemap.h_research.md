# Research: sources/yasm/libyasm/linemap.h

## Purpose

`linemap.h` defines the public interface for tracking virtual assembly line numbers and resolving them back to physical files, physical lines, bytecode, and saved source text.

## Important APIs/Data Structures

The opaque type is `yasm_linemap`. Public calls include creation/destruction, current-line access, `yasm_linemap_set()`, `yasm_linemap_poke()`, `yasm_linemap_lookup()`, source storage/retrieval, line advancement, and filename traversal.

## Control Flow

Clients create a repository, set an initial physical mapping, advance virtual lines with `goto_next()`, attach source with `add_source()`, and resolve later diagnostics or listing output through `lookup()` and `get_source()`.

## Dependencies

The API references `yasm_bytecode` and uses `YASM_LIB_DECL` for exported symbols. Full type definitions are provided by libyasm core headers included before or alongside this header.

## Integration Points

Parser and preprocessor modules consume this interface directly. Error/warning propagation and list-format output rely on stable virtual line numbers produced here.

## Risks

The header documents that `add_source()` duplicates source strings but stores bytecode as a dependent pointer; callers must keep bytecode lifetime tied to the owning object. `poke()` explicitly advances the current virtual line twice, so misuse can shift all subsequent diagnostics.

## Test and Build Signals

Build signals are successful compilation of modules using `yasm_linemap`. Runtime signals are diagnostics that point at expected physical source lines and list output that can recover original source text.
