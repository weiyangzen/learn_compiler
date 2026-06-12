# Research: sources/ninja/src/browse.h

## Purpose

`browse.h` declares the C++ entry point for Ninja's browse tool, which runs a Python web server for exploring dependency graph data.

## Important APIs/Data Structures

- Forward declaration `struct State;` avoids pulling graph state definitions into the header.
- `RunBrowsePython(State* state, const char* ninja_command, const char* input_file, int argc, char* argv[])` is the only exported function.

## Control Flow

The header contains no implementation. Its comments specify that the function execs a Python webserver and does not return on successful execution.

## Dependencies

The header has only an include guard and a forward declaration. Implementation dependencies live in `browse.cc`.

## Integration Points

Ninja's main tool dispatch can include this header to invoke browse mode without depending on the Python embedding implementation details. The `input_file`, `argc`, and `argv` parameters are forwarded to the embedded Python script.

## Risks

The declaration includes `State*`, but current implementation does not use it. Callers should still treat the function as transferring control on success because it execs the Python interpreter.

## Test/Build Signals

Compilation of files including `browse.h` validates the declaration. Runtime behavior is covered by invoking `ninja -t browse` on platforms where `browse.cc` is built.
