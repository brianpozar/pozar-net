# pozar.net

Brian Pozar's personal website, published at <https://www.pozar.net> with GitHub Pages.

It is a small static site built with [Eleventy](https://www.11ty.dev). Every push to
`main` rebuilds and publishes it (see `.github/workflows/deploy.yml`).

## Preview on your computer

```bash
npm install
npm start
```

Then open <http://localhost:8080>. The page reloads as you save changes.

## Where things live

| To change | Edit |
| --- | --- |
| Home page | `src/index.njk` |
| About page | `src/about.md` |
| Resume | `src/resume.njk` |
| Social links, site description | `src/_data/site.json` |
| Colors, fonts, layout | `src/assets/css/site.css` |
| Header and footer | `src/_includes/base.njk` |
| Photo | `src/assets/img/` |

## Write a post

1. Copy `src/posts/example-draft.md` to a new file in the same folder. The file name
   becomes the address: `woodshop-dust-collection.md` is published at
   `/writing/woodshop-dust-collection/`.
2. Set the `title`, `date` and `description` at the top and write the post in Markdown.
3. Delete the `draft: true` line when it is ready, then commit and push.

Drafts show up in the local preview only. The Writing link in the menu and the
"Latest writing" section on the home page appear once the first post is published.
