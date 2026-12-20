# victorhugo.dev

Personal site built with [Hugo](https://gohugo.io/) and the [hugo-neso](https://github.com/babeneso/hugo-neso) theme (pinned to commit `b8604d1`). It has an English version (`/`) and a Portuguese version (`/pt/`).

## Requirements

| Tool | Tested version | Notes |
|------|----------------|-------|
| Hugo **extended** | 0.172.3 | The theme requires `>= 0.150.0` and uses `css.TailwindCSS`, so the *extended* edition is required. |
| Node.js | 26.x (npm 11) | For Tailwind CSS 4 and the dependencies in `package.json`. |

Check your installation:

```bash
hugo version   # should say "extended"
node -v
```

If you don't have Hugo, on macOS run `brew install hugo`. On other systems, use the official Hugo installer (extended edition).

## Running locally

### 1. Clone the repository

```bash
git clone <REPOSITORY-URL> victorhugo.dev
cd victorhugo.dev
```

### 2. Install the theme (`hugo-neso` submodule)

The theme is a Git submodule registered in `.gitmodules`: source `https://github.com/babeneso/hugo-neso.git`, pinned to commit `b8604d156ffe43604c9abefe7d94ac47fd4a23ef` (`v0.1.2-2-gb8604d1`).

```bash
git submodule update --init --recursive themes/hugo-neso
```

Verify that it is on the correct commit:

```bash
git submodule status
```

The output should start with `b8604d156ffe43604c9abefe7d94ac47fd4a23ef themes/hugo-neso`. A `-` at the start means the submodule was not initialized. A `+` means the folder is on a different commit; run the command above again.

Notes:

- The command needs internet access to GitHub.
- If `themes/hugo-neso` already contains files that do not come from the submodule, the command fails. Empty the folder before running it.
- If you cloned with `git clone --recurse-submodules <REPOSITORY-URL>`, this step is already done.

### 3. Install Node dependencies

```bash
npm ci
```

Use `npm ci` (not `npm install`) so that `package-lock.json` is respected. `npm install` can rewrite the lockfile and the version ranges in `package.json`. This installs Tailwind CSS 4 and `@tailwindcss/typography`. A warning about `@parcel/watcher` and `install-scripts` is normal and does not stop the site from working.

### 4. Start the development server

```bash
npm run dev
```

Open <http://localhost:1313/> (English) or <http://localhost:1313/pt/> (Portuguese). The server reloads the page when you save changes. To stop it, press `Ctrl+C`.

### 5. Build the static site

```bash
npm run build
```

The output goes to `public/` (ignored by Git). This command uses `--gc --minify --cleanDestinationDir`.

## Creating content

```bash
hugo new content <path>/<name>.md
```

The `archetypes/default.md` archetype creates the file with `draft = true`. Drafts are not included in `npm run build`. To preview them in the development server, use `hugo server -D`, or set `draft` to `false` when you want to publish.

## Project structure

```
.
├── archetypes/        # Templates for hugo new
├── content/           # English pages (_index.md, search.md) and Portuguese page (_index.pt.md)
├── static/            # Files copied as-is (favicon, profile image, CNAME)
├── themes/hugo-neso/  # Theme (submodule, see step 2)
├── hugo.toml          # Hugo configuration: languages, menus and theme parameters
└── package.json       # npm scripts and Tailwind dependencies
```

## Troubleshooting

**`error calling Concat: TAILWINDCSS: ... "tailwindcss" is not whitelisted`**
Hugo blocks external programs that are not listed in `security.exec.allow`. `hugo.toml` already includes `^tailwindcss$` in that list. If the error comes back, check that the `[security]` block in `hugo.toml` has not been modified.

**Every page returns 404 on localhost:1313**
The `themes/hugo-neso` folder is probably empty. Hugo starts without errors but has no layouts, so it renders no pages. See step 2.

**Tailwind errors or missing CSS**
Run `npm ci` before `npm run dev` or `npm run build`.

**`WARN deprecated: ...` warnings**
The warnings from `hugo.toml` are already fixed (`locale` and `label`). Four warnings remain, coming from the theme's templates (`.Language.LanguageCode`, `.Language.LanguageDirection`, `.Language.LanguageName`, `.Page.IsNode`). They do not block the build and will go away when the theme is updated.
