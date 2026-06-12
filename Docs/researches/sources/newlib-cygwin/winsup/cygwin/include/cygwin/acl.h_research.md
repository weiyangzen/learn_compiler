# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/acl.h

## Purpose
Declares Cygwin's POSIX-style ACL compatibility interface, including `aclent_t`, file-descriptor and pathname ACL operations, validation, sorting, mode-bit conversion, and text conversion helpers.

## Important APIs/Data Structures
Important declarations include functions `acl`, `facl`, `aclcheck`, `aclsort`, `acltomode`, `aclfrommode`, `acltopbits`, `aclfrompbits`, `acltotext`, `aclfromtext`; structs `acl`; typedefs `aclent_t`; and macros/constants `SETACL`, `GETACL`, `GETACLCNT`, `MIN_ACL_ENTRIES`, `MAX_ACL_ENTRIES`, `GRP_ERROR`, `USER_ERROR`, `CLASS_ERROR`, `OTHER_ERROR`, `DUPLICATE_ERROR`, `ENTRY_ERROR`, `MISS_ERROR`, `MEM_ERROR`, `USER_OBJ`, `USER`, `GROUP_OBJ`, `GROUP`, `CLASS_OBJ`, and 12 more. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_ACL_H` guard; then imports `_ansi.h`, `sys/types.h`, `sys/stat.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_ACL_H`, `__cplusplus`; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `_ansi.h`, `sys/types.h`, `sys/stat.h`; Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
