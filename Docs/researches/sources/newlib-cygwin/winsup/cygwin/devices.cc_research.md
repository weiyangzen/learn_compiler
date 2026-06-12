# Research: sources/newlib-cygwin/winsup/cygwin/devices.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cdb265a8232c_0001: lines 1-12127
- chunk_9fa0c106ae61_0002: lines 12128-15153

## Synthesized Findings

### chunk_cdb265a8232c_0001 lines 1-12127

# Chunk Research: chunk_cdb265a8232c_0001

Source: `sources/newlib-cygwin/winsup/cygwin/devices.cc`
Line range: 1-12127

## Scope

This chunk covers the opening includes, device existence predicates, standalone `_device` constants, the full generated `dev_storage[]` table, exported pointer aliases into that table, and the first large portion of the generated `KR_find_keyword` string-to-device lookup. The chunk ends in the middle of a nested `/dev/ttyS*` lookup arm inside `KR_find_keyword`; the function body, `dev_storage_end`, disk parsing, and `device::parse` implementations continue after this range.

The central job of this chunk is to define Cygwin's static POSIX device namespace: `/dev`, console devices, serial devices, ptys, tape/floppy/CD/memory/sound pseudo devices, stdio symlinks, internal pipe/fifo/ptym pseudo names, and lookup code that maps exact names to entries in `dev_storage[]`.

## APIs And Entry Points

- `exists_internal(const device&)`, `exists(const device&)`, `exists_ntdev(const device&)`, `exists_ntdev_silent(const device&)`, `exists_console(const device&)`, and `exists_pty(const device&)` are local predicates stored in `_device::exists_func`.
- `KR_find_keyword(const char *KR_keyword, int KR_length)` is declared near the top and defined starting at line 1026. It returns a `const _device *` for exact generated names or `NULL` on miss.
- Standalone exported `_device` objects provide canonical non-table devices and pseudo categories: `dev_cygdrive_storage`, `dev_fs_storage`, `dev_dev_disk_storage`, `dev_proc_storage`, `dev_procnet_storage`, `dev_procsys_storage`, `dev_procsysvipc_storage`, `dev_netdrive_storage`, internal registry/pipe/socket/signal/timer/mqueue/AF devices, plus bad/error sentinels.
- `dev_storage[]` is the generated static table of 854 `_device` entries. Entries contain name, packed major/minor device id via `FHDEV`/`FH_*`, native backing path, existence predicate, file type mode, and `lives_in_dev`.
- Exported pointer aliases into `dev_storage[]` are initialized by fixed offsets: `cons_dev = dev_storage + 20`, `console_dev = dev_storage + 148`, `ptym_dev = dev_storage + 726`, `ptys_dev = dev_storage + 300`, and `urandom_dev = dev_storage + 721`.
- The chunk relies on the `_device`/`device` contract from `local_includes/devices.h`: `_device` carries name/native strings, `dev_t` union fields, existence callback, mode, and residency/allocation flags; `device` privately inherits `_device` and exposes parsing, mode, major/minor, existence, and type helpers.

## Control Flow

- `exists_ntdev` converts the table's native path from multibyte to wide characters, initializes an NT `UNICODE_STRING` and object attributes, then calls `NtOpenSymbolicLinkObject`. Only `STATUS_OBJECT_NAME_NOT_FOUND` and `STATUS_OBJECT_PATH_NOT_FOUND` are treated as absence; `STATUS_SUCCESS` closes the handle and falls through to true, while other statuses also return true because most native paths are direct device paths.
- `exists_ntdev_silent` wraps `exists_ntdev` but returns `-1` when present. This distinguishes "allow direct reference" from "show in directory listing" for COM devices.
- `exists_console` casts the device to `fh_devices` and special-cases `/dev/console`, `/dev/conin`, and `/dev/conout` by checking `cygheap`, controlling tty state, console-ness, and `fhandler_console::exists()`. Numbered `/dev/consN` devices are accepted only when `N < MAX_CONS_DEV` and `fhandler_console::console_unit(N) == N`.
- `exists_pty` checks for an existing pty slave by calling `cygwin_shared->tty.connect(dev.get_minor())` and accepting any result other than `-1`.
- The `dev_storage[]` table is data-driven control flow for later parsers and directory enumeration. Each lookup result carries both the device id and the function that decides whether the entry exists at runtime.
- `KR_find_keyword` dispatches first on string length, then on selected characters, then verifies exact strings with `strncmp` before returning a fixed `dev_storage + index`. It never computes indices dynamically in this chunk; all returns are generated constant offsets.
- The visible portion of `KR_find_keyword` covers short names such as `/dev`, `:pipe`, `:fifo`, `:ptym0` through many `:ptym*` variants, `/dev/fd`, and a large nested set of `/dev/ttyS*` cases. The range ends while handling `/dev/ttyS36`, before completing the surrounding case labels.

