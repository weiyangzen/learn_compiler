# Research: sources/newlib-cygwin/winsup/utils/regtool.cc

## Purpose

`regtool.cc` implements a Cygwin command-line editor for the Windows registry. It supports listing, checking, creating, removing, getting, setting, deleting values, and loading/saving/restoring registry hives.

## Important APIs and Data Structures

- Global option state includes `value_type`, `key_sep`, `listwhat`, `postfix`, `verbose`, `quiet`, `hex`, `wow64`, and `restore_flags`.
- `wkprefixes` maps textual prefixes such as `HKLM`, `machine`, and `users` to root `HKEY` handles.
- `commands[]` maps action names to `cmd_*` functions.
- `translate()` converts slash-separated and escaped paths into registry backslash form.
- `find_key()` parses optional remote hosts, `/proc/registry{,32,64}` prefixes, root key prefixes, subkey names, and optional value names.

## Control Flow

`main()` parses type, listing, verbosity, WOW64, restore, and separator options, then dispatches the action. Most actions call `find_key()` with the required access rights. `cmd_list()` enumerates subkeys and values. `cmd_set()` infers or uses a requested registry type and writes converted data. `cmd_get()` queries data and prints it according to type and output flags. Hive actions convert POSIX file paths to Win32 wide paths before `RegLoadKeyW`, `RegSaveKeyW`, or `RegRestoreKeyW`.

## Dependencies

The file depends on Win32 registry APIs, Cygwin path conversion, locale-aware multibyte/wide conversion, optional remote registry access, and Cygwin version metadata.

## Integration Points

It integrates Cygwin shell path conventions with native registry APIs. `/proc/registry` path support helps shell completion and scripting align with Cygwin's registry filesystem view.

## Risks

Registry edits are persistent and may need elevated rights. `find_key()` mutates `argv[0]` while parsing, making path parsing sensitive to option order and separators. Some verbose paths print duplicated value prefixes, and there is a duplicated `case 'p'`, both suggesting maintenance hazards. Binary and string conversion code assumes registry data is well-formed for its type.

## Test and Build Signals

Build signals include Windows registry headers and Cygwin conversion APIs. Runtime signals include correct exit status under `--quiet`, round-trip `set/get` for each supported type, WOW32/WOW64 view selection, remote-key failures being reported, and safe handling of hive save/restore permission errors.
