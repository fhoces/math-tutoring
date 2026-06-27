# Math, for Ben and Isa

A growing collection of materials to get the kids excited about math.

Three course repos, one idea:

- **ben-geometry** ([repo](https://github.com/fhoces/ben-geometry)) -- Ben (11)
  is working through geometry. He has done Berkeley Math Circle, so his materials
  don't shy away from real proofs. The path climbs on purpose: first you *see* it
  and build it with your hands, then you *prove* it, then you use it to crack a
  competition-style problem.
- **isa-math-play** ([repo](https://github.com/fhoces/isa-math-play)) -- Isa (8)
  gets playful, hands-on activities. Lots of doing, very little reading. Several
  activities quietly connect to what Ben is doing (snowflakes and hexagons,
  blocks that tile), so it feels like one shared project.
- **bmc-ben** ([repo](https://github.com/fhoces/bmc-ben), private) -- best-of
  Berkeley Math Circle, the non-geometry gems (pigeonhole, invariants, counting),
  reworked into our module format. Also for Ben. Private because it holds Ben's
  actual BMC handout PDFs as source material.

## How this is organized

This `math-tutoring` repo is an **umbrella**: it tracks only the shared files you
are reading now (`README.md`, `CLAUDE.md`, `resources.md`). Each course is its
**own** independent git repo (and its own public GitHub repo), living as a folder
inside this one but versioned separately. The umbrella's `.gitignore` keeps it
from tracking the course folders, so on GitHub this repo shows just the shared
files and links out to the three courses above.

Inside a course, work is split into `module-XX/` directories, and every module
ships the same three formats:

```
<course>/
  README.md          why it exists, how to use it, modules table
  learning-plan.md   the full road map (titles, hooks, what gets proved)
  index.html         click-through hub linking each module's slides + worksheet
  module-XX/
    concepts.md      md   -- the written reference + parent notes (source of truth)
    slides.Rmd       xaringan -> slides.html, the deck you teach from
    worksheet.tex    tex  -> worksheet.pdf, the printable student sheet
```

`resources.md` (in this folder) is a shared, vetted list of the best outside
materials for both kids.

## The philosophy (worth one read)

1. **Do before you read.** Every module starts with something to make, draw,
   tear, or fold. The math comes out of the activity, not before it.
2. **The surprise is the hook.** Each one opens with a question whose answer is
   "wait, that can't always be true." It always is. Finding out *why* is the
   point.
3. **Proof is the prize, not the homework.** For Ben, the goal is the moment of
   "oh, so it *has* to work, for *every* case." That feeling is what math circle
   is really about.

## Using a module

- **`slides.html`** to introduce a topic together at the screen.
- **`worksheet.pdf`** printed out, for the hands-on doing and the problems.
- **`concepts.md`** is for the grown-up: the full explanation, the proof, and
  notes on what to draw out and where kids get stuck. You do not have to be ahead
  of them; the notes tell you what to ask.

## Building the materials

Render an updated deck and worksheet from inside a module dir:

```sh
RSTUDIO_PANDOC=/Applications/quarto/bin/tools/aarch64 \
  Rscript -e 'rmarkdown::render("slides.Rmd", quiet=TRUE)'
xelatex worksheet.tex && xelatex worksheet.tex
```

See `CLAUDE.md` for the full authoring conventions.
