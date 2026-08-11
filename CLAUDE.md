# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.

## What this repo is

`web1` is a small **static HTML personal site** — a Korean-language photo
journal / love-letter site called **NANAJIN** ("나나진"). Content is written
in Korean; page titles and image filenames also use Korean.

There is **no build step, no package manager, no framework, no tests, no
CI**. Every deliverable is a plain `.html` file plus JPG assets served
straight from the repo root. Anything that looks like an app scaffold
(node/webpack/etc.) is out of scope — don't introduce one without asking.

## Layout

Everything lives at the repo root — there are no subdirectories.

```
index.html           NANAJIN_TOUR landing page (links to instagram, band, etc.)
1.html               NANAJIN_NANA — the main content page: photo gallery by
                     year (2015–2021), embeds Google Analytics, Disqus, Tawk.to
2.html               NANAJIN_JINI — a hand-written Korean letter, text only
3.html               Copy of index.html (title "NANAJIN_TOUR")
4.html               Copy of index.html (title "NANAJIN_TOUR")
cheakbox             Tiny HTML snippet with three <input type="checkbox">.
                     Filename is a typo of "checkbox"; extension is missing.
README.md            One line: "# web1"
*.jpg / *.JPG        Photos referenced by 1.html, grouped by year in filenames
                     (Korean prefixes: "2015년", "2017년 결혼", "4주년", …)
coding.jpg           Hero image used on index.html
NANA.jpg, NANA S.jpg Portrait images used on 1.html
```

`3.html` and `4.html` are byte-identical to each other and near-identical
to `index.html`. Treat them as accidental duplicates unless the user
says otherwise — don't refactor them into a shared template without
confirmation.

## Running / previewing

Open any `.html` file directly in a browser, or serve the repo root:

```
python3 -m http.server 8000    # then visit http://localhost:8000/
```

That's the whole dev loop. No install, no watcher, no lint.

## Conventions (as they exist today)

The existing code is intentionally simple/old-school HTML. When editing,
**match the surrounding style** rather than modernizing silently:

- `<title>` appears **before** `<!doctype html>` (not inside `<head>`).
  Unusual, but consistent across every page — keep it that way unless
  the user asks for a cleanup.
- Presentation uses deprecated HTML: `<font size="…" color="…">`,
  `align=`, `bgcolor=`, `border=`, inline `width="30%"` on `<img>`,
  and a `<style>` block that only sets `h1 { text-align: center; }`.
- Links use `target="blank"` (not `_blank`). Preserved from the
  original; don't rewrite en masse.
- Korean text is UTF-8; both `<meta charset="utf-8">` and
  `<meta http-equiv="Content-type" …>` are set in every `<head>`.
- Filenames contain spaces and Korean characters (e.g.
  `2020태안 (2).jpg`). URL-encode them when linking; don't rename
  assets — the existing pages reference them verbatim.
- Image tags use lowercase `.jpg` in `src=` even when the file on disk
  is uppercase `.JPG` (e.g. `IMG_7692.jpg` vs `IMG_7692.JPG`). Case
  matters on Linux/GitHub Pages hosting — if a picture 404s in
  production, that mismatch is almost always why. Fix by matching the
  `src=` to the on-disk casing.

## Known quirks and bugs (don't "fix" unprompted)

Several of these are wrong but shipped; flag them if you touch the
surrounding code, but don't sweep them up as a drive-by:

- `1.html`: `gtag('js', newDate());` should be `new Date()` — the
  space is missing, which throws at load time. Also the GA tag id
  `UA-G4C8BFJXQ5` looks like a placeholder.
- `1.html` references `IMG_8939.mp4` in a `<video>` tag, but the file
  isn't in the repo.
- `1.html` references `2015년.jpg` / `2015년1.jpg` (lowercase `.jpg`)
  but the on-disk files are `2015년.JPG` / `2015년1.JPG`.
- Several `<p>` and `<font>` tags are unclosed or mis-nested (e.g. the
  `<p style="margin-top:40px;"` on `2.html` never closes its opening
  tag). Browsers render it, but validators complain.
- `index.html` / `3.html` / `4.html` contain `<td span style=color:white"`
  — missing opening quote, `span` used as an attribute name.
- `2015년 통영 (2).jpg` sits at the repo root as a **9.6 MB** file — the
  largest asset. If the site ever moves to a host with a size cap,
  this one is the first to shrink.
- `cheakbox` is misspelled and has no extension, so GitHub Pages won't
  serve it as HTML. Rename to `checkbox.html` if the user wants it
  live.
- `혼인시고` in the 2019 section is a typo of `혼인신고` (marriage
  registration). Content, not code — leave unless the user asks.

## Git workflow for this session

- Remote: `https://github.com/parksungjin00/web1`
- Default branch: `main`
- Work branch for this session: `claude/claude-md-docs-pf0q8c`
- Commit history is small and informal (`"Add files via upload"`,
  `"frist ver."`). Keep new messages short and descriptive; you don't
  need to match the existing prose.
- Push with `git push -u origin claude/claude-md-docs-pf0q8c`.
- **Never** open a PR unless the user asks.
