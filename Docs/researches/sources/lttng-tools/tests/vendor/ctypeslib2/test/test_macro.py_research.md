# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/test_macro.py

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/test_macro.py`
Purpose: extensive macro regression suite covering integer and floating literals, suffix stripping, sign handling, concatenated strings, macro aliases, predefined macros, function-like macros, attribute macros, enum macros, stringizing, and many expected-failure edges. It is the functional spec for `MACRO_DEFINITION` and literal parsing.

Integration/risk: this is one of the most fragile areas because it depends on libclang tokenization, preprocessing records, and Python-side evaluation heuristics. Many tests explicitly document unsupported or partially supported cases such as token pasting and some predefined integer macros.
