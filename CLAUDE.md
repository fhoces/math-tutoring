# math-tutoring -- authoring conventions

A collection of kids' math course repos. This file documents what is not
derivable from the files themselves. It deliberately mirrors the *structure* of
`~/Desktop/sandbox/courses/` but NOT its tone or domain conventions.

```
math-tutoring/       (umbrella git repo: holds only README, CLAUDE.md, resources.md)
  ben-geometry/      (own git repo) geometry for Ben (11, has done Berkeley Math Circle)
  isa-math-play/     (own git repo) playful math for Isa (8)
  bmc-ben/           (own git repo, PRIVATE) best-of Berkeley Math Circle, non-geometry gems
  resources.md       shared, vetted outside-materials list
```

**Simple-umbrella layout.** `math-tutoring` is itself a git repo, but it tracks
ONLY the shared files (`README.md`, `CLAUDE.md`, `resources.md`, `.gitignore`).
Its `.gitignore` lists the three course folders so the umbrella never tracks
them. Each course is its **own** independent git repo under `fhoces`:
`ben-geometry` and `isa-math-play` are **public**; `bmc-ben` is **private**
because it holds Ben's actual (copyrighted) BMC handout PDFs as source material.
The umbrella is a public repo; its README links out to the three course repos. To change a course, commit inside that course's
repo, not the umbrella; the umbrella does not pin course versions.

## Audience (this is the big difference from the courses/ collection)

- These are for **children**, not an expert refreshing material. Write to a kid.
- **Ben (11)** has done BMC, so do not condescend: every topic ends at a real
  proof or a competition-flavored problem. He can handle rigor; he needs the
  hook first.
- **Isa (8)**: hands-on, very little reading, lots of doing and noticing. The
  grown-up reads the notes; Isa does the activity.
- Philosophy: **do before you read; the surprise is the hook; proof is the prize,
  not the homework.** See the collection `README.md`.
- There is **no fixed example domain** here (the courses/ ride-sharing rule does
  NOT apply). Use whatever makes the math vivid.

## Course directory structure (per repo)

- `README.md` -- why this course exists, how to use it, a modules table.
- `learning-plan.md` -- module-by-module breakdown: title, the hook, what gets
  built/proved, and the competition gem. The authoritative scope spec.
- `index.html` -- hand-written nav hub: links each `module-XX/slides.html` and
  its `worksheet.pdf`, with a status cell. Bootstrap-free, inline CSS,
  ~760px max-width, system fonts. GitHub link at the bottom.
- `module-XX/` directories, zero-padded.
- `.gitignore` -- ignore LaTeX build cruft (`*.aux *.log *.out *.synctex.gz`).

## Module structure: the concept -> show -> do trio

Every module has three artifacts, one per format:

- `concepts.md` -- **md**. The written reference and parent notes. This is the
  "what" and "why": the hook, the hands-on steps, the proof/idea, extensions, a
  competition gem, and a "For the grown-up" section. ~80-200 lines.
- `slides.Rmd` (xaringan) -> `slides.html` (+ `slides_files/`) -- **xaringan**.
  The "show": the deck a grown-up walks through with the kid. Rendered output is
  committed alongside the `.Rmd`.
- `worksheet.tex` -> `worksheet.pdf` -- **tex**. The "do": a printable
  student-facing sheet (the activity steps and the problems, room to draw, light
  or no answers). Committed alongside the `.tex`.

`concepts.md` is the source of truth; slides and worksheet are derived views of
it for two different uses (present vs. print).

## Rendering on this machine (important)

`pandoc` is NOT on PATH, but the quarto/RStudio bundle has one. Always render
xaringan with the env var set:

```sh
RSTUDIO_PANDOC=/Applications/quarto/bin/tools/aarch64 \
  Rscript -e 'rmarkdown::render("slides.Rmd", quiet=TRUE)'
```

(Machine is arm64; use the `aarch64` pandoc.) Verify it worked:
`rmarkdown::pandoc_available()` should be TRUE with the env var set.

LaTeX worksheets compile with **xelatex** (`/Library/TeX/texbin/xelatex`), run
twice for refs. To spot-check a rendered page visually, rasterize with
Ghostscript (`gs -sDEVICE=png16m -r150 ...`) and Read the PNG; `pdftotext` is
unreliable here.

## xaringan slide invariants

Every `slides.Rmd` opens with:

```yaml
---
title: "Module N: ..."
subtitle: "..."
output:
  xaringan::moon_reader:
    css: [default, default-fonts]
    nature:
      highlightStyle: github
      highlightLines: true
      countIncrementalSlides: false
      ratio: "16:9"
---
```

CSS chunk near the top:

```css
.remark-code, .remark-inline-code { font-size: 80%; }
.remark-slide-content { padding: 1em 2em; }
```

## House rules

- **No em-dashes** anywhere in materials (kids read these; also the global style
  rule). Use commas, colons, parentheses, semicolons, or two sentences.
- **Verify the math.** Geometry facts must be correct. Known gotcha: the regular
  pentagon IS compass-and-straightedge constructible; the regular heptagon and
  trisecting a general angle are NOT. Do not tell a kid something false-but-tidy.
- Geometry figures: prefer real generated figures (TikZ in the tex, or
  R-generated SVG/PNG) over ASCII when a module graduates from draft. ASCII
  placeholders in `concepts.md` are fine while drafting.
- Keep the two tracks cross-linked where the math rhymes (Isa's snowflake
  six-fold symmetry <-> Ben's compass hexagon; Isa's tiling blocks <-> Ben's
  tilings module).
