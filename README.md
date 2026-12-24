# Christmas gift tags

Printable Christmas gift tags in three looks. Each PDF is one US Letter page of 20 tags (1.8 x 1.9 inches each, with a 0.2 inch gap between tags for cutting), drawn as line art in muted tones with no photos, so they print quickly on a home printer.

| Look | File |
|---|---|
| Art Deco | [Gift-tags-Art-Deco.pdf](Gift-tags-Art-Deco.pdf) |
| Charles Dickens | [Gift-tags-Dickens.pdf](Gift-tags-Dickens.pdf) |
| Renaissance | [Gift-tags-Renaissance.pdf](Gift-tags-Renaissance.pdf) |

Print on plain paper or card at normal quality, cut along the grey outline, and punch the hole marked at the top.

## Source

- `tag-ideas.html` holds all three looks. Open it in a browser to compare them. Add `?sheet=deco`, `?sheet=dickens` or `?sheet=ren` to get the 20-tag print page for one look.
- `gift-tags.html` is an earlier Art Deco-only page with three frame styles (`?look=1`, `2` or `3`).

To rebuild a PDF with Chrome:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer \
  --print-to-pdf=Gift-tags-Dickens.pdf "file://$PWD/tag-ideas.html?sheet=dickens"
```

## Also in this repo

- `ring-certificate/` — a drawn gift certificate for a diamond ring, in two versions: portrait with a tile border (`Ring-gift-certificate.pdf`) and a full-page landscape scene (`Ring-gift-certificate-SCENE.pdf`). Sources: `ring-certificate.html`, `ring-scene.html`.
- `gift-flyers/` — seven drawn one-page gift flyers (`Christmas-gift-flyers-DRAWN.pdf`). Source: `cartoon.html`.

Everything here is drawn in the page itself (inline SVG); there are no photos.
