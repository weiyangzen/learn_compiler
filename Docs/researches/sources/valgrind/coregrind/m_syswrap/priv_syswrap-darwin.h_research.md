# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-darwin.h

## Purpose
This private header declares Darwin-specific syscall wrapper entry points and helper APIs. It covers UNIX syscalls, Mach traps, machine-dependent traps, port/mapping bookkeeping, and Darwin thread hijacking support.

## Important APIs/Data Structures
The file uses `DECL_TEMPLATE(darwin, name)` to declare paired `before`/`after` wrapper prototypes for many Darwin syscall families. It declares stack/thread helpers such as `allocstack`, `find_stack_segment`, and `start_thread_NORETURN`, port helpers such as `assign_port_name` and `record_named_port`, and mapping synchronization via `ML_(sync_mappings)`.

Mach/VEX conversion APIs include `thread_state_from_vex`, `thread_state_to_vex`, `build_thread`, and `hijack_thread_state`. Workqueue and pthread handoff symbols include `pthread_hijack_asm`, `wqthread_hijack_asm`, `pthread_starter`, `wqthread_starter`, `pthread_structsize`, and `pthread_tsd_offset`.

## Control Flow
The header itself has no executable flow, but its declarations shape Darwin syscall dispatch. Syscall tables include the declared wrappers, and wrappers classify Darwin calls into generic, Darwin-specific, not-yet-implemented, old, UNIX, Mach, or machine-dependent paths. Version guards such as `DARWIN_VERS >= DARWIN_10_12` expose wrappers only for OS versions where the syscall exists.

## Dependencies
It includes `pub_core_basics.h`, `priv_types_n_macros.h`, `<sys/syscall.h>`, and later `<mach/mach.h>`. It depends on Darwin syscall numbering, Mach thread-state types, `VexGuestArchState`, `ThreadState`, and `DARWIN_VERS` feature macros.

## Integration Points
The declarations are consumed by Darwin syscall table files and architecture-specific Darwin support. They connect Valgrind wrapper templates to Darwin's mixed UNIX/Mach syscall model and to the assembly client-syscall trampolines that distinguish UNIX, Mach, and MDEP calls.

## Risks
Darwin syscall availability changes across releases, so version guards and numbers must remain synchronized. Mach message and port wrappers are sensitive to ownership/right semantics. Thread-state conversion and hijacking declarations are architecture-coupled; mismatched flavors or counts can corrupt guest state.

## Test/Build Signals
Builds should compile for each guarded Darwin target/version combination. Runtime signals include Darwin syscall table coverage, Mach trap tests, pthread/workqueue creation tests, mapping synchronization checks, and open-port reporting that remains coherent after port operations.
