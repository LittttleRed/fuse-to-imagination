# Fuse-to-Imagination

Research project website for **Fuse-to-Imagination: Geometrically Grounded Progressive Spatial Reasoning**.

The website contains a responsive publication header and teaser figure with a centered caption. The author order, affiliations, and corresponding-author marks follow the supplied `workplace/author.tex`.

## Preview

This is a static website with no dependencies or build step. From the repository root:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000>.

## Editing

- `index.html`: publication title, authors, affiliations, and resource placeholders.
- `static/css/index.css`: typography, spacing, and responsive layout.
- `static/images/page_teaser.webp`: web preview of the teaser; clicking it opens `page_teaser.pdf` at full resolution.
- `workplace/`: local source materials, deliberately excluded from Git.

The arXiv and Code links are placeholders inside a `hidden` navigation element. Once the real URLs are available, replace their `href` values, remove `aria-disabled` and `tabindex`, and remove `hidden` from the navigation element.

The teaser is exported from `workplace/page_teaser.pdf` at 3200 pixels wide, using PyMuPDF and Pillow to create a quality-94 WebP preview. When updating it, replace both the preview and the public PDF in `static/images/`.

## Design reference

The visual direction follows the [GCA project website](https://gca-spatial-reasoning.github.io/) and its [Nerfies](https://github.com/nerfies/nerfies.github.io) template lineage. The HTML and CSS in this repository are newly implemented for this project.
