# Research: sources/valgrind/nightly/conf/cellbuzz-cross.sendmail

## Purpose
Sends nightly results for the cellbuzz cross-testing configuration using `mutt`, optionally attaching compressed failure diffs.

## Important APIs/Data Structures
The script consumes the standard nightly mailer arguments: `$1` subject, `$2` body file, and optional `$3` attachment file. It defines `sender` and `recipients`, though `sender` is informational here and actual sender identity is expected from `~/.muttrc`.

## Control Flow
If at least three arguments are present, it gzips the third file to `$3.gz`, sends the body through `mutt -s "$1" -a "$3.gz"`, and removes the temporary gzip. Otherwise, it sends only the body with the subject.

## Dependencies
Depends on `/bin/sh`, `gzip`, `mutt`, readable body/attachment files, and mutt configuration for the real sender name and address.

## Integration Points
Called by `nightly/bin/nightly` as `conf/$TAG.sendmail`. It targets `valgrind-developers@lists.sourceforge.net` by default and can be switched to the maintainer by editing `recipients`.

## Risks
No argument validation is performed. `mutt` attachment syntax varies across versions, so portability depends on the installed mutt behavior. Compression failure or missing `mutt` will be visible only through `sendmail.log`.

## Test/Build Signals
Success is inferred from `mutt` exit status and absence of diagnostics in `sendmail.log`. Temporary `$3.gz` should not remain after a successful attachment path.
