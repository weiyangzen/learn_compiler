# Research: sources/llvm-project/polly/lib/External/isl/isl_union_set_private.h

## Purpose

`isl_union_set_private.h` declares private union-set helpers that are not part of the public API but are needed across isl implementation files.

## Important APIs and Data Structures

- The header includes public `isl/union_set.h`.
- It declares `isl_union_set_combined_lineality_space()`.
- It declares `isl_union_set_plain_gist()`.
- No struct layout is defined here; the concrete layout is shared through `isl_union_map_private.h`.

## Control Flow

There is no executable control flow. This header provides function prototypes so other implementation files can call the private helpers implemented in `isl_union_map.c`.

## Dependencies

The only direct dependency is the public union-set header. The declared functions depend at implementation time on union-map/set conversion, per-set hull/lineality operations, and gist operations.

## Integration Points

The header lets internal code request combined lineality-space computation and plain gist simplification on union sets without exposing those entry points as public API.

## Risks

The risk is API drift: these prototypes must stay synchronized with their definitions and ownership annotations. Since callers receive `__isl_give` results and pass `__isl_take` inputs, misuse can cause leaks or use-after-free bugs in internal code.

## Test and Build Signals

Compilation of internal users is the primary signal. Behavioral signals should come from tests that exercise `isl_union_set_combined_lineality_space()` and `isl_union_set_plain_gist()` through any higher-level internal path that depends on them.
