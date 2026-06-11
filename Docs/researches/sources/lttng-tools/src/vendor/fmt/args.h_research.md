# Research: sources/lttng-tools/src/vendor/fmt/args.h

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/fmt/args.h`
Purpose: Implements dynamic runtime argument storage for `fmt`, especially for type-erased formatting APIs such as `vformat`.

Important symbols/configuration:
- `detail::dynamic_arg_list`: singly linked heap storage for copied arguments whose addresses must remain stable.
- `detail::node` / `typed_node<T>`: polymorphic storage nodes; comment notes MSVC and clang warning workarounds.
- `dynamic_format_arg_store<Context>`: main container holding contiguous `basic_format_arg<Context>` plus separate named-argument metadata.
- `need_copy<T>` and `stored_type<T>` decide when arguments must be owned vs referenced.

Dependencies:
- STL containers and smart pointers.
- Heavy dependence on `format.h`/base fmt types such as `basic_format_arg`, `named_arg_info`, `detail::make_arg`.

Integration role:
- Supports building `basic_format_args` dynamically at runtime instead of via compile-time parameter packs.
- Handles named arguments by reserving slot 0 in `data_` for `named_args` metadata when needed.

Risks:
- Reference lifetime remains caller-sensitive for `std::reference_wrapper` and types classified as non-copied.
- The mixed storage model is subtle: `data_` can reallocate safely because non-inline payloads live in `dynamic_args_`, but named-arg metadata pointer in `data_[0]` must be refreshed after `named_info_` growth, which this code does manually.
- `clear()` reconstructs `dynamic_arg_list`; anything holding references into prior dynamic storage becomes invalid.

Study notes:
- The distinction between copied strings/custom values and directly referenced trivial arguments is central to safe use.
- Named arguments are more expensive and alter the layout of `data_`, which matters when reading lower-level fmt internals.
