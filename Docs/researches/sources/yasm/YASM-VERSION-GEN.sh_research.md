# Research: sources/yasm/YASM-VERSION-GEN.sh

## Purpose
This shell script generates Yasm version metadata files from a release `version` file, Git tags, or a default version.

## Important APIs/Data Structures
Important variables are `YVF`, `DEF_VER`, `VN`, `VC`, and `LF`. Outputs are `YASM-VERSION-FILE` and `YASM-VERSION.h` with `PACKAGE_STRING` and `PACKAGE_VERSION` macros.

## Control Flow
It prefers a checked-in `version` file, otherwise runs `git describe --match 'v[0-9]*' --abbrev=4 HEAD`, appends `-dirty` when the worktree differs from HEAD, falls back to `v1.3.0`, strips leading `v`, and rewrites output files only when the version changed.

## Dependencies
Depends on POSIX shell, `git`, `sed`, `expr`, and repository tag naming conventions.

## Integration Points
Called by Autotools and flat make build paths to provide package version strings for headers and distribution files.

## Risks
Dirty detection can be affected by generated files. Non-Git release tarballs must include `version` for reproducible versions. Tag format must remain `v[0-9]*`.

## Test/Build Signals
Build signals are updated `YASM-VERSION-FILE`, generated `YASM-VERSION.h`, and stderr printing of the new version when it changes.
