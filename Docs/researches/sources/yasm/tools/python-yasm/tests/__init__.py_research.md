# Research: sources/yasm/tools/python-yasm/tests/__init__.py

## Purpose
`tests/__init__.py` is a small Python 2 unittest harness for the Yasm Python bindings. It imports each test module, collects registered test case classes, and runs selected or all suites.

## Important APIs/Data Structures
- `suites` stores test classes registered by `add`/`registerCase`.
- `Mock` is a generic attribute bag for simple fixtures.
- `Result` subclasses `unittest.TestResult` to print compact progress and detailed failures.
- `Runner.run(test)` builds a suite with `unittest.makeSuite()` and returns a boolean failure flag.
- `unit(run=[])` runs all registered suites or the named subset.

## Control Flow
Importing the package defines helpers, imports `test_intnum`, `test_symrec`, `test_bytecode`, and `test_expr`, and those modules call `add()`. `unit()` iterates the registered classes, filters by class name if requested, and returns whether any suite failed.

## Dependencies
It depends on Python's `unittest` and on sibling test modules being importable as top-level names after `python_test.sh` has adjusted `sys.path`. The test modules depend on the compiled `yasm` extension.

## Integration Points
`python_test.sh` imports `tests` and exits with `tests.unit(...)`, making this file the test suite entry point for automake.

## Risks
The code uses Python 2 syntax (`print` statement, old exception syntax in test modules, `long`) and private-ish `suite._tests`. It imports fixed module names eagerly, so one broken module prevents unrelated suites from running.

## Test/Build Signals
Successful output prints one line per test class and returns process exit 0. A failure or import error propagates through `python_test.sh` and should fail `make check`.
