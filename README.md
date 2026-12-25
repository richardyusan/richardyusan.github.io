<h1 align="center">richardyusan.github.io</h1>

<p align="center">
  Personal site of Richard Yusan, with a project list that updates itself.<br>
  Built on the <a href="https://github.com/academicpages/academicpages.github.io">Academic Pages</a> Jekyll template.
</p>

<p align="center">
  <a href="https://richardyusan.github.io/"><img alt="Open the site" src="https://img.shields.io/badge/open-richardyusan.github.io-2ea44f"></a>
  <a href="https://github.com/richardyusan/richardyusan.github.io/actions/workflows/jekyll.yml"><img alt="Deploy" src="https://github.com/richardyusan/richardyusan.github.io/actions/workflows/jekyll.yml/badge.svg"></a>
  <img alt="built with: Jekyll" src="https://img.shields.io/badge/built%20with-Jekyll-CC0000?logo=jekyll&logoColor=white">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue"></a>
</p>

<p align="center">
  <a href="#how-the-project-list-stays-in-sync">Project list</a> ·
  <a href="#editing">Editing</a>
</p>

## How the project list stays in sync

- `.github/workflows/jekyll.yml` runs `scripts/fetch_repos.py` before every build. It writes all public repos to `_data/repos.json`.
- The workflow runs on every push, every 6 hours, and on demand (**Actions → Deploy → Run workflow**).
- `_includes/repo-cards.html` renders that data. In the browser it also refreshes live from the GitHub API, so a new repo shows up right away.
- GitHub turns off scheduled workflows after 60 days without a commit. To prevent that, the scheduled run commits the refreshed `_data/repos.json` when the last commit is more than 30 days old.
- To hide a repo, add its name to `SKIP` in `scripts/fetch_repos.py`.

## Editing

- Sidebar / site info: `_config.yml`
- Home page: `_pages/about.md`
- CV: `_pages/cv.md`
- Menu: `_data/navigation.yml`
- Publications, talks, teaching, blog: add Markdown files to `_publications/`, `_talks/`, `_teaching/`, `_posts/`. For talks, teaching and blog, also remove `published: false` from the matching file in `_pages/` (the blog is `year-archive.html`) and add the page back to the menu.
- Formulas: add `mathjax: true` to a page's front matter to load MathJax on it.
