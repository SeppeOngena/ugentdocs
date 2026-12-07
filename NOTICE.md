Attribution
--

This work was derived from the `uantwerpendocs` v4.12 code, preserved at the Git tag `uantwerpendocs-v4.12-code`.
The original source was substantially rewritten and expanded for the UGent house style.
The major changes include:
- Renaming, restructuring, and merging of the classes and large portions of
  the code, and removal of legacy and unused code:
  - `uantwerpenphdthesis` → `ugentphd`
  - `uantwerpenbamathesis` → `ugentbama`
  - `uantwerpenreport` → `ugentreport`
  - `uantwerpencoursetext` → `ugentcourse`
  - `uantwerpenletter` → `ugentletter`
  - `uantwerpenexam` → `ugentexam`
  - `beamerthemeuantwerpen` → `beamerthemeugent`
  - new: `ugentbookcover` and `ugentarticle`
- Migration of class options (now key-value, e.g., `faculty=bw`, `campus=kortrijk`,
  `colormodel=cmyk`) and most internals to LaTeX3 (expl3), dropping the
  xstring, xparse, and ifthen packages.
- Reworked dictionary handling: `\translatekey` with casing and expansion
  options, support for empty lines and a `__NEWLINE__` placeholder in `.dict`
  files, and improved babel compatibility (in-document switching via
  `\selectlanguage`).
- Reworked logo handling. No images are used, only TikZ paths (converted from
  the official EPS files) and text, for the UGent logo, all faculty logos,
  GUGC, and campus Kortrijk, plus standalone UGent and faculty icons. The
  faculty may be omitted entirely.
- UGent font handling: UGent Panno Text is required for the logos (and hence
  LuaLaTeX or XeLaTeX), with Arial as option. Noto Sans Math is used with
  TeX Gyre DejaVu Math as fallback. Fake small caps were implemented
  for fontspec fonts.
- Unified handling of people and document data through generalised control sequences
  (authors, lecturers, supervisors, tutors, jury members, degrees, contact),
  including indexed affiliations, corresponding authors, author e-mail and
  ORCID, a unified `\embargo` macro, localized dates via `localizedates`,
  word counts via texcount, and warnings for missing mandatory macros.
- Reworked book-cover generation. A separate `ugentbookcover` class prints
  covers from command inputs instead of relying on PDF page inputs, and includes an
  automatic ISBN barcode; `\generatebookcover` now creates a more
  structured / readable cover file directly from the main document.
- Integration of UGent-specific covers and title pages following the official
  grid, adding colophons, headers and footers, chapter thumbs, four new chapter
  title styles, and copyright, confidentiality and embargo notices with auto-generated
  signature fields (for the `ugentbama` class).
- New `ugentarticle` class, e.g., for uploading Author Accepted Manuscripts
  to UGent Biblio or submitting to a journal where no template is available.
- A reworked beamer theme: 16:9, grid-based geometry,
  a single configurable graphic frame, title and section frames, title
  logos, and a new closing frame.
- A reworked exam class: added subquestions and point
  overview. Reworked answer spaces with grid or line fills spilling to the next page.
- Build and release tools: local build script using l3build, GitHub Actions workflow,
  encrypted fonts for CI builds, and an auto-generated changelog.
- Extensive changes to documentation and examples, including major restructuring, an index,
  demos of the logos, colours, and titles, copy-pasteable code blocks (line numbers not copied),
  customisation and citation notes, deduplicated examples,
  and a short LaTeX tutorial in the examples.
  
Code was included with permission from Joris Meys' LaTeX at UGent (see below, LaTeXInfo internal UGent repository).

The detailed development history can be found in CHANGELOG.md or in the GitHub repository.

Relation to other packages and templates
--
This package intends to supersede as many of the existing fragmented templates -- i.e., the current package has the same (or more!) functionality than the listed package -- and build a common framework based on Walter Daem's excellent `uantwerpendocs v4.12` package (available on [CTAN](https://ctan.org/pkg/uantwerpendocs), so that package was already present by default in my installation!).

