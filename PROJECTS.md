# Maintaining the project gallery

Each insignia represents a repository. All projects have equal visual weight, with no ranks, scores or award positions. The order in `projects.json` controls only the reading order of the gallery.

To add or reorder a project, edit that file and run:

```sh
python3 scripts/build_projects.py
```

The generator rebuilds the SVGs and the README section between `PROJECTS:START` and `PROJECTS:END`. It uses Python's standard library, requires no API credentials, and leaves the rest of the README untouched. Projects are grouped in rows of three, with proportional image widths that fit the GitHub profile column. The “Explore all repositories” link also leads to projects that do not yet have an insignia.

Use verified descriptions and source links. Keep `summary` brief enough for one line and `stack` to a few technologies. For a project still being planned, use `status` in place of `stack`. New drawings can be added to `frame()` in the generator. Each emblem has its own animation and a static fallback for reduced motion.

ARGUS uses an animated GIF. After editing its artwork, run `python3 scripts/build_projects.py --export-gifs` with ImageMagick installed. Its SVG shows the discovered vulnerability for readers who prefer reduced motion.

The current selection uses public repository code and documentation. DevReview AI is identified as a hackathon prototype because the structural and source-code analysis functions are placeholders. FirebaseForms uses Swing forms and Firebase Realtime Database operations.

Visual inspiration: the idea of clickable project crests in [Gustavo Martins's profile](https://github.com/gustavomartins-dev). The pixel drawings here are original and use this profile's existing palette.

Technology labels include static 16×16 pixel icons embedded by `scripts/technology_icons.py`. When adding a new technology, add its source SVG under `assets/icons/`, add its name to `ALIASES`, and regenerate its pixel version with `scripts/build_pixel_icons.py` (requires `fonttools`). Record third-party sources and licenses alongside the existing icons. The generated assets are embedded at build time, so the profile does not load icons from an external service.
