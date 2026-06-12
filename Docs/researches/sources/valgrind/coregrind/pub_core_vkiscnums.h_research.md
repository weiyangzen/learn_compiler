# Research: sources/valgrind/coregrind/pub_core_vkiscnums.h

## Purpose
This header is the core-facing syscall-number include. It gathers assembly-safe syscall-number definitions and tool-visible syscall-number helpers behind a single public core header.

## Important APIs/Data Structures
- Includes `pub_core_vkiscnums_asm.h`, which is safe for assembly consumers.
- Includes `pub_tool_vkiscnums.h`, which provides tool-visible syscall number constants and related operations.
- The file itself does not define functions; it is an include gateway and layering boundary.

## Control Flow
Core C modules include this header when they need syscall numbers or syscall-name helpers. Assembly consumers use the `_asm` variant where only macro constants are safe.

## Dependencies
The file depends on `pub_core_vkiscnums_asm.h` and `pub_tool_vkiscnums.h`. Platform-specific syscall-number definitions are selected indirectly through Valgrind's VKI/tool include machinery.

## Integration Points
Syscall wrappers, trampoline assembly, and platform code use this header to refer to `__NR_*`-style constants and related syscall metadata. It also helps tools use the same syscall-number view as the core.

## Risks
On Linux, the syscall-number path must remain compatible with assembly inclusion constraints. Darwin uses encoded syscall constants shared between 32-bit and 64-bit configurations. Including lower-level VKI files directly would bypass the intended abstraction and risk inconsistent platform selection.

## Test/Build Signals
Architecture/OS builds validate that the proper syscall-number set is available. Runtime signals include syscall dispatch correctness, syscall wrapper tests, and assembly builds such as trampoline code that rely on the `_asm` include being clean.
