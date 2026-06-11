# Research: sources/systemtap/staprun/guest/stapshd.in

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/guest/stapshd.in`
Purpose: SysV-style init script that discovers SystemTap virtio ports and starts/stops a `stapsh-daemon` instance per port.

Important symbols/configuration:
- `STAPSHD=@libexecdir@/systemtap/stapsh-daemon`.
- `PORT_BASENAME=/dev/virtio-ports/org.systemtap.stapsh`.
- Functions: `ports`, `count_missing`, `start`, `stop`, `condrestart`, `status`, `reload`.

Dependencies:
- `/etc/rc.d/init.d/functions` for `killproc` if available.
- `/run` pidfiles, virtio port device nodes, shell/coreutils.

Integration role:
- Legacy init-system management for guest stapsh endpoints when systemd template units are not used.

Risks:
- Uses shell return codes to transport counts; shell return values cap at 255.
- `condrestart` tests a quoted glob path, so existence detection is likely wrong.
- PID file naming and globbing logic are hand-rolled and easy to desynchronize from actual processes.
- Output/error handling is light; failures in child start are mostly silent.

Study notes:
- `reload()` is the most operationally relevant function: it reconciles pidfiles with currently existing character devices.
