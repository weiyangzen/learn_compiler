# Research: sources/newlib-cygwin/mkdep

## Purpose
`mkdep` updates a Makefile with C dependency rules. It trims any previous generated dependency section, runs `gcc -MM` over the requested files and flags, and appends a new guarded dependency block.

## Important APIs/Data Structures
The script accepts `-f makefile` to choose the target makefile and `-p` to remove `.o` suffixes from generated targets, producing `program: program.c`-style dependencies. All remaining arguments are passed to `gcc -MM`.

Key shell variables are `MAKE`, defaulting to `Makefile`; `SED`, optionally set by `-p`; and `TMP`, a `/tmp/mkdep$$` temporary path. The generated dependency region starts at `# DO NOT DELETE THIS LINE -- mkdep uses it.`

## Control Flow
The script parses options, checks that at least one compiler argument remains, and verifies that the selected makefile is writable. It installs a trap to remove the temporary file on common signals, saves a backup copy, and writes all Makefile content before the marker into the temp file. It appends the marker block, pipes `gcc -MM` output through `sed` to remove ` ./` path fragments and optionally strip `.o`, then appends a final warning comment. Finally it copies the temp file over the makefile to preserve permissions and deletes the backup and temp file.

## Dependencies
The script depends on a POSIX shell, `cp`, `sed`, `rm`, and `gcc` with `-MM` support. Comments include an older `egrep`-based fallback idea, but the active implementation always uses `gcc -MM`.

## Integration Points
`mkdep` integrates with make-based source trees that keep generated dependencies inside Makefiles. It modifies the chosen makefile in place, so it is a maintenance-time helper rather than a compiler wrapper used for every object build.

## Risks
The script uses `/tmp/mkdep$$`, so concurrent invocations by the same process id namespace are unlikely but not robust against all temporary-file attacks. It assumes `gcc -MM`; non-GCC toolchains need compatible behavior or the script fails. It does not quote `$MAKE` in every test/copy location, so makefile paths containing whitespace are unsafe. The generated section deletes everything after the marker, so manual content must stay above it.

## Test/Build Signals
A successful run exits zero and rewrites the makefile with a fresh marker section. Useful checks are that the selected makefile remains writable, the dependency block contains the expected headers, and no intended manual content was placed after the marker. Failure signals include usage output, `mkdep: no writeable file`, or compiler errors from `gcc -MM`.
