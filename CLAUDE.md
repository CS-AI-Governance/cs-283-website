# CS283 Course Website

Course website for **CS283: Governing Artificial Intelligence: Law, Policy, and
Institutions** (Stanford) — taught **every fall** to both **undergraduate and
law students**. Built with **Jekyll** and hosted on **GitHub Pages**.
(`site.title` holds the full title; `site.short_title` = `CS283` for tab
suffixes.)

- Repo: `CS-AI-Governance/cs-283-website`
- Live URL: https://cs283.stanford.edu (a Stanford bl.ink redirect, path-preserving,
  forwarding to https://cs-ai-governance.github.io/cs-283-website/ — the real origin)
- Local preview (requires Ruby 3.3 — see below):
  `export PATH="/opt/homebrew/opt/ruby@3.3/bin:$PATH" && bundle exec jekyll serve`
  → http://localhost:4000/cs-283-website/

## Design basis & license (IMPORTANT)

- **Site design** is adapted from MIT's **Missing Semester**
  (`github.com/missing-semester/missing-semester`, CC BY-NC-SA 4.0): the Jekyll
  layouts, includes, `assets/css/main.css` + `syntax.css` (re-themed), lecture
  template, sidenotes, and nav.
- **Course calendar** (the Schedule page) is adapted from **Just the Class**
  (`github.com/kevinlin1/just-the-class`, MIT): the `_modules` collection + a
  definition-list `date : topic : materials` format. Its CSS was re-implemented
  standalone (`assets/css/calendar.css`) — we do **not** depend on Just the Docs.
- Because Missing Semester is ShareAlike, **this site is licensed CC BY-NC-SA 4.0**
  (`LICENSE`), with attributions in `NOTICE`, the `/license/` page, and the footer.
  Keep those intact.

## Working agreement (IMPORTANT)

- **Content and bespoke design are done collaboratively, driven by human input.**
  Apply only design changes the user explicitly requests; do not invent content or
  extra styling. Collection docs (`_modules/*`, `_2026/*`) are clearly-labeled
  **placeholders**, not real course content.

## Theme tokens (defined in `assets/css/theme.css`)

- `--cardinal: #8C1515` (Stanford Cardinal) — nav bar, links, accents.
- `--cardinal-tint: rgba(140,21,21,.15)` — highlights, tinted labels.
- `--cardinal-light: #E8746F` — dark-mode accents.
- `--cream: #FBF6E9` — page background. A *warm* cream (R > G > B); it replaced
  `#FEFFED`, whose green channel sat above red and read as a pale yellow-green
  against the cardinal. Keep any replacement on the warm side of the wheel.
- Fonts (loaded in `_includes/head.html`): **Courier Prime** (nav bar), **Lato**
  (all headings/titles — bold, cardinal-colored — plus body), Source Code Pro
  (code — TBD). Playfair Display is no longer used. `main.css`/`calendar.css`
  reference the tokens above.

## Structure

- `_config.yml` — `baseurl: /cs-283-website`; `title` (full course title) +
  `short_title: CS283`; `current_year: 2026`; kramdown/GFM; `future: true`
  (lecture/module dates are in the future at build time — required or their pages
  are not written); collections + layout defaults.
- `_layouts/` — `default` (shell, sets `body.layout-<layout>`), `page`, `lecture`
  (two-column: lecture + readings), `module` (JtC calendar).
- `_includes/` — `head`, `nav`, `footer` (attribution), `readings` (the lecture
  readings box), `video`/`scaled_*` helpers.
- `assets/css/` — `theme` (tokens), `main` (adapted MS + home/assignment styles),
  `syntax` (Rouge), `calendar` (JtC modules), `lecture` (lecture grid, readings
  ledger, `/lectures/` index). `assets/js/sidenotes.js`. (Renamed from `static/`.)
- `assets/documents/` — gitignored local source material (old internal syllabus
  drafts with to-dos and `XXX` dates). **Not published.**
- `assets/readings/` — locally hosted reading files (e.g. L16's Ben Buchanan
  packet). A reading's `url:` may be a site path like `/assets/readings/…`;
  `_includes/readings.html` routes any `url` without `://` through `relative_url`.
- `assets/syllabus.pdf` — the public (instructor-issued "[EXTERNAL]") syllabus,
  linked from the home page's logistics list as "Syllabus: syllabus.pdf".
