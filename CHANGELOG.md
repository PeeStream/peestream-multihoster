# Changelog

## 0.3.5 - Live `/api/file/info` envelope fix and release refresh
- Fixed `PSMH_PeeStream_Adapter::file_info()` to unwrap the live PeeStream API `{"status": 200, "msg": "OK", "result": [...]}` response envelope (preserving backward compatibility with flat payloads), and properly map envelope `401`/`403` to `invalid_credentials` and per-item `404` to terminal `file_not_found`.
- Added contract regression tests in `tests/test-api-adapter.php` covering live `api_odg()` envelopes, `403`, and `404` responses.
- Removed stale Phase 3 scaffold wording from `README.md` and rebuilt reproducible `dist/peestream-multihoster.zip` (also including branding and Early Adopter Promo updates).

## 0.3.4 - Repository hygiene and reproducible release
- Added GPLv2 `LICENSE`, `SECURITY.md`, `CONTRIBUTING.md` and `SHA256SUMS` to the repository, matching the other PeeStream client packages.
- Added `scripts/build-release.sh`: fixed timestamps, allowlisted file list and explicit compression, so `dist/peestream-multihoster.zip` is byte-reproducible. The package now ships `LICENSE` next to the plugin files.
- Version bumped to 0.3.4. No functional, schema or API changes; the plugin remains a non-webhook (no `X-PeeStream-Signature`) component.

## 0.3.3 - Documentation scope clarification
- Clarified that the multi-hoster plugin is not an AutoPublish V2 webhook receiver.
- Documented that `X-PeeStream-Signature`, HMAC-SHA256 webhook secrets and `?secret=` webhook URLs do not apply to this plugin's optional PeeStream adapter API calls.

## 0.1.0 - Phase 1 MVP
- Added per-post multi-hoster source metadata and manual editor controls.
- Added multi-source player with first-alive default, selector and shortcode.
- Added validation, nonce/capability checks, tests and documentation.
- Excluded uploads, API credentials and automated health/self-healing per Phase 1 scope.

## 0.2.0 - Phase 2 status engine
- Added six-hour WP-Cron batch checks (maximum 20 source URLs per run).
- Added HEAD with Range-limited GET fallback, 404/410 immediate dead verdict, and three-failure transient backoff.
- Added editor status/check time and nonce/capability-protected manual check action.
- No rendering-time probes, automatic re-upload or iframe-error-driven DB updates.

## 0.3.0 - Phase 3 foundation
- Added encrypted credential storage and masked settings UI.
- Added hoster adapter interface/registry and guarded PeeStream adapter scaffold.
- Remote API calls remain disabled pending confirmation of auth, payload and response contract; healing queue not included yet.

## 0.3.1 - PeeStream adapter and gated healing worker
- Added documented remote URL ingest and file-info polling adapter calls.
- Added durable idempotent queue schema and opt-in worker that updates target metadata only after ready+HTTPS embed.
- Healing remains disabled by default; mock API tests only, no live API interaction.

## 0.3.2 - Queue observability
- Added admin totals for pending, processing, polling, failed and healed jobs.
- Added nonce/capability-protected one-off worker scheduling from settings.
- Claimed jobs now expose processing state while a lease is active.
