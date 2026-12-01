# Website V3 — update notes

Back up any locally edited source files before extracting the ZIP into your existing repository. This update replaces `_quarto.yml`, `index.qmd`, `styles.css`, `research.qmd`, `publications.qmd`, `about.qmd` and `cv.qmd`. It adds `assets/profile.jpg` (a neutral initials placeholder). It does not replace `software.qmd`, `.gitignore`, `README.md`, or `.git/`.

## Add your photo
Replace `assets/profile.jpg` with your own JPEG (preferably a high-quality head-and-shoulders portrait). Keep the name and extension exactly the same. In `index.qmd`, update the image alt text to `Portrait of Subhashis Natua`. Do not upload a full-resolution original containing private GPS metadata; use an exported, resized JPEG without location metadata.

## Add news
In `index.qmd`, find `News and Updates`. Each year is a `sn-news-year` block. Copy an existing `<li>` line and edit the date and text. Newest known dates go first; entries without an exact month/day are grouped under Year highlights. To add a year, copy a full year block and insert above the previous year.

## Preview
From the repository: `quarto preview`. This revision retains the V2 Quarto layout. A local browser reconstruction was tested; native Quarto rendering must be verified on your Mac. Publication metadata and CV dates were taken from your supplied CV, not independently verified. Unpublished manuscripts, journal review status and reference contacts are intentionally omitted. No CV PDF is included.
