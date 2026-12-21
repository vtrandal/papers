# Papers

Published papers by Vincent Randal.

## The Remnant of Jacob: God's Promises to Israel and His Mercy to the World

- [Read online](The-Remnant-of-Jacob.html) (best for phones and for listening)
- [Read the PDF](The-Remnant-of-Jacob.pdf)
- [LaTeX source](The-Remnant-of-Jacob.tex)

God's promises to Israel belong to Israel's remnant, the seed of Jacob saved after the fulness of the Gentiles, and the body of Christ receives God's mercy, not Israel's promises. Appendices address the prosperity gospel and the Lord's words "Moses wrote of me." Scripture is quoted from the King James Version.

## How the files are built

Edit only the LaTeX source. On every push to `main`, GitHub Actions
(`.github/workflows/build.yml`) compiles each paper's PDF, generates its
HTML edition with `tools/tex2html.py`, and commits both back to `main`.

## Versions

The version and date on each paper's cover and footer come from git, not
from the source file:

- Tag a commit to name a version: `git tag -a v1.1 -m "v1.1" && git push origin v1.1`.
  The cover then reads `v1.1`, and the PDF and HTML are attached to a
  GitHub Release for that tag.
- Commits after a tag read like `v1.1-2-g1a2b3c4`: 2 commits after v1.1,
  at commit 1a2b3c4.
- A local build outside GitHub Actions reads `draft` with that day's date.