- Pages (`layout: page`) live in `pages/` — each declares its own `permalink`, so
  the folder is cosmetic (Jekyll renders front-matter files by permalink from any
  dir, no collection needed): `pages/assignments.md`, `sections.md`, `resources.md`,
  `lectures.md` (lists the `_2026` collection), `license.md`, `schedule.md`. The
  home page `index.md` (`/`) and `404.html` stay at the repo root.
- `pages/schedule.md` (`/schedule/`) renders one 4-column table (date · lecture ·
  slides · deadlines) from `site.modules | where: "year", site.current_year`;
  each module contributes a `<tbody>`. Pages needing more than the 35rem measure
  set `wide: true` in front matter (see `body.is-wide` in `main.css`).
- Collections: `_modules/` (the calendar's thematic units, `output: false`, needs
  `year` + `order`), `_2026/` (lecture pages, `output: true`, `layout: lecture`).

## Conventions

- **All internal links must use `{{ '/path' | relative_url }}`** (and `doc.url |
  relative_url`). MS/JtC upstream used root-absolute paths that 404 under our
  `/cs-283-website` baseurl — always route through `relative_url`.
- New offering next fall: add a `_2027/` collection (mirror the `_2026` config +
  defaults), give new `_modules` docs `year: 2027`, and bump `current_year`.
- **Lecture readings live in front matter**, not prose: each `_2026/*.md` carries
  a `readings:` map with `required:` / `privacy:` / `supplementary:` lists of
  `{authors, year, title, venue, pages, url}` (all optional but `title`).
  `_includes/readings.html` renders them and sums each group's stated `pages`
  into the header total. `readings_tbd: true` renders an explicit TBD box for a
  lecture the syllabus has not filled in yet. Page counts and citations come
  from the instructors verbatim — **never invent a `url:` or a page count.**
  The `privacy:` group exists only for L6, where the syllabus prints a separate
  "Privacy Readings" block after the copyright list; it renders between
  `required` and `supplementary`. **The required/supplementary split must match
  the syllabus exactly** — L3 has only two required readings and L4 has none at
  all (its whole list is supplementary), which is what the syllabus says.
- **Course units, not weeks**: the calendar is grouped by the *thematic units* of
  the instructors' course map (Course Introduction, Technical Foundations,
  Individual Risks, Societal Risk, National & International Approaches to AI
  Governance, The AI Economy and Living with AI, Outlook) — **not** by calendar
  week, and the units are uneven (1 to 5 lectures each). Each `_2026/*.md` carries
  `unit:` (1–7) + `unit_title:`; `_layouts/lecture.html` prints the title alone
  and `pages/lectures.md` groups by it. There is deliberately no week number
  anywhere on the site. One `_modules` doc per unit, `order:` matching `unit:`.
- **Lecture nav titles**: the hover dropdown in `_includes/nav.html` shows each
  lecture's `nav_title:` (a short form, e.g. `AI Agents` for L3), falling back to
  `title` when it is absent. `/lectures/`, `/schedule/`, and the lecture pages
  themselves all keep the full syllabus `title`. New lectures should carry both.
- **`_modules` docs hold no prose** — just `title`/`year`/`order` and a `rows:`
  list referencing lectures by number (`- lecture: 11`), plus `- section: true`
  and `- note: "…"` rows. `_layouts/module.html` looks each one up in the `_2026`
  collection, so a lecture's date and title are never written twice. A unit may
  span several calendar weeks, so rows are listed in date order and a
  `- section: true` row goes wherever that week's Thu/Fri section falls.
  Per-lecture `slides:` (URL) and `deadlines:` feed the schedule's last two
  columns. `deadlines:` is a **list** of `{label, date}` so one lecture can carry
  more than one badge (L19 closes both the final project and the law paper); the
  `date` (e.g. `Fri Oct 16`) is a separate key so the layout can wrap it in
  `<strong>` — only the date is bold inside a badge. Give both keys even when the
  deadline falls on the lecture's own day. An entry may also set `track: law`,
  which adds `.label-due--law`.
