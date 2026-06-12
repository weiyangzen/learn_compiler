# Research: sources/newlib-cygwin/winsup/utils/cygpath.cc

## Purpose

`cygpath.cc` implements the Cygwin `cygpath` utility. It converts paths between POSIX, Windows, DOS short-name, mixed-slash, and root-local forms, reports text/binary mode for files, reads conversions from a file, and prints selected Windows system folder paths.

## Important APIs and Data Structures

Command-line state is held in global flags such as `unix_flag`, `windows_flag`, `path_flag`, `shortname_flag`, `longname_flag`, `rootlocal_flag`, `mixed_flag`, `cygdrive_flag`, and `codepage`. `long_options[]` and `options[]` define the public interface.

Path conversion relies on `cygwin_conv_path`, `cygwin_conv_path_list`, `cygwin_internal(CW_GET_BINMODE)`, and the local `wide_path` helper. Windows and NT APIs handle special cases: `GetShortPathNameW`, `GetLongPathNameW`, `GetSystemDirectoryW`, `GetSystemWindowsDirectoryW`, `GetProfilesDirectoryW`, shell `CSIDL_*` lookup through `SHGetSpecialFolderLocation`, and NT object-manager calls such as `NtOpenDirectoryObject`, `NtQueryDirectoryObject`, and `NtQuerySymbolicLinkObject`.

## Control Flow

`main` sets `LC_CTYPE`, parses options with `do_options`, and either processes command-line operands directly through `action` or reads one path per line from `--file`. When `--option` is used with `--file`, each line may carry a leading option token that is re-parsed in file mode.

`do_options` resets conversion state, processes output format and system-folder options, applies defaults, and validates incompatible combinations such as multiple output modes or mixing `--root-local` with mixed slashes. `action` dispatches either to `do_sysfolders`, `report_mode`, or `do_pathconv`.

`do_pathconv` chooses the conversion direction, calls Cygwin conversion APIs for a single path or path list, then post-processes Windows output through device-name resolution, short-name expansion, long-name correction, root-local prefixing, and slash conversion. `get_device_name` translates NT device paths like `\Device\...` to DOS device names by scanning local and global DOS device directories.

## Dependencies

The file depends on Cygwin path conversion APIs, Win32 shell/userenv APIs, NT native declarations from `ntdll.h`, locale-aware multibyte conversion, and `wide_path.h`. It assumes Cygwin's Windows path conversion flags such as `CCP_POSIX_TO_WIN_W`, `CCP_WIN_W_TO_POSIX`, `CCP_ABSOLUTE`, `CCP_RELATIVE`, and `CCP_PROC_CYGDRIVE`.

## Integration Points

`cygpath` is a public compatibility utility used by shell scripts and build systems, so option parsing and output formatting are integration contracts. Its system-folder modes bridge Cygwin POSIX paths and Windows special folders. The `--close` mode closes a passed Windows handle for captured-process workflows.

## Risks

The code uses fixed-size buffers for several Windows APIs, including `MAX_PATH`, `PATH_MAX`, and 32768-wide-character buffers. Device-name translation relies on NT object-manager behavior and can fall back to `\\.\GLOBALROOT` paths. The file-input option parser supports only a small `av[4]` argument vector per line, so richer per-line option sets are intentionally constrained. Codepage conversion can change byte output and must be tested under non-UTF-8 locales.

## Test and Build Signals

Build signals include successful compilation with Cygwin's `wide_path.h`, `ntdll.h`, shell headers, and userenv/shell libraries. Behavioral tests should cover Unix-to-Windows and Windows-to-Unix conversion, path-list conversion, `--proc-cygdrive`, `--short-name`, `--long-name`, `--root-local`, `--mixed`, `--codepage`, `--file`, `--option`, `--mode`, and all system-folder selectors.
