# Changelog

## 1.3.0 (2026-10-22)

- New optional plugin field `arch`: the CPU architecture of the installer
  an entry links to (`x64`, `x86`, `arm64`; missing means `x64`). Vendors
  who ship separate 32-bit and 64-bit Windows installers publish one
  `windows` entry per architecture instead of choosing one; consumers pick
  the file that matches the machine and never substitute another
  architecture's installer (new section 3.6, consumer rule in section 5).
  Asked for by a partner with split Windows installers. Schema updated;
  no change for existing manifests.

## 1.2.0 (2026-09-15)

- New optional plugin fields `category` and `subtype`: what kind of plugin
  a product is, in the vendor's own words, with an optional finer label.
  Consumers map the category onto their own vocabulary, treat it as
  vendor-declared truth above anything inferred from the binary or from
  other users, and ignore words they do not recognise. Asked for by a
  partner who wanted to set categories at the source (new section 3.5).
- Schema and the single-vendor example updated. No change for existing
  manifests.

## 1.1.1 (2026-09-09)

- Documented what `download_url` means when it points at a web page versus
  an installer file (new section 3.4). A page URL keeps a product
  website-only: consumers show a link and never fetch anything. A file URL
  allows direct in-app download. Website-only is the default and needs no
  extra field; requested by a vendor who wanted the opt-out spelled out.
- Example updated with one installer-file entry beside the page-link
  entries. No format change; existing manifests are unaffected.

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
