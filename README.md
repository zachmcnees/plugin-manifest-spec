# Plugin Manifest Spec

An open, vendor-hosted JSON format for publishing the current versions of
your audio plugins, so plugin-management tools can tell users when an
update is available, straight from you, with no scraping and no guesswork.

You host one small JSON file on your own site. That's the whole
integration.

A `download_url` that points at a web page keeps every update visit on
your site; only a URL that points at the installer file itself allows a
tool to download it directly. Website-only is the default, and the
choice is yours per product (see [SPEC.md, section 3.4](SPEC.md#34-website-only-or-in-app-download-download_url)).

```json
{
  "vendor": "Example Audio",
  "updated": "2026-07-11T12:00:00Z",
  "plugins": [
    {
      "name": "SuperVerb",
      "version": "2.4.1",
      "platform": "all",
      "download_url": "https://www.exampleaudio.com/superverb",
      "release_notes_url": "https://www.exampleaudio.com/superverb/changelog"
    }
  ]
}
```

## Why publish one

- **You are the authority.** Version data comes from you, not from a
  scraper reading your marketing pages. No wrong versions, no phantom
  update flags on your customers' machines, no crawler traffic.
- **Users update sooner.** Customers running old versions generate
  support tickets you've already fixed. A manifest turns every release
  into a prompt on the machines that need it.
- **It's nearly free to serve.** One static JSON file, updated on
  release day. Many vendors generate it from the same database that
  renders their product pages.
- **One file, every consumer.** Any tool that speaks this format can
  read it. [PluginHub](https://www.pluginhubapp.com) is the reference
  implementation and consumes manifests from dozens of vendors today.

## Quickstart for vendors

1. Create a JSON document matching the format above; the full field
   reference is in [SPEC.md](SPEC.md).
2. Host it at a stable HTTPS URL on your own domain. The conventional
   path is `https://yourdomain.com/pluginhub.json`, but any stable URL
   works.
3. Validate it against [`schema/plugin-manifest.schema.json`](schema/plugin-manifest.schema.json):

   ```
   npx ajv-cli validate -s schema/plugin-manifest.schema.json -d your-manifest.json
   ```

   or with Python:

   ```
   python3 -m pip install jsonschema
   python3 -c "import json, jsonschema; jsonschema.validate(json.load(open('your-manifest.json')), json.load(open('schema/plugin-manifest.schema.json')))"
   ```

4. Update the file whenever you ship a release. That's it; there is no
   registration step for the format itself. (To have PluginHub start
   reading your manifest, email support@pluginhubapp.com with the URL.)

## Two document shapes

- **Single vendor** (most common): one JSON object, as above.
- **Multi-vendor aggregator**: a JSON array of vendor objects, for
  distributors and platforms that host many brands behind one endpoint.
  See [examples/multi-vendor.json](examples/multi-vendor.json).

## Examples

- [examples/single-vendor.json](examples/single-vendor.json), a typical
  catalog with paid upgrades and per-platform entries
- [examples/minimal.json](examples/minimal.json), the smallest valid
  manifest
- [examples/multi-vendor.json](examples/multi-vendor.json), the
  aggregator shape

## Versioning

The spec follows semantic versioning; the current version is **1.0.0**
(see [CHANGELOG.md](CHANGELOG.md)). Consumers must ignore fields they
don't recognize, so vendors can add extra data without breaking anyone,
and new optional fields only ever arrive in minor versions.

## Contributing

Field proposals, clarifications, and consumer implementations are
welcome; open an issue or a pull request. Changes that alter the meaning
of existing fields require a major version and a strong reason.

## License

MIT for everything in this repository, the spec text, schema, and
examples alike.
