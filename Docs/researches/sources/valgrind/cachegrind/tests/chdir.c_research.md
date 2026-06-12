# Research: sources/valgrind/cachegrind/tests/chdir.c

## Purpose
This regression test verifies that Cachegrind still writes its `cachegrind.out.<pid>` file when the client program changes working directory during execution.

## Important APIs/Data Structures
The file uses `chdir` from `<unistd.h>` and a simple `int main(void)`.

## Control Flow
`main` calls `chdir("..")` and returns zero. The important behavior is the side effect on process working directory, not computation.

## Dependencies
It depends on POSIX `unistd.h` and is built as the `chdir` test program by `Makefile.am`.

## Integration Points
The paired `chdir.vgtest` and `chdir.stderr.exp` run the program under Cachegrind and verify output-file handling.

## Risks
The test assumes `..` is accessible from the test working directory. The historical bug involved output path construction after directory changes, so changes to Valgrind output-file logic should keep this case in mind.

## Test/Build Signals
Successful build of `chdir` and passing `chdir.vgtest` indicate the regression remains covered.
