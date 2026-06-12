# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/fs.h

## Purpose
Defines filesystem and block-device ioctl constants plus Cygwin's file-attribute flag namespace for DOS, NTFS, sparse, compressed, encrypted, pinned, and case-sensitive-directory state.

## Important APIs/Data Structures
Important declarations include functions none declared; structs none declared; typedefs none declared; and macros/constants `BLKRRPART`, `BLKGETSIZE`, `BLKSSZGET`, `BLKIOMIN`, `BLKIOOPT`, `BLKALIGNOFF`, `BLKPBSZGET`, `BLKGETSIZE64`, `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `FS_READONLY_FL`, `FS_HIDDEN_FL`, `FS_SYSTEM_FL`, `FS_ARCHIVE_FL`, `FS_TEMP_FL`, `FS_SPARSE_FL`, `FS_REPARSE_FL`, `FS_COMPR_FL`, and 10 more. The header role is Cygwin-private public ABI include, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_FS_H_` guard; then imports `asm/socket.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_FS_H_`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `asm/socket.h`; Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates with filesystem, device, and descriptor-facing libc entry points where user code needs stable constants or structure layouts for syscalls and ioctls.

## Risks
macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; ioctl and flag values are externally visible kernel/runtime contracts.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; preprocessor tests should confirm important constants remain available with expected values.
