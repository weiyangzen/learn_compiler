# Research: sources/valgrind/include/vki/vki-xen-tmem.h

## Purpose
This header models Xen transcendent-memory (`tmem`) operation arguments for Valgrind. It defines command numbers for pool and page operations plus privileged save/restore/control suboperations.

## Important APIs/Data Structures
The file defines `vki_xen_tmem_cli_va_t` as a guest character handle, `VKI_XEN_TMEM_spec_version`, commands such as `VKI_XEN_TMEM_control`, `new_pool`, `put_page`, `get_page`, `flush_page`, `read`, `write`, `xchg`, and privileged commands. `vki_xen_tmem_ctrl` carries control suboperation data, client ID, arguments, object ID words, and a guest buffer. `vki_xen_tmem_op` wraps command, pool ID, and the control union.

## Control Flow
There is no code flow in this header. The Xen tmem hypercall dispatches by `cmd`, and control operations dispatch again by `subop`.

## Dependencies
It depends on Xen guest-handle macros and integer types from `vki-xen.h`.

## Integration Points
Valgrind's Xen wrapper layer uses these definitions to classify tmem operation buffers and client virtual addresses. Save/restore control suboperations are most likely to use the buffer field.

## Risks
The modeled union contains only the control payload even though many tmem commands exist. Wrapper logic must not use `ctrl` for non-control commands without checking command semantics. Buffer size is not explicit in the immediate structure for every subop, which can complicate memory marking.

## Test/Build Signals
Xen-enabled builds catch type issues. Runtime signals require tmem control/save/restore operations under Valgrind; many environments may not exercise this interface.
