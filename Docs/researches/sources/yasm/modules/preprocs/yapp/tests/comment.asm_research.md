# Research: sources/yasm/modules/preprocs/yapp/tests/comment.asm

## Purpose
Tests YAPP comment handling on full-line and trailing semicolon comments.

## Important APIs/Data Structures
Contains a commented-out `mov` line and an active `mov ax, 4` with a trailing comment.

## Control Flow
YAPP should suppress the full-line comment content and pass the active instruction while ignoring the trailing comment.

## Dependencies
Depends on lexical comment recognition in the YAPP token scanner and output buffering in `yapp-preproc.c`.

## Integration Points
Run by `yapp_test.sh` and compared to `comment.pre`.

## Risks
Comment handling is usually lexer-driven, so changes outside `yapp-preproc.c` can affect this fixture. Whitespace normalization in the test may hide minor spacing changes.

## Test/Build Signals
Expected `.pre` output validates the preprocessed text stream.
