# Research: sources/rust/library/std/src/sys/exit.rs

## Purpose
Implements process termination for supported targets and a Linux-specific guard against concurrent/reentrant libc exit calls.

## Important APIs/Data Structures
Defines `unique_thread_exit()` with a Linux implementation and no-op fallback, plus `exit(code: i32) -> !` with target-specific branches.

## Control Flow
On Linux, `unique_thread_exit` records the first exiting thread using the address of thread-local errno. Reentry on the same thread aborts; other threads wait in `pause()`. `exit` then dispatches to Hermit, Linux libc, Motor, SGX, SOLID, TEEOS, UEFI boot services, Unix/WASI libc, VEXos, Windows `ExitProcess`, Xous, or abort fallback.

## Dependencies
Depends on libc, platform ABI modules, atomics, UEFI boot services, and target cfgs.

## Integration Points
Used by `std::process::exit` and runtime paths that return from main. Linux mitigation is tied to rust-lang issue 126600.

## Risks
The Linux mitigation cannot stop foreign direct `libc::exit` calls. Some targets intentionally abort or panic instead of exiting. UEFI exit depends on boot services and image handle availability.

## Test/Build Signals
Build validation is target cfg coverage. Runtime tests are target-specific; Linux should test reentrant/concurrent behavior carefully, while embedded-style targets should validate abort/loop semantics.
