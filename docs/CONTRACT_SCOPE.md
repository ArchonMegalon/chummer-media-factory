# Contract scaffold scope

The deliverable is the dependency-light .NET 10 `Chummer.Media.Contracts` package. It declares deterministic render requests, job and deduplication state, binary storage and manifests, approval/persistence lifecycle fields, previews, retention requests and lineage queries. This is developer-facing product source; it adds no runnable renderer or user-facing media workflow.

There is no service host, durable queue, persistence adapter, renderer, signed-URL implementation or cross-service cutover in this scaffold. The lifecycle and handoff documents describe required future behavior. DTO fields do not enforce transitions, authorization, idempotency or retention.

`scripts/ai/verify.sh` checks render-only namespace/dependency boundaries and lifecycle field presence, then restores, builds and packs the contract project. Those checks establish packaging and declared contract boundaries only. Runtime approval/persist/reject, retry/deduplication, storage, purge, signed access and upstream cutover still require implementation and behavioral tests.

Historical queue and audit completion records are not product verification dependencies. Keep execution evidence separate from these source requirements.