| Relation | Project      | Maintainer | Status          | Document types |
|:-------------|:-------------|:-----------| :---------------|:---------------|
| Starting point, basis of framework           | [uantwerpendocs](https://ctan.org/pkg/uantwerpendocs)               | Walter Daems   | Active                 | `report`, `coursetext`, `phdthesis`, `bamathesis`, `letter`, `exam`, `beamer` |
| Served as reference for functionality        | [ugent2016](https://github.com/niknetniko/ugent2016)                | Niko Strijbol  | Left UGent             | `article`, `book`, `report`, `course`, `notes` |
| Served as reference for functionality        | [ugent-doc](https://github.com/driesbenoit/ugent-doc)               | Dries Benoit   | Stale/Complete?        | `article`, `report` (only coverpage) |
| Served as reference for functionality        | [ugent-beamer](https://github.com/driesbenoit/ugent-beamer)         | Dries Benoit   | Complete               | `beamer` |
| Served as reference for functionality        | [ugent-letter](https://github.com/driesbenoit/ugent-letter)         | Dries Benoit   | Complete               | `letter` |
| Cover page, headers, and GAI disclaimer code | [Latex at UGent](https://github.ugent.be/LatexInfo) (internal only) | Joris Meys     | Incomplete, but active | `ba/ma thesis` (only BW faculty templates, separate classes for NL and EN)|
| Served as reference for functionality        | [Volunteer examples](https://styleguide.ugent.be/files/uploads/LaTeX_UGent_volunteers_2019.zip) | Guillaume Henderson, Bram Vanroy, Jan Baetens, Karel Van Bockstal, Lieven Van de velde, Fien Gistelinck, Johannes Weytjens, Kevin De Bruycker, Emma Maetens, Marcel Samyn, Milan Van den Heuvel, and Pierre Kibleur | One-off templates | PhD dissertations, letters, course notes, master's dissertations, slides |
"Served as reference for functionality" means that the class was completed in `ugentdocs`, and after that the other templates were checked to see if something was still missing and needed implementation. As `uantwerpendocs` was already quite comprehensive and my own requirements filled in the gaps, this was hardly ever the case. Notable exceptions are the discovery of the [UGent grid layout](https://styleguide.ugent.be/basic-principles/grid-and-layout.html) from Dries Benoit's template (adjusted the layout with own implementation, [see commit d75af43](https://github.com/SeppeOngena/ugentdocs/commit/d75af43cb24259019fba580237a9df2543fe7607)) and the support of chapter thumbs as seen in the PDF of Jan Baetens' practicum notes (implemented using the `thumbs` package, [see commit fb89560](https://github.com/SeppeOngena/ugentdocs/commit/fb89560b6554b6ddf881a96ed9ba487a94e39cdb)).

Why another template?
--
There are already five (or more?) existing templates, why add another one? This might remind you of the xkcd comic on [competing standards](https://xkcd.com/927/). There are no official templates provided, and options when starting `ugentdocs` were fragmented and developed by different people (some already left UGent). When I started my master's thesis, no official templates were present (or I couldn't find them easily), which has been a pet peeve ever since. When finishing my PhD, I stumbled into the same issue. I found several issues with existing templates/classes:
- None of them use a single-source .dtx file. Some have common .sty files, which is good to avoid having to maintain duplicate code for e.g. logos or other common stuff, but some have separate classes entirely for e.g. different languages. While I think .dtx files have a drawback in that you're editing one long file and it's easy to get lost, it's also a major advantage that you have documentation and code essentially interwoven.
- Most of them seem incomplete. Often, only a titlepage is generated or title style set, but no generation of copyright pages, dissertation covers, data pages for dissertations, etc. Dries Benoit's ugent-beamer and ugent-letter seem the most complete in this regard.
- They're not providing all possible templates. While this is not necessarily an issue, it does create chaos, e.g. on the [house style page](https://styleguide.ugent.be/templates/digital.html#latex). Users need to do a treasure hunt almost to find what they need.
- They're not distributed on CTAN. The `uantwerpendocs` package was already in my TexLive distribution, which meant I could just start using it without messing with class files or copying them in each document directory. The `ugentdocs` package is now also available on CTAN
- One counterargument towards my own package would be that it is very complex (we're currently sitting at 13 000 lines of code) compared to other packages or classes. Overrides are present where necessary (e.g. if you want to change copyright page contents), so users don't have to dig into that complexity

---
 
