# Research: sources/perfetto/test/vts/vendor_perfetto_atrace_test.cc

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/vts/vendor_perfetto_atrace_test.cc`
Purpose: VTS regression test that vendor atrace category files, if present, parse successfully. Important symbols are `vendor_tracepoints::kCategoriesFile` and `DiscoverVendorTracepointsWithFile`, with results stored in `std::map<std::string, std::vector<GroupAndName>>`. Dependencies are the vendor tracepoint parser and base file existence helper. Integration role: lightweight vendor-compatibility validation rather than functionality coverage. Risk: it only checks parse success, not semantic correctness of parsed categories.
