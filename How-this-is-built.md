# How this is built

The pages in `docs/` are the source. The [site](https://chiefgyk3d.github.io/ProjectPlus-Without-The-Bullshit/), this wiki, the mind map and the flashcards are all generated from them.

| Output | Built by |
| --- | --- |
| [Site](https://chiefgyk3d.github.io/ProjectPlus-Without-The-Bullshit/) | `mkdocs build --strict` |
| Mind map | `scripts/build_mindmap.py` |
| Flashcards | `scripts/build_anki.py` |
| [PDF](https://chiefgyk3d.github.io/ProjectPlus-Without-The-Bullshit/ProjectPlus-PK0-005.pdf) | `scripts/build_pdf.py` (WeasyPrint), deployed with the site |
| This wiki | `scripts/gen_wiki.py`, published by `.github/workflows/wiki.yml` |

**Do not edit the wiki.** Every publish replaces every page. Edit `docs/`, open a pull request, and the wiki follows when it merges to `main`.

CI regenerates the mind map and the flashcards and fails if they are stale, and fails if the wiki generator finds a link it cannot resolve. All of it comes from [git-your-ship-together](https://github.com/ChiefGyk3D/git-your-ship-together). Source: [ChiefGyk3D/ProjectPlus-Without-The-Bullshit](https://github.com/ChiefGyk3D/ProjectPlus-Without-The-Bullshit).
