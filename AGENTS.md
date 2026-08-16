# AGENTS

## Cursor Cloud specific instructions

This repository is **documentation-only**. It contains a set of Chinese-language
markdown guides (`美股指南（*）*.md`) about investing in US stocks, a `README.md`
index, and referenced screenshots under `images/`. There is no application
source code, package manager manifest, build system, automated tests, or lint
configuration.

Practical implications for future agents:

- There is nothing to install, build, or unit-test. The update/setup script is a
  no-op; do not add a package manager step (there is no `package.json`,
  `requirements.txt`, lockfile, etc.).
- The "product" is the rendered documentation. To preview a guide locally, render
  a markdown file to HTML and serve the **repository root** so the image links
  resolve. Note the docs reference images with root-absolute paths
  (e.g. `![](/images/6-1.png)`), so a server whose document root is the repo root
  is required — opening the generated HTML via `file://` will show broken images.
  Example ephemeral preview (does not modify the repo):
  - `npx --yes marked -i "美股指南（六）加密入金.md" -o /tmp/body.html`
  - wrap `/tmp/body.html` in a UTF-8 HTML document written to the repo root
  - `python3 -m http.server 8080` from the repo root, then open
    `http://localhost:8080/<generated>.html`
- All files are UTF-8 with CJK content; ensure any generated HTML declares
  `<meta charset="utf-8">` or Chinese text will be garbled.
