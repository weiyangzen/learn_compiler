# Research: sources/uclibc-ng/extra/scripts/install_headers.sh

## Purpose
This script installs sanitized uClibc public headers from a source include directory into a destination include directory.

## Important APIs/Data Structures
Inputs are `$1 source dir`, `$2 destination dir`, `and top_builddir. It requires extra/scripts/unifdef and include/generated/unifdef_config.h. It filters each header through unifdef with private macros such as _LIBC undefined`, `then removes hidden prototype lines with sed`.

## Control Flow
The script validates directories, creates the destination, checks `unifdef`, enumerates non-hidden source paths excluding `config`, creates destination directories, skips `libc-*.h`, writes sanitized files, and finally fixes permissions/ownership.

## Dependencies
It depends on shell, `find`, `sed`, `mkdir`, `chmod`, `chown`, `id`, `and the built unifdef` executable.

## Integration Points
This is the install step that turns internal uClibc headers into the exported development header set.

## Risks
The script intentionally does not abort if `unifdef` fails for a file, which can leave partially filtered headers. Ownership changes may fail silently on restricted systems. Filtering rules must stay aligned with internal visibility macros.

## Test/Build Signals
A successful install produces headers in the destination with mode 644/755 style permissions and without private hidden prototype declarations.
