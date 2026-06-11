# Research: sources/systemtap/stapvirt.c

Source group: `group-007666-d3813a0641ab`
Grouped report: `Docs/researches/groups/group-007666-d3813a0641ab_research.md`

## `sources/systemtap/stapvirt.c`
- Purpose: standalone `stapvirt` helper for libvirt/QEMU guests. It lists domains, inspects domain state/ports, edits persistent domain XML to add/remove SystemTap virtio-serial channels, and can connect a live `stapsh` session through a libvirt channel.
- Important symbols/config:
  - Global CLI state: `verbose`, `sockDir`, `virURI`, `conn`, `targetDomStr`, `targetDom`.
  - Command table `commands[]` drives dispatch and read-only vs read-write libvirt access.
  - `PORT_BASENAME` is fixed to `org.systemtap.stapsh`; XML helpers treat channels matching `basename.NUM` as SystemTap ports.
  - Version gates: `libvirtdCanOpenChannel`, `libvirtdCanListAll`, `libvirtdCanHotplug`, `libvirtCanHotplug`, `qemuCanHotplug`.
- Dependencies:
  - Heavy use of libvirt APIs for lookup, XML fetch/redefine, attach/detach, streams, and event loop.
  - Uses libxml2 XPath to find `<devices><channel type="unix">...` nodes and to synthesize new channel XML.
  - Uses POSIX I/O (`fcntl`, `read`, `write`, signals) for the interactive `connect` path.
- Integration role:
  - Bridges SystemTap tooling to guest domains by managing virtio channels named for `stapsh`.
  - `cmd_connect()` is effectively an event-driven terminal/stream pump modeled on `virsh console`, including optional hotplug of a temporary channel.
  - `preCommand()` centralizes libvirt init, event registration, connection open, and target-domain resolution.
- Risks:
  - `virSetErrorFunc(NULL, ...)` changes libvirt’s global error handler; this is process-global and fragile if the tool were ever reused in a multithreaded context.
  - `cmd_port_remove()` unlinks `maxPort` then prints `getXmlPortName(maxPort)` afterward; the node still exists in memory here, but post-unlink lifetime assumptions deserve care.
  - XML/XPath code assumes expected node structure; malformed domain XML yields generic runtime errors.
  - `connect` switches stdin/stdout to nonblocking but does not restore flags before exit.
- Study notes:
  - Read `getDomainPorts()`, `generateNextPort()`, `addXmlPort()`, `redefineDomain()`, then `cmd_port_add/remove/connect()`; that sequence explains the full persistent vs live-channel workflow.
  - The code explicitly distinguishes permanent XML edits from temporary live hotplug.
