# Kutay’s portfolio

[View the site](https://mkebiclioglu.github.io/) · [GitHub profile](https://github.com/mkebiclioglu/mkebiclioglu)

The page lives in [index.html](index.html). It includes the styles, navigation, work history and project links. The headshot and favicon live in [images/](images/).

## Preview a change

From the repository root, run this command with Python 3.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/). Check the navigation and project links at both phone and desktop widths. The colors follow the system’s light or dark setting.

## Files for AI assistants and crawlers

- [llms.txt](llms.txt): a short summary with links, following [llmstxt.org](https://llmstxt.org/).
- [index.md](index.md): the full page as Markdown.
- The JSON-LD block in the `<head>` of index.html describes the person and projects for search engines.
- [robots.txt](robots.txt) and [sitemap.xml](sitemap.xml) allow all crawlers, AI crawlers included.

Keep these in step with index.html when the page changes, and update the `lastmod` and `dateModified` dates.

## Publish

Push to `master` to update GitHub Pages. There’s no build step. When changing the introduction, update the page title, description and Open Graph tags in the same file so shared links match the page.
