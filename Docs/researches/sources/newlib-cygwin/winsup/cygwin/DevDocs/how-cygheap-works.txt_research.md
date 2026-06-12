# Research: sources/newlib-cygwin/winsup/cygwin/DevDocs/how-cygheap-works.txt

## Purpose
This developer note explains the Cygwin heap (`cygheap`), an inherited internal heap holding process-specific state that must survive fork/exec, such as file descriptors, current directory, chroot, and child argument data.

## Important APIs/Data Structures
Named elements include `cygheap_fixup_in_child`, `cygheap_setup_for_child`, `cygheap_setup_for_child_cleanup`, `child_info`, fork/exec fixup functions, the fd table, and a fixed cygheap address near the Cygwin DLL.

## Control Flow
Before `CreateProcess` during fork or exec, Cygwin prepares a shared memory region containing the cygheap. If no handle fixups are needed, it copies the heap before starting the child. If fixups are needed, it starts the child suspended, duplicates/fixes handles, then copies the final cygheap data and resumes. In the child, NT maps the shared data into the cygheap address; older 9x behavior copies from a temporary mapping into the fixed heap address.

## Dependencies
The design depends on Windows process creation, shared memory handles, address-space layout, Cygwin fork/exec code, and Cygwin's allocator derived from DJ Delorie/BSD-style malloc work.

## Integration Points
`cygheap` is central to exec/fork inheritance, fhandler storage, argv passing, fd table correctness, and child initialization through `child_info`.

## Risks
The document explicitly notes the setup path is not thread-safe if the cygheap grows during child setup. Fixed-address allocation can fail if DLLs occupy the reserved region. Data containing self-pointers must be restored at the same virtual address in parent and child.

## Test/Build Signals
Runtime signals include fork/exec with inherited descriptors, socket handle fixups, non-Cygwin child execution without parent hangs, and failures such as inability to reserve cygheap space.