## State And Data Model

- Device identity is represented as a packed `dev_t` made from unsigned-short major/minor fields. The table uses `BRACK(x)` to initialize the `_device::d` union by `.devn`.
- Table rows describe several broad device families:
  - `/dev` and `/dev/disk` directories.
  - `/dev/clipboard`, `/dev/dsp`, `/dev/mixer`, `/dev/full`, `/dev/null`, `/dev/random`, `/dev/urandom`, `/dev/windows`, and `/dev/zero` character devices.
  - `/dev/com1` through `/dev/com16` as silent serial aliases backed by `\\??\\COM1` through `\\??\\COM16`.
  - `/dev/conin`, `/dev/conout`, `/dev/console`, and `/dev/cons0` through `/dev/cons127`.
  - `/dev/fd`, `/dev/stdin`, `/dev/stdout`, and `/dev/stderr` symlink-style entries to `/proc/self/fd`.
  - `/dev/fd0` through `/dev/fd15`, `/dev/scd0` through `/dev/scd15`, and `/dev/sr0` through `/dev/sr15` block devices.
  - `/dev/nst0` through `/dev/nst127` and `/dev/st0` through `/dev/st127` tape character devices.
  - `/dev/ptmx`, `/dev/pty0` through `/dev/pty127`, and internal `:ptym0` through `:ptym127`.
  - `/dev/tty`, `/dev/ttyS0` through `/dev/ttyS127`, and internal `:fifo`/`:pipe`.
- Most table entries are marked `S_IFCHR`; the table also uses `S_IFDIR`, `S_IFLNK`, and `S_IFBLK`. The generated table has 854 entries in this file.
- Runtime existence is deliberately not uniform. Some names always exist, some probe NT object paths, some are hidden from readdir, console devices depend on the active console state, pty slaves depend on shared tty state, and internal pseudo devices are not listed.
- Pointer aliases are index-sensitive state: external code can compare or dereference well-known device pointers without doing a lookup. Any table reordering must update the hard-coded offsets and generated `KR_find_keyword` return offsets together.

## Dependencies

- Cygwin local headers provide the data contracts and runtime globals: `devices.h`, `tty.h`, `pinfo.h`, `shared_info.h`, `path.h`, `fhandler.h`, `dtable.h`, and `cygheap.h`.
- NT-native APIs and constants come through `ntdll.h`: `NtOpenSymbolicLinkObject`, `NtClose`, `RtlInitUnicodeString`, `InitializeObjectAttributes`, `UNICODE_STRING`, `OBJECT_ATTRIBUTES`, `STATUS_*`, `SYMBOLIC_LINK_QUERY`, and `OBJ_CASE_INSENSITIVE`.
- Encoding and allocation helpers used or implied include `sys_mbstowcs`, `cstrdup`, and `cfree`.
- Console existence depends on `cygheap->ctty`, `fhandler_console::exists()`, `fhandler_console::console_unit()`, and `MAX_CONS_DEV`.
- Pty existence depends on `cygwin_shared->tty.connect()`.
- Device ids and file type constants depend on `FHDEV`, `FH_*`, `DEV_*_MAJOR`, `_major_t`, `_minor_t`, `S_IFDIR`, `S_IFCHR`, `S_IFLNK`, and `S_IFBLK`.
- The table and lookup are generated from the Cygwin device table workflow noted in `local_includes/devices.h` as shilka-based generation; the generated source is tightly coupled to `_device` field order.

