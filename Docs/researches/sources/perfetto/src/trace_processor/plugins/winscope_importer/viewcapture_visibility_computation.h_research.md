# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/viewcapture_visibility_computation.h`
Purpose: declares the visibility computation class over an externally prepared vector of view decoders. Important API points are the constructor taking `const std::vector<ViewDecoder>&` and `Compute()` returning `std::unordered_map<int32_t, bool>`. Integration role is a lightweight post-processing step inside the winscope viewcapture pipeline. Risks/study: lifetime of `views_top_to_bottom_` is borrowed, not owned; the header also carries an anonymous-namespace alias and includes `unordered_set` even though it is unused in this excerpt.
