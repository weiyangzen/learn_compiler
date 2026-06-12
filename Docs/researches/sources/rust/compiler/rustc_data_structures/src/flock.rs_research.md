# Research: sources/rust/compiler/rustc_data_structures/src/flock.rs

## Purpose

`flock.rs` is the cfg-selecting facade for platform-specific file-lock implementations used by rustc data structures.

## Important APIs/Data Structures

- It selects `linux`, `unix`, `windows`, or `unsupported` implementation modules.
- Linux and Redox use the Linux-style implementation.
- Other Unix targets use the `fcntl` implementation.
- Windows uses the Windows API implementation.
- The public API is `pub use imp::Lock`.

## Control Flow

At compile time, `cfg_select!` chooses exactly one implementation module and aliases it as `imp`. Consumers import `flock::Lock` without knowing which OS-specific backend was selected.

## Dependencies

The file depends on the `cfg_select!` macro and sibling implementation files. Platform modules depend on `libc` or `windows` through `Cargo.toml`.

## Integration Points

It is the integration point for compiler components, such as rustdoc or cache users, that need a best-effort advisory lock across platforms.

## Risks

The module comments explicitly state this is bare-bones and not production quality. Platform differences in advisory-lock semantics leak through behavior even though the Rust type name is unified.

## Test/Build Signals

Signals are target-specific builds on Linux, other Unix, Windows, and unsupported targets, plus file-lock smoke tests for blocking/nonblocking and shared/exclusive modes.
