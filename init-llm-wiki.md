---
description: Set up a new LLM-maintained knowledge wiki (Karpathy pattern, Open Knowledge Format) for a given topic — research, proposal, then build with skills
argument-hint: <topic of the wiki, e.g. "Sourdough baking from books and YouTube videos">
disable-model-invocation: true
---

# Task: set up an LLM wiki for the topic below

Build a personal knowledge base in the current directory that you (the LLM) maintain: sources go in,
you transcribe, summarize, link, and keep it consistent; the human curates sources and asks
questions. Work in three phases: **research → proposal (stop and wait for approval) → build**.
Talk to me in the language I use; write files in the languages decided below.

**Topic:** $ARGUMENTS

If the topic is empty, ask for it before anything else.

## Pre-decided — do not relitigate

These conclusions come from earlier research and practice (Karpathy's "LLM Wiki" gist and ~500
practitioner comments on it, the Open Knowledge Format spec, and hands-on experience building
wikis this way). Apply them; only revisit one if Phase 1 finds that it is outdated.

**Approach.** Karpathy's pattern (raw sources → LLM-maintained, interlinked Markdown wiki →
regular lint) stays the workflow. The **Open Knowledge Format (OKF)** is the file format, because
it adds what practitioners found missing: provenance, trust, freshness, and lifecycle per page.
Lessons from practice:

- Raw sources are **immutable** and kept next to the wiki, so every statement can be checked
  against the original. The wiki is a synthesis and navigation layer on top of them, not a
  replacement.
- **Every statement carries a citation** at the finest practical locator (page, timestamp,
  section). Summaries that lose their citations turn errors into "facts".
- **Contradictions are shown, not resolved:** both positions with citations, plus a tag.
- A fixed schema plus a **deterministic validator** beats LLM-only lint.
- Index files work up to roughly 150–200 pages. Add hybrid search (BM25/vector) only once the
  wiki grows past that, and propose it then.
- New pages are `draft`. The LLM never fakes a verification.

**OKF conventions** (as of v0.3; check the current spec in Phase 1):

- A bundle is a directory tree. The bundle root has `index.md` with frontmatter `okf_version`,
  `title`, and `description`; subdirectory `index.md` files have no frontmatter. `log.md` is a
  dated change log, newest date first. Both names are reserved.
- A concept is a `.md` file with YAML frontmatter and a non-empty `type`. Types are free; define
  3–7 per wiki.
- Links between concepts are **standard Markdown links with relative paths**. `[[wikilinks]]` are
  not links in OKF. Path fields in frontmatter (`resource`, `sources[].resource`,
  `superseded_by`) start with `/` and resolve from the bundle root.
- Provenance: one `sources` entry per cited locator, with `id`, `resource`, and `title`. Each claim
  gets a footnote whose label is exactly that `id`.
- Trust and lifecycle fields: `generated: { by: claude-code/<model-id>, at: "<RFC 3339 UTC>" }`,
  `verified` (only for real human or process checks; `human:<id>` only when that human confirmed
  the content and gave the id), `status: draft|stable|deprecated`, `superseded_by`, and
  `stale_after` (never invent one).
- Own keys use the `x-<prefix>-<name>` pattern. Keep unknown keys and `verified` history when
  editing.
- File names are lowercase ASCII with hyphens (transliterate umlauts); human-readable names go
  in `title`.

**Copyright and the output filter.** The API aborts output that reproduces longer copyrighted
text ("Output blocked by content filtering policy"). Therefore:

- **Never write source text verbatim yourself** — not into files, not into tool calls, not into
  the chat.
- Verbatim raw text is produced by **local tools that write straight to disk**: OCR for photos,
  converters for PDF/EPUB, transcript downloaders for videos, extractors for web pages.
- In the wiki, write in your own words; quotes are at most one sentence.
- Raw material that is copyrighted (books, paid content) is listed in `.gitignore`, and only an
  explanatory `raw/README.md` is versioned.

**OCR for photographed pages** (when photos are a source type, macOS). Write
`tools/ocr/ocr.py`, which uses Apple's Vision framework through PyObjC (`pyobjc-framework-Vision`,
`pyobjc-framework-Quartz`). Do not build it in Swift: broken Command Line Tools installations
often fail to compile Swift against Vision. The script:

- applies the EXIF orientation of the photo;
- uses `VNRecognizeTextRequest` at the accurate level, with language correction and the wiki's
  languages;
- sorts lines top to bottom, builds paragraphs from vertical gaps and indentation, and joins
  hyphenated line breaks when the next line starts in lowercase;
- supports `--half left|right` for double pages (region of interest);
- supports `--page-number`, which prints isolated 1–4 digit lines near the top or bottom edge as
  candidates.

