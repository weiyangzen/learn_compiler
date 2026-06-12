# Research: sources/newlib-cygwin/winsup/cygwin/registry.cc

## Purpose

`registry.cc` implements Cygwin's internal registry-key helper class. It opens the appropriate Cygwin registry subtree under machine or user hives, creates nested keys on demand, and reads or writes DWORD, string, and binary values through NT registry APIs.

## Important APIs/Data Structures

Key APIs are `reg_key` constructors, `reg_key::build_reg`, `reg_key::get_dword`, `reg_key::set_dword`, `reg_key::get_string`, `reg_key::get_binary`, `reg_key::set_string`, and `reg_key::~reg_key`.

Important fields are the registry `key` handle, `key_is_invalid` NTSTATUS/error state, and `_disposition` returned by `NtCreateKey`. The helper `top_key` opens either `\Registry\Machine` or a user hive under `\Registry\User\<sid>`, falling back to `.DEFAULT`.

## Control Flow

Constructors gather varargs path components and call `build_reg`. For Cygwin-relative construction, the bool constructor first opens HKLM or HKU, creates/opens the base `SOFTWARE\<CYGWIN registry name>` key, then opens additional caller-supplied subkeys.

`build_reg` resolves top-level handles, iterates wide-string path components until NULL, creates each key with `OBJ_OPENIF`, closes intermediate handles, and records the first failure in `key_is_invalid`.

Getters return defaults or zero sizes if the key is invalid or the value is missing/wrong type. Setters write `REG_DWORD` or `REG_SZ` values. The destructor closes valid handles and marks the object invalid.

## Dependencies

The file depends on `registry.h`, Cygwin user SID state from `cygheap`, NT registry APIs (`NtOpenKey`, `NtCreateKey`, `NtQueryValueKey`, `NtSetValueKey`, `NtClose`), Unicode string helpers, and temporary stack buffers via `alloca`.

## Integration Points

This helper is used by Cygwin configuration code that stores settings in the registry. It deliberately avoids HKCU and instead opens user hives directly by SID, matching the comment about Microsoft KB 199190.

## Risks

The varargs interface requires a NULL terminator and wide-string path components; misuse can walk arbitrary stack data. `get_binary` sizes its temporary query buffer as `max * sizeof(WCHAR)` rather than raw `max` bytes plus header, so callers should be conservative and tests should cover binary sizes. Failure state is stored as an NTSTATUS and silently causes getters to return defaults.

## Test/Build Signals

Tests should cover HKLM and user-hive opens, nested key creation, DWORD/string/binary read and write, missing values returning defaults, wrong registry types, `.DEFAULT` fallback, and destructor handle closure. Build coverage requires Cygwin registry name macros and NT key structures.