## Risks And Edge Cases

- `exists_ntdev` treats many NT failures as "exists" to support direct device paths. That is intentional, but it can report presence for access-denied or other unexpected statuses.
- `exists_ntdev_silent` uses `-1` as a meaningful non-false result. Callers must not collapse existence results to a strict boolean if they need directory-listing behavior.
- `exists_console` uses `const_cast<device *>` only to invoke the non-const `operator fh_devices()`. This is structurally safe if the operator remains read-only, but fragile if the class changes.
- Numbered console and pty names are bounded by table size and runtime state. A listed table entry can still be absent if no matching console unit or pty slave exists.
- The table contains duplicate device identities for aliases, for example `/dev/scdN` and `/dev/srN`, `/dev/comN` and `/dev/ttyS(N-1)` for early serial devices, and fd/std* links sharing `FH_DEV_FD`. Reverse parsing by major/minor in later code may pick the first matching table order rather than a preferred alias.
- `dev_storage` offsets are embedded in exported pointer aliases and in thousands of generated `KR_find_keyword` returns. Manual edits to the table are high risk unless the lookup and aliases are regenerated.
- `KR_find_keyword` assumes the caller passes the exact string length and that `KR_keyword` is indexable at the probed positions for that length. That contract is met by later `device::parse(const char *)`, but the helper itself does not validate a null pointer.
- The chunk boundary cuts a control-flow block in half at line 12127, so this range alone is not syntactically complete and cannot be compiled independently.

## Unresolved Cross-Chunk References

- The remainder of `KR_find_keyword` continues after line 12127, completing `/dev/ttyS*` cases and other longer device-name cases before the final default return.
- `#undef BRACK`, `dev_storage_end`, disk-specific parsing helpers, and all `device::parse` overloads are outside this chunk. Those later functions are the consumers that call `KR_find_keyword`, scan `dev_storage`, and synthesize `/dev/sd*` entries.
- The manually handled `/dev/sd*` disk namespace is not represented in this chunk's static table; its major/minor mapping and NT existence probing are defined after this range.
- Directory enumeration behavior for `exists_func` return values, especially `-1` from `exists_ntdev_silent`, is implemented in `fhandler/dev.cc`, not here.
- The source-generation inputs for `dev_storage[]` and `KR_find_keyword` are not shown in this chunk, so exact regeneration rules and ordering guarantees must be confirmed from the generator inputs or build rules.


### chunk_9fa0c106ae61_0002 lines 12128-15153

# Chunk Research: chunk_9fa0c106ae61_0002

Source path: `sources/newlib-cygwin/winsup/cygwin/devices.cc`
Line range: 12128-15153

## Scope

This chunk is the tail of Cygwin's device-name registry implementation. It starts in the middle of the generated `KR_find_keyword` decision tree and finishes the source file with disk-device parsing helpers and `device::parse` overloads.

The visible code has two distinct roles:

- A generated lookup tail that maps selected literal `/dev/...` names to `_device` entries in `dev_storage` by returning `dev_storage + <index>`, or returns `NULL` when the literal does not match.
- Runtime helpers that handle dynamic `/dev/sd*` disk names without adding thousands of static `dev_storage` and keyword-matcher entries.

The chunk does not define `dev_storage` itself, `_device`, `device`, `fs_dev`, `exists_ntdev`, major-number constants, or the start of `KR_find_keyword`; those are cross-chunk dependencies.

## APIs

Visible callable or externally referenced symbols:

- `const _device *dev_storage_end`: points one past the static `dev_storage` table and is used as an iteration sentinel for major/minor reverse lookup.
- `static void conv_dp_to_mm(int drive, int part, _major_t &major, _minor_t &minor)`: converts a zero-based disk number and partition number into Cygwin block-device major/minor numbers.
- `void device::parse(const char *s)`: parses a POSIX device path string into the current `device` object. Static device names go through `KR_find_keyword`; dynamic `/dev/sd*` names are parsed and verified against NT native devices.
- `void device::init()`: currently a no-op placeholder.
- `void device::parse(_major_t major, _minor_t minor)`: reverse maps a major/minor pair to a static `_device` table entry if present, otherwise preserves the raw `FHDEV(major, minor)` value.
- `void device::parse(dev_t dev)`: convenience overload that extracts `_major(dev)` and `_minor(dev)`.
- `void device::parsedisk(int drive, int part)`: constructs a `/dev/sd...` display name and assigns matching major/minor fields.

