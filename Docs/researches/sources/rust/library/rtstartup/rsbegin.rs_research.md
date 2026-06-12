# Research: sources/rust/library/rtstartup/rsbegin.rs

## Purpose
`rsbegin.rs` builds one of Rust's compiler runtime startup objects. It is linked before user code so section markers or callbacks can appear at the beginning of relevant image sections.

## Important APIs/Data Structures
The file defines minimal no-core lang items (`PointeeSized`, `MetaSized`, `Sized`, `Sync`, `Copy`, `Freeze`) and `drop_glue` so it can compile as an `rlib` without the standard library. On 32-bit Windows GNU targets it defines `eh_frames::__EH_FRAME_BEGIN__`, scratch `OBJ`, and constructor/destructor callbacks.

## Control Flow
Normal targets only compile minimal lang items. For `target_os = "windows", target_arch = "x86", target_env = "gnu"`, startup invokes `.ctors.65535` callback `init`, which calls `__register_frame_info`; shutdown invokes `.dtors.65535` callback `uninit`, which calls `__deregister_frame_info`.

## Dependencies
The crate is no-core and depends only on compiler lang item support and external C unwinder functions on the MinGW x86 configuration.

## Integration Points
The linker sandwiches program objects between `rsbegin.o` and `rsend.o`. On MinGW x86 this file starts the `.eh_frame` section and registers frame unwind metadata with libgcc-style unwinder APIs.

## Risks
Section placement and callback ordering are platform ABI-sensitive. Incorrect lang item definitions, link sections, or callback priorities could break startup, unwinding, or DLL load/unload behavior. Unsafe extern calls must match unwinder expectations.

## Test/Build Signals
Signals are target-specific bootstrap builds and link tests, especially Windows GNU x86 unwinding. The file has no unit tests; correctness is observed through successful startup and exception/unwind behavior.
