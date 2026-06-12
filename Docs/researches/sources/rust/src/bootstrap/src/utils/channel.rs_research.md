# Research: sources/rust/src/bootstrap/src/utils/channel.rs

## Purpose
`channel.rs` collects and stores git metadata used in Rust version strings and source tarballs. It distinguishes absent git data, live repository data, and recorded tarball metadata.

## Important APIs and Data Structures
`GitInfo` has `Absent`, `Present(Option<Info>)`, and `RecordedForTarball(Info)` variants. `Info` stores `commit_date`, full `sha`, and `short_sha`. `GitInfo::new` probes a directory for git or `git-commit-info`, `info`/`sha`/`sha_short`/`commit_date` expose metadata, `version` appends short hash and date to release text, and boolean helpers identify managed git subrepositories and tarball sources. File helpers read/write `git-commit-info` and write `git-commit-hash`.

## Control Flow
`GitInfo::new` first checks for `.git`. Without `.git`, it returns recorded tarball info if a `git-commit-info` file exists, otherwise `Absent`. With `.git`, it runs `git rev-parse` to confirm repository validity. If git hashes are omitted, it returns `Present(None)` after the repository check. Otherwise it starts three git commands concurrently for date, full hash, and short hash, then waits and returns `Present(Some(Info))`.

## Dependencies
The module depends on `ExecutionContext`, `helpers::git`, `Build` for release formatting, `t!` for filesystem writes, and standard `fs`/`Path` APIs.

## Integration Points
`Build::new` receives precomputed `GitInfo` values from config and uses Rust tarball detection to set descriptions. `GitInfo::version` feeds `Build::rust_version` and other component version strings. The write helpers support producing source distributions that can preserve commit metadata outside a git checkout.

## Risks
Malformed `git-commit-info` panics. Git probing may classify repositories as absent if `rev-parse` fails. Concurrent command output is assumed to be valid UTF-8 after trimming. `version` includes metadata only when `info()` exists, so `Present(None)` intentionally suppresses hash/date even for real repositories.

## Test and Build Signals
No companion test file is listed for this module. Build signals include generated version strings, tarball metadata files, and failures from malformed recorded metadata or git command execution.
