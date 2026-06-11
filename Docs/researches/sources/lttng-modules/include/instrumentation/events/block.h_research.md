# Research: sources/lttng-modules/include/instrumentation/events/block.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/instrumentation/events/block.h`
- Purpose: very large compatibility header for block-layer tracepoints across many kernel families and versions.
- Key symbols/config: `RWBS_FLAG_*`, optional bitwise enum `block_rq_type`, compatibility macros `lttng_req_op`, `lttng_bio_op`, `blk_rwbs_ctf_integer`, many tracepoint classes/events for requests, bios, plugging, splits, remaps, completion, merge, etc.
- Dependencies/integration: depends on block-layer kernel headers, SCSI request APIs for some versions, LTTng version-dispatch macros, and current task metadata.
- Risks/study notes: this is a high-churn compatibility surface; most complexity is signature/field adaptation rather than business logic. The `blk_rwbs_ctf_integer` macro is central because it normalizes request/bio flags into a portable tracing representation across kernel eras.
