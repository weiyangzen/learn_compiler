# Research: sources/rust-bindgen/releases/friends.sh

## Purpose
This release helper lists unique contributors since a given commit or tag for release notes.

## Important APIs/data structures
The script uses Bash strict mode, optional positional argument `since`, interactive `read` fallback, `git shortlog`, `cut`, `sort`, `grep`, and `xargs`.

## Control flow
It changes into the releases directory, determines the starting revision from `$1` or a prompt, runs `git shortlog -s -n "$since.."`, strips counts, sorts names, excludes `bors-servo`, and formats each contributor as a markdown bullet.

## Dependencies
It depends on Bash, git history, and standard Unix text tools.

## Integration points
Release maintainers can paste its output into changelogs or release announcements.

## Risks
Running from a shallow clone can omit contributors. The script filters only `bors-servo`; other bot accounts may still appear. Interactive mode is unsuitable for noninteractive CI.

## Test/build signals
The output should be a sorted bullet list of contributor names for the requested revision range.
