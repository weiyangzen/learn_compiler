# Research: sources/llvm-project/third-party/boost-math/include/boost/math/tools/mp.hpp

## Purpose

This header provides a small Boost.Math metaprogramming layer modeled after Boost.MP11. It replaces heavier MPL usage with C++11 variadic templates.

## Important APIs and Data Structures

- Type-list primitives: `mp_list`, `mp_size_t`, `mp_bool`, and `mp_identity`.
- Metafunction adapters: `mp_quote_trait`.
- List operations: `mp_size`, `mp_front`, `mp_at_c`, `mp_at`, `mp_back`, `mp_push_back`, `mp_push_front`, `mp_append`, `mp_remove_if`.
- Selection/search: `mp_if_c`, `mp_if`, `mp_find_if`, and `_q` variants.
- Integer sequence support: `integer_sequence`, `index_sequence`, `make_integer_sequence`, `make_index_sequence`, and `index_sequence_for`.

## Control Flow

All work happens at compile time through partial specialization and alias templates. List operations unpack template parameter packs, compute indices with integral constants, and rebuild lists. Integer sequence generation recursively halves `N`, appends shifted sequences, and handles base cases for 0 and 1.

## Dependencies

The header includes Boost.Math config, type traits, and fixed-width/size typedef support.

## Integration Points

Boost.Math template code can use these aliases for SFINAE, type-list traversal, and pack indexing without depending on Boost.MP11 directly. It is scoped under `boost::math::tools::meta_programming`.

## Risks

`mp_at_c` is manually specialized only for the visible set of low indices, so larger direct indexes may fail unless extended elsewhere. Template recursion and pack expansion can produce difficult diagnostics. The integer sequence implementation requires nonnegative `N`.

## Test and Build Signals

Compile-time tests should assert sizes, indexing, append/remove behavior, predicate search, and generated sequence contents. Build signals include C++11 compilation without MPL.
