# ippLang.github.io

Website of the i++ language, served by GitHub Pages at <https://ipplang.github.io/>.

| Path | Content |
|---|---|
| `index.html`, `home.css` | Main page; leads to the guide and to the wiki |
| `guide/` | i++ Language Guide (for people who write i++) |
| `wiki/` | i++ Developer Wiki (for people who work on the reference compiler) |
| `_docs/` | Design notes for this website; not published (GitHub Pages skips folders that start with `_`) |

The pages are static HTML without a build step. The frame of each guide page is built by `guide/layout.js`;
the wiki uses an adapted copy, `wiki/layout.js`. Both wiki and main page reuse `guide/guide.css`.

The binding documents for the language and the compiler are in
[ippLang/CompilerInfrastructure](https://github.com/ippLang/CompilerInfrastructure): the i++ specification and
the design of the reference compiler. Guide and wiki only explain.
