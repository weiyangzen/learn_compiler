# Research: sources/uclibc-ng/ldso/ldso/xtensa/dl-startup.h

## Purpose
Defines Xtensa dynamic-loader startup code, including non-FDPIC and FDPIC entry paths, argument handling, optional early GOT page permission changes, and transfer to the user entry point.

## Important APIs/Data Structures
Defines `_start`, `GET_ARGV`, `NO_FUNCS_BEFORE_BOOTSTRAP`, `optional PERFORM_BOOTSTRAP_GOT`, `FDPIC-specific DL_START`, `and START. It uses Xtensa registers`, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `xtensa_got_location`, `DT_XTENSA(GOT_LOC_OFF)`, `DT_XTENSA(GOT_LOC_SZ)`, and FDPIC load-map/function-descriptor values.

## Control Flow
Non-FDPIC startup computes the load offset, calls `_dl_start` with the stack argument block, optionally shifts argc/argv/envp/auxv when `_dl_skip_args` is nonzero, loads `_dl_fini`, and jumps to the user entry. FDPIC startup performs self relocation, preserves boot FDPIC pointers, calls `_dl_start`, then builds the function descriptor used to enter the executable.

## Dependencies
Depends on Xtensa ABI mode macros, FDPIC macros, `_dl_mprotect`, `dynamic info entries for GOT locations`, `_dl_start`, `_dl_fini`, `and _dl_loaded_modules`.

## Integration Points
Included by common startup code for Xtensa. It connects to `xtensa/dl-sysdep.h` for GOT metadata and load-address abstractions and to `xtensa/elfinterp.c` after relocation is possible.

## Risks
This file runs before normal function calls are safe, as noted by `NO_FUNCS_BEFORE_BOOTSTRAP`. Stack shifting across argv/envp/auxv and FDPIC function descriptor setup are high-risk. GOT page permission changes must cover all required GOT ranges without leaving writable executable pages longer than needed.

## Test/Build Signals
Build non-FDPIC and FDPIC configurations plus call0/windowed ABI variants. Runtime smoke tests should execute normal programs, direct-loader invocation with skipped arguments, and FDPIC binaries where supported.
