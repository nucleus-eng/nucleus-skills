---
name: author-myst-content
description: Author or review a MyST page in any Nucleus repo — docs or DevNotes — fence and tab-set nesting depth, figure placement, composition-table depth, DNA sequence wrapping, `{seqviz}`, page-status frontmatter and banners, and the empty-dropdown policy. Use when writing a new process page, module spec, or implementation page, when editing an existing one, or when a page renders wrong and the cause looks like fence depth.
---

# Author MyST content

Conventions for MyST pages in any Nucleus repo — `nucleus-docs`, a DevNote repo, or anything else built with MyST. Rules that hold because of how MyST resolves and renders are marked as such; where a rule is specific to one repo's layout, it says so. For the tools that check a page after you write it, see `lint-docs`. For BOM tables and download cards, see `build-boms`.

## Page structure

Pages use MyST admonition nesting with `:::` fences. Process pages follow a consistent structure:

1. Frontmatter (`title:`)
2. `# Overview` with an `:::::::{card}` block containing nested dropdowns for Notes, Prerequisites, Hazardous Materials, Critical Materials, Genetically Encoded Components, Composition, and References
3. `# Protocol` with `##` subsections and checklist steps (`- [ ]`)
4. `# Downloads` grid with cards linking to PDF lab protocol and Bill of Materials

Protocol steps use `- [ ]` checkboxes and `:::{hint}` dropdowns for extended notes. Cross-references use MyST `{ref}` syntax for same-page targets and standard markdown links for cross-page references.

## Syntax rules

**Internal links in inline HTML must use `.md` extensions, not `.html`.** MyST resolves internal links via the source `.md` paths. Using `.html` in an `<a href="...">` tag produces a 404 on the deployed site. This applies to all inline HTML links (e.g. version badges, quick-link pills) — always write `href="./path/to/page.md"`, never `href="./path/to/page.html"`.

**Tab-set fence depth.** Tab-sets require a consistent three-level nesting: the outer `{tab-set}` uses `:::::` (5 colons), each `{tab-item}` inside uses `::::` (4 colons), and figures or admonitions inside a tab-item use `:::` (3 colons). Mismatched colon counts are a common source of rendering failures. The counts are relative, not absolute: when another directive wraps the set, count from the outermost fence and drop one colon per level. A real DevNote (`10-nucleus_cytosol_v05/main.md`) nests tab-set, tab-item, figure and `{seqviz}` at 6/5/4/3.

**Define a tab-set before the prose that cites it.** When a `{numref}` comes before the tab-set that defines its label, MyST can give two tables the same number.

**Use `:sync:` keys on parallel tab-items** (Time Series and End Point pairs, for example), so that every tab-set on the page switches together.

**Secondary figures.** Within a section that has a primary figure (e.g. a performance plot), de-emphasize supplementary or supporting figures by wrapping them in a `::::{hint} <descriptive title>` block with `:class: dropdown`. The dropdown title should describe the finding, not just label the figure (e.g. `::::{hint} The Emitter Cell causes E. coli to express GFP in response to IV-HSL`). This keeps the primary figure prominent while keeping supporting context one click away. When there are multiple parallel secondary figures (e.g. the same experiment across several conditions), use a hybrid: a single dropdown wrapping a tab-set, so readers open one drawer and switch between conditions with tabs. The outer hint uses 7 colons, the `{tab-set}` inside uses 6, each `{tab-item}` uses 5, and figures inside use 3 — consistent with the tab-set nesting rules above.

**System-context figure placement (module specs).** A figure showing the module in the context of the Base Cell or Developer Cell belongs in the `## Cells` section, not `# Overview`. The Overview section should carry mechanism and schematic figures only.

## Cross-references

**Never link to a bare section slug.** MyST resolves `#anchor` by global identifier and ignores the file path. Any heading name shared across pages — `Overview`, `Requirements`, `Expected Behavior` — collides, and the link binds to whichever page won. The reader lands somewhere else entirely, and nothing reports it.

This is not theoretical. In nucleus-docs, `../reporter-xyle/spec.md#expected-behavior` sent readers to the POPC/Chol membrane spec, and a page's own `[Overview](#overview)` left the docs for a getting-started page. Twenty-five links broke this way before anyone noticed.

**A link checker cannot catch it.** The named file exists and does own that heading, so the link passes every check; MyST simply never reads the path.

Two forms are safe:

