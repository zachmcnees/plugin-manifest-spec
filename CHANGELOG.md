# Changelog

## 1.1.0 (2026-09-08)

- New optional plugin field `lines`: the last released version of each older
  generation still in customers' hands (short form `"7": "7.2.8"`, or an
  object with `version` and optional `download_url`, `windows_download_url`,
  `paid_upgrade`). Consumers compare an install against its own generation
  and present the current version as a separate, paid-by-default upgrade.
- Schema and the single-vendor example updated. No change for existing
  manifests; `lines` is additive.

## 1.0.0 (2026-07-11)

Initial public release of the spec.

- Single-vendor and multi-vendor (aggregator) document shapes.
- Plugin entry fields: `name`, `version` (required); `platform`,
  `download_url`, `release_notes_url`, `release_notes`,
  `is_paid_upgrade` (optional).
- JSON Schema and examples.

The format codifies what more than a dozen vendors already publish for
PluginHub in production today; 1.0.0 introduces no changes for existing
manifests.
