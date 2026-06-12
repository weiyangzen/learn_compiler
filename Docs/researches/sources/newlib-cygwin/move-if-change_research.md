# Research: sources/newlib-cygwin/move-if-change

## Purpose
`move-if-change` updates a destination file only when the new source content differs. This preserves destination timestamps when generated content is unchanged, reducing unnecessary rebuilds.

## Important APIs/Data Structures
The command interface is `move-if-change SOURCE DEST`, plus `--help` and `--version`. The environment variable `CMPPROG` can override the comparison program; otherwise it defaults to `cmp`. The key variables are `VERSION`, `usage`, `help`, `version`, and `cmpprog`.

## Control Flow
The script parses help/version options and rejects invalid options. It requires exactly two operands. If the destination is readable and `CMPPROG -- SOURCE DEST` reports identical content, it removes the source file. Otherwise it attempts `mv -f -- SOURCE DEST`. If the move fails, it performs one more comparison against a now-readable destination and removes the source if another concurrent process already installed identical content.

## Dependencies
The script depends on a POSIX shell, `expr`, `echo`, `rm`, `mv`, and a `cmp`-compatible comparison program that accepts `--`. Its version and license text identify it as a gnulib helper.

## Integration Points
Generated-file rules can write to a temporary file and call this helper to avoid touching the real output when content did not change. That pattern is useful for Autoconf/Automake-style build systems where timestamp churn can trigger large rebuilds.

## Risks
The script assumes the comparison tool supports the `--` end-of-options marker. It handles one concurrent replacement case but does not lock the destination. If the destination is unreadable, it always attempts to move over it, which may fail depending on permissions.

## Test/Build Signals
For identical source and destination files, a successful run should delete the source and leave the destination timestamp/content unchanged. For different files, the destination should be replaced. `--help` and `--version` should exit successfully.
