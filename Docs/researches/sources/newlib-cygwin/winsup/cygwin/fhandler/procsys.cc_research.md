# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/procsys.cc

## Purpose

This file implements `/proc/sys` as a view into the native NT object namespace. It maps POSIX-looking paths under `/proc/sys` to NT object paths, classifies NT directories, symbolic links, devices, pipes, files, and filesystem-backed objects, and delegates raw reads/writes to the base fhandler for openable non-directory objects.

This is not Linux `/proc/sys` sysctl emulation; it is a Cygwin-specific bridge into Windows native object manager paths.

## Important APIs and Data Structures

- `procsys` and `procsys_len` define the `/proc/sys` prefix.
- `mk_unicode_path(p)` converts the current POSIX path suffix to an NT-style `UNICODE_STRING`, changing `/` to `\` and using `\` for the root.
- `fhandler_procsys::exists(struct stat *buf)` classifies the target and optionally fills owner/group/mode from object attributes.
- `fhandler_procsys::fill_filebuf()` reads a native symbolic link target and returns it as a `/proc/sys` path string, or `<access denied>` on failure.
- Directory methods `opendir`, `readdir`, `telldir`, `seekdir`, and `closedir` enumerate NT object directories using a buffered `NtQueryDirectoryObject` result stored in `DIR->__handle`.
- `read` and `write` call `fhandler_base::raw_read` and `raw_write` for openable non-directory objects.

## Control Flow

`exists` first treats exact `/proc/sys` as the root directory. For other paths, it converts to an NT object path and probes in stages. It opens the parent directory to determine whether the object is inside the internal namespace, then checks for a symbolic link, then an object directory, then a file/device via `NtOpenFile`.

When `NtOpenFile` reports missing path/name, no media, sharing violation, or filesystem access hints, the function can return filesystem-like virtual types so callers can retry through normal file handling. For access denied on non-internal objects, it attempts `NtQueryAttributesFile` and, if needed, a parent search to distinguish real filesystem objects from native objects. For successfully opened handles, it queries volume/device information to classify named pipes, disks, block devices, filesystem files, or directories.

`open` rejects exclusive creation, opens directories as no-handle virtual directories, reports `ENOENT` for missing targets, and otherwise delegates to `fhandler_base::open`. `close` closes the NT handle when one exists and then closes virtual state.

Directory enumeration opens the NT directory object, queries entries into a dynamically grown buffer up to a bounded size, then exposes each object name and approximate `d_type` through `readdir`.

## Dependencies

- NT object manager APIs: `NtOpenDirectoryObject`, `NtQueryDirectoryObject`, `NtOpenSymbolicLinkObject`, `NtQuerySymbolicLinkObject`, `NtOpenFile`, `NtQueryAttributesFile`, `NtQueryVolumeInformationFile`, and `NtQueryInformationFile`.
- NT string/object helpers: `UNICODE_STRING`, `OBJECT_ATTRIBUTES`, `RtlInitUnicodeString`, `RtlSplitUnicodePath`, and `RtlEqualUnicodeString`.
- Cygwin base and virtual fhandler infrastructure: `fhandler_virtual`, `fhandler_base`, `virtual_ftype_t`, `get_object_attribute`, `hash_path_name`, and path/device metadata.
- Windows file/device metadata structures: `FILE_BASIC_INFORMATION`, `FILE_FS_DEVICE_INFORMATION`, and device type constants.

## Integration Points

- `/proc` root routing in `proc.cc` delegates `/proc/sys` to `FH_PROCSYS`.
- Native symbolic links are exposed as virtual symlinks whose content is transformed back into `/proc/sys/...` form.
- Real filesystem objects reachable through NT namespace paths can be classified as `virt_fsfile` or `virt_fsdir`, allowing higher layers to retry with regular filesystem behavior.
- `fstat` maps virtual types to POSIX mode bits, using default uid/gid guesses and optional NT security attributes when available.

## Risks

- The comments explicitly warn that some NT information calls can crash machines when invoked against badly written drivers. The code avoids deeper queries unless the device type is considered safe.
- Object classification is heuristic and path-dependent; errors such as sharing violations, access denied, or missing media are used as signals for fallback behavior.
- `DIR->__handle` stores a memory buffer, not a real handle, after `opendir`; lifecycle assumptions must remain consistent with `closedir`.
- Symbolic link targets that cannot be read return `<access denied>` but `fill_filebuf` returns false, so callers must handle readable content and open failure semantics carefully.
- Converting path characters assumes the NT device namespace is ASCII only.

## Test and Build Signals

- Build coverage should include NT object namespace declarations and fhandler virtual directory support.
- Directory tests should open `/proc/sys`, enumerate entries, and exercise `telldir`/`seekdir`.
- Symlink tests should read known native symbolic links and verify `/proc/sys` path conversion.
- Stat tests should cover root directory, object directory, symbolic link, character/block device classification, and missing objects.
- Open tests should verify directory write rejection, exclusive create rejection, missing path `ENOENT`, and base-handler delegation for openable objects.
- Stability tests should avoid unsafe device probing and focus on known benign NT namespace objects.
