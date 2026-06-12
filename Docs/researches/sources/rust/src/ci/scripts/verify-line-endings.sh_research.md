# Research: sources/rust/src/ci/scripts/verify-line-endings.sh

## Purpose
This script verifies that key lockfiles do not have DOS CRLF line endings after checkout.

## Important APIs/Data Structures
It checks `Cargo.lock` and `src/tools/cargo/Cargo.lock` using `grep -Ul $(printf '\r$')`.

## Control Flow
The script prints Git config with origins, searches the two lockfiles for CRLF endings, and fails with the affected file list if any are found.

## Dependencies
It depends on Git, grep behavior including `-U` on Windows, and the lockfiles being present.

## Integration Points
It validates that `disable-git-crlf-conversion.sh` and checkout settings worked for both the main repository and submodules.

## Risks
It only checks two files, so it is a sentinel rather than a full tree line-ending audit. Platform grep behavior is why `-U` is required.

## Test/Build Signals
Signals are printed Git config and either no output for `endings` or a clear error listing files with DOS line endings.
