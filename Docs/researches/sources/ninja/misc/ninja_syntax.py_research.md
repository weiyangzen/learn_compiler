# Research: sources/ninja/misc/ninja_syntax.py

## Purpose

`ninja_syntax.py` provides a Python helper API for generating `.ninja` files. It is not required by Ninja at runtime, but it is used by generators that want structured output for variables, rules, pools, build edges, includes, subninjas, and defaults.

## Important APIs/Data Structures

- `escape_path()` escapes spaces, colon separators, and dollar-space patterns in paths.
- `Writer` wraps a text output stream and exposes `comment`, `variable`, `pool`, `rule`, `build`, `include`, `subninja`, `default`, `newline`, and `close`.
- `Writer._line()` performs width-based wrapping using Ninja continuation syntax while avoiding escaped spaces.
- `as_list()` normalizes optional string/list inputs.
- `escape()` doubles dollar signs for literal Ninja strings.
- `expand()` performs a small subset of Ninja variable expansion with optional local overrides.

## Control Flow

Callers construct `Writer(output, width)`, then issue high-level methods. `rule()` emits a rule header and known indented bindings only when values are supplied. `build()` normalizes outputs and inputs, appends implicit input markers `|`, order-only markers `||`, and implicit output markers, emits the build line, and then writes optional edge bindings such as `pool`, `dyndep`, and caller-provided variables. All final line emission funnels through `_line()`, which chooses a legal break point and writes continuation lines with additional indentation.

## Dependencies

The module uses Python standard library `re`, `textwrap`, `io.TextIOWrapper`, and typing helpers. `write_fake_manifests.py` imports it for synthetic manifest generation, and the local unit test file validates wrapping and expansion behavior.

## Integration Points

Generated Ninja files must remain parseable by Ninja's C++ manifest parser. This helper encodes path escaping and continuation rules that configure scripts and performance generators rely on. Its public API is a compatibility surface for downstream build generators.

## Risks

`expand()` intentionally implements only the subset needed by local configure use, so it is not a full Ninja evaluator. Mutable default `local_vars={}` is safe here because the function does not mutate it, but it is still a recognizable Python footgun. `_line()` must preserve escaped-space semantics; regressions can create manifests that parse differently from what generators intended.

## Test/Build Signals

Run `python3 sources/ninja/misc/ninja_syntax_test.py`. Important signals include stable wrapping around escaped spaces and dollars, correct implicit output syntax, dictionary/list variable emission, and expected variable expansion precedence.
