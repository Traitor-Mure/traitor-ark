# Memory Ark site scaffold — start here (Dec. 29, 2026, v2)

Files only. Nothing here is published, and nothing touches Ricky's GitHub until Ricky puts it there.

## What changed from the first scaffold (same day)
- Every chapter is now its own page (sidebar + Previous/Next through the life, like a book). ADITUS 2005 and Sullivan and Associates 2006 are separate chapters again, as Ricky listed them.
- Each chapter links the year arcs already told (`1-Life by Year/YEAR-EVENT.txt`, names checked against the Dec. 24, 2026 archive copy; live GitHub not checked).
- Pencil edit button on every page (`repo_url` + `edit_uri` in mkdocs.yml): click it, GitHub opens that page's file in its editor, save, site rebuilds. Only repo-access holders can save; the public can only read.
- Build tested locally Dec. 29, 2026: `mkdocs build --strict` passes, CNAME lands at site root.

## Before you drop this into the live repo — read this
The live repo root already has `index.html`, `CNAME`, and `README.md` (Dec. 24 archive copy). This scaffold does not overwrite any of those — there is deliberately no README.md and no index.html in it. But:

1. Unzip first. GitHub cannot use the zip itself. Upload the *contents* (mkdocs.yml, docs/, .github/) to the repo root.
2. Uploading alone changes nothing on memory-ark.com. The workflow builds a `gh-pages` branch; the site switches only when you change Settings → Pages → Source to `gh-pages`.
3. That switch replaces the current memory-ark.com homepage with this scaffold, which is still mostly empty. Do not flip it until the chapters are filled enough — or test first in a copy/fork repo with no custom domain.
4. Rollback is one setting: Settings → Pages → Source back to `main`. Nothing is deleted by switching.
5. Keep `docs/CNAME` as memory-ark.com in Ricky's repo. Anyone copying the framework changes or deletes it in their copy.

## Editing after it is live
Pencil button on a page → edit the text file in GitHub → Commit → workflow rebuilds → live in a minute or two. Rename a chapter in two places: its file in docs/ricky/ and the contents list in mkdocs.yml.

## Known limit
The build tool printed Dec. 29, 2026: Material for MkDocs reaches end of life May 5, 2027, security fixes until then, successor named Zensical using the same mkdocs.yml. The files are plain Markdown either way — content is not locked to the theme.
