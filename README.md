# Anthrena web content

Words, menus, and page settings for anthrena.com. The site design stays in the app.

## Edit a page

Each page is a folder:

```
pages/research/page.yaml
pages/research/index.md
```

`page.yaml` holds the title, path, and search description. `index.md` holds the words under the heading. If a line contains a colon, wrap the value in quotes.

## Menus

`menus/brand.yaml` is the main header and footer.

## Blog

Each post is a folder under `collections/blog/`:

```
collections/blog/what-is-an-asbx-file/page.yaml
collections/blog/what-is-an-asbx-file/index.md
```

A new folder with those two files becomes a new post. FAQ, dates, and the call-to-action live in `page.yaml`.

## Images

Put editorial images in `assets/`. In Markdown, link them as `/content-assets/filename.png`.

Product art such as logos and Desk screenshots stays in the app.

## Going live

Commit to the default branch. The site picks up the change within about a minute. No app deploy is required.
