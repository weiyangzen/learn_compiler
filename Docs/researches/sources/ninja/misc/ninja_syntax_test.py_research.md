# Research: sources/ninja/misc/ninja_syntax_test.py

## Purpose

`ninja_syntax_test.py` is the unittest coverage for the Python Ninja syntax writer. It verifies wrapping, escaping, build edge emission, and minimal variable expansion behavior.

## Important APIs/Data Structures

- `TestLineWordWrap` constructs a narrow `ninja_syntax.Writer` around `StringIO` and checks exact output strings.
- `TestBuild` verifies edge variable handling and implicit output syntax.
- `TestExpand` verifies `ninja_syntax.expand()` for variables, locals, escaped spaces, and literal dollars.
- Constants such as `LONGWORD`, `LONGWORDWITHSPACES`, and `INDENT` make wrapping expectations explicit.

## Control Flow

Each test creates an in-memory writer, invokes one writer or expansion method, and compares the entire emitted string to an expected literal. The wrapping tests force small widths to cover overlong words, indentation, escaped spaces, and embedded `$$` sequences. The build tests call `Writer.build()` with dict/list variables and implicit outputs. The expansion tests call `expand()` with global and local variable maps.

## Dependencies

The file depends on Python `unittest`, `StringIO` or `io.StringIO`, typing `Dict`, and the sibling `ninja_syntax` module. It does not require a built Ninja binary.

## Integration Points

The tests protect the output contract used by Python-based manifest generators, including `write_fake_manifests.py` and external projects that vendor or import this helper. Exact string assertions make the tests sensitive to formatting changes that could affect parser compatibility.

## Risks

The suite covers representative syntax helpers, but not every `Writer.rule()` option or every valid Ninja escape form. Because expectations are exact literals, intended formatting changes require coordinated test updates. The tests also validate the simplified `expand()` behavior, not full Ninja expansion semantics.

## Test/Build Signals

Run `python3 sources/ninja/misc/ninja_syntax_test.py`. Passing output confirms the helper can emit expected continuation lines, variables, implicit output separators, and basic variable substitutions.
