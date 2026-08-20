# Pumpkins.food — Landing Page

A single self-contained landing page. No build tools, no dependencies.

## Files

- `index.html` — the entire site (HTML, CSS, and JS in one file)
- `images/` — put your photos here

## How to edit content

Open `index.html` and find the `CONFIG` object near the top of the
`<script>` tag (search for `const CONFIG`). Every piece of text on the
page — nav, hero copy, the "known for" tiles, gallery captions, contact
details — is a field there. Change a value, save, refresh.

Nothing below the line that says `RENDER (do not edit)` needs to change.

## Adding your photos (5 image slots)

1 hero image + 4 gallery slots. To add one:

1. Drop the image file into `images/` (e.g. `images/hero.jpg`).
2. In `CONFIG`, point the matching field at that path:
   - `hero.image: "images/hero.jpg"`
   - `gallery.items[0].image: "images/gallery-1.jpg"`, and so on.
3. Leave a slot's `image` as `""` and you'll see a labeled placeholder
   box instead of a broken image.

Suggested sizes: hero ~1200×960px, gallery ~600×600px (square).

**A note on the source photo:** the Google search result this site was
built from included a link to a Google-hosted photo thumbnail
(`lh3.googleusercontent.com/...`). Those links are session-based and can
stop working at any time, so one wasn't wired into the page. Pull real
photos from the Pumpkins.food Instagram (@pumpkins.food) or your own
camera roll instead, so they don't disappear later.

## Putting it on GitHub

1. Create a new repo and upload this whole folder (`index.html`,
   `images/`, this README).
2. Edit `CONFIG` directly in GitHub's web editor if you don't want to
   work locally — commit the change and you're done.
3. Turn on **GitHub Pages** in the repo's Settings → Pages, pointing at
   the `main` branch, for a free live URL.
