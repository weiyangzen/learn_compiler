# Research: sources/nasm/tools/cleanpatch

## Purpose
Perl maintenance utility that cleans only added lines inside unified diff hunks, preserving removed/context lines while normalizing whitespace and trimming trailing blank additions.

## Important APIs/Data Structures
CLI accepts -width/-w and patch files. It shares clean_space_tabs and strwidth with cleanfile and tracks hunk state using plus_lines, minus_lines, @hunk_lines, and @lines.

## Control Flow
Parses patch hunk headers, decrements expected plus/minus counts for each line, cleans added lines, adjusts hunk headers when trailing blank additions are removed, and rewrites only changed patches.

## Dependencies
Depends on Perl, File::Basename, unified-diff syntax, and writable patch files.

## Integration Points
Used before applying or submitting patches so new lines meet project whitespace policy without altering removed lines.

## Risks
Malformed patch detection is simple and can reject uncommon diff formats. In-place rewrite can corrupt a patch if the parser logic is wrong.

## Test/Build Signals
Signals are stderr malformed-patch/width messages, exit status, and modified patch contents.
