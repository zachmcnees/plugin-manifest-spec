# Plugin Manifest Specification

Version 1.3.0

A plugin manifest is a JSON document, served over HTTPS, that states the
current released versions of a vendor's audio plugins. Consumers (plugin
managers, update checkers) poll it periodically and compare it against
what a user has installed.

The words MUST, SHOULD, and MAY are used in the RFC 2119 sense.

## 1. Document shapes

A manifest is one of:

- a **vendor object** (single-vendor manifest), or
- an **array of vendor objects** (multi-vendor aggregator manifest, for
  distributors serving several brands from one endpoint).

Consumers reading an aggregator select the vendor object whose `vendor`
field matches the brand they are looking up, compared case-insensitively
after trimming whitespace.

## 2. Vendor object

| Field     | Type   | Required | Meaning |
|-----------|--------|----------|---------|
| `vendor`  | string | yes      | The vendor's display name, e.g. `"Example Audio"`. In aggregator manifests this is the lookup key, so it must be stable. |
| `plugins` | array  | yes      | One entry per product (see section 3). May be empty only if the vendor currently ships nothing. |
| `updated` | string | no       | ISO 8601 timestamp of the last time this document changed, e.g. `"2026-07-11T12:00:00Z"`. Informational. |

Unknown fields MUST be ignored by consumers.

## 3. Plugin entry

| Field               | Type    | Required | Meaning |
|---------------------|---------|----------|---------|
| `name`              | string  | yes      | Product name as users know it, e.g. `"SuperVerb"`. SHOULD match the product's installed bundle name on disk as closely as possible; that is what consumers pair against. Must be non-empty. |
| `version`           | string  | yes      | The current released version, e.g. `"2.4.1"`. This is vendor-authored truth: publish exactly the version string your installers stamp into the product (on macOS, `CFBundleShortVersionString`). Must be non-empty. |
| `platform`          | string  | no       | Which OS this entry describes: `"mac"`, `"windows"`, or `"all"`. Defaults to `"mac"` when omitted. Publish one entry per platform when versions differ; consumers filter to their own platform. (`"macos"` is accepted as an alias of `"mac"`.) |
| `arch`              | string  | no       | CPU architecture of the installer this entry links to, for platforms that ship more than one: `"x64"`, `"x86"`, or `"arm64"`. Defaults to `"x64"` when omitted. Only meaningful with `"platform": "windows"`; publish one entry per architecture when the files differ. See section 3.6. |
| `download_url`      | string  | no       | Where a user goes to get the update. A web page (your product or downloads page) keeps the user on your site: consumers show it as a link and never fetch anything. A direct installer file (`.dmg`, `.pkg`, `.zip`, `.exe`) additionally allows in-app download of that file. Strongly recommended either way; without it, consumers fall back to a generic vendor link. See section 3.4. |
| `release_notes_url` | string  | no       | A page describing what changed in this version. |
| `release_notes`     | string  | no       | Short inline prose about the release. Keep it to a sentence or two; link `release_notes_url` for the full changelog. |
| `is_paid_upgrade`   | boolean | no       | `true` when moving to this version from the previous major is a paid purchase rather than a free update. Defaults to `false`. Consumers use this to label the update honestly instead of implying a free download. |
| `lines`             | object  | no       | Older product generations you still support or that customers still run, keyed by generation (`"7"`, or a longer prefix like `"2.10"`). Each value is that generation's last released version (`"7.2.8"`) or an object with `version` and optional `download_url` / `windows_download_url` / `paid_upgrade`. See section 3.3. |
| `category`          | string  | no       | What kind of plugin this is, in your own words: `"Reverb"`, `"Compressor"`, `"Synth"`, `"Channel strip"`. Consumers map it onto their own category vocabulary and treat it as vendor-declared truth, above anything they can read from the binary. Unrecognised words are ignored, never guessed at. See section 3.5. |
| `subtype`           | string  | no       | A finer label shown beside the category: `"Convolution"`, `"Opto compressor"`, `"Drum machine"`. Free text, keep it short. Meaningful only with `category`. |