- **No fragment** — `[LacZ Reporter Module](../reporter-lacz/spec.md)`. Builds as a plain link and resolves by path. Use it when the whole page is the destination, which is most of the time.
- **A unique label** — put `(reporter-lacz-requirements)=` on the line above the target heading, then link to `../reporter-lacz/spec.md#reporter-lacz-requirements`. Name labels `<page-directory>-<section-slug>`: unique by construction, and readable at the link site.

Same-page links follow the same rule. `[Overview](#overview)` is broken; `[Overview](#ph-cascade-overview)` is not.

**Renaming or removing a heading is a link change**, because inbound anchors do not follow it. Deleting a section is the common case. Re-run the link check after any such edit.

**Audit against the built AST, never the source.** In `_build/site/content/*.json`, a correct same-page anchor is a `crossReference` with `resolved: true` and **no** `url`; a colliding one carries a `url` pointing at another page. Do not filter such a scan on `urlSource` — same-page links do not have one, so a scan keyed on it reports a confident zero.

## Figures

**Parallel figures go in a tab-set** — never a dropdown, never stacked. Tab names describe the data, not the format: `Microscopy Images` not `Montage`; `Fluorescence Intensity` not `Endpoint`.

**Secondary or supporting figures go in a `::::{hint}` dropdown whose title states the finding**, not the figure's label. See *Secondary figures* under Syntax rules for the nesting.

**Leave the figure number out of the caption.** MyST writes the "Figure N:" prefix itself, so a caption that starts with "Figure 2:" is numbered twice. In prose, cite figures and tables with `{ref}` or `{numref}`, never a typed number.

**Check the whole asset chain before you trust a notebook figure.** A `#label` figure needs its notebook, the labelled output cell, the platemap and the raw data in the project. When one is missing, the figure renders blank and the page still builds.

## Composition tables

