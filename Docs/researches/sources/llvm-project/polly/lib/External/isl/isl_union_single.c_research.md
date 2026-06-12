# Research: sources/llvm-project/polly/lib/External/isl/isl_union_single.c

## Purpose

`isl_union_single.c` is a macro-based implementation for union expression types that allow at most one base expression per domain space. It supplies the storage policy and lookup behavior, then includes `isl_union_templ.c` for common union operations.

## Important APIs and Data Structures

- `struct UNION` stores `ref`, optional `enum isl_fold type` under `HAS_TYPE`, parameter `isl_space *space`, and a hash table keyed by domain tuple space.
- Local helpers include `FN(UNION,find_part_entry)`, `FN(UNION,remove_part_entry)`, `FN(UNION,foreach_inplace)`, `FN(UNION,foreach_on_domain)`, and `FN(UNION,free_u_entry)`.
- Generated APIs include counting and foreach functions, plus the common APIs supplied by `isl_union_templ.c`.

## Control Flow

Lookup hashes by domain tuple space and finds the entry with the same domain space, ignoring parameters. If the full range/output tuple also matches, the entry is returned; if the domain matches but the range differs and a reserve operation is requested, the code rejects the insertion because this union kind permits only one expression per domain. Domain-disjoint checks are therefore trivial: other entries with the same domain space cannot exist.

`foreach_on_domain()` uses the domain-space hash to call a callback on the single matching part when present. Generic operations such as add, transform, alignment, domain extraction, and parameter handling are provided by the included shared template.

## Dependencies

The file includes `isl/hash.h` and `isl_union_macro.h`, and depends on macro definitions for `UNION`, `PART`, `BASE`, and optional type support. It ends by including `isl_union_templ.c`.

## Integration Points

This file is used by union expression families where domain space uniquely identifies the stored expression. It integrates with per-part space access, copy/free, zero checks, addition, and domain tuple predicates required by the generic template.

## Risks

The single-entry invariant is strict. Accidentally using this implementation for a union type that needs multiple target spaces per domain will cause invalid "single expression over a given domain" failures. Lookup compares range tuple spaces only after domain match, so part spaces must report domain/range tuples consistently. Optional `HAS_TYPE` fields must be initialized and propagated by the shared template.

## Test and Build Signals

Build tests should instantiate this template for all intended union single-domain types. Functional tests should add one part per domain, reject a second part over the same domain with a different range, extract by domain, iterate by domain, and verify shared template operations preserve the one-entry-per-domain invariant.
