# Research: sources/rust/src/ci/scripts/disable-git-crlf-conversion.sh

## Purpose
This script disables Git automatic CRLF conversion in CI, especially on Windows runners.

## Important APIs/Data Structures
It sets global Git config `core.autocrlf false`.

## Control Flow
The script runs a single `git config --replace-all --global core.autocrlf false` command under strict shell options.

## Dependencies
It depends on Git and write access to the current user's global Git config.

## Integration Points
`verify-line-endings.sh` later checks that critical lockfiles do not contain DOS line endings. Windows CI setup may run this more than once as user/PATH context changes.

## Risks
If run as the wrong user, later Git operations under another user can still use different CRLF settings.

## Test/Build Signals
Signals are `git config --global core.autocrlf` returning `false` and line-ending verification passing.
