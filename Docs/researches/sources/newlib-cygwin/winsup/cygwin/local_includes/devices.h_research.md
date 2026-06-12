# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/devices.h

## Purpose

`devices.h` defines Cygwin's internal device-number encoding, device enum constants, and the `device` wrapper used to parse and describe Cygwin special files. It maps POSIX-like device identities onto Cygwin fhandler classes, native names, modes, and generated device-table entries.

## Important APIs and Data Structures

- `_major_t`, `_minor_t`, `FHDEV()`, `_major()`, and `_minor()` encode and decode device numbers.
- `enum fh_devices` assigns major/minor values for ttys, consoles, ptys, serial ports, `/proc` entries, pipes, fifos, filesystems, cygdrive, disks, memory devices, sound, sockets, signalfd, timerfd, mqueue, and error/nada values.
- `_device` is the table-compatible storage layout containing name, device union, native path, existence callback, mode, residency flags, filesystem flags, and allocation flags.
- `device` privately inherits `_device` and adds parsing, ownership-aware name/native setters, disk parsing, mode access, existence checks, device classification, assignment operators, and conversion operators.
- Externs expose generated storage entries such as `dev_storage`, `console_dev`, `ptmx_dev`, `urandom_dev`, socket devices, proc/dev/cygdrive devices, and pipe devices.
- Macros such as `isproc_dev`, `isvirtual_dev`, `iscons_dev`, and `istty_slave_dev` classify device numbers.

## Control Flow

Device lookup and path parsing code creates or assigns a `device`, parses names or major/minor values, and then uses mode, native path, and existence callbacks to choose fhandler behavior. The generated device table initializes static `_device` records, while `device` instances duplicate names when they own dynamic strings and free those names on destruction.

## Dependencies

The header depends on `<dirent.h>`, `cygheap_malloc.h`, Cygwin mode macros such as `IFTODT`, generated `devices.cc`/`devices.in` storage, and fhandler/path code that consumes `fh_devices`.

## Integration Points

It integrates path conversion, `/dev` and `/proc` virtual filesystem handling, fhandler construction in `dtable.h`, disk/partition naming, sockets, terminal devices, and filesystem-backed special device detection.

## Risks

The comment warns not to add members directly to `device`; generated table compatibility depends on `_device` layout. Device-number constants are part of persistent and cross-subsystem classification logic, so renumbering can break path, stat, or fhandler dispatch behavior. Assignment and `dup()` combine shallow table copies with optional cygheap string duplication, making ownership flags important.

## Test and Build Signals

Build signals include successful generation/compilation of device tables and all fhandler users. Runtime signals include correct `stat` modes and `dirent` types for `/dev` entries, correct parsing of disks and partitions, terminal/pty classification, socket device handling, virtual filesystem routing, and no leaks or double frees for allocated device names.
