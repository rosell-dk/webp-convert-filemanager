# AGENTS.md

Guidance for AI agents working in the **webp-convert-filemanager** repository.

## Project at a glance

A Vue 3 single-page file manager for browsing media folders and converting images to WebP.
It is the UI used by [WebP Express](https://github.com/rosell-dk/webp-express) on top of
[webp-convert](https://github.com/rosell-dk/webp-convert).

- Package: `webp-convert-filemanager` (private, not published)
- Stack: Vue 3 (Options API), Vite 8, PostCSS with `postcss-nesting`
- Package manager: pnpm (version pinned in `packageManager`; `pnpm-lock.yaml` is committed)
- Language: JavaScript, no TypeScript
- Node: `^20.19.0` or `>=22.12.0` (required by Vite 8)
- Tests: none yet (see [Testing notes](#testing-notes))
- License: MIT
- Mount element: `#webpconvert-filemanager`
- Host bridge: `window.wcfmoptions.poster(action, options, success, error)`

The frontend never reads the filesystem itself. Everything goes through `Poster.post()`
in `src/classes/Poster.js`, which calls the host-provided `poster()` function. The
contract is documented in `docs/usage.md`; keep that document in sync with `src/main.js`
(the mock is the executable reference).

## Common commands

```bash
pnpm install --frozen-lockfile # deterministic install from pnpm-lock.yaml
pnpm dev                       # dev server with the built-in mock backend
pnpm build                     # production build into dist/
pnpm build:relative            # same, with ./ asset paths for embedding
pnpm preview                   # serve dist/ locally
pnpm options:update <autoload>  # regenerate src/options.js from webp-convert
```

There is no lint or test script yet. `pnpm build` is the compile check; do not claim a
change is verified without at least running it.

## Working in this Windows checkout

- The repository uses LF line endings in git (`core.autocrlf=false`). Keep files LF.
- Windows is case-insensitive. Do **not** add files whose names differ only by case.
  The legacy `src/components/old/splitpanes.vue` was renamed to
  `splitpanes-vendor.vue` for this reason; history still contains the collision.
- `git status` may contain changes that are not yours. Stage only your own files and
  commit with an explicit pathspec when committing.
- `package.json` has `"type": "module"`. JavaScript config files (`vite.config.js`,
  `postcss.config.js`) must use ESM (`export default`). Use a `.cjs` extension if a
  CommonJS file is ever needed.
- Long inline `node -e "..."` / `php -r "..."` one-liners get mangled by PowerShell
  quoting. Write a small script file and run it instead.

## Working on issues

Work is issue-driven for changes that matter to users and belong in a release message;
minor internal changes do not need an issue. If there is no GitHub issue for such a
change, create one first - it gives people a place to comment and makes the change easy
to link from release notes.

Use this workflow for bug reports and compatibility issues. Do one step at a time.

1. **Analyse first.** Read the issue and any linked issues. Locate the failing code using
   the description, stack trace or screenshot, check when it was introduced
   (`git log` / `git blame`), and reproduce it. Determine the blast radius (which
   components, browsers or host integrations are affected).
2. **Comment the findings on the issue.** Post a concise analysis: root cause, relevant
   files and lines, how it was verified, user-facing impact and proposed fix direction.
3. **Add or update a regression test first if appropriate.** The repo has no test suite
   yet; for a UI bug, document a precise manual reproduction (or add a Vitest test when
   the fix justifies setting that up) and confirm it fails for the right reason before
   fixing.
4. **Fix the code.** Make the smallest change that addresses the root cause, preserve
   existing behaviour, and follow the surrounding style.
5. **Verify.** Run `pnpm build`, then run the dev/preview server and exercise the
   affected screen. For broader changes, walk through the checklist in
   `docs/development.md`.
6. **Record user-facing changes.** Update `README.md` and/or `docs/` when behaviour,
   commands or integration requirements change. There is no changelog file yet; if one
   is introduced, add an entry under `## Upcoming`.
7. **Stage, do not commit.** Stage only the relevant files and propose a compact commit
   message. Do not create the commit unless explicitly asked. Exception: minor
   documentation and maintenance changes (for example `AGENTS.md`, `docs/`, README typos)
   may be committed right away without approval.
8. **Mirror when needed.** Changes to the `poster` contract or option definitions may
   also belong in the webp-convert backend or WebP Express. Coordinate instead of
   silently changing the protocol.
9. **Comment the result on the issue when it is closed.** When the fix is committed with
   a `Closes #N` reference and pushed, post a comment with the fix in plain language, the
   verification performed, a workaround until release, and anything left to do in the
   backend or host plugin.

When writing in forums or on GitHub (issue comments, PR descriptions, discussions,
release notes, etc.), end the message with a brief disclosure that it was written with AI
and name the model used. Normally this is the last line. Example:

`_Written with AI assistance (model: SubQ Savant 1.4 Free, provider: opencode)._`

Commit messages are deliberately compact: a short imperative subject, a brief body only
when it adds context, and an issue reference such as `Closes #123`. End commit messages
with the same AI-assistance disclosure and model name.

Useful commands:

```bash
gh issue list --repo rosell-dk/webp-convert-filemanager
gh issue create --repo rosell-dk/webp-convert-filemanager --title "..." --body-file <file>
gh issue comment <number> --repo rosell-dk/webp-convert-filemanager --body-file <file>
```

## Architecture

Boot flow:

1. `index.html` loads `/src/main.js` (dev) or the built bundle.
2. `src/main.js` imports the global CSS, creates the Vue app, registers `floating-vue`
   (tooltips) and `vue-zoomer`, installs the mock backend if `window.wcfmoptions` is
   missing, then mounts `WCFM.vue` on `#webpconvert-filemanager`.
3. `src/WCFM.vue` is the root layout: a `splitpanes` view with the file tree on the left
   (`Files.vue` -> recursive `FileTree.vue` / `FileItem.vue`) and the properties pane on
   the right (`FileProperties.vue` for files, `FolderProperties.vue` for folders). A modal
   hosts `ConvertOptions2.vue`.

Data flow:

- `Poster.post(action, options, successCallback)` delegates to
  `window.wcfmoptions.poster(...)`. It has no request queue, cancellation or error UI of
  its own.
- `WCFM.vue` requests the root folder and tracks the selected file/folder.
- `FileProperties.vue` requests `info`, renders the original and converted variants
  (`Variant.vue` -> `ImageViewport.vue` -> `vue-zoomer`), runs `convert`, and handles
  `delete-converted`.
- `ConvertOptions2.vue` requests `conversion-settings`, then builds the form from the
  returned option definitions: `general` options, per-converter `unique` options and a
  PNG override form. `AutoUI.vue`/`AutoComponent.vue` render each `ui.component`, and
  `@rosell/js-expression` evaluates `ui.display` expressions against the `general` and
  `png` global contexts.
- `src/options.js` is a development fixture only, generated from
  `WebPConvert::getConverterOptionDefinitions()` by `scripts/generate-options.php`
  (`pnpm options:update <path-to-webp-convert-autoload.php>`). Do not hand-edit it. The
  production UI gets the same definitions from the backend at runtime.

Keep these invariants:

- The app must still work with the mock backend after your change (`pnpm dev`).
- Preserve the `poster` action names and response shapes unless you are intentionally
  changing the protocol, in which case update `docs/usage.md`, the mock and the host
  integrations together.
- Never use `v-model` on a component prop. Bind the prop and listen for
  `update:<prop>`, or use a local data/computed value. Vue 3.5 rejects this at compile
  time.
- `vue-zoomer` is a beta and `ImageViewport.vue` relies on its internals
  (`scale`, `translateX`, `tapDetector`, ...). Do not upgrade it casually; smoke-test the
  image viewer if you do.

## Repository layout

```text
index.html                    Vite entry page and mount element
vite.config.js                Vite config (ESM)
postcss.config.js             PostCSS nesting config (ESM)
src/
  main.js                     App bootstrap, plugin registration, dev mock
  WCFM.vue                    Root layout and selection state
  options.js                  Generated dev fixture of webp-convert option definitions
  options-schema.js           Legacy option schema data (no longer imported)
  options-ui.js               Byte-identical duplicate of options-schema.js (no longer imported)
  options-schema2.js          Older option schema experiment (no longer imported)
  autoui/                     Schema/UI-driven form renderer
  classes/                    Poster (backend bridge), SimpleMarkdown
  components/                 File tree/properties, conversion options, standard widgets
  components/old/             Dead legacy components; see before reusing
public/                       favicon
docs/                         Documentation and screenshots
```

`src/components/old/` is not imported by the app. Treat it as historical reference and
do not extend it.

## Coding conventions

- Vue 3 Options API is used throughout; match the surrounding component style.
- One component per file, PascalCase component filenames, 2-space indentation.
- Use scoped styles where the component already does; CSS nesting is supported through
  PostCSS.
- Prefer `const`/`let` in new code; old code still contains `var` and some dead branches.
- Use optional chaining (`?.`) where the existing code does.
- Keep console noise out of committed code; the existing `//console.log` comments are
  historical.
- Import third-party CSS from the package that owns it (for example
  `floating-vue/dist/style.css`), not a copy.
- Do not commit `node_modules/`, `dist/`, `.vite/`, coverage output or `*.local` files.
- Avoid speculative dependency upgrades. Major upgrades of runtime libraries need a
  rendered-app smoke test, not just a successful build.

## Testing notes

- There is no automated test suite yet. If you add one, Vitest + `@vue/test-utils` fits
  the stack; keep the mock backend usable from tests.
- `pnpm build` catches template/compiler errors (it already caught several
  `v-model`-on-prop mistakes when Vue was upgraded) but not runtime errors.
- Render smoke test: build, `pnpm preview --port 5200`, then run headless Chrome
  with `--dump-dom http://localhost:5200/` and check that
  `<div id="webpconvert-filemanager" data-v-app="">` contains rendered markup.
- Manual checklist: expand folders, select a file, open "Conversion options", convert,
  view the log, delete the conversion, hover a tooltip.
- The dev mock in `src/main.js` simulates a file where conversion fails (`/file2`), so
  error paths can be exercised without a backend.

## Documentation and release

- `README.md` - what the project is and the quick start.
- `docs/development.md` - install, run, build, test-run checklist, troubleshooting.
- `docs/usage.md` - embedding the app and implementing the `poster` backend contract.
- `docs/wcfm-screenshot*.png` - screenshots referenced by the README.
- There is no CI workflow yet (`.github/` only contains `FUNDING.yml`); a green local
  build plus smoke test is the best signal before pushing.
- The package is private. "Release" means tagging a commit for hosts such as WebP
  Express to consume; check with the maintainer before tagging.