Unknown fields MUST be ignored by consumers. The reference
implementation also accepts `url` and `downloadPage` as legacy aliases
for `download_url`; new manifests SHOULD use `download_url`.

### 3.1 Version strings

- Publish the string your installer actually stamps into the shipped
  product, not a marketing name. If the About box says `2.4.1` and the
  bundle metadata says `2.4.1`, publish `2.4.1`. Mismatches between the
  manifest and on-disk metadata are the single biggest source of wrong
  update flags.
- Dotted-numeric versions (`1.2`, `1.2.3`, `1.2.3.4`) compare most
  reliably. Suffixes and prefixes (`v2.1`, `2.1 beta`) are legal but
  make comparisons vendor-specific; avoid them if you can.
- Never reuse a version string for changed binaries.

### 3.2 Product naming

- One entry per installable product. Suites MAY be listed as their
  individual products, their bundle, or both, but each listed `name`
  should correspond to something that exists on the user's disk.
- If your installer writes a differently-named bundle than your product
  page uses (brand prefixes, format suffixes, edition tags), prefer the
  on-disk name in `name`.

### 3.3 Older generations (`lines`)

Many products live on as an older generation after a paid major release: a
user who owns version 7 and sits on its final build is fully up to date on
what they bought, and the version 8 entry is an upgrade to consider, not a
missing update. Without that information a consumer can only compare 7.2.8
against 8.2.7 and nag.

`lines` fixes this with one object per plugin entry:

```json
{
  "name": "SuperVerb",
  "version": "8.2.7",
  "download_url": "https://example.com/superverb/",
  "lines": {
    "7": { "version": "7.2.8", "download_url": "https://cdn.example.com/SuperVerb_7.2.8_mac.dmg" }
  }
}
```

The short form `"lines": { "7": "7.2.8" }` is equivalent without links. The
current generation is implied by `version`; you do not need to repeat it.
Keys are the generation prefix a consumer should match installed versions
against: usually the major, or a longer prefix such as `"2.10"` when a paid
boundary falls inside a major. Moving between generations is a paid upgrade
unless the entry says `"paid_upgrade": false`.

Consumers MUST compare an installed version against its own generation's
last version, treat a match as up to date, and present the current `version`
as a separate upgrade. A generation's `download_url` follows section 3.4: a
page keeps it website-only, a file allows in-app download of that
generation's last installer when you still host it.

### 3.4 Website only, or in-app download (`download_url`)

`download_url` does two different jobs depending on what it points at,
and the choice is entirely the vendor's:

- **A web page** (the default, and what every example in this document
  uses). Consumers present it as a link, for example a "Website" button
  on the product. The user lands on your page and downloads from there.
  Nothing is fetched by the consumer. Choose this when you want update
  traffic to arrive on your site.
- **An installer file**: a URL that returns the `.dmg`, `.pkg`, `.zip`
  or `.exe` itself, reachable without a login. Consumers MAY offer to
  download that file directly, from your server to the user's machine,
  and hand it to the operating system's installer unchanged. A stable
  URL that redirects to the current file is acceptable. Choose this
  when you are happy for the update to happen without a page visit.

Consumers MUST treat any `download_url` that is not an installer file as
a page link, never download it, and never guess an installer location
from it. There is no separate opt-out flag: a page URL is the opt-out.

Both shapes, side by side:

```json
{
  "name": "SuperVerb",
  "version": "2.4.1",
  "download_url": "https://www.exampleaudio.com/superverb"
}
```

```json
{
  "name": "SuperVerb",
  "version": "2.4.1",
  "platform": "mac",
  "download_url": "https://downloads.exampleaudio.com/SuperVerb_2.4.1_macOS.dmg"
}
```

The first keeps SuperVerb website-only. The second allows in-app
download of the macOS installer; publish a second entry with
`"platform": "windows"` when the Windows file differs. The same rule
applies to the `download_url` inside a `lines` entry.

### 3.5 Category (`category`, `subtype`)

Consumers that organise a user's plugins by type otherwise have to
infer a category from the binary (a Pro Tools category flag, a VST3
module file), from a curated list, or from other users' votes. Your
own word is better than all of those, so a declared `category` is
treated as vendor-declared truth and outranks every inferred signal.

