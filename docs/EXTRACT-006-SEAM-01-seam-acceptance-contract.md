# Render seam acceptance requirements

These are requirements for a future runtime implementation. The current package declares DTOs only; no runtime gate is marked passed here.

- Intake owns idempotency and deduplication through `SubmitRenderJobRequest`, `SubmitRenderJobResult` and queue contracts.
- Queue terminal states and asset approval, rejection and persistence transitions must be enforced and tested by the media service.
- Retention evaluation, purge decisions and immutable output lineage belong to media-factory. Upstream orchestration supplies policy decisions without writing lifecycle state directly.
- Lineage lookup must remain deterministic and render-only.

The contract fields are in `src/Chummer.Media.Contracts`; the intended invariants are in `EXTRACT-002-queue-asset-lifecycle-invariants.md` and the ingress requirements are in `EXTRACT-006-SEAM-02-run-services-handoff-conformance-matrix.md`.

See `CONTRACT_SCOPE.md` for implemented scope and verification limits. DTO declarations and textual boundary checks cannot establish runtime idempotency, durable transitions, purge behavior or cross-service cutover.
