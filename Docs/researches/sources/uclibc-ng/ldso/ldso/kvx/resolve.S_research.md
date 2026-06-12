# Research: sources/uclibc-ng/ldso/ldso/kvx/resolve.S

## Purpose
Provides the KVX assembly entry point `_dl_linux_resolve` used by lazy PLT binding. The file is the architecture veneer between PLT-generated control flow and the C resolver in `elfinterp.c`.

## Important APIs and Data Structures
The exported symbol is `_dl_linux_resolve`. It follows the KVX calling convention and passes the loader module pointer plus relocation entry information to `_dl_linux_resolver`.

## Control Flow
Execution reaches `_dl_linux_resolve` from an unresolved PLT slot. The veneer arranges the arguments expected by `_dl_linux_resolver`, transfers control to the C resolver, and returns so the original call can continue at the resolved target.

## Dependencies
Depends on the KVX ABI register convention, the GOT/PLT layout initialized by architecture loader macros, and the C symbol `_dl_linux_resolver`.

## Integration Points
Integrated with `INIT_GOT` and PLT entries that store resolver metadata in GOT slots. It is the only assembly handoff used by KVX lazy binding in this file set.

## Risks
Any mismatch in register use, stack preservation, or relocation index scaling will corrupt lazy binding. Because this path runs before the target function executes, failures usually appear as early process crashes.

## Test and Build Signals
Assembler acceptance for the KVX target is the build signal. Runtime validation needs a dynamically linked KVX program that calls an external function through an initially unresolved PLT entry.
