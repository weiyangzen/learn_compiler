# Research: sources/perfetto/protos/perfetto/trace/chrome/chrome_trigger.proto

Source group: `group-007475-8ebe6f55a90a`
Grouped report: `Docs/researches/groups/group-007475-8ebe6f55a90a_research.md`

## `sources/perfetto/protos/perfetto/trace/chrome/chrome_trigger.proto`
Purpose: records named background tracing triggers. Key symbols: `ChromeTrigger {trigger_name, trigger_name_hash, flow_id}`. Dependencies: self-contained. Integration role: packet-level marker useful for scenario delimiting and filtering. Risks/study: both raw name and hash may coexist; consumers can use either depending on privacy or indexing needs.
