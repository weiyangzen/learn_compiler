# Research: sources/systemtap/staprun/guest/stapsh-daemon.in

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/guest/stapsh-daemon.in`
Purpose: simple bash watchdog that continuously respawns `stapsh` for a given virtio serial port.

Important symbols/configuration:
- `STAPSH=@bindir@/stapsh`.
- PID files:
  - `/run/stapsh.<port>.pid` for child
  - `/run/stapshd.<port>.pid` for daemon wrapper
- Abort rule: if `stapsh` restarts more than 5 times within 1 second, exit with error.

Dependencies:
- Shell utilities: `basename`, `date`, `expr`.
- A character device path argument, typically under `/dev/virtio-ports`.

Integration role:
- Guest-side availability helper; keeps a guest `stapsh` endpoint alive for host/guest SystemTap communication.

Risks:
- PID file handling is manual and race-prone.
- `while [ true ]` relies on string test rather than a more idiomatic infinite loop; works, but is shell-fragile style.
- Suppresses all `stapsh` output with `&>/dev/null`, which reduces diagnosability.

Study notes:
- The script is deliberately minimal; its main policy is restart throttling and device existence checks.
