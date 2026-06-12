# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_add_disjoint_templ.c

## Purpose
Adds all pieces from one piecewise object to another when their domains are expected to be disjoint.

## Important APIs and Data Structures
Defines internal `PW_grow` and public `PW_add_disjoint`. The data structures are the active `PW` piece array, `isl_set` piece domains, and `EL` base expressions.

## Control Flow
`PW_add_disjoint` handles nulls, copy-on-writes the destination, grows its piece storage by the source piece count, transfers/copies piece domains and bases, updates the count, and frees the second object.

## Dependencies
Includes `isl_pw_macro.h`; relies on piece storage layout and helper accessors defined by the main piecewise template. Local file signals: 94 lines; includes `isl_pw_macro.h`; defines none declared directly.

## Integration Points
Used by union/add paths where callers have already split or proven domains disjoint and need a cheap concatenation.

## Risks
The function does not itself prove disjointness, so misuse can create ambiguous piecewise values. Growth and transfer logic must preserve ownership on every failure path.

## Test and Build Signals
Build signals are template instantiation. Runtime tests should combine empty, singleton, and multi-piece inputs and separately validate overlapping-domain callers are not routed here blindly.
