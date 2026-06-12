# Research: sources/rust/library/std/src/os/windows/process.rs

## Purpose
This file defines Windows-specific `std::process` extensions for raw handle interop, command creation flags/startup info, raw command-line arguments, child process/thread handles, exit status/code conversion, and process thread attribute lists.

## Important APIs/Data Structures
It implements raw/owned handle conversions for `Stdio`, `Child`, and child streams. `ExitStatusExt` and unstable `ExitCodeExt` construct status/code values from raw `u32`. `CommandExt` exposes creation flags, show window, force quotes, raw args, async pipes, spawning with `ProcThreadAttributeList`, startup info flags, and handle inheritance. `ChildExt` exposes the main thread handle. `ProcThreadAttributeList` and `ProcThreadAttributeListBuilder` wrap Windows extended process attributes.

## Control Flow
Handle conversions unwrap or wrap sys handles through `FromInner`/`IntoInner`. Command extension methods delegate to `process::Command` internals. `spawn_with_attributes` passes an attribute list into sys process spawning with inherited stdio. The attribute builder first queries required buffer size with `InitializeProcThreadAttributeList`, allocates the buffer, initializes it, and then applies each attribute with `UpdateProcThreadAttribute`.

## Dependencies
It depends on Windows I/O handle traits, `crate::sys::process`, `crate::sys::c` process attribute functions, `MaybeUninit`, `BTreeMap`, sealed traits, and Windows command-line/startup-info semantics.

## Integration Points
This is the Windows `std::os::windows::process` surface and connects safe `std::process` abstractions to native `CreateProcess` behavior and handle ownership.

## Risks
Raw command-line appending can create injection bugs if untrusted text is not validated. Handle inheritance can leak sensitive handles into children. Attribute values are raw pointers whose lifetimes must outlive the list. The source view shows an extra closing brace near `ProcThreadAttributeListBuilder::attribute`, which is a build-risk signal to verify against the actual compiler parse.

## Test/Build Signals
Windows process tests should cover raw handle round trips, creation flags, raw args/quoting, startup flags, inheritance behavior, and attribute-list spawning. A direct `x.py check library/std` or equivalent would catch the noted brace/parse risk.