- **Badge colors** (styled in `calendar.css`): deadlines are **grey**, sections
  are cardinal, so the two badge kinds in the schedule's columns never have to be
  told apart by shade. Shared/non-law deadlines (`.label .label-due`) use
  `--grey-dark` with white text; law-track deadlines (`+ .label-due--law`) invert
  to `--grey-light` with `--grey-ink`. Sections (`.label .label-section`) keep
  `--cardinal-tint`. Two reds were tried first and were not separable at 0.7rem —
  don't reach for a third red. `.label-exam` / `.label-red` are unused Just the
  Class aliases and stay on `--cardinal-wash`, since their names promise red.
- CSS/JS `<link>`/`<script>` tags in `head.html` carry a `?v={{ site.time | date:
  '%s' }}` cache-buster so each Pages build serves fresh assets (Pages sets
  `max-age=600` on assets). Keep new local assets on that pattern.

## Local Ruby

Use **Ruby 3.3** (`brew install ruby@3.3`, keg-only) to match GitHub Pages'
build (`github-pages` 232 / Jekyll 3.10). Prepend `/opt/homebrew/opt/ruby@3.3/bin`
to `PATH` before bundler. Newer Rubies (3.4+/4.x) drop stdlib libs and
`String#tainted?` that the Pages-pinned Jekyll needs. The `Gemfile` also declares
`csv`/`base64`/`bigdecimal`/`logger` for forward safety.

## Deployment

GitHub Pages builds from `main` (root). Push → auto rebuild. **Always push
`main` to both remotes**: `origin` (`CS-AI-Governance/cs-283-website`, which
Pages builds from) and `stanford` (`stanford-developers/cs-283-website`, a
mirror) — `git push origin main && git push stanford main`. Poll with
`gh api /repos/CS-AI-Governance/cs-283-website/pages/builds/latest -q .status`.

## Content status (Fall 2026, from `assets/documents/F26 AIGov Syllabus.pdf`)

Populated from the syllabus: home (description, logistics, instructor and
course-staff cards), `/schedule/` (8 units, 19 lectures), `/lectures/` + 19
lecture pages, `/assignments/`, `/sections/`, `/resources/`.

**The instructors' biographies are deliberately not published.** Every syllabus
revision carries a full paragraph bio for each of Reich, Persily, Reuel, and
Koyejo; the home page's cards carry only name, department, email, office, and
office hours. A syllabus-versus-site audit will keep surfacing the bios as a
gap — they are an intentional omission, not a gap. Do not add them.

**The syllabus PDF is superseded.** The instructors issued an updated course map
that renumbered and regrouped most of the term: the old weekly grouping was
replaced by 8 thematic units, AI Agents moved to L3, AI Evaluations to L4, the
separate Privacy and Copyright lectures merged into L6, AI Harms to L7, AI &
Democracy to L8, AI Infrastructure & the Environment to L9, and "Human in an AI
Age" to L17. Treat the PDF as history; the map and the instructors' direct input
are the source of truth.

A **further revised syllabus** (Sept 2026) was then reconciled into the site: it
refreshed the reading lists for L9, L14, L15, and L16, supplied summaries for L6
and L10, filled in the learning objectives, corrected Persily's office hours, and
moved two assignment deadlines. That syllabus organizes the term by **Week 1–10**
again, but the site deliberately keeps the 8 thematic units — see "Course units,
not weeks" above. Its bracketed editorial notes ("DOM UPDATE WITH PRIVACY",
"CHECK FOR 2026 version", "This Lecture will need to be revised") are internal
and are not published.

A **finalized syllabus** (Sept 2026) is now the source of truth and has been
fully reconciled into the site. It moved two deadlines (public comment Oct 26 →
**Fri Oct 23**, Milestone 2 Oct 22 → **Fri Oct 30**), renamed L7 to "AI Harms:
Defamation & **Mental Health**", supplied L10's reading list and L18's
placeholder summary, split L19's combined list back in two, added one L3 reading
(Freedman, NYT — unlinked), dropped L6's Kibby & Sentinella entry, moved L2's
Wolfram to supplementary, and corrected ~35 citations (page counts, years,
venues, author names). It also confirmed Milestone 3 (Nov 6) and the final paper
(Dec 4), resolving the earlier "due XXX" ambiguity (Milestones 2 and 3 have
since moved to Nov 4 / Nov 11 — see "Assignment due dates" below). Like the Sept revision it
organizes the term by **Week 1–10**; the site still keeps the 8 thematic units.

A full re-audit against the **current syllabus text** (Sept 2026, supplied by
the user as prose rather than a PDF) found every lecture already correct — all
19 titles, dates, summaries, and all ~118 citations matched — and corrected the
rest of the site:

