# THRIVE Literature Review Site

A prebuilt static deployment of the THRIVE literature-review interface. The default `gh-pages` branch contains `index.html` and bundled JavaScript/CSS in `assets/`, rather than the editable source project.

## Local preview

Requires Git, Python 3, and a modern browser. The generated HTML uses absolute URLs beginning with `/thrive-search/`, so serve it from a parent directory:

```bash
git clone https://github.com/siaslas/thrive-search.git
python3 -m http.server 8000 --bind 127.0.0.1
```

Run the server in the directory **containing** the cloned `thrive-search/` folder, then open <http://localhost:8000/thrive-search/>. Stop with Ctrl+C. Use the interface to browse/search the literature review; any remote services referenced by the bundle also need to be available.

## Development and deployment

There is no `package.json`, source tree, dependency lockfile, or build/test command on this branch. To make maintainable feature changes, obtain the original source project, build it there, and publish the generated output here. Manually changing minified bundles is difficult to maintain.

The HTML references `/thrive-search/logo_fci.svg`, which is absent from this branch; the favicon may return 404. Hosting must preserve the `/thrive-search/` base path or rebuild the site with another base path.
