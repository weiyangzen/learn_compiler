# Research: sources/valgrind/auxprogs/make_or_upd_vgversion_h

## Purpose
`make_or_upd_vgversion_h` generates or refreshes `include/vgversion.h`, defining `VGGIT` for Valgrind version reporting through `-v --version`.

## Important APIs/Data Structures
- `extract_git_version()` computes a shortened commit/date string with an optional dirty marker.
- `srcdir="${1:-.}"` optionally selects the source directory.
- `include/vgversion_dist.h` is copied when present, supporting distribution builds.
- `include/vgversion.h.tmp` is the temporary candidate output.

## Control Flow
The script checks for a distribution version header and copies it if available. Otherwise it generates a header containing a hash/date value with an optional trailing `X`, where `X` indicates tracked modifications. If `include/vgversion.h` already exists, it replaces it only when the candidate is different and not `unknown`; otherwise it installs the generated file.

## Dependencies
It depends on POSIX shell, `git`, `sed`, `cmp`, `cp`, `mv`, and a writable `include/` directory in the build tree. It relies on git commands working from the source tree or a worktree.

## Integration Points
The top-level Valgrind build invokes this helper to create `include/vgversion.h`. Core and tools consume `VGGIT` when reporting version information.

## Risks
- If git metadata is unavailable, existing real version headers are intentionally preserved, which can hide source changes in non-git builds.
- Dirty detection ignores untracked files via `git status -s -uno`.
- The function changes directories and restores `$PWD`; unexpected failures before restore could affect caller context in sourced use, though normal script execution isolates it.

## Test/Build Signals
Signals are a generated `include/vgversion.h`, a stable file timestamp when content is unchanged, and expected `VGGIT` values in `valgrind --version -v` output. Distribution builds should use `include/vgversion_dist.h` exactly.
