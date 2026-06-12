# Research: sources/newlib-cygwin/libgloss/libnosys/warning.h

## Purpose
Defines constants, macros, declarations, or data-layout contracts for the libnosys libgloss support code. Generic no-system-call fallback library for bare-metal newlib links where the board does not provide real host services.

## Important APIs/Data Structures
Key macros/constants: `__WARNING_H__`, `__make_section_unallocated`, `link_warning`, `stub_warning`.

## Control Flow
Control flow follows the local target-support role: setup functions initialize state or metadata, service functions translate newlib calls into target monitor operations, and helper routines return simple status values to the caller.

## Dependencies
Depends on `config.h`, `_syslist.h`, errno constants, and `warning.h` to expose link-time warnings for unimplemented stubs.

## Integration Points
Built by `libnosys/Makefile.inc` into `libnosys.a` plus `nosys.specs`, commonly linked as the fallback syscall provider. Consumers include sibling C/assembly files that need shared constants to match the monitor ABI.

## Risks
These stubs intentionally fail; accidentally treating them as real OS support can mask missing board ports until runtime.

## Test/Build Signals
The libnosys build should produce `libnosys.a`; link-time warnings and ENOSYS returns are expected behavior for most stubs.
