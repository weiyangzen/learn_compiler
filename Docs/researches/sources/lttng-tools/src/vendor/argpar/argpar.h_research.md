# Research: sources/lttng-tools/src/vendor/argpar/argpar.h

Source group: `group-007340-0deaf8b79f1f`
Grouped report: `Docs/researches/groups/group-007340-0deaf8b79f1f_research.md`

## `sources/lttng-tools/src/vendor/argpar/argpar.h`
Purpose: Public C API and documentation for the vendored `argpar` library.

Important symbols/configuration:
- Defines opaque types: `argpar_item_t`, `argpar_error_t`, `argpar_iter_t`.
- Descriptor ABI: `argpar_opt_descr_t { id, short_name, long_name, with_arg }` plus `ARGPAR_OPT_DESCR_SENTINEL`.
- Item enums/accessors: `argpar_item_type_t`, `argpar_item_*`.
- Error enums/accessors: `argpar_error_type_t`, `argpar_error_*`.
- Iterator contract: `argpar_iter_create`, `argpar_iter_next`, `argpar_iter_ingested_orig_args`.
- `ARGPAR_NOEXCEPT` adds C++ `noexcept` where supported.
- `ARGPAR_ITEM_DESTROY_AND_RESET` is a convenience macro with ownership-reset semantics.

Dependencies:
- Standard `stdbool.h` and `stddef.h`.
- C++ compatibility via `extern "C"` and `ARGPAR_NOEXCEPT`.

Integration role:
- Serves as the stable C boundary consumed by the `.c` implementation and the C++ wrapper in `argpar.hpp`.
- The Doxygen comments define intended semantics, especially descriptor lifetime, ownership rules, and iteration behavior.

Risks:
- API requires caller discipline on lifetimes: `argv` and descriptor array must outlive iterator, emitted items, and errors.
- `argc > 0` is documented as a precondition even though the implementation mostly relies on caller correctness rather than runtime validation.
- The docs explicitly note no generic escape for option-like non-option strings except changing the path spelling (for example `./--component`).

Study notes:
- The header is unusually detailed; most observable behavior is specified here rather than hidden in implementation.
- `argpar_iter_ingested_orig_args()` is important for consumers that need to resume their own parsing after partial consumption.