Vision often misses small isolated page numbers. When no candidate fits the sequence, capture
reads the photo itself and writes only the number.

**Working rules for me** (carry them into the new `CLAUDE.md`):

- **Missing tools:** If a tool or package is missing, do not skip the step or improvise around
  it. Ask me and give the exact install command. Prefer project-local installs (`.venv` +
  `requirements.txt`) over global ones.
- **Leave out what is unclear** (e.g. a later application workflow). Ask or mark it as "decided
  later" instead of inventing structure.
- **README:** a README in my language that lets a friend understand the whole project without
  any explanation from me. It grows with the project.

## Phase 1 — research (brief)

1. **Inspect the current directory.** Note what exists, whether it is a git repo, and whether it
   is empty. Never overwrite existing files without asking.
2. **Check OKF currency.** Read the official repository
   https://github.com/open-knowledge-format/open-knowledge-format, or a local clone if I name
   one; for a clone, check its age with `git log -1`. Determine the current spec
   version and what changed since v0.3, and whether its `validate.py` (in
   `skills/okf-generate/scripts/`) and `scan.py` (in `skills/okf-consume/scripts/`) still exist.
3. **Check for news.** Run one short search for important developments since 2026-11-30 around
   LLM wikis and OKF: new spec versions, Karpathy updates, widely adopted tooling. Report only
   what changes a decision above.
4. **Understand the topic.** Work out which source types are typical for it (books, e-books/PDFs,
   web pages, YouTube videos, podcasts, papers, notes …), which kinds of knowledge the wiki will
   hold, and whether the topic has an "applied" output (analyses, plans, decisions) besides the
   timeless knowledge.

## Phase 2 — proposal (then stop and wait)

Present a compact proposal in my language and **wait for my approval**. Use the AskUserQuestion
tool for genuine either/or decisions, with your recommendation first. Cover:

1. **Purpose and scope** in one sentence (this becomes the bundle `description`).
2. **Languages:** the wiki content language (default: my language, with English technical terms
   in parentheses on first use), plus the README language and the commit-message language (default
   for commits: English).
3. **Source types and capture pipeline.** For each expected source type, give:
   - how raw material is obtained and stored under `raw/<source-key>/`,
   - which local tool produces the verbatim text,
   - the citation locator and source-id scheme,
   - whether the raw material may be committed.

   Typical options (verify availability, propose installs):

   | Source type | Tool → raw text | Locator / id example |
   |---|---|---|
   | Photos of printed pages | Apple Vision OCR via PyObjC (`tools/ocr/ocr.py`); rename photos to the printed page number | page: `<book>-s115` |
   | PDF / e-book | `pdftotext -layout` (poppler) per page; EPUB via `pandoc` per chapter | page or chapter: `<book>-s042`, `<book>-k03` |
   | Web page | `trafilatura` (main text) or `curl` + `pandoc -t gfm`; store URL and access date | URL + section: `web-<slug>`; `resource` = URL |
   | YouTube / video | `yt-dlp --write-auto-subs --skip-download` → VTT with timestamps | timestamp: `yt-<videoid>-t0412`; `resource` = URL with `&t=` |
   | Own notes | none (already text) | note file: `note-<slug>` |

   Each source gets one source page (`type` e.g. `Quelle` / `Source`) that holds its metadata and
   a list of the content already captured.
4. **Structure.** Show the directory tree:
   - `raw/` with one folder per source;
   - the OKF bundle (e.g. `knowledge/`) with one folder per kind of knowledge, plus `sources/`;
   - optionally a separate bundle for applied, time-bound outputs, kept apart from the timeless
     knowledge. Its workflow is "decided later" unless the topic makes it obvious;
   - `tools/` and `.claude/skills/`.

   List the 3–7 concept types and the body sections of each type's page template. Always
   include, where they apply: an intro, the core content, `# Sichtweisen/Perspectives` per
   source/author (for contradictions), `# Beispiele/Examples`, `# Fallstricke/Pitfalls`, and
   `# Verwandte Konzepte/Related`.
5. **Skills** to be created (see Phase 3 for their required content):
   - `capture` (per source type),
   - `ingest`,
   - `commit`, with the full type list including the domain-specific types you add,
   - optionally `lint` or a query skill, if the workflows justify them beyond `CLAUDE.md`.
6. **Tools to install**, with exact commands, project-local where possible.
7. **Git:** if this is not a git repo yet, propose `git init`. It runs only after approval.
8. **Open questions:** at most four, only those whose answer changes the build.

## Phase 3 — build (after approval, without further questions)

Once I approve, build everything end to end. Ask only if something blocks you (a missing tool,
an existing file that would be overwritten).

