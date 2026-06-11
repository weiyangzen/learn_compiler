# Research: sources/systemtap/staprun/stapsh.c

Source group: `group-007665-f70dc04735be`
Grouped report: `Docs/researches/groups/group-007665-f70dc04735be_research.md`

## `sources/systemtap/staprun/stapsh.c`
- Purpose: remote shell/transport shim that receives a simple line protocol, writes transferred files into a temp directory, and launches `staprun`/`stapdyn`/`stapbpf` on behalf of a remote client.
- Important symbols: command handlers `do_hello()`, `do_option()`, `do_file()`, `do_run()`, `do_quit()`; protocol options `verbose`, `data`, `dyninst`, `bpf`; process launch helpers `spawn_staprun()` and `spawn_staprun_piped()`; `process_command()` and `prefix_staprun()`.
- Dependencies/configuration: compile-time `VERSION` and `BINDIR`; POSIX spawning and pipes; `poll()` multiplexing; optional listening mode via `-l PORT` using one opened serial/socket-like FD; `uname()` for protocol greeting; SIGIO support gated by kernel version `>= 2.6.37`.
- Integration role: this is the remote execution front end for SystemTap transports. It stages module/runtime files in a private `mkdtemp()` directory, starts the backend, optionally prefixes backend stdout/stderr with `data <stream> <size>` frames, and mirrors backend exit during cleanup.
- Protocol details visible in code: whitespace-tokenized commands, quoted-printable decoding for `run` args, strict-ish basename filtering for uploaded files, and special handshake behavior in listening mode where the first accepted command must be `stap`.
- Risks: `char staprun[] = BINDIR "/staprun";` followed by `strcpy(..., BINDIR "/stapdyn")` or `..."/stapbpf"` can overflow if those paths are longer than the original initializer buffer; `qpdecode()` handles `=\r\n` incorrectly because the `\r`/`\n` single-character branch fires before the CRLF branch; invalid commands only emit debug logs, not protocol errors; option selection through filename-character side effects in `do_file()` (`dyninst`/`bpf`) is subtle and non-obvious.
- Study notes: the file-transfer and backend-output framing are intertwined. When `data` is enabled or listening mode is active, stapsh must own backend pipes and stay in the poll loop until both command input and child outputs are drained.