Visible generated keyword entries include:

- `/dev/ttyS10` through `/dev/ttyS39` in the length-11 branch, plus `/dev/ttyS100` through `/dev/ttyS127` in the length-12 branch.
- `/dev/cons10` through `/dev/cons39`, plus `/dev/cons100` through `/dev/cons127`.
- `/dev/pty100` through `/dev/pty127`.
- `/dev/nst100` through `/dev/nst127`.
- `/dev/windows`, `/dev/urandom`, `/dev/console`, and `/dev/clipboard`.

The lookup API is indirect: callers use `KR_find_keyword(s, len)` through `device::parse(const char *)`, not the table offsets directly.

## Control Flow

The generated matcher is a nested switch/compare tree. The enclosing `KR_find_keyword` function is not fully visible in this chunk, but the visible tail follows a repeated pattern:

1. Switch on string length, then selected characters such as `KR_keyword[5]`, `KR_keyword[10]`, and `KR_keyword[11]`.
2. Validate the full literal with `strncmp(KR_keyword, "...", expected_len) == 0`.
3. Return the corresponding `dev_storage` entry when matched.
4. Return `NULL` for a failed literal check or default branch.

The lack of `break` statements is intentional because every case returns. The chunk begins inside one such case, so the opening switches and some preceding cases are outside the requested range.

`conv_dp_to_mm` converts disk and partition numbers by first treating partitions `>= 16` as high-partition devices. Those use `DEV_SD_HIGHPART_START + drive / 5`, reduce `drive` modulo 5, and compute `minor = (part - 16) + 48 * drive`. Lower partitions select one of `DEV_SD_MAJOR` through `DEV_SD7_MAJOR` based on disk-number bands and compute `minor = part + drive * 16` after normalizing the drive within the selected major.

`device::parse(const char *s)` flows as:

1. Compute `len` with `strlen` and ask `KR_find_keyword(s, len)` for a static table entry.
2. If a static device is found, copy it into `*this` and return.
3. Otherwise, try the manual `/dev/sd*` parser. Reject paths that do not start with `/dev/sd` followed by a lowercase disk letter.
4. Decode one-letter and two-letter disk names. The visible rules support `/dev/sda` through `/dev/sddx`, with special handling for `/dev/sd[a-c][a-z]` and `/dev/sdd[a-x]`.
5. Decode an optional partition suffix. No suffix means partition 0; one or two decimal digits are allowed; the first digit cannot be `0`; values over 63 are rejected.
6. Format the NT native path as `\Device\Harddisk%u\Partition%u`, temporarily assign it with `native(buf, false)`, and call `exists_ntdev(*this)`.
7. If the NT device exists, populate the Cygwin name, major/minor, native name, existence callback, block-file mode, and flags, then return.
8. On any reject or nonexistent NT path, fall through to `no_disk` and copy `*fs_dev`.

`device::parse(_major_t, _minor_t)` builds a `dev_t` using `FHDEV`, clears `d.devn`, then scans from `dev_storage` to `dev_storage_end`. On a matching `d.devn`, it copies the whole table entry. If no entry is found, it stores the raw `FHDEV(major, minor)` value so the object still carries the requested device number.

`device::parsedisk(int drive, int part)` uses `conv_dp_to_mm`, builds a `/dev/sd` name in a fixed local buffer, emits a second letter for `drive >= 26`, appends a nonzero one- or two-digit partition number, terminates the string, and calls `name(buf, true)`.

## State And Data Effects

The generated lookup code is read-only with respect to runtime state. It returns pointers into the static `dev_storage` array.

The parsing helpers mutate the current `device` object:

