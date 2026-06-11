# Research: sources/perfetto/tools/export_power_profiles.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/export_power_profiles.py`
Purpose: convert Android XML power profiles into SQL `INSERT OR REPLACE` statements. Important symbols are `ExtractValues`, which reads arrays like `cpu.clusters.cores`, `cpu.core_speeds.*`, and `cpu.core_power.*`, and `ExportProfiles`, which emits SQL tuples `(device, cpu, cluster, freq, drain)`. Dependencies are `xml.etree.ElementTree` and a CLI accepting repeated `--device-xml DEVICE XML_FILE CORRECTION`. Integration role: one-off data generation for power-profile SQL assets. Risks: it assumes array ordering aligns across cluster speed/power arrays and never validates missing/extra elements; `sql_path = 'result.sql'` is dead code because `args.output` is used directly.
