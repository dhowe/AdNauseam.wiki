# AdNauseam Lite for developers

The source lives in the [AdNauseam repository](https://github.com/dhowe/AdNauseam), under `platform/mv3`. The [AdNauseam-lite repository](https://github.com/dhowe/AdNauseam-lite) holds it as a submodule and publishes the releases.

For AdNauseam on MV2, see the [Developer FAQ](https://github.com/dhowe/AdNauseam/wiki/Developer-FAQ).

## Install a release

Chromium-based browsers only.

1. Download `AdnauseamLite_<version>.chromium.zip` from the [releases](https://github.com/dhowe/AdNauseam-lite/releases) and unzip it.
2. Open `chrome://extensions` and enable _Developer mode_.
3. Click _Load unpacked_ and select the unzipped folder.

Disable other adblockers, AdNauseam on MV2 included.

## Build

Requires `bash`, `node`/`npm`, `jq` and `zip`.

```sh
git clone --recurse-submodules https://github.com/dhowe/AdNauseam.git
cd AdNauseam
```

Build the CodeMirror bundle once (it is not committed):

```sh
cd platform/mv3/extension/lib/codemirror/codemirror-ubol
npm ci && npm run build
```

Then, from the repository root:

```sh
tools/make-mv3.sh chromium
```

The unpacked extension lands in `dist/build/ADNLite.chromium/`, with the build log in `log.txt`.

| | |
| --- | --- |
| `tools/make-mv3.sh chromium <version>` | Also writes `AdnauseamLite_<version>.chromium.zip` to `dist/build/` |
| `tools/make-mv3.sh chromium ubol-filters` | Rulesets exactly as uBO Lite builds them (no `adn-allow`), in `dist/build/ADNLite.chromium.ubol-filters/`, for comparison |
| `make cleanassets` | Removes the filter lists cached in `dist/build/mv3-data` |

The filter lists are downloaded on the first build, then cached. `filters/adnauseam.txt` is always taken from the checkout.

## Run

Load `dist/build/ADNLite.chromium/` with _Load unpacked_ in `chrome://extensions`. After a rebuild, reload the extension there.

## Debug

Enable 'Debug mode' on the settings page to log AdNauseam events (`[ADN ...]`):

- Rulesets, vault, visit queue: the service worker console (`chrome://extensions` → _service worker_).
- Ad parser: the console of the page.
- Ad-visits: the console of `offscreen.html`.

## Code

Paths are relative to `platform/mv3`. Lines changed in uBO Lite's files are marked `// adn`.

| | |
| --- | --- |
| `adn-allow`, lists whose blocks are kept | `make-rulesets.js` |
| Hiding style | `extension/js/adn/hide-style.js` |
| Ad parser | `extension/js/adn/parser.js` |
| Vault storage | `extension/js/adn/core.js` |
| Ad-visits | `extension/js/adn/visitor.js`, `offscreen-visitor.js` |
| Strict Blocking | `extension/js/ruleset-manager.js` |
| Menu | `extension/js/adn/menu.js` |

## Release

See [BUILD.md](https://github.com/dhowe/AdNauseam-lite/blob/main/BUILD.md).
