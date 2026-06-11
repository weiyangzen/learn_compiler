# Research: sources/llvm-project/llvm/utils/llvm-original-di-preservation.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-original-di-preservation.py`
- Purpose: consumes debugify/original-DI JSONL bug reports and emits HTML or terminal-friendly summaries, with optional deduplication.
- Important symbols/config: bug classes `DILocBug`, `DISPBug`, `DIVarBug`; `print_bugs_yaml`; `generate_html_report`; `get_json_chunk`; `--reduce`, `--report-html-file`, `--acceptance-test`.
- Dependencies: `json.loads`, `re`, `defaultdict`, `OrderedDict`, filesystem access.
- Integration role: reporting layer for debug info preservation validation pipelines and acceptance tests.
- Risks: lookup defaults mistakenly use literal keys `"bugs_file"`/`"bugs_pass"` instead of variables when retrieving existing per-file/pass lists, so previously accumulated bugs are not read back through `.get(...)`; practical persistence still works when assigned later, but the retrieval is clearly wrong. HTML generation does no escaping of cell contents. Chunking starts at line `0`, while reader counts from `1`, so the first pass still works but indexing is nonintuitive.
- Study notes: `--acceptance-test` treats missing input files as success, matching “no errors emitted means no report file produced”; `reduced_key` strips hex addresses from origin stack traces for cross-file deduplication.
