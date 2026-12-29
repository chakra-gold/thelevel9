# thelevel9

### using githubAPI + Vue.js

A single static page: type a GitHub username, press Enter or **Search**, and the page lists that user's public repositories from the GitHub API (`GET https://api.github.com/users/<user>/repos`) in a table with project, private flag, URL, description and language. Clicking the **Lang** header toggles the sort by language. An unknown user shows an error message.

## Recap (2019)

- **15/10/2019**: all four commits on the same day: the page (`index.html`, `app.js`, `style.css`), this README, and the removal of a results file from the repository.
- **Status:** stopped, no commits since 15/10/2019.

## Stack

- Vue 2 (`new Vue`, loaded from the jsDelivr CDN without a pinned version) and axios, both from CDNs
- Bootstrap 4.1.3 from CDN, plus `style.css`
- No build step, no dependencies to install

## Running

Open `index.html` in a browser, or serve the folder with any static server, for example:

```bash
python3 -m http.server 8000   # http://localhost:8000
```

Note: `https://cdn.jsdelivr.net/npm/vue` has no version, so it now loads the latest Vue (3.x), where `new Vue(...)` no longer exists. The page was written for Vue 2; pinning `vue@2` in `index.html` is probably needed to run it today (not tested).

History: [CHANGELOG.md](CHANGELOG.md).
