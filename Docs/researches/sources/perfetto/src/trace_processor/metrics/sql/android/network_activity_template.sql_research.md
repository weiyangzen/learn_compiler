# Research: sources/perfetto/src/trace_processor/metrics/sql/android/network_activity_template.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/network_activity_template.sql`
A templated network-activity aggregator that turns raw packet spans into coarser “interface active” windows separated by `idle_ns`. It depends on `android.network_packets` and caller-supplied `{{view_name}}`, `{{group_by}}`, `{{filter}}`, `{{idle_ns}}`, and `{{quant_ns}}`; pipeline stages are `quantized`, `with_last`, and `with_group`. Integration role is reusable activity estimation for higher-level networking metrics; risks/study notes: behavior is sensitive to quantization choice and treats the network as active for an added trailing `idle_ns`.
