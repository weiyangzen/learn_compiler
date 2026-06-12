# Research: sources/valgrind/nightly/conf/freebsd.sendmail

## Purpose
Provides a FreeBSD-specific mailer for nightly Valgrind results using the `mail` command.

## Important APIs/Data Structures
It maps `$1`, `$2`, and `$3` to `subject`, `body`, and `file`. `filename=$(basename $3)` is computed but not used.

## Control Flow
The script concatenates the body and diff file with `cat "$body" "$file"` and pipes the combined content to `mail -s "$subject"` addressed to the Valgrind test-results list, setting the envelope/from field with `-f`.

## Dependencies
Requires `/bin/sh`, `basename`, `cat`, and a FreeBSD-compatible `mail` implementation that supports `-s` and `-f`.

## Integration Points
Called by `nightly/bin/nightly` as `conf/$TAG.sendmail`, receiving `final` and `diffs.txt`. It sends to `valgrind-testresults@lists.sourceforge.net`.

## Risks
There is no attachment handling despite computing `filename`; large diff files are inlined. `mail -f` behavior is implementation-specific. Missing body or diff files cause `cat` failures recorded in `sendmail.log`.

## Test/Build Signals
The primary signal is whether `sendmail.log` is empty or contains `cat`/`mail` diagnostics. Delivered messages should contain both summary and diff text in the body.
