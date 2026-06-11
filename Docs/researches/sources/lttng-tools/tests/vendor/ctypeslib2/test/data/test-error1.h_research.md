# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-error1.h

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-error1.h`
Purpose: intentionally invalid header. It starts with a valid typedef’d enum `E`, then injects garbage tokens (`axasxas`, `N LN LNKLNLN`, malformed preprocessor line) before a struct typedef `SS`.

Integration/risk: parser and CLI tests assert that diagnostics point into the include file and stop processing cleanly. This is a direct fixture for `InvalidTranslationUnitException` paths.