- **Grading weights were wrong**: the question/relevance/novelty write-up is
  **25%** (was 15%) and the project plan is **20%** (was 30%). Peer review 10%
  and final project 45% were already right.
- **The Public Comment Assignment was superseded in full.** It is now the
  Request for Comments (RfC) on the **Colorado Automated Decision-Making
  Technology and Chatbot Safety Acts**, **1,000–1,500 words**, with no cover
  analysis. The earlier "respond to any open AI governance consultation" brief,
  its 1-page cover analysis, and its 1,200–2,000 word count are gone.
- **The three research-project tracks** (Who decides what gets measured /
  Building evaluations that deserve trust / Evaluations at the point of
  decision/deployment) were missing entirely and are now on `/assignments/`
  verbatim. Track 2's text ends mid-sentence ("…in court, ...") in the
  syllabus itself; that is reproduced as written — **do not "finish" it.**
- Added the two-person group limit, the Canvas/formatting-template sentences,
  and the "readings are online, no textbook required" sentence.
- The AI Initiative speaker series starts at **12:40**, not 12:45.
- The law paper is due **Sun** Jan 3 — `/assignments/` had said Sat while
  `/schedule/` said Sun.
- Milestone 1 establishes **that** the question is novel and has **not**
  already been addressed (the site had inverted this into an open question) and
  runs **3 to 4 pages**. The syllabus contradicts itself here: its grading line
  calls the same deliverable "4-page", so the milestone says 3 to 4 and the
  grading table says 4.
- Removed a proctoring sentence ("examinations in this course may be
  proctored") that appears in no syllabus; the course has no examinations.
- Restored paraphrases to the instructors' wording per the verbatim rule: all
  four milestone descriptions, learning objective 2, "failing grade **for the
  course**", "class/section participation", "no fewer than 25 pages", "the last
  class, **on December 2nd**", "questions **or accommodations**", the Hume
  Center's "PowerPoint", "everyone **should** register", and Volokh's `3(2)`.

An **Oct 13 2026 revision** (now `assets/syllabus.pdf`) was reconciled next.
It **swapped L14 and L16**: Future of Labor is now L14 (Mon Nov 9, unit 6) and
Geopolitics & Global AI Governance is now L16 (Mon Nov 16). Per the user, L16
sits in unit 7 "Living with AI", matching the syllabus's Week 9 "Security &
Human Futures"; the law R-credit badge stays on the Nov 16 date, i.e. L16. It
also shortened L3's title to "AI Agents", renamed L13 to "China and Middle
Powers Approaches to AI Governance", added a Habuka reading to L13 (a 15-minute
video, so no page count; its Drive link came from the user), added two late days (non-law assignments) and
two excused absences (attendance policy), gave Zappia office hours, and
dropped Graciano.

