# Research: sources/lttng-modules/include/instrumentation/events/scsi.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/scsi.h`
- Purpose: defines SCSI command dispatch/completion/error-handling tracepoints and local symbolic pretty-printers for command/status decoding.
- Important symbols: compatibility macro `show_opcode_name(val)` with multiple kernel-version variants; helper symbol printers for host/driver/msg/status/protection op bytes; events `scsi_dispatch_cmd_start`, `scsi_dispatch_cmd_error`, `scsi_dispatch_cmd_done`, `scsi_dispatch_cmd_timeout`, `scsi_eh_wakeup`.
- Version/config logic: `show_opcode_name` is conditionally replaced or expanded depending on kernel version; `6.15+` defers to upstream definition.
- Dependencies: `scsi/scsi_cmnd.h`, `scsi/scsi_host.h`, `linux/trace_seq.h`, SCSI helpers `scsi_sg_count`, `scsi_prot_sg_count`, `scsi_get_prot_op`, and external parser declaration `scsi_trace_parse_cdb`.
- Integration role: bridges raw SCSI command structures into trace payloads, including command descriptor block bytes, device address tuple, result code, and protection metadata.
- Risks/study notes: the opcode macro tables are long and version-sensitive; missing newer opcodes or mismatched upstream enum changes can reduce decode quality without breaking compilation.
