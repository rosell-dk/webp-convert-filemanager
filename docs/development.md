# Development

## Stack

- Node.js `^20.19.0` or `>=22.12.0` (required by Vite 8)
- pnpm (the version is pinned in `packageManager` in `package.json`; enable
  [Corepack](https://nodejs.org/api/corepack.html) or install that pnpm version)
- Vue 3 and Vite 8
- PostCSS with [postcss-nesting](https://github.com/csstools/postcss-plugins/tree/main/plugins/postcss-nesting)

The package is private and is not published to npm.

## Install

Use a deterministic install when you just want the locked dependency tree:

```bash
pnpm install --frozen-lockfile
```

Use `pnpm install` when you are intentionally changing dependencies (and commit the
updated `package.json` / `pnpm-lock.yaml` together).

## Run the dev server

```bash
pnpm dev
```

Then open the URL Vite prints (normally <http://localhost:5173/>).

No backend is needed for this. When `window.wcfmoptions` is not defined, `src/main.js`
installs a mock `poster()` that returns:

- a small fake file tree (`/`, `/empty-folder`, `/test-folder`, files and folders),
- a sample conversion-settings payload,
- sample `info` responses (with a fake original/converted image),
- fake `convert` and `delete-converted` responses.

The mock lives at the bottom of `src/main.js`. Edit it when you need different fixtures.

To test against a real host, load the app inside that host (for example WebP Express) or
define your own `window.wcfmoptions` before the bundle runs. See [usage.md](usage.md) for
the API contract.

## Build

```bash
pnpm build
```

The output is written to `dist/` (`index.html`, one JS bundle and one CSS bundle).

By default asset URLs are absolute (`/assets/...`). If you embed the app below a
subdirectory, build with a matching base:

```bash
pnpm build:relative                 # ./assets/...
pnpm exec vite build --base=/my/sub/path/      # /my/sub/path/assets/...
```

Preview the production build locally:

```bash
pnpm preview
```

## Regenerating option definitions

`src/options.js` is a snapshot of webp-convert's option definitions. It is only used by
the development mock in `src/main.js`; in production the `conversion-settings` poster
action returns live definitions from the backend (see [usage.md](usage.md)).

The source of truth is:

```php
WebPConvert\WebPConvert::getConverterOptionDefinitions()
```

Regenerate the snapshot from a webp-convert checkout that has `vendor/autoload.php`:

```bash
php scripts/generate-options.php C:/code/php-libraries/webp-convert/vendor/autoload.php

# equivalent, through the package script:
pnpm options:update C:/code/php-libraries/webp-convert/vendor/autoload.php
```

Or set `WEBP_CONVERT_AUTOLOAD` instead of passing the path. PHP is only needed for this
maintenance task, not for building or running the frontend.

Some generated values depend on the machine running the generator (for example the
precompiled cwebp binary list follows the current OS, and `unsupportedBy` follows loaded
extensions). That is acceptable for a development fixture, but expect those lines to
change if you regenerate on a different platform.

`src/options-ui.js` and `src/options-schema.js` are legacy, byte-identical snapshots that
are no longer imported. There is no build step for them; they were pasted by hand. Do not
regenerate them - if you need UI metadata, it already lives in the `ui` key of the option
definitions. Prefer deleting both files over reviving them.

## Test-run checklist

There is no automated test suite yet. The minimum check before handing off a change is:

1. `pnpm build` succeeds.
2. `pnpm dev` (or `pnpm preview`) renders the app without errors in the browser
   console.
3. In the mock UI:
   - the root folder opens and folders expand/collapse,
   - selecting a file shows its properties and the original/converted previews,
   - "Conversion options" opens and the option groups render,
   - "Convert" returns the fake result and fills the conversion log,
   - deleting the conversion clears it again.
4. Tooltips still appear (the app uses `floating-vue`'s `v-tooltip` directive).

For a quick headless check that the bundle boots and mounts, with Chrome installed:

```powershell
pnpm build
pnpm preview --port 5200
# in another terminal:
& "C:\Program Files\Google\Chrome\Application\chrome.exe" `
  --headless=new --disable-gpu --virtual-time-budget=8000 `
  --user-data-dir="$env:TEMP\chrome-wcfm" --dump-dom http://localhost:5200/ |
  Select-String "webpconvert-filemanager"
```

A non-empty `<div id="webpconvert-filemanager" data-v-app="">...</div>` means Vue mounted.
If you introduce automated tests, Vitest plus `@vue/test-utils` is the natural fit for this
stack.

## Project layout

```text
index.html                  Vite entry page; contains the mount element
src/
  main.js                   Bootstraps Vue, registers plugins, installs the dev mock
  WCFM.vue                  Root layout: file tree, properties pane, options modal
  options.js                Option definitions used by the mock backend
  options-schema.js         Legacy option schema data (duplicated by options-ui.js)
  options-ui.js             Legacy option UI data
  options-schema2.js        Older, smaller option schema experiment
  autoui/                   Schema/UI-driven option renderer
  classes/                  Poster (backend bridge) and SimpleMarkdown
  components/               File tree, file properties, conversion options, ...
  components/old/           Dead legacy components, kept for reference
public/                     favicon
docs/                       This documentation and screenshots
```

## Troubleshooting

- **Blank page after an upgrade:** run `pnpm install --frozen-lockfile` again. A
  `node_modules/` tree left over from an older Vite/Vue version can produce confusing
  errors.
- **`config must export or return an object`:** `package.json` declares
  `"type": "module"`, so config files are ESM. Use `export default`, or name a CommonJS
  file `*.cjs`.
- **Assets 404 when embedded:** rebuild with `pnpm build:relative` or the correct
  `--base`.
- **Windows checkout shows a modified file you did not touch:** the repo used to contain
  two files whose names differed only by case (`SplitPanes.vue` and `splitpanes.vue`).
  They were renamed to avoid the collision. If you see it again, rename one of the files;
  do not commit case-only renames.
