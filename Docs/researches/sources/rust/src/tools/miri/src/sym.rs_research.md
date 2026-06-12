# Research: sources/rust/src/tools/miri/src/sym.rs

## Purpose
Defines Miri-specific interned symbols in addition to the predefined `rustc_span::sym` set. The listed symbols are supplied to `rustc_interface::Config` and used by Miri code that needs stable symbolic names for extra runtime items.

## Important APIs/Data Structures
`EXTRA_SYMBOLS`, the `val!` and `generate!` macros, and exported constants such as `sys_mutex_lock`, `sys_mutex_try_lock`, and `sys_mutex_unlock`.

## Control Flow
`generate!` builds both the string slice of extra symbol names and one `rustc_span::Symbol` constant per entry. Symbol values are offset from `PREDEFINED_SYMBOLS_COUNT` using macro repetition index order, so order is part of the contract.

## Dependencies
Depends on `rustc_span::sym::*`, `rustc_span::Symbol`, and `rustc_span::symbol::PREDEFINED_SYMBOLS_COUNT`.

## Integration Points
Included by Miri so additional symbols can be registered alongside rustc predefined symbols. The constants become shared identifiers for shims or interpreter logic that refers to these Miri-only names.

## Risks
Changing order or deleting entries can shift symbol values and break code expecting the configured extra-symbol table. Adding names requires keeping `EXTRA_SYMBOLS` and constants generated together.

## Test/Build Signals
Compilation verifies macro expansion and symbol construction. Integration tests that exercise sys mutex shims indirectly signal that these extra symbols are registered and resolvable.
