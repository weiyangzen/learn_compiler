# Research: sources/systemtap/staprun/guest/stapsh@.service.in

Source group: `group-007664-ddebdb9d6299`
Grouped report: `Docs/researches/groups/group-007664-ddebdb9d6299_research.md`

## `sources/systemtap/staprun/guest/stapsh@.service.in`
Purpose: systemd template unit for running `stapsh` bound to a virtio-serial device instance.

Important symbols/configuration:
- Template instance `%I` maps to `/dev/virtio-ports/%I`.
- `BindsTo` and `After` tie service lifecycle to `dev-virtio\x2dports-%i.device`.
- `ExecStart=@bindir@/stapsh -l /dev/virtio-ports/%I`.
- `Restart=always`, `RestartSec=0`.

Dependencies:
- systemd instance units and virtio-port device naming.
- Installed `stapsh` binary in `@bindir@`.

Integration role:
- Newer service-manager-native alternative to the SysV helper scripts in the same `guest/` subtree.

Risks:
- No explicit hardening or rate limiting in the unit itself; restart storm control is delegated to systemd defaults.
- Assumes the exact device naming convention for virtio ports.

Study notes:
- This file is narrowly declarative; the interesting logic lives in `stapsh` itself, not here.
