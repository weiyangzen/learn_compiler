# Research: sources/nasm/editors/dumpbuiltin.sh

## Purpose
`dumpbuiltin.sh` extracts built-in NASM macro definitions from a NASM binary by assembling an empty file with listing output and filtering macro definition comments.

## Important APIs/Data Structures
- Optional first argument overrides `NASM`, the executable to run.
- A temporary directory from `mktemp -d` holds `junk.asm`, `junk.bin`, and `junk.lst`.
- The final `sed -n -E` expression extracts `%define`, `%idefine`, `%defalias`, `%macro`, and `%imacro` names from listing lines.

## Control Flow
The script creates a temp directory, optionally sets `NASM`, writes an empty assembly input, runs NASM with binary output and special listing options, prints a generated header, pipes the listing through `sed`, and removes the temp directory.

## Dependencies
It depends on POSIX shell tools, `mktemp`, `sed -E`, and a working NASM executable capable of `-f bin`, `-Lsb`, and `-l`.

## Integration Points
The output is intended for editor tooling and token generation around built-in macros that may not live in `.mac` files.

## Risks
There is no trap cleanup, so interrupted runs can leave temporary directories. If `NASM` is unset and no argument is supplied, execution depends on the environment. The sed pattern is tightly coupled to listing comment formatting.

## Test/Build Signals
Run the script against a built NASM binary and verify it emits the header plus macro definition lines. Portability tests should include shells and sed implementations used by release tooling.
