# Research: sources/valgrind/coregrind/pub_core_ume.h

## Purpose
This header declares Valgrind's user-mode exec support: checking an executable, loading it, mapping interpreters/scripts, and returning the initial execution image metadata needed to start client execution.

## Important APIs/Data Structures
- `ExeInfo` is the load-result structure. Inputs include original `argv` and executable address bounds; outputs include entry/init IP, brk base, optional TOC, and script interpreter name/args.
- Non-Darwin fields include mapped program-header address/count, stack protection, and interpreter relocation offset.
- Darwin fields include stack range, Mach header text address, dynamic/static marker, and executable path.
- Solaris fields include initial thread pointer, real `PT_PHDR` presence, and runtime-linker execution marker.
- Linux carries architecture-specific ELF loading state through `struct vki_arch_elf_state *arch_elf_state`.
- `VG_(pre_exec_check)(const HChar* exe_name, Int* out_fd, Bool allow_setuid)` validates executability and optionally returns an open fd.
- `VG_(do_exec)(const HChar* exe, ExeInfo* info)` performs the load up to but not including running the executable.

## Control Flow
The launcher or exec path fills `ExeInfo` with input arguments and address constraints, calls `VG_(pre_exec_check)` to validate the target, and then calls `VG_(do_exec)` to locate the executable, handle script interpreters, read binary headers, map segments, and populate initial register/stack-relevant metadata. Execution startup consumes `entry`, `init_ip`, stack data, and loader metadata.

## Dependencies
The header includes `pub_core_basics.h`; platform-specific fields rely on VKI types and OS macros from the broader core build. Implementations are in the `m_ume` subsystem with ELF, Mach-O, and script loaders.

## Integration Points
This interface feeds client initial image setup, address-space mapping, brk initialization, interpreter setup, and platform-specific startup state. It is used by process launch and execve emulation paths, not by individual tools directly.

## Risks
Executable validation must match kernel behavior closely, especially permissions, scripts, setuid policy, and interpreter handling. `ExeInfo` contains many platform-conditioned fields, so incomplete initialization can cause startup failures on less common OS/architecture combinations. Address bounds are `INOUT`, so callers must respect loader adjustments.

## Test/Build Signals
Build signals come from Linux, Darwin, and Solaris loader paths. Runtime signals include starting static and dynamic executables, `#!` scripts, setuid-denial behavior, brk/stack setup, interpreter relocation correctness, and platform-specific loader tests.
