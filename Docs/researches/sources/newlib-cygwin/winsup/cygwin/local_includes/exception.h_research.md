# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/exception.h

## Purpose

`exception.h` declares Cygwin's local structured exception handling support. It provides inline assembly metadata for installing a Windows SEH handler around scoped code, declares the static handler entry points used by that metadata, and exposes `cygwin_exception` helpers for dumping exception context.

The header is architecture-aware for AArch64 and x86_64 Windows targets, where the SEH handler symbol name and section directive differ.

## Important APIs/Data Structures

`exception_list` is defined as `void`, which makes the SEH handler declarations use a placeholder pointer type for the exception registration/list parameter.

`EXCEPTION_HANDLE_REF` is the mangled symbol reference for `exception::handle`. It has one definition for `__aarch64__` using the ARM64 dispatcher context type name in the mangled string, and one for `__x86_64__` using the x86_64 dispatcher context type name.

`SEH_CODE` selects the assembler section directive used after emitting handler data. AArch64 uses `.text`; x86_64 uses `.seh_code`.

`EXCEPTION_HANDLER_DATA` is the key macro. It emits volatile inline assembly that:

- Defines label `1`.
- Registers `exception::handle` with `.seh_handler`.
- Opens `.seh_handlerdata`.
- Emits one handler-data record with `.long 1`.
- Emits an `.rva` tuple referencing label `1b` and label `2f`.
- Switches back to the selected code section.

`class exception` is an RAII-style scope object. Its constructor emits `EXCEPTION_HANDLER_DATA`, and its destructor emits label `2` bracketed by `nop` instructions. It declares two static `EXCEPTION_DISPOSITION` functions, `myfault` and `handle`, that receive `EXCEPTION_RECORD`, context, and dispatcher-context pointers.

`myfault_altstack_handler` is declared as a `LONG CALLBACK` taking `EXCEPTION_POINTERS *`.

`class cygwin_exception` stores exception reporting state:

- `PUINT_PTR framep`, the frame pointer or stack frame anchor supplied by the caller.
- `PCONTEXT ctx`, the Windows CPU context.
- `EXCEPTION_RECORD *e`, the exception record.
- `HANDLE h`, likely used by the private stack dump file helpers.

It exposes `dumpstack()`, `context()`, and `exception_record()`, while keeping `dump_exception()` and `open_stackdumpfile()` private.

## Control Flow

The `exception` object is intended to be placed in a C++ scope. Constructing it emits SEH metadata whose start label is `1`. Destroying it emits label `2`, which the constructor's `.rva` record already references as the end/handler boundary. The compiler and assembler therefore see a protected region with `exception::handle` registered as its exception handler.

When a Windows structured exception occurs in the protected region, the platform unwinder can call the static `exception::handle` entry point described by the emitted SEH data. That handler can delegate to `myfault` or other implementation logic declared elsewhere.

For crash reporting, code can construct `cygwin_exception` with a frame pointer plus optional `CONTEXT` and `EXCEPTION_RECORD`, then call `dumpstack()`. Accessors let other code inspect the stored context or exception record.

## Dependencies

This header depends on Windows and compiler-specific definitions:

- Windows SEH types: `EXCEPTION_DISPOSITION`, `EXCEPTION_RECORD`, `CONTEXT`, `PDISPATCHER_CONTEXT`, `EXCEPTION_POINTERS`, `LONG`, `HANDLE`, `PUINT_PTR`, and `PCONTEXT`.
- Windows calling convention macro `CALLBACK`.
- GNU C/C++ extensions: `#pragma once`, `__attribute__ ((always_inline))`, and volatile inline `asm`.
- Assembler support for `.seh_handler`, `.seh_handlerdata`, `.rva`, `.seh_code`, and `.text`.
- Target macros `__aarch64__` or `__x86_64__` to select the correct mangled handler reference.

The mangled handler names encode the exact C++ signature, so the declarations and the out-of-line definitions must remain ABI-compatible with the strings in `EXCEPTION_HANDLE_REF`.

## Integration Points

The `exception` class integrates with Cygwin code that needs local SEH protection around fault-prone operations. It bridges C++ scope lifetime with Windows SEH unwind metadata by emitting assembly from the constructor and destructor rather than registering a handler through a normal function call.

`cygwin_exception` integrates with exception diagnostics and stack dump generation. Its private `dump_exception()` and `open_stackdumpfile()` declarations show that the implementation owns formatting exception details and opening the output handle, while `dumpstack()` is the public trigger.

`myfault_altstack_handler` is a separate callback entry point for exception handling on an alternate stack, making this header part of both normal SEH handling and crash/stack-dump recovery paths.

## Risks

The largest risk is ABI fragility. `EXCEPTION_HANDLE_REF` hard-codes mangled C++ symbol names, so any signature, namespace, type spelling, or ABI change can silently disconnect the emitted SEH metadata from the real handler.

The inline assembly relies on labels shared between constructor and destructor expansion. Moving, outlining, optimizing, or otherwise changing how these always-inline functions are emitted can affect the protected range encoded by labels `1` and `2`.

Architecture coverage is explicit only for `__aarch64__` and `__x86_64__`. A build for any other target would leave `EXCEPTION_HANDLE_REF` and `SEH_CODE` undefined while still defining `EXCEPTION_HANDLER_DATA`.

The header has no include guard beyond `#pragma once` and assumes all Windows SEH types are already declared by earlier includes. Include order problems will show up as compile failures.

## Test/Build Signals

Compile-time validation should cover both supported target branches, because the mangled handler reference and section directive differ between AArch64 and x86_64.

Assembler acceptance is a key signal: successful builds must accept the emitted `.seh_handler`, `.seh_handlerdata`, `.rva`, and selected code-section directive in inline assembly.

Link-time validation should prove that the hard-coded `EXCEPTION_HANDLE_REF` symbol resolves to the actual `exception::handle` implementation. Runtime validation should exercise a protected region that faults, confirming that the handler is invoked and that `cygwin_exception::dumpstack()` can consume a supplied `CONTEXT` and `EXCEPTION_RECORD` without corrupting the exception path.
