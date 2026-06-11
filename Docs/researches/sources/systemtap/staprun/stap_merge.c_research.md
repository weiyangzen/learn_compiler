# Research: sources/systemtap/staprun/stap_merge.c

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/stap_merge.c`
Purpose: merge per-CPU trace files into a single ordered stream using embedded sequence numbers.

Important symbols/configuration:
- Command line: `[-v] [-o file] input_files...`.
- Assumes each input record layout begins with a 4-byte magic word, then a timestamp/sequence (`TIMESTAMP_SIZE == sizeof(int)`), then record length and payload.
- Tracks `dropped` gaps when observed sequence numbers skip.

Dependencies:
- Only libc stdio/unistd/string/errno.

Integration role:
- Offline post-processing utility for bulk/per-CPU trace outputs.

Risks:
- Uses `int` for sequence/timestamp interpretation; format assumptions are rigid.
- Visible bug near loop tail: after choosing source file `j`, it reads the next magic word from `fp[i]`, where `i` is stale from the selection loop; likely intended `fp[j]`.
- Error strings have typos and some misleading wording (`fread error` after `fwrite` failure).
- `MAX_NR_CPUS` caps number of input files at 1024.

Study notes:
- The merge logic is simple selection by smallest current sequence number, not a heap; adequate for bounded CPU counts.