**DevNotes and docs pages use different schemas.** The rest of this section is for module specs in nucleus-docs, whose columns are set by `templates/module-template/spec-*.md` in that repo. For a DevNote, see [DevNote pages](#devnote-pages).

**Convert mass to molar with the functionally active stoichiometry**, not the oligomeric state a reference database defaults to. When sources disagree, prefer solution-phase or functional evidence for the specific organism over crystal-packing annotations, and flag the disagreement.

**Composition table depth for composed modules.** Some module specs are themselves a composition of other modules — e.g. a chassis made of a cytosol and a membrane, a sensing cell made of a chassis and a detector, a cascade made of a sensing cell, an effector, and a reporter. For these pages, the default is to flatten the Composition/Reference table **one level deep**: list each direct constituent module as a single line item with its working concentration or fraction in the combined recipe (e.g. `Base Cytosol: <amount>`, `Chicago Membrane: <amount>`). Do not expand a constituent module further into its own sub-components (e.g. don't break Base Cytosol down into its ~100 individual PURE-system components on the composed page) — that level of detail belongs on the constituent's own spec page. The full composition is a mathematically well-defined, fully collapsible object all the way down to base components, so a page can show that full expansion if it is genuinely useful, but one level of flattening is the expected default for readability. Citation-only rows with no numbers are not sufficient — the direct constituents' working concentrations should always appear.

## DevNote pages

These rules apply to a DevNote's `main.md` only. Section order, the six-column composition table and the data layout are owned by the archive's [style guide](https://github.com/nucleus-eng/nucleus-devnote-archive-1/blob/main/style-guide/sections.md). Notation and units are in [`references/devnote-style-guide.md`](../../references/devnote-style-guide.md).

**Give `main.md` its own `title:`**, the same string as the project title in `curvenote.yml`. MyST takes a page's title from that page's frontmatter, never from the project, and falls back to the first heading. DevNotes shipped without it were titled "Abstract" or "Overview".

**Do not add a `status:` field.** Page status, below, is a nucleus-docs convention.

**Never drop a row or column to fit the six-column table.** When a source table does not map onto it, such as a bill of materials with vendor and catalog columns, keep the source's columns. Write `—` for a missing value, and use plain text in cells, including the totals row.

**Do not write a References section.** MyST builds one from inline DOI links, and a second one repeats every entry. Do write a **Resources** section for what has no DOI: Benchling links, Colab notebooks, software documentation, plasmid repositories.

**Break long DNA or RNA sequences with `<br>`** about every 60 characters, or the table overflows. Break lines only. Never change a base, and do not count or split inline markup such as `**promoter**` or `<u>overlap</u>`.

**`{seqviz}` embeds a sequence viewer**: `:::{seqviz} ./dna/pOpen-deGFP.gb`. The argument is a local path or a GitHub file URL, and `:height:` sets the height (default `600px`). Newer copies of the plugin also take `:viewer:` (`linear`, `circular`, `both` or `both_flip`). The plugins and how to load them are described in [devnote-template](https://github.com/nucleus-eng/devnote-template/blob/main/plugins/README.md).

**A vendor catalog number can look like a badly spaced unit** (`810158C-1mg`) and draw a Vale warning. Put `<!-- vale nucleus.magnitude-unit-spacing = NO -->` before the table and the same comment with `YES` after it. Never edit the catalog number.

**Signs that a DevNote is a stub**: an empty Overview, an analysis that was never run, a notebook named `Untitled.ipynb`, commented-out `toc` entries in `curvenote.yml`, or a leftover `template-blank.md`. Point these out to a person; they do not block. A missing `doi:` is not one of them, because DOIs are assigned after publication.

## Page status (draft / published)

Every content page has a maturity `status`, declared as a frontmatter field. This keeps stub or unvalidated pages from misrepresenting themselves on the public site without a heavyweight build-exclusion mechanism (nucleus-docs issue #74; #57 may later add build-time exclusion keyed off this same field).

| `status:` value | meaning | TOC | banner |
| --- | --- | --- | --- |
| `draft` | incomplete; not ready for public consumption | must be `hidden: true` (keep out of the sidebar) | **Draft** banner (below) |
| `unvalidated-published` | complete and publicly visible, but not yet validated in the current Nucleus Cytosol | normal | **Not yet validated** banner (below) |
| `validated-published` | complete and validated; ready | normal | none |

- **Absent `status:` is treated as `validated-published`** — do not churn the ~50 ready pages. Only `draft` and `unvalidated-published` pages need an explicit field.
- **Templates ship with `status: draft`** so a new page can't accidentally appear validated; the author changes it to `unvalidated-published` or `validated-published` when ready.
- `hidden: true` in the `myst.yml` TOC is used for *every* non-sidebar child page. It is a navigation setting, **not** a maturity signal. Do not read it as one.
- The `status:` field does **not** auto-render anything — add the matching banner by hand when you set `draft` or `unvalidated-published`. The two standard banners:

```
:::{attention} 🚧 Draft
This page is a work in progress and not yet ready for use.
:::
```

```
:::{attention} Not yet validated
This page has not been validated in Nucleus Cytosol. <optional specifics, e.g. "Expected performance data below is from PURExpress cells.">
:::
```

A page may also carry an unrelated content caveat (e.g. aHly's "not actively supported" BSL-2 note) — that is independent of `status:` and stays as its own admonition.

## Empty dropdown policy

The process template includes all possible dropdown sections as a starting point. **When authoring or reviewing a process page, only keep dropdowns that have real content.** Delete any dropdown whose only content is a placeholder (e.g. `- TODO`).

The template uses `- TODO` as the scaffold placeholder — this is intentional so contributors know which sections need to be filled in. **A placeholder-only list that survives into published content fails `check-dropdowns.py` and CI.** The script's docstring states the full placeholder vocabulary and the directories it exempts; read it there rather than trusting a list here. An earlier version of this line enumerated four of the tokens it rejects, which left readers believing an em-dash placeholder was safe — it is not. Before opening a PR, run:

```bash
python3 scripts/check-dropdowns.py
```

**When editing or reviewing a process page**, scan for empty dropdowns matching this pattern and flag them:

```
::::::{<type>} <Section Title>
:class: dropdown
:icon: false

- TODO

::::::
```

If you find one, flag it and ask the developer: **"The `<Section Title>` dropdown is empty — should it be deleted, or does it need content?"** Wait for confirmation before making any changes. Do not silently leave placeholder content in committed files, but also do not silently delete it. The template file (`templates/process-template/process-make_template.md`) is the only file exempt from this rule.

**If all dropdowns in the Important Information card are removed**, the containing card block should also be removed:

```
:::::::{card}
:header: **Important Information**

Please read this section carefully. It contains important notes, resources, and safety information. Not all information included here is included in the lab-ready protocol.

:::::::
```

Again, confirm with the developer before deleting the card.
