# Changelog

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
