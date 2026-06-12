# Research: sources/valgrind/nightly/conf/illumos.sendmail

## Purpose
Sends nightly Valgrind results on illumos using `mailx`, with summary and diff contents inlined.

## Important APIs/Data Structures
It binds positional arguments to `subject`, `body`, and `file`; `filename=$(basename $3)` is unused. The recipient and sender are hardcoded in the `mailx` invocation.

## Control Flow
The body and diff file are concatenated and piped into `mailx -s "$subject" -r "Paul Floyd <pjfloyd@wanadoo.fr>" valgrind-testresults@lists.sourceforge.net`.

## Dependencies
Requires `/bin/sh`, `cat`, `basename`, and an illumos-compatible `mailx` with `-s` and `-r`.

## Integration Points
Used by the nightly driver through the standard `conf/$TAG.sendmail` contract. Output and errors are captured by `nightly/bin/nightly` in `sendmail.log`.

## Risks
Large diffs are not compressed or attached separately. The script assumes `mailx -r` support and a working local MTA. The unused `filename` suggests no MIME attachment behavior.

## Test/Build Signals
Success is reflected by `mailx` exit status and minimal `sendmail.log` output. Received messages should include both `final` and `diffs.txt` contents.