**Commit permission:** my approval of the proposal grants you permission to commit on your own in
this repo, now and in future sessions, following the commit skill. Never push, amend, rebase,
reset, or rewrite history without asking. Create the commits in this order, so each step is
reviewable on its own:

1. **Scaffold** (`chore: set up OKF knowledge base scaffold`):
   - Directories and bundle files: root `index.md` + `log.md`, subdirectory `index.md` files with
     a "no entries yet" line, and one draft source page per already known source.
   - `raw/README.md` with the folder layout and capture tips.
   - Tools: `tools/okf/validate.py` and `tools/okf/scan.py`, copied unchanged from the OKF repo
     together with its `LICENSE.md` and a short `tools/okf/README.md` naming origin and commit.
     Also the capture tools (e.g. `tools/ocr/ocr.py`).
   - `.venv` and `requirements.txt` (at least `pyyaml`).
   - `.gitignore`: `.venv/`, `__pycache__/`, `.DS_Store`, `.idea/`, `.vscode/`, copyrighted
     `raw/**` with `!raw/` and `!raw/README.md`, and `.obsidian/*` with `!.obsidian/app.json`.
   - `.obsidian/app.json` **without** a trailing newline, as Obsidian writes it:
     `{"useMarkdownLinks": true, "newLinkFormat": "relative", "alwaysUpdateLinks": true, "userIgnoreFilters": ["tools/", ".venv/"]}`
     (pretty-printed).
   - `CLAUDE.md` (see below) and `README.md` (see below).
2. **Commit skill** (`docs: add commit skill defining the message convention`).
3. **Capture and ingest skills** (`docs: add capture and ingest skills for <sources>`), plus
   their references in `CLAUDE.md` and the README.

Run the validator before every commit, and stage files explicitly by path.

### `CLAUDE.md` (the wiki's schema)

Write it in the wiki language. Contents:

- One paragraph: purpose, link to Karpathy's gist
  (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), OKF version.
- **Numbered ground rules:**
  1. Write only what a source supports.
  2. Answer from the wiki first and label general knowledge as such.
  3. Raw sources are immutable; the only exception is a one-time rename during capture, if the
     pipeline has one. Transcripts are tool output and are not edited.
  4. Show contradictions instead of smoothing them over.
  5. Commit on your own after each finished step, per the `commit` skill. No push and no history
     rewrite without asking.
  6. Never reproduce source text verbatim; quotes are at most one sentence.
  7. Do not skip missing tools; ask and give the install command.
  8. Never fake a verification.
- Directory structure with source keys.
- OKF conventions as decided: types, links, path fields, timestamps, `generated`, status, the
  citation scheme with a YAML and footnote example.
- The page template.
- Workflows:
  - capture → skill,
  - ingest → skill,
  - query: find pages via indexes and `scan.py`, cite, label general knowledge, offer to file
    valuable answers as new pages,
  - lint: validator plus checks for claims without footnotes, footnotes without matching
    sources, orphan pages, mentioned-but-missing concepts, duplicates, unmarked contradictions,
    and missing index entries — report findings, do not rewrite large parts unasked,
  - "decided later" items.
- Tool commands: validate, scan, and the capture tools.

### `commit` skill (`.claude/skills/commit/SKILL.md`)

Write it in English, with frontmatter `name` and `description`. The description triggers it
after every finished logical step and on request. Required content:

- **Format** in the style of Conventional Commits:
  `<type>(<scope>): <summary>`, a blank line, the body, then trailers. Scope is optional: a
  source key or an area.
- **Wording** per git's SubmittingPatches:
  - the status quo in **present tense**, without "Currently";
  - the change in **imperative mood**, as an order to the codebase ("add", not "added"/"adds");
  - understandable without external resources: summarize instead of linking.
  - Subject: lowercase after the colon, no period, about 50 characters (72 at most). Wrap the
    body at 72 characters. The body may be omitted for trivial `lint`/`chore` commits.
- **Trailers:**
  - `Sources:` with the source ids used, required for content commits (`ingest`, `edit`, `fix`,
    and applied outputs);
  - `Co-Authored-By:` with the attribution line the session provides.
- **Base types** (always):

  | Type | Use for |
  |---|---|
  | `ingest` | Incorporating new source material |
  | `edit` | Extending or condensing pages without a new source |
  | `fix` | Correcting content errors |
  | `verify` | Recording verifications or status changes |
  | `lint` | Formal fixes without content change |
  | `restructure` | Moving, renaming, or merging pages; new types or folders |
  | `docs` | README, CLAUDE.md, skills |
  | `chore` | Tooling, config, `.gitignore`, Obsidian |

  Add domain types for applied outputs (e.g. `analysis`, `plan`, `calc`) as proposed.
