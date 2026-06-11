# Research: sources/perfetto/src/trace_processor/plugins/interval_intersect/interval_intersect.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/interval_intersect/interval_intersect.cc`
Implements variadic intrinsic `__intrinsic_interval_intersect` over up to 15 `PartitionedTable` inputs. The algorithm groups by shared partition keys, picks the table with the fewest partitions and then, within each partition, orders tables by interval count, seeding from the smallest partition and intersecting incrementally using `IntervalIntersector`; results contain `ts`, `dur`, `id_0..id_14`, plus up to four partition columns. Important helpers are `FromSqlValueTypeToBuilderType`, `GetPartitionsSqlType`, `PushPartition`, and `MultiIndexInterval`. Dependencies include `PartitionedTable`/`Partitions`, `AdhocDataframeBuilder`, `StringPool`, interval containers, and SQLite function bindings. Integration role: efficient relational primitive for intersecting time ranges across multiple partitioned datasets. Risks/study notes: output schema always reserves 15 id columns and later null-fills unused ones; partition type inference fails if an entire partition column is null across all partitions.
