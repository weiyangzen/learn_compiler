# Research: sources/valgrind/coregrind/m_extension/extension-main.c

## Purpose

This file is the top-level entry for Valgrind's client extension handler. Extensions are used for instructions whose register and memory effects are too complex to model as ordinary dirty helpers. In this source, the implemented architecture path is s390x Linux.

## Important APIs/Data Structures

- `enum ExtensionError VG_(client_extension)(ThreadId tid)` is the exported core entry.
- On `VGP_s390x_linux`, it validates the thread id, retrieves `ThreadState*`, and delegates to `ML_(do_client_extension)(tst)`.
- On all other architectures, `VG_(client_extension)` calls `VG_(core_panic)` with an unsupported-architecture message.
- The key data structure touched directly is `ThreadState`, obtained through `VG_(get_ThreadState)`.

## Control Flow

For s390x Linux, the function asserts that `tid` is valid, in range `1 <= tid < VG_N_THREADS`, and currently running. It then obtains the `ThreadState` for that thread and returns the result of the lower-level extension implementation. For non-s390x builds, the same public symbol exists but always panics, making unsupported use fail loudly.

## Dependencies

- `libvex_guest_offsets.h` is included for guest-state offset context used by extension machinery.
- `pub_core_extension.h` declares extension-facing types such as `ExtensionError`.
- `pub_core_libcassert.h` supplies `vg_assert`.
- `pub_core_threadstate.h` supplies thread validation, running-state checks, `VG_N_THREADS`, and `ThreadState`.
- `priv_extension.h` declares the private extension implementation `ML_(do_client_extension)`.

## Integration Points

The file connects the public core extension API to the private architecture implementation under `coregrind/m_extension`. It also ties extension execution to Valgrind's thread scheduler state by requiring a valid running thread and passing the full `ThreadState` rather than only raw guest registers.

## Risks

The non-s390x implementation is a hard panic, so any caller must be guarded by architecture support. The s390x path relies on assertions for precondition checking; assertion-disabled builds still call `VG_(get_ThreadState)` and delegate. If extension handling is added for another architecture, this file must grow a new conditional path rather than allowing the fallback panic.

## Test/Build Signals

Build signals include successful compilation on both s390x and non-s390x targets, with `ML_(do_client_extension)` available for `VGP_s390x_linux`. Runtime signals include assertions passing for valid running thread ids, correct propagation of `ExtensionError`, and an intentional core panic if an unsupported architecture attempts extension execution.
