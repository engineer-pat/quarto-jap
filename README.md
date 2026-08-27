# Journal of Applied Physics Quarto template

![Tested on Quarto-1.3](https://img.shields.io/badge/quarto-1.3-blue?label=quarto)
![Tested on Quarto-1.4](https://img.shields.io/badge/quarto-1.4-blue?label=quarto)

`quarto-jap` provides a [`revtex4-2`][revtex4-2] (`aip`/`jap`) template for
[journal format](https://quarto.org/docs/journals/formats.html) [Quarto](https://quarto.org/)
documents targeting the **Journal of Applied Physics** (and, by changing one
option, other AIP Publishing journals -- see below).
It uses the `revtex4-2.cls` document class with AIP Publishing's `aip`
style file, the same class used by AIP's own LaTeX author templates.
It supports both `PDF` and `HTML` output.

[revtex4-2]: https://journals.aps.org/revtex/ "REVTeX 4.2, the LaTeX class used by APS and AIP Publishing journals"

This extension follows the same architecture as, and was built alongside,
[`engineer-pat/quarto-ieee`](https://github.com/engineer-pat/quarto-ieee)
(a maintained fork of David Folio's [`quarto-ieee`](https://github.com/dfolio/quarto-ieee)).
If you need an IEEE Transactions/Journal template instead, use that repo.

## Creating a New Article

To create a new article using this format:

``` bash
quarto use template engineer-pat/quarto-jap
```

This will create a new directory with an example document that uses this
format.

## Using with an Existing Document

To add this format to an existing document:

``` bash
quarto add engineer-pat/quarto-jap
```

Then, add the format to your document options:

``` yaml
format:
  jap-pdf: default
```

## Usage

Most basic [`revtex4-2`][revtex4-2] front-matter and body commands are
supported. For PDF output, using the LaTeX command directly is often the
solution for anything not covered by Quarto/Pandoc markup, though this may
break the HTML output.
\
`quarto-jap` also supports the [`mhchem`](https://ctan.org/pkg/mhchem) (for
chemical equations) and [`physics`](https://ctan.org/pkg/physics) (for
flexible macros for typesetting equations) LaTeX packages, and the
corresponding [MathJax(v3) extensions](https://docs.mathjax.org/en/latest/input/tex/extensions/index.html)
for HTML output.

### Targeting a different AIP Publishing journal

`revtex4-2`'s `aip` style covers more than JAP. Set `journaltype` in your
document's front matter to switch:

``` yaml
journaltype: apl   # Applied Physics Letters
```

Recognized values include `jap` (default), `apl`, `jcp`, `pop`, `rsi`,
`apm`, `cha`, `pof`, `bmf`, `rse`, `jmp`, `adv`, `sd`, `jor`, and `cp` --
see `aipguide4-2.pdf` (produced by running `_extensions/jap/aip4-2.dtx`
through LaTeX, or downloading the [REVTeX 4.2 package](https://ctan.org/pkg/revtex4-2))
for what each does differently.

### Front Matter

Most [Quarto](https://quarto.org)'s [authors and affiliations scheme](https://quarto.org/docs/journals/authors.html)
is supported. Per author:

- `email` renders as REVTeX's `\email{}`; if the author also has
  `attributes: {corresponding: true}`, it renders as
  `\email[Corresponding author: ]{}`.
- `url` renders as `\homepage{}`.
- `orcid` renders inline next to the author's name via `\orcidlink{}`.
- `note` renders as `\thanks{}` (PDF only).
- `affiliations` renders as one `\affiliation{}` per entry.

Document-level entries:

- `pacs`: a list of Physics and Astronomy Classification Scheme codes.
- `keywords`: rendered via REVTeX's `\keywords{}`.
- `funding.statement` and/or `acknowledgments`: rendered as an
  `acknowledgments` environment before the bibliography.
- `data-availability`: rendered as a "Data Availability" section before the
  bibliography.
- `collaboration`: rendered as `\collaboration{}` after the author list.
- `citation` (see <https://quarto.org/docs/authoring/create-citeable-articles.html>).

Similarly, you can manage the page header from the front matter:

```yaml
pageheader:
  left: J. Appl. Phys., Month Year
  right: 'First Author et al.: Short title'
```

### HTML styling

The HTML output includes a masthead bar styled after the "Journal of
Applied Physics | ARTICLE | pubs.aip.org/aip/jap" running header used on
the journal's own PDF/HTML pages, in AIP's orange. The exact hex
(`$jap-orange` in `_extensions/jap/styles.scss`) is a visual approximation,
not an official brand color -- adjust it there if you have AIP's exact
value. This styling is HTML-only; the PDF output stays plain
black-and-white, consistent with a REVTeX manuscript submission (AIP's own
typesetting adds the color when the paper is actually published).

### Bibliography

AIP journals traditionally use numeric, order-of-appearance citations via
the `aipnum4-2.bst` BibTeX style. Since Quarto/Pandoc process citations with
`citeproc`, this template ships the Zotero/CSL `american-institute-of-physics.csl`
style (`_extensions/jap/aip.csl`), which reproduces that same numeric
format for both PDF and HTML output. `aipnum4-2.bst` and `aipauth4-2.bst`
(for author-year citations) are also bundled for anyone who wants to
compile the generated `.tex` file directly with `bibtex`/`biber` instead.

### Examples

The source for a minimal sample document is in [template.qmd](template.qmd).

### Unsupported features and limitations

- If you are using [Quarto](https://quarto.org), it is strongly recommended
  to use TeX Live from the LaTeX distribution instead of the one provided
  by your Linux distribution, to avoid missing-package problems.
- Several authors sharing an affiliation may produce a duplicated
  affiliation line; list the shared affiliation once and use `note` for
  anything author-specific.
- For `PDF` output
  - Pandoc's `longtable` package does not support REVTeX's two-column
    `reprint` mode. Prefer plain pipe tables for anything table-shaped.
- For `HTML` output
  - The default Quarto table of contents is used, so the reading experience
    differs from the AIP Publishing site.
  - The `HTML` output is a [Quarto citeable article](https://quarto.org/docs/authoring/create-citeable-articles.html),
    so a citation appendix is automatically added to the end of the
    article.

> [!IMPORTANT]
> The `quarto-jap` template is intended to **only approximate the final
> look and page length of the article** in either `PDF` or `HTML` output.
> **It is NOT intended to be the final produced work submitted to AIP
> Publishing** -- always build your final submission from AIP's own current
> templates and follow the journal's author guidelines.

### Contributing

If you want to improve the `quarto-jap` template or need a specific
feature, feel free to open an issue or submit a pull request.

### Attribution

- REVTeX 4.2 (`revtex4-2.cls`, `aip4-2.rtx`, `aipnum4-2.bst`,
  `aipauth4-2.bst`) is Copyright (c) the American Physical Society,
  distributed under the LPPL; see <https://journals.aps.org/revtex/>.
- `aip.csl` is the "AIP Style Manual, 4th edition" CSL style from the
  [Zotero Style Repository](https://www.zotero.org/styles), CC BY-SA 3.0.
- The overall Quarto-extension architecture (partials, filters, and HTML
  scaffolding) mirrors [dfolio/quarto-ieee](https://github.com/dfolio/quarto-ieee)
  (MIT licensed).