```json
{
  "name": "SuperVerb",
  "version": "2.4.1",
  "category": "Reverb",
  "subtype": "Convolution"
}
```

`category` is matched loosely: a consumer's own category names, common
words for them (`"Compressor"`, `"Limiter"`, `"Amp sim"`, `"Noise
reduction"`, `"Channel strip"`, `"Synth"`, `"Sampler"`, `"Drums"`), and
the broader groups a consumer displays (`"EQ & Filter"`, `"Distortion &
Amps"`, `"Instruments & MIDI"`) are all understood. A word the consumer
does not recognise is ignored rather than guessed at, so a typo can
never file a product under the wrong heading. One category per entry;
pick the one users would look under first.

`subtype` is free text shown as the finer label. Instrument subtypes
consumers commonly recognise are `"Synth"`, `"Sampler"`, `"Drums"`,
`"Keys"`, `"Orchestral"` and `"Guitar & Bass"`; anything else is shown
as written.

The reference implementation (PluginHub 2.0.5 and later) reads both
fields; older consumers ignore them.

### 3.6 Architecture (`arch`)

Some vendors ship separate Windows installers for 32-bit and 64-bit
hosts, and a few are starting to ship Windows-on-ARM builds. `platform`
alone cannot tell those files apart, and a consumer that picked one by
guessing from the file name could hand a user the wrong installer.

`arch` names the CPU architecture of the file in `download_url`:
`"x64"` (the default when omitted), `"x86"`, or `"arm64"`. Publish one
entry per architecture, each with its own `download_url`; the `version`
is normally the same on all of them. The field is only meaningful with
`"platform": "windows"`; on macOS a single universal installer is the
norm, and consumers ignore `arch` there.

```json
{
  "name": "SuperVerb",
  "version": "2.4.1",
  "platform": "windows",
  "arch": "x64",
  "download_url": "https://downloads.exampleaudio.com/SuperVerb_2.4.1_Win64.exe"
}
```

```json
{
  "name": "SuperVerb",
  "version": "2.4.1",
  "platform": "windows",
  "arch": "x86",
  "download_url": "https://downloads.exampleaudio.com/SuperVerb_2.4.1_Win32.exe"
}
```

Consumers pick the entry that matches the machine they run on and MUST
NOT fall back to a different architecture's file. When no entry matches
(for example an `arm64` host and only `x64` published), the product is
shown as website-only on that machine. A vendor who ships only a
64-bit Windows installer needs no `arch` at all.

## 4. Serving requirements

- The manifest MUST be reachable by a plain unauthenticated HTTPS GET.
- The URL SHOULD be stable for years; consumers store it. The
  conventional location is `https://yourdomain.com/pluginhub.json`, but
  any stable URL is fine.
- Respond with the JSON body directly (no HTML wrapper, no redirect
  chains to other hosts if avoidable). A `Content-Type` of
  `application/json` is preferred; consumers are lenient.
- Ordinary HTTP caching is fine and encouraged. Consumers poll on the
  order of hours, not seconds; a manifest served from a CDN or static
  host is ideal.
- Update the document on release day. A manifest that lags your releases
  tells users they are current when they are not.

## 5. Consumer requirements

- Filter plugin entries to your own platform, treating missing
  `platform` as `"mac"` and `"all"` as matching every platform.
- Among entries for your platform, pick the one whose `arch` matches
  the machine (missing `arch` means `"x64"`); never substitute another
  architecture's installer.
- Skip entries missing `name` or `version` rather than failing the
  whole document.
- Ignore unknown fields at every level.
- Treat the manifest as authoritative for version truth; do not
  second-guess vendor-published versions with heuristics.
- Identify yourself with a meaningful User-Agent, and poll politely.

## 6. Extending the spec

Propose new fields via issue or pull request. Additions ship as optional
fields in minor versions; anything that changes the meaning of an
existing field requires a major version. Vendors MAY include private
extension fields at any time (consumers ignore them); prefixing them
with `x_` avoids collisions with future spec fields.
