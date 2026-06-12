# Research: sources/meson/mesonbuild/interpreterbase/disabler.py

## Purpose
`disabler.py` implements Meson's `Disabler` sentinel, which short-circuits interpreter operations when optional dependencies or features are disabled. It also provides recursive helpers to detect disablers in argument lists and keyword dictionaries.

## Important APIs/Data Structures
- `Disabler(MesonInterpreterObject)` is the sentinel object.
- `Disabler.method_call()` returns `False` for `found()` and another `Disabler` for all other methods.
- `_is_arg_disabled()` recursively checks a value or list for disablers.
- `is_disabled(args, kwargs)` checks positional and keyword arguments for disablers.

## Control Flow
Function and method call paths in `InterpreterBase` call `is_disabled()` after argument reduction. If a disabler is present, most functions return a new `Disabler` instead of executing. Direct calls on the disabler also propagate another disabler except for `found()`.

## Dependencies
- `MesonInterpreterObject` from `baseobjects`.
- Type aliases for method signatures.

## Integration Points
- `InterpreterBase.function_call()` excludes a small set of variable/disabler helper functions from short-circuiting.
- `InterpreterBase.method_call()` short-circuits all method calls with disabled arguments.
- `disablerIfNotFound` in `decorators.py` can convert not-found results into `Disabler`.

## Risks
- `_is_arg_disabled()` only recurses into lists, not dictionaries nested inside lists or other containers.
- Over-propagation can skip side effects if a disabler is accidentally included in arguments.
- APIs that must inspect disablers need explicit exceptions in the interpreter call path.

## Test/Build Signals
- DSL tests should cover `disabler.found()`, propagation through function and method arguments, nested list detection, and exempt functions such as `is_disabler`.
