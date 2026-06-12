# Research: sources/newlib-cygwin/winsup/cygwin/fhandler/netdrive.cc

## Purpose
`netdrive.cc` implements virtual handling for UNC-style network directories such as `//` and `//MACHINE`. It presents network roots and server shares as directories, enumerating network computers and shares through Windows Shell Network Discovery, WNet provider APIs, and provider-specific fallbacks.

## Important APIs/Data Structures
- `fhandler_netdrive` implements `exists`, `fstat`, `opendir`, `readdir`, `seekdir`, `rewinddir`, `closedir`, `open`, and `close`.
- `dir_cache` stores dynamically collected wide-character directory entries and supports optional lowercasing for network computer names.
- `netdriveinf` passes `DIR`, error status, provider selection, and semaphore state into worker threads.
- `thread_netdrive_wsd` enumerates the top-level Network folder via Shell COM interfaces.
- `thread_netdrive_wnet` enumerates shares for a specific server through WNet APIs, with provider-specific handling for SMB, NFS, WebDAV, Terminal Services, and Plan 9.
- `server_is_running_nfs`, `wnet_find_server`, and `create_thread_and_wait` implement provider discovery, NFS reachability checks, retry behavior, and thread orchestration.

## Control Flow
`exists` treats the two-character network root as a virtual root directory. For named servers it first handles special provider directories `tsclient` and `wsl$` by checking whether the corresponding provider is installed. Other names are converted to wide characters, stripped at an embedded WebDAV `@` marker, and resolved with `GetAddrInfoW`; successful resolution means a virtual directory exists.

`opendir` delegates to `fhandler_virtual::opendir`, replaces `DIR->__handle` with a new `dir_cache`, and calls `create_thread_and_wait`. For the network root, `create_thread_and_wait` starts `thread_netdrive_wsd`, which initializes COM, opens the Windows Network known folder, binds to the storage enumerator, sleeps to let discovery populate, collects server display names, strips leading backslashes, lowercases them, and adds them to the cache. It also adds `wsl$` if the Plan 9 provider is installed.

For `//MACHINE`, `create_thread_and_wait` starts WNet enumeration. If the name looks like a fully qualified NFS server and the NFS provider is installed, it tries NFS first. `thread_netdrive_wnet` identifies the provider using `WNetGetResourceInformationW`, `WNetGetNetworkInformationW`, or recursive WNet enumeration. It avoids slow SMB top-level enumeration, checks NFS port 2049 before enumerating NFS shares, enumerates connected-only resources for WebDAV, converts MS NFS share-name encoding, rewrites provider-internal backslashes to slashes, removes duplicates already collected from the first provider pass, and adds shares to the cache. If an ambiguous provider result requests SMB retry, `create_thread_and_wait` reruns enumeration with the SMB provider.

`readdir` returns one cached entry per call, marks entries as directories, and computes inode numbers either by hashing under the network root or by calling `readdir_get_ino` for a full `//server/share` path. `seekdir` rewinds and consumes entries until the requested position; `rewinddir` just resets the cache position. `closedir` deletes the `dir_cache` and delegates virtual directory cleanup. `open` rejects exclusive create and write attempts, then opens a fake `\\Device\\Null` handle for read-style directory descriptors.

## Dependencies
- Shell COM APIs: `CoInitialize`, `SHGetKnownFolderItem`, `IShellItem`, `IEnumShellItems`, `BindToHandler`, and the locally defined `FOLDERID_NetworkFolder`, `BHID_StorageEnum`, and `BHID_EnumItems` GUIDs.
- WNet APIs: `WNetOpenEnumW`, `WNetEnumResourceW`, `WNetCloseEnum`, `WNetGetResourceInformationW`, `WNetGetNetworkInformationW`, and `WNetGetProviderNameW`.
- Winsock name resolution and probing: `GetAddrInfoW`, sockets, nonblocking connect, `WSAPoll`, and `FreeAddrInfoW`.
- Cygwin virtual fhandler, thread, semaphore, path conversion, temporary buffer, errno conversion, hashing, and directory-entry helpers.

## Integration Points
- This handler exposes `//` and `//MACHINE` as virtual directories in the Cygwin namespace.
- `readdir_get_ino` from disk directory handling is used to assign inode values for discovered shares.
- `open_null` supplies a concrete handle for virtual network directories while `fhandler_virtual` supplies much of the directory shell.
- Provider-specific names such as `tsclient` and `wsl$` integrate Terminal Services and WSL/Plan 9 network providers into the root listing.

## Risks
- Network Discovery is intentionally delayed with a sleep because Shell enumeration is unreliable without time to populate; this can be slow and still incomplete.
- Provider detection is heuristic, especially when servers support both NFS and SMB or when WebDAV resources only appear in connected-resource enumeration.
- WNet provider calls can block or return provider-specific errors; the code avoids some SMB paths because they are known to be very slow.
- NFS share-name conversion handles MS NFS encoding quirks and can misrepresent names if provider behavior differs.
- `exists` relies on name resolution and can take several seconds when DNS or network resolution is unavailable.

## Test/Build Signals
- Root enumeration tests should cover COM initialization failures, Network folder enumeration, lowercasing, empty network results, and optional `wsl$`.
- Server enumeration tests should cover SMB, NFS, WebDAV connected shares, provider retry, duplicate removal, and unavailable providers.
- Directory operation tests should cover `exists`, `opendir` error propagation, `readdir`, `seekdir`, `rewinddir`, `closedir`, read-only open, write rejection, and exclusive-create `EEXIST`.
- Build coverage needs Shell, WNet, Winsock, COM interface, Cygwin virtual fhandler, and thread support.
