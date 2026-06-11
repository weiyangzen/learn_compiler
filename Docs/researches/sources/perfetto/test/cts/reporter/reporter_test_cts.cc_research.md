# Research: sources/perfetto/test/cts/reporter/reporter_test_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/reporter/reporter_test_cts.cc`
Purpose: CTS end-to-end test of framework trace reporting to an app service. Important symbols: builds a tiny trace with fake producer, disables builtin extras to minimize size, sets explicit trace UUID, configures `android_report_config` with package/class and testing pipe mode, runs CLI `perfetto --upload`, then polls reporter external storage for the UUID-named file. Dependencies: `TestHelper`, fake producer, `Exec("perfetto", ...)`, UUID helper, reporter app manifest/service. Integration role: validates the upload/report path across CLI, framework, service, and on-disk receipt. Risk/study note: polling and external-storage path hardcoding make this timing- and environment-sensitive.
