# Research: sources/yasm/modules/objfmts/bin/tests/multisect/vfollows-notfound-err.asm

## Purpose
Negative fixture for unresolved virtual-follow targets.

## Important APIs/Data Structures
Uses `section foo vfollows=bar`, where `bar` is not defined.

## Control Flow
Parsing succeeds, but virtual layout resolution should fail because the target section does not exist.

## Dependencies
Depends on bin section-name lookup and diagnostic stability.

## Integration Points
Included in the multisect harness and classified as an expected-error test by filename.

## Risks
Silently ignoring missing virtual dependencies could mask real layout bugs in bootloader-style binaries.

## Test/Build Signals
Passing requires nonzero Yasm exit and stderr matching `vfollows-notfound-err.errwarn`.
