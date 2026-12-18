# WebP Convert filemanager

A Vue 3 front end for browsing a media folder and converting images to WebP. It is the
file-manager UI used by [WebP Express](https://github.com/rosell-dk/webp-express) and is
designed to sit on top of the [webp-convert](https://github.com/rosell-dk/webp-convert)
backend plus a small file/folder API.

The frontend does not touch the filesystem itself. The host application provides a
`window.wcfmoptions.poster()` function that answers requests such as "list this folder",
"give me conversion settings", "convert this file" and "delete the converted file".

## Quick start

```bash
pnpm install --frozen-lockfile
pnpm dev
```

`pnpm dev` works without a backend: `src/main.js` installs a small in-memory mock when
`window.wcfmoptions` has not been provided by the host.

Production build:

```bash
pnpm build          # assets use absolute /assets paths
pnpm build:relative # assets use ./ paths, for embedding under any URL
pnpm preview        # serve the built dist/ locally
```

## Documentation

- [Development](docs/development.md) - install, run, build, test-run and troubleshoot.
- [Using it in a project](docs/usage.md) - mount the app and implement the backend API.
- [AGENTS.md](AGENTS.md) - guidance for AI agents and contributors working in this repo.

## Screenshots

**File Tree and File Properties:**
![File Properties](https://raw.githubusercontent.com/rosell-dk/webp-convert-filemanager/master/docs/wcfm-screenshot1.png)

**Conversion Options:**
![Conversion options](https://raw.githubusercontent.com/rosell-dk/webp-convert-filemanager/master/docs/wcfm-screenshot2.png)
