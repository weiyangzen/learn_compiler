# Research: sources/perfetto/src/ipc/service_proxy.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/service_proxy.cc`
Purpose: client-side proxy base implementation for bound IPC services. It tracks remote method IDs, starts invokes through `ClientImpl`, and resolves deferred callbacks when replies arrive.

Important symbols: `InitializeBinding`, `BeginInvoke`, `EndInvoke`, `OnConnect`, `OnDisconnect`, `GetWeakPtr`. `BeginInvoke` computes `drop_reply` from `DeferredBase::IsBound()`, calls `ClientImpl::BeginInvoke`, and stores callbacks in `pending_callbacks_` by `RequestID`; `EndInvoke` resolves an `AsyncResult<ProtoMessage>` and erases terminal callbacks unless `has_more`.

Dependencies: `client_impl.h`, `ServiceDescriptor`, `WeakPtr`, wire protocol types. Integration role: generated proxies subclass this and expose typed methods; `HostImpl` replies flow back here. Risks/study notes: unexpected replies trigger `PERFETTO_DFATAL`; disconnect clears pending callbacks, relying on `DeferredBase` destruction to reject them; destructor unbinds only if still connected and client exists.
