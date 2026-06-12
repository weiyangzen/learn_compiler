# Research: sources/make/src/vms_progname.c

## Purpose

`vms_progname.c` normalizes `program_name` on OpenVMS so GNU-style diagnostics and recursive invocations use a command-like program name instead of the absolute image path provided by DCL.

## Important APIs and Data Structures

- `const char *program_name` is the exported program-name string.
- `set_program_name(argv0)` validates and rewrites `program_name` when `argv0` appears to be DCL-supplied.
- `need_vms_symbol()` reports whether a VMS symbol/foreign command may be needed.
- `struct item_list_3` and `struct filescan_itmlst_2` describe OpenVMS system-service item lists.
- Static `vms_new_nam[256]` stores rewritten names.

## Control Flow

`set_program_name()` first rejects null `argv0`. If `argv0` begins with `/`, it treats the first path component as a potential device or `DISK$volume`, queries `SYS$GETDVIW()`, and if it matches, strips directories, facility prefixes before `$`, numeric version suffixes, `.exe`, and stray trailing dots. If the name is VMS syntax instead, it uses `SYS$FILESCAN()` to detect a device and extract the file name/type, again stripping facility prefixes and `.exe` where appropriate. Non-DCL-looking names pass through unchanged.

## Dependencies

The file depends on VMS descriptors and system services from `<descrip.h>`, `<dvidef.h>`, `<efndef.h>`, `<fscndef.h>`, and `<stsdef.h>`. It optionally includes `progname.h` when `USE_PROGNAME_H` is set.

## Integration Points

The module plugs into GNU Make startup. Its `need_vms_symbol()` result can drive creation of VMS command symbols for child processes, while `program_name` is used by diagnostics and GNU-style program-name consumers.

## Risks

Heuristics distinguish DCL-provided absolute paths from exec-provided Unix paths; false positives can rewrite legitimate `argv[0]`. Buffer size is fixed at 256 for the rewritten name. Different CRTL pathname feature settings, ODS2/ODS5 naming, facility prefixes, and version suffixes all affect correctness.

## Test and Build Signals

Signals include VMS startup tests for DCL `RUN`, foreign command, POSIX path, VMS path, facility-prefixed images, `.EXE;version`, null extensions, and exec-passed relative names. Build signals include successful compilation with and without `USE_PROGNAME_H`.
