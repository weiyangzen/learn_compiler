# Research: sources/valgrind/coregrind/pub_core_commandline.h

## Purpose
Declares command-line splitting for launcher arguments and supplemental Valgrind option sources.

## Important APIs/Data Structures
The exported API is `VG_(split_up_argv)(Int argc, HChar** argv)`, which populates Valgrind, client, and extra argument arrays.

## Control Flow
Startup calls this before option processing so Valgrind flags, client executable arguments, `$VALGRIND_OPTS`, and rc-file extras are separated.

## Dependencies
Includes `pub_core_basics.h` for core types and the `VG_` macro.

## Integration Points
Feeds global argument arrays later used by option parsing, output headers, child tracing, and client image creation.

## Risks
Incorrect splitting changes the client command, Valgrind options, or extra option precedence. Shell-like quoting is not described here and must match the implementation.

## Test/Build Signals
Command-line parsing tests should cover tool options, `--`, client args, environment/rc extras, missing executable handling, and reporting of unknown options.
