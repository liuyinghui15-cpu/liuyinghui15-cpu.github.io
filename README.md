# Yinghui Liu — Personal Archive

A responsive editorial homepage for GitHub Pages: a personal masthead, an annotated group portrait, album covers, a film contact sheet, and coffee print studies. The first chapter is a Projects section that links to a personal project and a team project.

## Projects

- **VIVARIUM · 粒子生命实验室** — personal project. [Live demo](https://liuyinghui15-cpu.github.io/vivarium/) · [Source](https://github.com/liuyinghui15-cpu/vivarium)
- **BAYMUSE · 湾觅 Campus Radar** — team project with 农夫小组. [Team release](https://github.com/liuyinghui15-cpu/campus-radar/releases/tag/v1.0.0) · [Walkthrough](https://liuyinghui15-cpu.github.io/projects/baymuse/) · [Source](https://github.com/liuyinghui15-cpu/campus-radar)

The BAYMUSE walkthrough lives on this site at `projects/baymuse/` and uses synthetic fixture-mode captures from the team's project documentation. The VIVARIUM page is served by the pages build of its own repository.

## Local preview

Open `index.html` directly in a browser, or serve this folder locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish folder

This folder contains only the files required by the page:

- `index.html`
- `README.md`
- `assets/albums/` — album artwork used on the page
- `assets/film/` — film photographs used on the page
- `assets/coffee-prints/` — coffee artwork used on the page
- `assets/projects/` — optimized project captures used by the Projects chapter and the BAYMUSE walkthrough
- `assets/portrait-middle-collage-torn.webp` — main portrait, with PNG fallback
- `assets/fonts/` — local display fonts and their license
- `projects/baymuse/index.html` — a static walkthrough of the team project

All photographs and album artwork were supplied by the site owner. The BAYMUSE captures are synthetic fixture-mode images from the team's documentation. Confirm public distribution rights before publishing this folder.
