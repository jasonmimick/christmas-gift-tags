# christmas-gift-tags

Printable Christmas gift tags, public on GitHub. Static HTML with inline SVG drawings; no build step, no dependencies.

- `tag-ideas.html`: three looks (`deco`, `dickens`, `ren`), ten drawings each. Without a query it is a review page; `?sheet=<look>` renders one US Letter page of 20 tags (each drawing twice).
- `gift-tags.html`: earlier deco-only page, `?look=1|2|3`.
- PDFs are built with headless Chrome `--print-to-pdf` (command in README.md).
- Drawings sit in a 100 x 100 box inside `art(P)`; `P` is the look's palette. Tag frames are in `LOOKS`.
- Keep it easy to print: vector only, light fills, white paper, no photos.
- The repo is public: do not add photos from the web or anything personal.
