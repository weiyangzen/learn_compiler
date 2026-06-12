# Research: sources/valgrind/nightly/conf/solaris12.sendmail

## Purpose
Sends Solaris 12 nightly Valgrind results through `mailx`, using inline summary and diff content.

## Important APIs/Data Structures
It follows the nightly sendmail positional interface: subject, body file, diff file. `filename` is derived but unused.

## Control Flow
The script concatenates `$body` and `$file`, pipes the combined stream into `mailx`, sets the subject from `$subject`, sets sender identity with `-r`, and sends to `valgrind-testresults@lists.sourceforge.net`.

## Dependencies
Requires `/bin/sh`, `cat`, `basename`, Solaris 12 `mailx`, and a configured mail transport.

## Integration Points
Integrated as `conf/$TAG.sendmail` for Solaris 12 nightly machines. It receives files produced by `nightly/bin/nightly` and logs through the driver's `sendmail.log` redirection.

## Risks
No fallback exists for missing `mailx` or unsupported `-r`. Large or binary-like diff output is inlined. The unused `filename` variable can mislead maintainers into expecting attachment behavior.

## Test/Build Signals
Check `sendmail.log` for command errors and the mailing list for a message containing both the nightly `final` report and `diffs.txt`.