An **Oct 25 2026 revision** (now `assets/syllabus.pdf`) changed only three
things: it moved Milestones 2 and 3 to Wed Nov 4 / Wed Nov 11 (already on the
site), added a second Stanford-only Drive video to L13 (Sen Gupta, "AI Policy &
Regulation in India", no length given), and dropped Zappia's office hours,
so his card now carries only his email.

On **Oct 30 2026** the user inserted a new **L11 "Existential Risks
Continued"** (Wed Oct 28, unit 4 Societal Risk, guest Audrey Tang) and moved
every later lecture up one number and one date slot: EU → L12 (Nov 2), US → L13
(Nov 4), China & Middle Powers → L14 (Nov 9), Future of Labor → L15 (Nov 11),
Competition → L16 (Nov 16), Geopolitics → L17 (Nov 18), Human in an AI Age →
L18 (Nov 30), consuming the old blank L18. L19 is unchanged. Units travel with
the content; deadline badges stay with their dates (Milestone 2 → L13,
Milestone 3 → L15, law R-credit → L16). L10 gained guest Meredith Whittaker.
Lecture numbers in the history paragraphs above predate this shift (e.g. the
Habuka and Sen Gupta videos are now on L14). Guests use the lecture's
`guest:` front-matter key.

On **Nov 2 2026** the user swapped **L16 and L17**: Geopolitics & Global AI
Governance is now L16 (Mon Nov 16) and Competition, Open Models, & Antitrust is
L17 (Wed Nov 18); the law R-credit badge stays on the Nov 16 date, i.e. L16. To
keep units contiguous, the user merged units 6 and 7 into one unit, **"The AI
Economy and Living with AI"** (L15–L18, unit 6), and Outlook became unit 7 —
so the site now has **7** units, not 8.

The Sept syllabus also still lists **Thay Graciano** and omits **Laise Barbosa**,
and titles the TAs "Teaching Assistant" / "Law Teaching Assistant". The site's
roster and titles come from the instructors' later direction and stay as they
are — see "Course staff" below.

Known gaps — these render as **TBD/TBA** on the site and should not be filled in
by guessing:

- [x] **Lecture 18 (Mon Nov 30)** — once a blank slot; filled by the Oct 30
      renumbering (see above), which moved "Human in an AI Age" into it.
- [x] **Lecture 11 (Existential Risks Continued)** carries a copy of L10's
      summary and readings, per the user. Edit both if either changes.
- [x] **Lecture 6** (AI, Copyright, Creativity & Privacy) — the merged
      copyright + privacy list and its summary landed in the Sept 2026 syllabus.
      The superseded lists that were once preserved as commented YAML are gone.
      The two groups are kept apart on the page via the `privacy:` key, matching
      the syllabus's own "Privacy Readings" heading.
- [x] Lecture 10's readings landed with the finalized syllabus — the seven
      existential-risk entries that L19 had been carrying under a "Combined from
      two previous sessions" note moved back to L10, where they belong.
- [x] Lecture 7 (AI Harms: Defamation & Well-being) — its stale Week 9 antitrust
      list was replaced with the defamation/well-being readings. The
      `readings_note: "Assigned in previous weeks."` key it was once blamed for
      actually sat on L15, and has been removed there too.
- [x] Lecture 14 — Geopolitics and Global AI Governance — is not in the syllabus
      PDF; the instructors added it, and the Sept 2026 syllabus supplied its
      summary and readings. (Lecture 16 exists in the PDF's body but is missing
      from its TOC.)
- [x] Slide decks — a lecture's `slides:` URL in its front matter puts a
      `[slides]` link in its `/schedule/` row and under the date on the lecture
      page itself. Rows without a deck show nothing: the greyed-out `[slides]`
      placeholder was removed once the course ended (Dec 2026). Decks live in `assets/slides/`; L1–L15 and L17–L19 are in (L16 had no slides; L19 merges three decks). Section rows take the
      same `slides:` key on their `- section: true` row in `_modules/`; decks live in
      `assets/slides/section/` (`CS283_WeekN_Section_Public.pdf`); Weeks 2–4 and 7 are in; Week 7's (best practices for writing with generative AI) is also linked from `/resources/`, under the AI-tools policy.
      Each section row also carries `week:` (2–10; fall break is unnumbered), and
      `/sections/` lists those rows with their decks, dating each Thu/Fri from the
      preceding lecture. Its section leaders are the listed CAs minus Fischli,
      Zappia first, then by last name, with "(law)" after Friedman-Feldman.
- [x] Reading URLs — 117 of the 118 citations are linked. The one exception is
      L19's Reich et al., a print book with no canonical link. The links for
      L3's METR report and L13's AI Verify Foundation & IMDA framework are
      absent from the syllabus and came from the instructors. Never invent a
      `url:`; if the syllabus omits one, ask the instructors for it.
- [x] Assignment due dates — all set from the updated course map and live on
      `/assignments/`, each with a `deadlines:` badge on the nearest preceding
      lecture in `_2026/` (or on the lecture held that day): Milestone 1 Fri
      Oct 16 → L7, law paper outline Mon Oct 19 → L8, public comment Fri Oct
      23 → L9, Milestone 2 Wed Nov 4 → L13, Milestone 3 Wed Nov 11 → L15, law
      R-credit draft Mon Nov 16 → L16, and both Milestone 4 Fri Dec 4 and the
      law paper Sun Jan 3 → L19. The course map calls the public comment
      assignment the "RFC"; the site keeps the fuller name it already used.
      **Milestones 2 and 3 were moved by the user on Oct 23 2026** from the
      syllabus's Fri Oct 30 and Fri Nov 6 (badges formerly on L11 and L13);
      the user's dates override every syllabus revision, including the
      Oct 13 PDF. Don't restore Oct 30 / Nov 6.
- [ ] Section topics and which staff member leads each section (the leaders
      themselves are listed on `/sections/`); office hours for
      Koyejo (Reuel's came from the instructors: Fri 11am-12pm in Durand,
      room still tbd). (Learning objectives are now filled in from the Sept 2026
      syllabus. Course staff and the section room came with the finalized
      syllabus — see below.)
- [x] Course staff — the five names from the finalized syllabus (SLS TAs
      Friedman-Feldman and Barbosa, course assistants Fischli and Khan, and
      course manager Zappia), plus TAs Cheng and Vasudeva, who the
      instructors added after it, are on the home page under "Course staff",
      sharing the instructors' card layout. That layout's modifier
      was renamed `--instructor` → `--person` so both grids use one set of rules.
      The order is deliberate and does **not** follow the syllabus: Zappia
      comes first and Fischli second (the two leads), then the others
      alphabetically by last name (Barbosa, Cheng, Friedman-Feldman,
      Khan, Vasudeva). They all share one `.staff-grid`; Zappia used to sit alone in
      a one-card grid of his own so he got his own row,
      and that was dropped once the count came out even. The instructor
      grid above keeps the syllabus's order. Every staff member is labelled
      "Course Assistant" except Zappia, who is "Head Course Assistant", and
      Fischli, who is "Co-Head Course Assistant" — both titles stay spelled out
      rather than abbreviated to "CA"; the two
      law-school TAs keep an "(SLS)" qualifier ("Course Assistant (SLS)"), not
      the syllabus's "Law School Teaching Assistant". Barbosa's card is currently
      commented out in `index.md`, so the grid renders six cards. Thay Graciano
      was on the team briefly and has been removed — card and `assets/img/thay.jpg`
      both deleted.
- [x] Section location — Room 14, in the basement of the Crown Building, per the
      finalized syllabus — on `/sections/` and in the home page's Sections
      logistics line (the home "Location" row is the lecture room, Crown 290).
      `/sections/` also now carries the syllabus's
      "Distinguished Guests / Supplementary Workshops" text: the term's outside
      guest speakers and the Law School AI Initiative's Thursday 12:40–2:00pm
      speaker series in 270 Crown, with its RSVP/mailing-list link.
      The finalized syllabus calls sections **optional** twice (the header block
      and the sections paragraph) while its attendance paragraph calls attendance
      at "lectures and sections" mandatory. **Resolved in favor of optional:**
      sections are labelled "(optional)" in the logistics lists and the
      Attendance paragraph was narrowed to "Attendance at lectures is mandatory."
      Relatedly, the two Thursday/Friday slots are the *same* section offered
      twice, so the site says sections meet Thursday **or** Friday where the
      syllabus writes "Thursday (2:30-3:20) and Friday (2:30-3:20)". These two
      are the places the site knowingly departs from the syllabus's wording —
      don't restore "and sections" or "Thursday and Friday".
- [ ] Custom domain — `cs283.stanford.edu` is recorded as `site.url` and shown on
      the home page, but it is only a **bl.ink redirect**; GitHub Pages still has
      `cname: null` and serves from the project path, so **`baseurl` must stay
      `/cs-283-website`**. A real custom domain needs Stanford to repoint the DNS
      off bl.ink to `cs-ai-governance.github.io` first, then a `CNAME` file, the
      Pages custom-domain setting, and `baseurl: ""` — in that order. Shipping
      `baseurl: ""` before the DNS move takes the site down. Nothing reads
      `site.url`/`site.baseurl` directly; all links go through `relative_url`.
- [x] Favicon — `assets/img/favicon.png`, a 168×168 crop of the white Stanford
      mark on cardinal, wired into `head.html` as `icon` + `apple-touch-icon`.
      Other branding assets under `assets/` are still open.
- [x] FERPA — `/resources/` links Stanford's Student Record Privacy Policy at
      `studentservices.stanford.edu/my-information/student-records-ferpa`. The
      URL printed in the syllabus
      (`studentaffairs.stanford.edu/registrar/students/ferpa`) 404s; this
      replacement came from the user. Don't restore the syllabus's link.
- [ ] Course Playlist — the syllabus header links "Course Schedule | Course
      Playlist" beside `cs283.stanford.edu`. The schedule is `/schedule/`; the
      playlist URL is not in the syllabus text and is not on the site. Ask the
      instructors for it.
- [ ] Code/monospace font choice.