- `device::parse(const char *)` either copies a static `_device`, synthesizes a block-device entry for an existing `/dev/sd*` disk/partition, or assigns the filesystem fallback `*fs_dev`.
- For synthesized disk devices, it sets `name`, `native`, `d.major`, `d.minor`, `exists_func`, `_mode`, `lives_in_dev`, and `dev_on_fs`.
- `device::parse(_major_t, _minor_t)` clears and then repopulates `d.devn`; it may replace the whole object with a static table entry.
- `device::parsedisk` updates `d.major`, `d.minor`, and the device name, but it does not verify existence or set the native NT path in this visible code.

External state is observed through `exists_ntdev(*this)`, which probes an NT object path after `native(buf, false)` has assigned it to the current object.

## Dependencies

This chunk depends on earlier declarations and definitions in `devices.cc` or included headers:

- `KR_find_keyword` signature and its generated opening branches.
- `dev_storage` table order and contents. All `dev_storage + N` offsets in the matcher assume the table layout is stable.
- `_device`, `device`, `dev_t`, `_major_t`, `_minor_t`, `FHDEV`, `_major`, `_minor`, `S_IFBLK`, and device major constants such as `DEV_SD_MAJOR`, `DEV_SD1_MAJOR`, and `DEV_SD_HIGHPART_START`.
- `fs_dev`, `exists_ntdev`, `__small_sprintf`, `stpcpy`, `strlen`, and `strncmp`.
- Member helpers and fields on `device`: `name`, `native`, `exists_func`, `_mode`, `lives_in_dev`, `dev_on_fs`, `d.major`, `d.minor`, and `d.devn`.

The dynamic disk path format depends on the Windows NT native naming convention encoded by `hd_pattern`, `\Device\Harddisk%u\Partition%u`.

## Risks And Invariants

- The generated matcher and `dev_storage` offsets are tightly coupled. Reordering the table without regenerating the matcher would return the wrong device metadata for valid names.
- The chunk starts inside a generated branch. Manual edits around the boundary risk breaking switch nesting or returning `NULL` for names whose earlier branch conditions are outside this chunk.
- `device::parse(const char *)` calls `strlen(s)` and indexes `s` through `pos`; callers must provide a valid NUL-terminated string.
- The `/dev/sd*` parser intentionally rejects leading-zero partitions, non-decimal suffixes, more than two partition digits, and partitions above 63. Any later expansion beyond 64 partitions would require changes here and in `conv_dp_to_mm`.
- `conv_dp_to_mm` notes that more than 128 disks can create duplicate `/dev/sddx` entries in `/proc/partitions`; the mapping is bounded by the visible `/dev/sddx` naming scheme.
- `parsedisk` uses `char buf[sizeof("/dev/sddx63")]`; it assumes callers pass drive and partition values within the same range handled by the parser. Larger values could overflow the naming assumptions even though the function itself does not validate them.
- The dynamic disk path is accepted only if `exists_ntdev` succeeds. This prevents nonexistent `/dev/sd*` names from becoming block devices, but it also makes parse results dependent on the host's current NT device namespace.
- Static reverse lookup by major/minor is linear over `dev_storage`; correctness depends on unique `d.devn` values for static entries. Dynamic `/dev/sd*` names are not in the static table and therefore cannot be recovered by this scan except as a raw `FHDEV` value.

## Unresolved Cross-Chunk References

- Lines 1-12127 contain the file includes, `exists_ntdev` helpers, `_device dev_storage[]`, `BRACK`, and most of the generated `KR_find_keyword` function. The first visible line of this chunk is mid-branch.
- The chunk manifest shows an earlier chunk for this same source file covering lines 1-12127; the merged report should reconcile static table entries with the offsets returned here.
- Definitions for the `device` class, `d` field layout, major-number constants, and fallback device pointers are outside this chunk.
- Consumers of `device::parse`, `device::parsedisk`, and reverse major/minor parsing are outside this file chunk; their expectations determine whether fallback to `fs_dev` or raw `FHDEV` is acceptable.
- The generated lookup tool or source list that produced `KR_find_keyword` is not visible here, so regeneration rules and ordering guarantees cannot be verified from this chunk alone.

