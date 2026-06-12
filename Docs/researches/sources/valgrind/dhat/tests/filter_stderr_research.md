# Research: sources/valgrind/dhat/tests/filter_stderr

## Purpose

`filter_stderr` removes volatile or uninteresting DHAT stderr lines before regression comparison. It strips generic Valgrind noise through the shared filter, DHAT banner/copyright text, profile-viewer hint lines containing installation and output paths, and blank lines.

## Important APIs/data structures

The script uses shell, `dirname`, a sibling/top-level `filter_stderr_basic` script, and a sequence of `sed` filters. It stores its directory in `dir` so it can locate `../../tests/filter_stderr_basic`.

## Control flow

The script invokes the shared basic stderr filter with all original arguments. It then pipes through sed commands that delete the DHAT banner block, delete the fixed viewer-hint lines and path-looking lines, delete the bottom-text hint, and remove blank lines. The final filtered stream is stdout.

## Dependencies

It depends on `sources/valgrind/tests/filter_stderr_basic` relative to the DHAT test directory and on `sed`. It also depends on the current wording of DHAT's `dh_fini()` summary/hint text.

## Integration points

This is the common filter for DHAT `.vgtest` files and is reused by `filter_copy` and `filter_user_histo`. `Makefile.am` distributes it as a non-installed test script.

## Risks

The deletion of any line beginning with two spaces and `/` is described as feeble in the script; it can remove path-like output beyond the intended profile path if DHAT starts printing additional absolute paths. Any wording changes in `dh_main.c` hint text require updating this filter.

## Test/build signals

Regression stderr comparisons should be stable across install directories and PIDs. A filter failure usually appears as expected-output diffs containing DHAT banner lines, `file:///.../dh_view.html`, or `dhat.out.<pid>` paths.
