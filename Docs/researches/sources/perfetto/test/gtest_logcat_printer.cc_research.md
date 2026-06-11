# Research: sources/perfetto/test/gtest_logcat_printer.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/gtest_logcat_printer.cc`
Purpose: Android-only test listener that mirrors GTest lifecycle events into logcat. Important symbols: `LogcatPrinter`, overridden `OnTestCaseStart/End` and `OnTestStart/End`, and constructor-based `SetupGtestLogcatPrinter()`. Dependencies: `__android_log_print` and GTest listener APIs. Integration role: correlates native test progress with logcat timestamps for debugging device-side failures. Risk/study note: uses deprecated `TestCase` API names, which is acceptable here only because the build already suppresses gtest warnings.
