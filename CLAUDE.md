# scoop-sdods

The Scoop bucket for the SDODS desktop app on Windows (BDD test automation for UI, API and hybrid
flows, <https://sdods.com>). It holds one generated manifest that installs the NSIS installer from a
`desktop-v*` release of
[YarlisAISolutions/sdods-releases](https://github.com/YarlisAISolutions/sdods-releases). Users run
`scoop bucket add sdods https://github.com/YarlisAISolutions/scoop-sdods` and then
`scoop install sdods`. The CLI is not here: on Windows it comes from npm (`@sdods/cli`).

## Layout

- `bucket/sdods.json`: the manifest. Generated; never edit it by hand.
- `README.md`: the install note for users.

There is no build, no package manifest and no CI here.

## How a release updates it

- `bucket/sdods.json` is rendered in the SDODS repository by `scripts/sync-channels.ts` from the real
  release asset: the `version`, both installer URLs (`x64`, `arm64`) and their `hash` values come from
  the published `desktop-v<version>` release, never from a transcribed checksum.
- A new desktop version lands as one commit or pull request that replaces the whole file, titled
  like `sdods 0.1.8` or `chore: sdods 0.1.5`.
- `checkver` and `autoupdate` follow the `desktop-v*` tags in sdods-releases and read hashes from
  each release's `SHA256SUMS.txt`.

## Never edit by hand

- `version`, any `url` or `hash`. A hand-typed checksum is one nobody verified, and a wrong one makes
  `scoop install` refuse the download.
- The `##` array: Scoop's schema allows no other comment key (a `##installer` key fails validation).
- The installer arguments `/S` and `/D=$dir`: `/D` must come last and must not be quoted, an NSIS rule;
  quoted, the app silently installs to the default location instead of Scoop's directory.

## Checking an update

The file must stay valid JSON (`python3 -c 'import json; json.load(open("bucket/sdods.json"))'`), and
each `url` must point at an asset that exists on the matching sdods-releases release.
