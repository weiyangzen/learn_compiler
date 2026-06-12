# Research: sources/llvm-project/polly/lib/External/isl/isl_pw_hash.c

## Purpose
Computes a structural hash for a piecewise object.

## Important APIs and Data Structures
Defines `PW_get_hash`, combining the hash of the object space, each piece domain, and each piece base expression through `isl_hash` helpers.

## Control Flow
The function initializes a hash state from the piecewise space, then iterates over pieces and folds in domain and element hashes in order.

## Dependencies
Includes `isl_pw_macro.h` and `isl/hash.h`; relies on generated `EL_get_hash` and set hash APIs. Local file signals: 34 lines; includes `isl_pw_macro.h`, `isl/hash.h`; defines none declared directly.

## Integration Points
Supports hash tables, memoization, and equality shortcuts for concrete `isl_pw_*` types.

## Risks
The hash is order-sensitive, so callers that expect canonical equality should coalesce/sort consistently. Hash changes can affect caches even if semantics are unchanged.

## Test and Build Signals
Build instantiation plus tests comparing equal canonical objects and differently ordered noncanonical objects provide coverage.
