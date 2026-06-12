# Research: sources/ninja/src/parser.h

## Purpose
Declares the abstract base class for parsers that load text files and use Ninja's lexer.

## Important APIs/Data Structures
- `Parser(State*, FileReader*)` stores shared graph and file access dependencies.
- `Load` reads a named file and invokes subclass parsing.
- `ExpectToken` centralizes token diagnostics.
- Protected members `state_`, `file_reader_`, and `lexer_`.

## Control Flow
Subclasses implement the private pure virtual `Parse(filename, input, err)`. Callers use `Load` for file-backed parsing, while tests may expose direct parse helpers in subclasses.

## Dependencies
Includes `<string>` and `lexer.h`; forward-declares `FileReader` and `State`.

## Integration Points
`ManifestParser` is the concrete subclass in this subset. The base isolates file reading and lexer storage from statement parsing.

## Risks
Raw dependency pointers must outlive parser instances. The private virtual parse method prevents direct external calls but requires subclass wrappers for tests.

## Test/Build Signals
Compile coverage plus manifest parser tests validate expected-token diagnostics and load error propagation.
