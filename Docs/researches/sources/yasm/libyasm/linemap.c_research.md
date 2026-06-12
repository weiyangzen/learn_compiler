# Research: sources/yasm/libyasm/linemap.c

## Purpose

`linemap.c` maps Yasm virtual line numbers to physical source filenames and line numbers, and optionally stores original source text plus the first bytecode associated with a virtual line.

## Important APIs/Data Structures

Internal `line_mapping` entries record virtual-line breakpoints, filename, physical base line, and line increment. `line_source_info` stores a dependent `yasm_bytecode *` and owned source string. `struct yasm_linemap` owns a HAMT of interned filenames, a mapping vector, current virtual line, and expandable source-info array.

## Control Flow

Creation initializes current line 1, an empty mapping vector, filename HAMT, and source-info slots. `yasm_linemap_set()` truncates mappings at or after the new virtual line, interns any new filename, and records the physical mapping. `yasm_linemap_poke()` temporarily inserts one physical association and then restores the previous incrementing mapping. Lookup binary-searches the mapping vector for the latest breakpoint and computes the physical line by applying `line_inc`. Source storage expands geometrically and replaces any previous string for the current line.

## Dependencies

The file depends on `util.h`, `coretype.h`, `hamt.h`, `errwarn.h`, and `linemap.h`. It uses Yasm allocation wrappers and HAMT traversal/destruction callbacks for filename ownership.

## Integration Points

Preprocessors and parsers advance and set the linemap as input files, includes, and line directives are processed. Listing formats use `yasm_linemap_get_source()` and filename traversal to correlate output bytecode with original source.

## Risks

`yasm_linemap_lookup()` asserts `line <= current` and assumes at least one mapping has been set; callers that lookup before setting a mapping risk invalid vector access. Source-info uses `line-1`, so line 0 is not a valid source query. Filename deduplication relies on HAMT replacement callbacks to avoid leaks when duplicate names are inserted.

## Test and Build Signals

The listed assembly-output tests indirectly exercise line propagation through error/warning files and listing-capable builds. Strong signals are correct source line reporting for include, macro, and error cases, and clean destruction under leak checking.
