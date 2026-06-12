# Research: sources/valgrind/nightly/conf/cellbuzz-native.sendmail

## Purpose
Sends native cellbuzz nightly Valgrind results with `mutt`, using the same behavior as the cross sendmail helper.

## Important APIs/Data Structures
The mailer API is positional: subject in `$1`, body path in `$2`, and optional diff attachment path in `$3`. It uses `recipients` for the destination list and relies on external mutt account configuration.

## Control Flow
The script checks whether three or more arguments were provided. With an attachment, it creates a gzip-compressed copy, invokes `mutt` with `-s` and `-a`, then removes the compressed file. Without an attachment, it sends the body directly.

## Dependencies
Requires `/bin/sh`, `gzip`, `mutt`, valid file paths from the nightly driver, and local mutt settings for from/realname metadata.

## Integration Points
Integrated through `nightly/bin/nightly` as a tag-specific `conf/$TAG.sendmail` script. Its output and errors are captured in `nightly/sendmail.log`.

## Risks
The `sender` variable is unused, so sender identity can drift from the script if mutt config changes. Missing attachments, mutt option incompatibilities, or delivery failures are not handled beyond process exit.

## Test/Build Signals
Mailer diagnostics appear in `sendmail.log`; a successful attached run should create and remove `$3.gz`; recipients should receive a message containing the nightly `final` body.
