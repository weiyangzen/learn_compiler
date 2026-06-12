# Research: sources/newlib-cygwin/winsup/cygwin/aarch64/fastcwd.cc

## Purpose
`aarch64/fastcwd.cc` finds the private `ntdll.dll` global pointer used for fast current-directory access on ARM64/ARM64EC-related Windows environments. It lets Cygwin locate an unexported NTDLL variable by scanning nearby AArch64 instructions.

## Important APIs/Data Structures
Important routines are `GetArm64ProcAddress`, `extract_bl_target`, `extract_adrp_address`, and `find_fast_cwd_pointer_aarch64`. The file defines instruction IDs/masks for `add`, `adrp`, `b`, `bl`, `cbz/cbnz`, `ldr`, and `ret/br`. The returned type is `fcwd_access_t **`.

## Control Flow
`GetArm64ProcAddress` returns a native ARM64 function address directly on AArch64; on x86_64 it detects ARM64EC fast-forward thunks and resolves the branch target. `find_fast_cwd_pointer_aarch64` gets `RtlGetCurrentDirectory_U` and `RtlEnterCriticalSection`, scans the former for a call to the current-directory helper, scans that helper for an `ldr` of the current-directory reference, verifies a following null-check branch, works backward to verify the fast PEB lock passed to `RtlEnterCriticalSection`, then works backward to compute the referenced global address from `adrp` plus offset.

## Dependencies
The file depends on `winsup.h`, Windows module/procedure lookup, NTDLL internals, ARM A64 instruction encodings, `NtCurrentTeb()->Peb->FastPebLock`, and architecture conditionals for AArch64/x86_64.

## Integration Points
`Makefile.am` includes this source for AArch64 and also in x86_64 target files because the thunk-aware code can inspect ARM64EC targets. It supports Cygwin's fast current-directory implementation.

## Risks
The scanner relies on undocumented NTDLL instruction patterns and short scan windows. Windows updates can change function layout or thunk bytes. Incorrect instruction decoding could return a bogus pointer to internal process state.

## Test/Build Signals
Signals include successful builds on supported architectures, non-null pointer discovery on expected Windows ARM64/ARM64EC systems, and safe `NULL` returns when symbols or patterns do not match.
