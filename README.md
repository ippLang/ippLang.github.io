# ippLang.github.io

Website of the i++ language, served by GitHub Pages at <https://ipplang.github.io/>.

| Path | Content |
|---|---|
| `index.html`, `home.css` | Main page; leads to the guide and to the wiki |
| `guide/` | i++ Language Guide (for people who write i++) |
| `wiki/` | i++ Developer Wiki (for people who work on the compilers; so far mainly about the Java version) |
| `_docs/` | Design notes for this website; not published (GitHub Pages skips folders that start with `_`) |

The pages are static HTML without a build step. The frame of each guide page is built by `guide/layout.js`;
the wiki uses an adapted copy, `wiki/layout.js`. Both wiki and main page reuse `guide/guide.css`.

Two compilers for i++ are in development: the Java version, also called the reference compiler, in
[ippLang/CompilerInfrastructure](https://github.com/ippLang/CompilerInfrastructure), and the LLVM version in
[ippLang/ipp-llvm](https://github.com/ippLang/ipp-llvm/tree/ipp-reference). The i++ specification is binding for the
language in both; it is in the repository of the Java version. For how a compiler is built, the design of that compiler
is binding. Guide and wiki only explain.
