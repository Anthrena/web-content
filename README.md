# Anthrena web content

Markdown, YAML, menus, and blog posts for anthrena.com. The site design stays in the app.

Point an LLM at this folder and ask it to add or edit a page. It must follow the rules below. After the files are on the default branch, the site picks them up within about a minute. No app deploy is required.

## Layout

```
site.yaml                      Site name and locale
menus/brand.yaml               Header, header button, footer
pages/<slug>/page.yaml         Page title, path, and search description
pages/<slug>/index.md          Page words in Markdown
pages/desk/<slug>/             Nested Desk pages
collections/blog/<slug>/       One blog post per folder
assets/                        Editorial images
templates/page/                Copy this folder to start a new article page
preview.html                   Local preview of menus and pages
```

`site.yaml`:

```yaml
name: Anthrena
locale: en
```

## Edit an existing designed page

Home, Desk, legal, and company pages keep their current layout in the app. Change the words in that page’s `index.md`.

- Home: `pages/home/index.md`
- Desk: `pages/desk/index.md` and `pages/desk/<slug>/index.md`
- Privacy and Terms: `pages/privacy/index.md` and `pages/terms/index.md`
- About, Support, Careers, Docs, Contact, Partner: `pages/<slug>/index.md`

On a designed page, keep the section headings and their order. The layout places each section. Privacy and Terms are the page body itself.

Keep prices, row limits, and download tracking names as they are unless the request is to change them. Do not invent new limits.

## Add a new landing page

Example: a new menu item **New menu**.

1. Copy `templates/page/` to `pages/new-menu/`.
2. Set `pages/new-menu/page.yaml`:

```yaml
title: "New menu"
path: /new-menu
layout: article
tag: "New menu"
description: "One sentence for search results."
```

3. Write the page in `pages/new-menu/index.md`.
4. Add the menu item in `menus/brand.yaml`:

```yaml
- label: New menu
  href: /new-menu
```

The folder name, the path, and the menu `href` must match: `new-menu`, `/new-menu`, `/new-menu`.

## Page rules

- New article slugs: lowercase letters, numbers, and hyphens only. Example: `new-menu`.
- Nested folders use a slash in the slug. Example: `desk/charts` with `path: /desk/charts`.
- `path` must match the public address.
- `layout: article` is for a new landing page. Existing designed pages keep their own layout name (`home`, `desk`, `legal`, `about`, …).
- `title` and `path` are required.
- If a YAML value contains a colon, wrap it in quotes. `href: "/#how"` stays quoted.
- Page words live in `index.md`. Use Markdown headings, lists, links, and tables.
- Designed pages keep their layout. Edit the matching section in `index.md`; do not rename or reorder those headings.
- Do not put product screenshots or logos here. Those stay in the app.
- Editorial images go in `assets/`. Link them as `/content-assets/filename.png`.

## Reserved paths

Do not create a second folder for a path the app already owns:

`/`, `/desk`, `/studio`, `/viewer`, `/blog`, `/chat`, `/about`, `/contact`, `/partner`, `/pricing`, `/privacy`, `/terms`, `/support`, `/careers`, `/docs`, `/team`, `/content`, `/content-assets`

Edit the existing folder for that path.

`pages/blog/` is the blog index heading only. New posts go in `collections/blog/`.

Studio stays in the app. Do not add `pages/studio/`.

## Menus

`menus/brand.yaml` is the public header and footer.

- A new landing page needs a header or footer link, or people cannot find it.
- Keep existing product links (`/desk`, `/studio`, `/#how`) unless the request is to change the menu.
- Nested header items use `items`.

## Blog

Each post is a folder:

```
collections/blog/what-is-an-asbx-file/page.yaml
collections/blog/what-is-an-asbx-file/index.md
```

`page.yaml` needs `title`, `description`, and `publishedAt`. FAQ, dates, and the call to action stay in `page.yaml`.

## Preview

From this folder:

```
python3 -m http.server 4173
```

Open [http://localhost:4173/preview.html](http://localhost:4173/preview.html).

## Going live

Commit to the default branch. The public site reads this repo. The app does not need a rebuild for copy changes.
