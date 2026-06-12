# Research: sources/ninja/src/version.cc

## Purpose
This file defines Ninja's current version string and implements parsing/checking for `ninja_required_version` compatibility.

## Important APIs/data structures
It exports `const char* kNinjaVersion = "1.14.0.git";`, `ParseVersion`, and `CheckNinjaVersion`. Versions are parsed into integer major and minor components; patch and suffix data are ignored.

## Control flow
`ParseVersion` finds the first dot for the major component and the next dot for the minor component, using `atoi` on substrings. `CheckNinjaVersion` parses both the binary version and required version. If the binary major is greater than the file major, it warns about possible incompatibility. If the file requires a newer major or a newer minor within the same major, it calls `Fatal`.

## Dependencies
The file depends on `version.h`, `stdlib.h`, and `util.h` for `Warning` and `Fatal`.

## Integration points
Manifest parsing or loading code calls `CheckNinjaVersion` when it sees `ninja_required_version`. The version string is also used by CLI/version reporting elsewhere in Ninja.

## Risks
Parsing is intentionally simple: malformed prefixes become `0` via `atoi`, and patch/suffix components do not affect compatibility checks. The warning on newer binaries versus older build files is conservative and may surprise users with trunk or git versions.

## Test/build signals
No listed test directly targets this file. Useful signals would include parse cases for `1`, `1.2`, `1.2.3`, git suffixes, older required versions, and fatal newer requirements.
