# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-solaris.h

## Purpose
This header declares Solaris-specific syscall wrapper helpers, context save/restore APIs, and x86 Solaris wrapper prototypes. It supports Solaris syscall variants and machine-context handling.

## Important APIs/Data Structures
`SC2` and `SC3` concatenate syscall names with variant suffixes. Thread setup helpers include `ML_(call_on_new_stack_0_1)`, `ML_(start_thread_NORETURN)`, `ML_(allocstack)`, and `ML_(setup_start_thread_context)`.

Checksum/context helpers include `ML_(fletcher32)`, `ML_(fletcher64)`, `ML_(save_machine_context)`, and `ML_(restore_machine_context)`. x86 Solaris additionally declares GDT helpers: `ML_(setup_gdt)`, `ML_(cleanup_gdt)`, and `ML_(update_gdt_lwpgs)`.

`DECL_TEMPLATE(x86_solaris, ...)` declares x86-specific Solaris 64-bit file and mmap wrapper variants.

## Control Flow
This file has no executable flow. Solaris wrappers elsewhere use the declared helpers to create threads, set up ucontexts, save/restore machine state, and populate syscall tables with variant-specific wrappers.

## Dependencies
It includes `pub_core_basics.h`, `priv_types_n_macros.h`, and `pub_core_tooliface.h`. It depends on `vki_ucontext_t`, `CorePart`, `VexGuestX86State`, and platform macros `VGP_x86_solaris`/`VGP_amd64_solaris`.

## Integration Points
The context helpers integrate Solaris signal/ucontext handling with Valgrind guest state. The x86 GDT helpers connect Solaris LWP/thread behavior to x86 descriptor state. Solaris syscall assembly trampolines and tables use these declarations to manage syscall result and interruption semantics.

## Risks
Solaris syscall and ucontext handling is tightly coupled to kernel ABI details. The header currently has x86-specific wrapper declarations and an amd64 placeholder, so adding variants requires careful target guards. Context checksum routines must match the exact buffer format expected by their callers.

## Test/Build Signals
Build signals include x86 and amd64 Solaris configurations compiling with the correct conditional declarations. Runtime signals include thread creation, ucontext save/restore, interrupted syscall handling, and x86 large-file syscall variants.