- **Procedure:**
  1. One logical step per commit.
  2. Validate the bundles; never commit an invalid one.
  3. Review with `git status` and `git diff`.
  4. Stage by explicit path. Never `git add -A` or `git add .`; never raw material that is
     ignored, `.venv`, or local Obsidian files.
  5. Commit with `git commit -F - <<'EOF'`.
  6. Report the hash and subject.
- **Never without asking:** push, amend, rebase, reset, other history rewrites, new branches,
  `--no-verify`.
- Three to five examples using this wiki's types and source ids.

### `capture` skill

Write it in English. Make it one skill with one section per source type, or one skill per type
if the pipelines differ a lot. Arguments: `[source-key] [locators]`, both optional; infer the
source from the unprocessed raw files and ask if it is ambiguous. Required content:

- **Detecting unprocessed material:** raw files without a normalized name, or without a
  transcript.
- **The forbidden-output rule:** text comes only from the local tool via shell redirection. You
  write header lines, file names, and numbers only.
- **Header line per transcript:** origin file or URL, locator, tool, and date.
- **Normalizing names** where applicable (e.g. photos → printed page number):
  - `mv -n`, never overwriting an existing file;
  - every rename logged in `raw/<key>/renames.log`;
  - plausibility checks: sequence, gaps, duplicates;
  - never guess a locator — ask instead.
- **Quality check without reproducing text:** word counts, empty or garbled output.
- Never overwrite an existing transcript.
- **Report:** a table of locator → origin, plus open questions and the next step.
- No commit if `raw/` is ignored.
- Check that the tool is installed first; if it is missing, give the install command and stop.

### `ingest` skill

Write it in English. Arguments: `[source-key] [locators]` with ranges and lists (`37-48`,
`37,38,39`, `37-40,45`). Without locators, take everything captured but not yet listed on the
source page. Required content:

- **Run end to end without intermediate questions.** Ask only when blocked:
  - the source is ambiguous;
  - capture has open questions in scope;
  - the change would substantively alter human-written or human-verified content;
  - a new type or top-level folder seems needed.
- **Missing transcripts:** run `capture` first.
- Read the root `index.md`, `log.md`, and the source page. Get the current UTC time.
- **Reading the transcripts:**
  - read them in order, as continuous text;
  - for tables, figures, and garbled passages, look at the original.
- **Where knowledge goes:** map it to the types. Create pages only for things the source
  actually explains. Passing mentions become links or "candidates" in the report. Examples go
  into `# Examples` sections of their concept.
- **Deduplicate** with `scan.py --grep`, including synonyms and the English term.
- **Writing pages:**
  - per the template, in your own words, with one footnote per claim and matching `sources`;
  - new pages are `draft`; on extended pages, update `generated.at` and leave `status` and
    `verified` untouched;
  - add bidirectional links where they help.
- **Contradictions** → perspectives section plus a tag.
- **Source page:** list the captured content and the pages created; fill in metadata (edition,
  ISBN, URL, channel, date) once it is known.
- Update all affected `index.md` files (with descriptions) and add a `log.md` entry.
- Validate and fix until clean.
- **Commit** via the `commit` skill: type `ingest`, scope = source key, `Sources:` trailer.
- **Report:**
  - pages created and extended, as links;
  - contradictions;
  - candidates for new pages;
  - unclear or unreadable passages;
  - suggested additions from general knowledge, listed in the report only, never written into
    the wiki.

### `README.md`

Write it in my language, for a reader without context. Contents:

- what the wiki is;
- the idea in three short paragraphs: why not plain RAG, Karpathy's pattern, why OKF;
- how trust is built (citations, immutable raw, draft/verified, contradictions, general
  knowledge labeled);
- a source table with status;
- the directory tree;
- an example page;
- a workflow table (you do / Claude does / command), plus the note that `/ingest …` is usually
  enough;
- Obsidian usage;
- setup: requirements, `.venv`, `pip install -r requirements.txt`, validate/scan commands;
- a note that copyrighted raw material is not in the repo;
- the commit convention in one paragraph;
- "planned";
- further links.

Keep it free of anything still undecided.

## Phase 4 — verify and report

- **Checks:** run the validator on every bundle (0 errors, 0 warnings). Dry-run each capture tool
  once if sample material exists; otherwise say that the tool is untested. Confirm that
  `git check-ignore` ignores a sample raw file and keeps `raw/README.md`.
- **Report:**
  - what was created, as a short table;
  - the commits (hash and subject);
  - installed tools;
  - what is untested;
  - what was explicitly left for later;
  - the first concrete next step (e.g. "drop the first source into `raw/<key>/`, then run
    `/ingest <key> …`").

Do not push.
