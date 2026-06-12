# Research: sources/nasm/asm/listing.h

## Purpose
`listing.h` defines the listing-generator interface, default listing options, listing event types, global listing state, and inline option helpers.

## Important APIs/Data Structures
- `enum list_type` identifies source lines, macro lines, informational lines, include nesting, incbin suppression, and times suppression.
- `struct lfmt` is the callback interface for listing initialization, cleanup, binary output, source lines, nesting changes, diagnostics, and offset updates.
- `extern const struct lfmt *lfmt` points to the active listing format.
- `extern bool user_nolist` tracks user-directed suppression.
- `extern uint64_t list_options, active_list_options` store requested and active option masks.
- `list_option_mask()`, `list_option()`, `list_on_this_pass()`, and `list_active()` provide option queries.
- `list_update_options()` and `list_pragma()` update listing behavior.

## Control Flow
The inline helpers map ASCII option letters to bit positions and test active bits. `list_on_this_pass()` activates listing on the final pass or earlier if the `p` option is requested. `list_active()` checks the low activation bit set by the implementation after successful initialization.

## Dependencies
It includes `nasm.h` for `struct out_data`, `errflags`, pass-state helpers, callback attributes, integer types, and directive-result types. It is paired with `listing.c` for the default `lfmt` implementation.

## Integration Points
Assembler code emits all listing activity through `lfmt`. Error handling reports diagnostics through `lfmt->error()`. Directive and pragma handling uses `list_update_options()` and `list_pragma()`. Command-line handling can seed `list_options` before `lfmt->init()`.

## Risks
The option mask mapping reserves low bits and packs alphanumeric characters into a `uint64_t`; changes to accepted option characters must preserve that invariant. Callback implementations must silently tolerate calls before initialization, as documented by the interface. `list_on_this_pass()` couples listing behavior to pass state, so pass-control changes can alter listing output.

## Test/Build Signals
Tests should verify option-mask mapping for lowercase, uppercase, digits, invalid characters, activation on final and `-Lp` passes, callback behavior before and after initialization, and pragma/command-line option updates.
