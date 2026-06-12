# Research: sources/llvm-project/polly/lib/External/isl/isl_union_multi.c

## Purpose

`isl_union_multi.c` is a macro-based implementation for union expressions that may hold multiple base expressions over the same domain space as long as their domains are disjoint or their full expression spaces differ appropriately. It defines the storage and lookup policy, then includes `isl_union_templ.c` for common union-expression operations.

## Important APIs and Data Structures

- `S(UNION,group)` groups expressions by `domain_space` and stores individual parts in `part_table`, keyed by full expression space.
- `struct UNION` stores `ref`, parameter `isl_space *space`, and a top-level hash table keyed by domain space.
- Important local helpers include group allocation/free, `FN(UNION,find_part_entry)`, `FN(UNION,remove_part_entry)`, `FN(UNION,check_disjoint_domain_other)`, `FN(UNION,foreach_inplace)`, and single-base conversion helpers.
- Instantiated public-style functions include `FN(FN(UNION,n),BASE)`, `FN(FN(UNION,foreach),BASE)`, `FN(FN(UNION,isa),BASE)`, and `FN(FN(UNION,as),BASE)`.

## Control Flow

Lookups first hash the domain tuple space to find or create a group, then hash the full tuple space inside the group to find the concrete part. Adding or replacing parts is delegated to the shared template, but this file supplies the domain-disjointness checks needed when several parts share a domain space. When a part is removed, the containing group is removed too if it becomes empty.

Iteration happens in two layers: the top-level table iterates groups, and each group iterates copied or in-place parts. Single-base conversion validates that there is exactly one group and exactly one part, then extracts a copied part before freeing the union.

## Dependencies

This file depends on `isl/hash.h`, `isl_union_macro.h`, and the macro definitions supplied by the including build configuration for `UNION`, `PART`, `BASE`, `S`, and `FN`. It includes `isl_union_templ.c` at the end to attach generic allocation, arithmetic, alignment, domain, and parameter operations.

## Integration Points

The file is a template implementation for union types whose semantic model allows multiple target spaces per domain space with disjoint domains. It integrates with per-part APIs such as `PART,domain`, `PART,peek_space`, `PART,copy`, `PART,free`, and `PART,union_add_`.

## Risks

The disjoint-domain checks are the key invariant. If a new instantiation supplies a `PART,domain` implementation with unexpected behavior, overlapping parts may be admitted and the union expression may stop being functional. Hashing by domain space and then full space must stay consistent with `isl_space_has_domain_tuples()` and `isl_space_has_equal_tuples()`. Group ownership is single-reference by design; introducing shared group references would make `group_cow()` insufficient.

## Test and Build Signals

Build signals require successful macro instantiation and inclusion of `isl_union_templ.c`. Behavioral tests should add multiple parts with the same domain space but disjoint domains, reject overlapping domains with different target spaces, remove entries until groups disappear, iterate all parts, and verify `isa`/`as` only succeed for exactly one stored part.
