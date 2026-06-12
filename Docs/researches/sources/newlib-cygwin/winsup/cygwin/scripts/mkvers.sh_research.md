# Research: sources/newlib-cygwin/winsup/cygwin/scripts/mkvers.sh

## Purpose
This shell script generates Cygwin DLL version metadata and a Windows resource object. It writes `version.cc` from `cygwin/version.h` definitions, embeds build date/tag strings, computes the Windows product version, and invokes `windres` to produce `winver.o`.

## Important APIs/Data Structures
- Positional arguments: version include file, resource file, `windres`, then compiler/resource flags.
- Honors `SOURCE_DATE_EPOCH` for reproducible build dates.
- `parse_preproc_flags` translates `$CC` flags into `windres` preprocessor arguments.
- Temporary `/tmp/mkvers.$$` captures emitted version strings for later parsing.

## Control Flow
The script opens `version.cc` on fd 9, parses include flags, derives UTC build date, emits C++ constants and `cygwin_version_info`, scans `CYGWIN_INFO_*` and `CYGWIN_VERSION_*` defines from the include file, and writes searchable `%%% Cygwin ...` strings. It parses DLL major/minor from the temp output, converts the major value into a dotted version, optionally appends a CVS sticky tag, and invokes `windres` with build date/time/year/version defines.

## Dependencies
It depends on `/bin/sh`, `date`, `sed`, `expr`, `dirname`, `basename`, `tee`, `$CC`, `windres`, `config.h`, `cygwin_version.h`, and optionally CVS metadata in `CVS/Tag`.

## Integration Points
`version.cc` is compiled into the Cygwin DLL. `winver.o` provides Windows resource/version information. The generated shared ID string participates in DLL/shared-data compatibility checks.

## Risks
The script writes `version.cc` in the current directory unconditionally. Version parsing is sed-based and can fail if header define formatting changes. There appears to be a reference to `build_date` in the info string pipeline while the computed variable is `builddate`, which may be intentional legacy shell behavior or a latent metadata bug.

## Test/Build Signals
Signals include generated `version.cc` compiling, `windres` producing `winver.o`, reproducible output under fixed `SOURCE_DATE_EPOCH`, correct dotted version derivation, and expected searchable strings in the final DLL.
