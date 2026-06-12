# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/registry.cc

## Purpose

This file implements the `/proc/registry`, `/proc/registry32`, and `/proc/registry64` virtual filesystem handlers. It presents Windows registry hives, keys, and values as POSIX-like directories, regular files, and a special symlink used to avoid UAC virtualization recursion.

## Important APIs and Data Structures

- `fhandler_registry::exists`, `fstat`, `open`, `close`, `opendir`, `readdir`, `telldir`, `seekdir`, `rewinddir`, `closedir`, `fill_filebuf`, `set_name`, and `dup` implement the virtual filesystem contract.
- `registry_listing` and `registry_keys` define root entries such as `HKEY_CLASSES_ROOT`, `HKEY_CURRENT_USER`, `HKEY_LOCAL_MACHINE`, and `HKEY_PERFORMANCE_DATA`.
- `fetch_hkey` opens context-correct HKCR/HKCU handles, including impersonated-user handling.
- `encode_regname` and `decode_regname` map registry names containing path separators, `:`, `%`, special `.`/`..`, default value `@`, and value-name conflicts into safe path components.
- `__DIR_hash` tracks subkey names already emitted so same-named values can receive the `%val` suffix.
- `REG_ENUM_VALUES_MASK` and `REG_POSITION_MASK` encode whether `DIR::__d_position` is enumerating subkeys or values.

## Control Flow

`set_name` detects registry32/registry64 paths and adjusts WOW64 flags. `exists` strips the `/proc/registry*` prefix, handles the virtual root, identifies root hives, decodes the final component, tries to open it as a key, and otherwise enumerates the parent key's subkeys and values to decide whether the path is a directory, file, symlink, or absent.

Directory reads first emit root or dot entries, then lazily open the registry key and allocate the per-directory hash. They enumerate subkeys first; after `ERROR_NO_MORE_ITEMS`, they switch to values by setting `REG_ENUM_VALUES_MASK`. Names are encoded for filesystem safety, and values that collide with subkeys get `%val`.

Opening rejects writes because the virtual filesystem is read-only, handles root and hive directories specially, opens subkeys or parent keys for values, stores the decoded `value_name`, and materializes value contents through `fill_filebuf`. `fill_filebuf` queries value type and size, converts string-like values from UTF-16 to multibyte, copies binary values as bytes, has a growing-buffer path for `HKEY_PERFORMANCE_DATA`, and synthesizes the VirtualStore `Classes` symlink target when needed.

## Dependencies

The file depends on Windows registry APIs (`RegOpenKeyExW`, `RegOpenCurrentUser`, `RegOpenUserClassesRoot`, `RegEnumKeyExW`, `RegEnumValueW`, `RegQueryValueExW`, `RegQueryInfoKeyW`, `RegCloseKey`, and backup-intent `RegCreateKeyExW`), Cygwin path/virtual fhandler infrastructure, heap allocation helpers, conversion routines (`sys_wcstombs`, `sys_mbstowcs`), security helpers such as `get_reg_attribute`, and dirent internals.

## Integration Points

The handler integrates with Cygwin's `/proc` virtual filesystem and exposes registry contents to normal POSIX file and directory operations. It also integrates with Windows WOW64 registry views through `/proc/registry32` and `/proc/registry64`, with Cygwin stat ownership/mode synthesis, and with descriptor duplication where pseudo registry handles cannot use normal `DuplicateHandle`.

## Risks

Registry naming is complex: default values, path separators, percent encoding, `%val` suffixes, and case-insensitive comparisons all need to remain reversible. `HKEY_PERFORMANCE_DATA` is hazardous and receives special filtering because some names can mutate performance data files. The virtual symlink for `VirtualStore/MACHINE/SOFTWARE/Classes` prevents infinite recursion, but callers that follow symlinks blindly can still recurse. Access-denied keys require guessed metadata, and read-only behavior is hard-coded even though comments mention possible future writes.

## Test and Build Signals

Build coverage should verify registry API declarations, dirent internal fields, and Cygwin virtual fhandler interfaces. Runtime tests should cover root listing, registry32/registry64 selection, key and value existence, encoded names and `%val` collisions, default value `@`, regular value reads for string, multi-string, binary, and missing values, `HKEY_PERFORMANCE_DATA` allowed names, VirtualStore `Classes` symlink behavior, `telldir`/`seekdir`/`rewinddir`, read-only open failures, and descriptor duplication.
