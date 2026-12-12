# IWAI Lough Derg Rally 50 — Project Context & Technical Handover

> **Purpose of this document:** A single, human- and AI-agent-legible source of truth for the **IWAI Lough Derg Rally 50 Digital Archive** (`burked9/rally50`). It captures the project scope, timeline, live domains, repository architecture, completed deliverables, design/engineering decisions (and *why* they were made), playbooks for integrating large datasets/photo dumps, and the outstanding backlog.
>
> **Last Updated:** December 2026  
> **Repository:** `https://github.com/burked9/rally50` (Public)  
> **Public Teaser Mirror Repo:** `https://github.com/burked9/loughdergrally50-public` (Public, auto-deployed — never edit directly)

> **🔒 SECURITY RULE (READ FIRST):** Both GitHub repositories are **public** (required for free GitHub Pages hosting). **Never** commit passwords, API keys, personal access tokens, or `handover.html` (which stores private account credentials locally and is listed in `.gitignore`).

---

## 1. Project Scope, Vision & Timeline

### Mission
Build a permanent, celebratory digital archive for the **50th IWAI (Inland Waterways Association of Ireland) Lough Derg Rally**, taking place in **2027** and spanning **50 rallies from 1975 to 2027**.

### The Rally Numbering Rule (Important Domain Logic)
There are **3 non-rally gap years** in Lough Derg Rally history:
- **1979** — Cancelled due to major works at Ardnacrusha requiring the lake to be lowered drastically.
- **2020 & 2021** — Cancelled due to COVID-19.

All scripts (`generate_rallies.py`, `generate_eras.py`) enforce this exact mapping:
- `1975–1978` → Rallies `1–4` (`year - 1974`)
- `1980–2019` → Rallies `5–44` (`year - 1975`)
- `2022–2027` → Rallies `45–50` (`year - 1977`)

### Delivery Phases & Roadmap

| Phase | Scope & Deliverables | Status |
| :--- | :--- | :--- |
| **Phase 0: Public Call for Material** | Standalone splash/announcements page live on `https://loughdergrally50.com` to gather photos, stories, brochures, and memorabilia without exposing the unfinished archive. | ✅ **Live** |
| **Phase 1: Core Archive & Prototype** | Static site framework (Pelican), dual-domain CI/CD, Homepage + Roll Call of Commodores, 10 Eras & Decades pages, 50 Rally year pages, 10 Artifact categories (Hall of Fame, Brochures, Plaques, Mugs, Flags & Burgees, Pookas, Misc, Dinner Dance, etc.), People section (Commodores, 2015 Flag Ceremony, Boat Entries & Transcriptions, Welcomes, Stories/Songs w/ MP3 audio, Memories, Collages, Snippets), Magazine Articles, and the first 5 bulk Google Drive photo dumps (**1,693 photos**). | ✅ **Delivered** *(DNS cutover to `loughdergrallyarchive.com` ready when desired)* |
| **Phase 2: Big Datasets & Media Dumps** | Integrating remaining multi-hundred-photo rally archives, bulk structured historical datasets (e.g., expanded boat entry lists, trophy/competition records, archival indexes), fixing permissions on 14 early PDF brochures, adding 2022–2026 brochures, and filling remaining physical artifact collections. | 🟡 **Next Up** |
| **Phase 3: Rally 50 Launch (2027)** | Flip `loughdergrally50.com` from splash filter to the full archive website (1-line CI change), polish Committee/About page, custom Era card thumbnails, accessibility pass, and optional Stage 2 volunteer photo captioning. | ⬜ **Planned (2027)** |
| **Phase 4: Post-Rally 50 Stewardship (2027–2037)** | Archive the 50th Rally site onto `loughdergrallyarchive.com` (and redirect `loughdergrally50.com` there) as the permanent living archive ahead of Rally 60 in 2037. | ⬜ **Long-Term** |

---

## 2. Tech Stack & Dual-Domain Deployment Architecture

### Stack
- **Static Site Generator:** [Pelican](https://getpelican.com/) (Python 3.10+ in GitHub Actions; local virtualenv in `./venv/`). Dependencies in `requirements.txt`: `pelican`, `markdown`.
- **Templates & Styling:** Custom Jinja2 templates in `theme/templates/`, base CSS in `theme/static/css/style.css`, Geist Google Font, inline section-specific grid overrides where full-width layouts are needed.
- **Client-Side Libraries (CDN):**
  - **Lightbox2 (`2.11.4`)** — loaded globally in `theme/templates/base.html` for photo galleries, plaques, flags, and multi-page document flips.
  - **jQuery + DataTables (`1.13.7`) + Responsive (`2.5.0`)** — loaded on the Hall of Fame page (`theme/templates/hall_of_fame.html`) for searchable/sortable trophy winner history tables.
- **Local Image Processing:** macOS `sips` (preferred for fast batch JPEG conversion/resizing) and Python `Pillow` / `PyMuPDF` (for brochure page extraction scripts).

### Single-Codebase, Dual-Domain CI/CD Pipeline
All content and code live in **one repo** (`burked9/rally50`). On every push to `main`, `.github/workflows/deploy.yml` builds and deploys **two separate websites** automatically:

```text
  burked9/rally50 (main branch)
         │
         ▼  GitHub Actions (.github/workflows/deploy.yml)
  pelican content -o output -s publishconf.py
         │
         ├──► [1] Full Working Archive
         │        Deployed to: burked9/rally50 (gh-pages branch)
         │        Current URL: https://burked9.github.io/rally50
         │        Target URL:  https://loughdergrallyarchive.com (GoDaddy DNS ready to attach)
         │
         └──► [2] Public Splash / Content Filter
                  Extracts ONLY output/category/announcements.html → output_public/index.html
                  + output/theme/ (rewriting SITEURL to https://loughdergrally50.com via sed)
                  Deployed to: burked9/loughdergrally50-public (gh-pages branch)
                  via repo secret: PUBLIC_DEPLOY_TOKEN (Classic PAT with `repo` scope)
                  Live URL:    https://loughdergrally50.com (and www.loughdergrally50.com)
```

**Why this architecture was chosen:**
1. **Zero duplicate codebases:** Editing `content/pages/announcements.md` or `theme/templates/splash.html` updates both sites in one `git push`.
2. **Hard content isolation:** Because `output_public/` literally contains *only* `index.html`, `theme/`, `.nojekyll`, and `CNAME`, nobody visiting `loughdergrally50.com` can guess or stumble onto unfinished `/archive/` URLs.
3. **One-line Launch Day switch:** When ready to unveil the full site on `loughdergrally50.com`, change `publish_dir: ./output_public` to `publish_dir: ./output` (and align `SITEURL`) in `.github/workflows/deploy.yml`.

---

## 3. Repository & File Structure

```text
rally50/
├── .github/workflows/
│   └── deploy.yml                  # Dual-site CI/CD (full archive + public splash mirror)
├── .gitignore                      # Ignores output/, output_public/, venv/, raw_brochures/, handover.html
├── README.md                       # Repo front page: docs map, quick commands & structural health roadmap
├── docs/
│   └── LDRreport_public.html       # Photo Archive & Watermarking Report (rename_and_watermark.py, D1–D18, runbook)
├── pelicanconf.py                  # Core Pelican config (MENUITEMS, STATIC_PATHS, theme, paths)
├── publishconf.py                  # Production config for the full archive site
├── publishconf_public.py           # Legacy/standalone Pelican config for public splash builds
├── requirements.txt                # pelican, markdown
├── handover.html                   # [GITIGNORED / LOCAL ONLY] Private credentials & volunteer guide
├── PROJECT_CONTEXT.md              # This document
│
├── content/
│   ├── pages/                      # Top-level static pages
│   │   ├── about.md                # About / Committee page (needs overhaul)
│   │   ├── admin.md                # Hidden /pages/admin.html roadmap checklist (linked from footer ⚙️)
│   │   ├── announcements.md        # Splash page source (Template: splash → category/announcements.html)
│   │   ├── archive.md              # /pages/archive.html 4-card Archive hub
│   │   └── photos.md               # Legacy photos page
│   ├── announcements/
│   │   └── launch.md               # Announcement article
│   ├── articles/                   # General articles (welcome.md, journey_to_rally_1.md)
│   ├── audio/
│   │   └── lough_derg_martin_burke.mp3  # Embedded MP3 recording of The Lough Derg Rally Song
│   ├── js/
│   │   ├── winners_data.js         # GENERATED by parse_winners.py — feeds Hall of Fame DataTables
│   │   └── trophy_photos.js        # Trophy photo references
│   ├── data/
│   │   ├── all_winners_template.csv # MASTER CSV for all trophy winners across 50 rallies
│   │   ├── trophies.csv            # Trophy metadata reference
│   │   ├── photo_counts.json       # GENERATED by sync_csv_to_json.py — year→photo count map
│   │   ├── era_1.json .. era_10.json # GENERATED by generate_eras.py — drives Era pages
│   │   ├── rally_2002.json         # Google Drive photo manifest (14 photos)
│   │   ├── rally_2003.json         # Google Drive photo manifest (70 photos)
│   │   ├── rally_2015.json         # Google Drive photo manifest (888 photos)
│   │   ├── rally_2023.json         # Google Drive photo manifest (400 photos)
│   │   ├── rally_2024.json         # Google Drive photo manifest (321 photos)
│   │   ├── Rally_2024_Metadata.xlsx - PHOTO_CAPTIONS.csv  # Real 2024 captions source
│   │   └── archive_winners/        # Historical backups of older winner exports
│   ├── images/                     # Local static images (full-res + _thumb.jpg pairs)
│   │   ├── archive/magazines/      # Images for extracted magazine articles
│   │   ├── brochures/{year}/       # Curated highlight pages extracted from PDF brochures
│   │   ├── commodores-plaques/     # (Empty — awaiting scans)
│   │   ├── dinner-dance/           # Dinner dance menus & memorabilia
│   │   ├── flags/                  # Flags & burgees
│   │   ├── misc/                   # Cards, postcards, keyrings
│   │   ├── people/                 # committees/, commodores-gathering-2015/, commodores-welcomes/,
│   │   │                           # entries/, memorials/, memories/, snippets/, stories/
│   │   ├── pookas/                 # Pooka artifacts
│   │   ├── prizes/                 # Special prize plaques (e.g., Rally 13 Barge Race)
│   │   └── rallies/{year}/         # Physical artifacts per year (plaque*, mug*, archive/)
│   └── archive/
│       ├── eras/                   # index.md + 1/index.md .. 10/index.md (Template: era_dynamic)
│       ├── rallies/                # index.md + 1975/index.md .. 2027/index.md (Template: rally_dynamic)
│       ├── artifacts/              # index.md (5-wide) + brochures.md, winners.md, stimpson_cup.md,
│       │                           # plaques/, rally-mugs/, pookas/, flags/, misc/, dinner-dance/,
│       │                           # commodores-tankards/, commodores-plaques/
│       ├── people/                 # index.md + commodores.md, commodores-gathering-2015.md,
│       │                           # commodores-welcomes/, entries/, generations/, memorials/,
│       │                           # memories/, stories/, committees/
│       └── magazines/              # index.md + 18 extracted historical/flora/fauna/boat articles
│
├── theme/
│   ├── static/                     # css/style.css, images/ (logo, q_cropped.png, hero_background.jpg), js/
│   └── templates/
│       ├── base.html               # Master layout, top nav, floating #quick-nav, conditional Lightbox2
│       ├── index.html              # Homepage hero, 4 Archive widgets, Roll Call of Commodores table
│       ├── splash.html             # Standalone glassmorphism splash card (used on loughdergrally50.com)
│       ├── page.html / article.html / home.html
│       ├── commodores_table.html   # Roll Call of Commodores HTML table (included in index.html)
│       ├── eras_gallery.html       # GENERATED by generate_eras.py — Eras index grid
│       ├── era_dynamic.html        # Client-side loader for content/data/era_N.json
│       ├── rallies_gallery.html    # GENERATED by generate_rallies.py — All Rallies index + badges
│       ├── rally_dynamic.html      # Client-side loader for content/data/rally_YYYY.json (24/page)
│       └── hall_of_fame.html       # GENERATED by generate_winners_page.py — Trophies + DataTables
│
└── [Root Python/Shell Scripts & Metadata CSVs]
    ├── generate_eras.py            # CORE: Rebuilds era_1..10.json, eras/*/index.md, eras_gallery.html
    ├── parse_winners.py            # CORE: Converts all_winners_template.csv → content/js/winners_data.js
    ├── generate_winners_page.py    # CORE: Rebuilds hall_of_fame.html & winners.md from trophy defs
    ├── sync_csv_to_json.py         # CORE (CAUTION — see §5): Syncs metadata CSVs & builds photo_counts.json
    ├── generate_rallies.py         # CORE: Generates 50 rally year pages & rallies_gallery.html
    ├── rally_{year}_metadata.csv   # Volunteer captioning CSV templates (2002, 2003, 2015, 2023, 2024)
    └── [One-off utilities]         # extract_brochure_highlights.py, optimize_brochures.py,
                                    # generate_all_thumbnails.sh, process_plaques*.py, map_photos.py, etc.
```

---

## 4. Site Sections & Current Inventory (What's Done So Far)

### 1. Homepage & Navigation
- **Top Navigation (`pelicanconf.py`):** `Home`, `About`, `Archive ▾` (Eras, Rallies, Artifacts, People), `Articles` (`/archive/magazines/index.html`), `Announcements`.
- **Floating Quick-Nav (`theme/templates/base.html`):** Right-edge circular shortcuts (`Ho`, `Ab`, `Er`, `Ra`, `Ar`, `Pe`, `Mg`).
- **Homepage (`theme/templates/index.html`):** Full-width hero with logo, 4 archive hub cards, and the vintage parchment scrollable **Roll Call of Commodores** (`commodores_table.html`).

### 2. Eras & Decades (`content/archive/eras/` — 10 Chapters)
- Groups the 50 rallies into 10 five-rally buckets, displayed **reverse chronologically** (Era 10 `2023–2027` first, Era 1 `1975–1980` last).
- Each Era page loads `content/data/era_{N}.json` via `era_dynamic.html` and automatically pulls together for every year in the chapter:
  1. **Brochure PDF link** (from `BROCHURES_RAW` in `generate_eras.py`).
  2. **Physical artifacts** (plaques, mugs found in `content/images/rallies/{year}/`, excluding `_thumb.*` and `archive/`).
  3. **Curated brochure highlight pages** (found in `content/images/brochures/{year}/`).
  4. **Photo preview strip:** Randomly shuffles **4 preview photos** on every page load from `rally_{year}.json` plus a `📸 View All X Photos` button linking to the full rally gallery.
  5. **People & Memories cross-links:** `generate_eras.py` automatically parses 5 subsections of `content/archive/people/index.md` (`Our Commodores`, `Rally Memories`, `Rally Committees`, `Rally Photo Collages`, `Snippets & Snapshots`) and attaches items to a rally by matching the **first `Rally \d+`** pattern in each card's `.gallery-caption`.

### 3. All Rallies (`content/archive/rallies/` — 50 Individual Years)
- Every rally year (`1975–2027`, skipping `1979, 2020, 2021`) uses `Template: rally_dynamic`.
- `rally_dynamic.html` fetches `/data/rally_{year}.json`, renders 24 thumbnails per batch (`Load More Photos`), displays a floating scroll progress + viewed-count bar + Year Jumper dropdown, and shows hover metadata overlays (`Boat`, `People`, `Location`, `Category`, `Caption`, `Memory_Story`) when populated.
- **Populated Google Drive Photo Galleries (5 years, 1,693 photos total):**
  - `2002` (Rally 27): **14 photos** (`rally_2002.json`)
  - `2003` (Rally 28): **70 photos** (`rally_2003.json`)
  - `2015` (Rally 40): **888 photos** (`rally_2015.json` — visually culled, renamed, watermarked)
  - `2023` (Rally 46): **400 photos** (`rally_2023.json`)
  - `2024` (Rally 47): **321 photos** (`rally_2024.json` — partially captioned)

### 4. Artifacts (`content/archive/artifacts/` — 5-Wide Centered Grid)
10 artifact tiles arranged in two centered rows of 5 (`max-width: 1200px`):
1. **Hall of Fame (`winners.md` / `hall_of_fame.html`):** 30 trophies across 6 categories (*Premier, Navigation & Handling, Barge, Junior, Community/Spirit, Historical*). Click any trophy card to open its history + searchable DataTables winners list sourced from `content/data/all_winners_template.csv` → `content/js/winners_data.js` (including 2015–2025 Eric Timon Cup winners).
2. **Rally Brochures (`brochures.md`):** 5-wide centered grid of **44 Google Drive PDFs** (`Derg Rally 01` through `Derg Rally 44`), loading Google Drive page-1 thumbnails (`sz=w400`).
3. **Rally Plaques (`plaques/index.md`):** 5-wide grid covering Rallies 1–49 + a *Prize Plaques & Statuettes* section (Rally 13 Barge Race Changsha prize). Rallies 7, 8, and 9 currently display the original brochure artwork/source photos pending real plaque photos; Rally 4 is marked `(unconfirmed)`.
4. **Rally Mugs (`rally-mugs/index.md`):** 8 mugs (`2002, 2003, 2005, 2006, 2007, 2011, 2012, 2026`).
5. **Pookas (`pookas/index.md`):** 6 Pooka artifacts.
6. **Flags & Burgees (`flags/index.md`):** Split into `## Flags` (2 Lotus Two flags — *Royal Bog of Allen Pooka Club* set as tile thumbnail, and *Rally 25 Millennium Flag Athlone 2000*) and `## Burgees` (Rally 39 burgee).
7. **Misc Artefacts (`misc/index.md`):** 5 items (*Toms Crew, Rally 24 1999* keyring set as tile thumbnail, Rally 45 card, Rally 49 card & front/back postcards).
8. **Dinner Dance Artefacts (`dinner-dance/index.md`):** 1 item (Rally 49 Dinnerdance Menu).
9. **Commodores Tankards (`commodores-tankards/index.md`):** Placeholder ("Collection coming soon").
10. **Commodores Plaques (`commodores-plaques/index.md`):** Empty grid ready for images.

### 5. People (`content/archive/people/index.md` — 10 Subsections)
1. **Our Commodores:** Full Commodores list (`commodores.md`) + **Rally 40 (2015): Gathering of the Commodores & Flag Presentation** (`commodores-gathering-2015.md` — 26 captioned photos: 24 individual/family flag presentations + 2 full-width group photos with combined roll-call caption and subtle `"Read YYYY Welcome →"` pill links).
2. **Boat Entries & Entry Forms:** Visually split onto two separate `.gallery-grid` rows without sub-headings:
   - *Row 1 (Boat Entries):* Rally 1 Entries, Rally 3 Entries, Rally 5 Entries (3-page Lightbox).
   - *Row 2 (Entry Forms & Receipts):* Rally 2 Entry Form, Rally 4 Entry Form, Rally 5 Entry Form, Rally 27 Entry Form (3-page Lightbox), Treaty Press Receipts 1980 (2-page Lightbox).
   - *Transcribed Database:* Prominent link to `archive/people/entries/transcribed-boat-entries.md` containing **all 215 entries** (Rally 5: 89, Rally 3: 68, Rally 1: 58) verified against original scans, with a sticky **JS live search box** and **class filter pills** (`All`, `Barge`, `Cruiser`, `Sailer / Motor Sailer`, `Open / Speed / Dinghy`).
3. **Commodore's Welcomes:** 24 entries spanning Rallies 3, 5–27, and 37 (combination of Lightbox scan spreads and dedicated markdown articles).
4. **Generations:** *Legends of the Lake: Eamon Egan* + 2 placeholder cards.
5. **Rally Memories:** 7 transcribed memory articles (Rallies 16, 26, 27, 37).
6. **Rally Stories, Poems & Songs:** 10 items, including *The Lough Derg Rally Song – Martin Burke* (`the-lough-derg-rally-song.md`) featuring an embedded HTML5 `<audio>` player (`content/audio/lough_derg_martin_burke.mp3`) and a c. 1980 photo of Martin Burke & JJ Kennelly.
7. **Memorials:** *Eric Timon*, *First Rally Commodore: Bill Knight*.
8. **Rally Committees:** *Rally 23 Committee (1998)*.
9. **Rally Photo Collages:** 16 large-format (`600px`, `object-fit: contain`) collage spreads from Rallies 24–28.
10. **Snippets & Snapshots:** 15 historical snapshots from Rallies 22–26.

### 6. Magazine Articles (`content/archive/magazines/index.md`)
Curated articles extracted from historical brochures across 3 groups:
- **Flora and Fauna (8 articles):** Corncrake, Fish of the Shannon, Heron, Wildlife of the Canal, Mayfly, The Roche, Kingfisher, Irish Fleabane.
- **History of the Lake and River (6 articles):** Secret Places of Lough Derg, Castlebawn, Clonrush Churchyard, Tuamgraney Famine Memorial, Limerick Fishing Hooks (1833), *Lough Derg Rallies (A Potted History)*.
- **Snippets & Snapshots (6 items):** Barge Race, Old Sailing Barge 1896, History of 4E, Parts & Rigging, Irish Floatels, History of 68M.

---

## 5. Key Architectural Decisions, Trade-offs & Gotchas ("Why We Did It This Way")

Future agents should read these carefully before modifying templates, scripts, or data pipelines:

1. **Google Drive JSONs vs. Local Git Images (Media Strategy)**
   - **Decision:** Bulk unedited/culled rally photo dumps (hundreds of photos per year) are stored in public Google Drive folders and indexed as lightweight JSON arrays (`content/data/rally_YYYY.json`). High-value curated artifacts, plaques, people items, and special galleries (like the 26-photo 2015 Commodores ceremony) are stored locally in `content/images/` as paired full-size (`1600px–1800px` max dimension JPEG) and thumbnail (`500px` `_thumb.jpg`) files.
   - **Why:** Keeps the Git repo fast and safely under GitHub Pages' soft 1 GB repo/site limit while supporting thousands of rally photos with fast `w400` Drive thumbnails and 24-per-page client-side pagination.

2. **⚠️ CRITICAL GOTCHA — `sync_csv_to_json.py` and `rally_2024.json`**
   - **What happened:** `rally_2024_metadata.csv` in the repo root still contains early placeholder rows generated by `generate_metadata_csv.py`, whereas `content/data/rally_2024.json` was updated with real captions from `content/data/Rally_2024_Metadata.xlsx - PHOTO_CAPTIONS.csv`.
   - **Rule for agents:** If you run `sync_csv_to_json.py` to regenerate `photo_counts.json` or sync a new year, **check `git diff content/data/rally_2024.json`** and revert it (`git checkout content/data/rally_2024.json`) unless `rally_2024_metadata.csv` has been reconciled with the real 2024 captions first!

3. **jQuery / Lightbox2 / DataTables Conflict Fix (`theme/templates/base.html`)**
   - **What happened:** `hall_of_fame.html` loads jQuery and DataTables inside `{% block content %}`. Previously, `base.html` unconditionally loaded `lightbox-plus-jquery.min.js` at the bottom of `<body>`, which overwrote `window.jQuery` and stripped `.DataTable()`, breaking every trophy winners list on the site.
   - **Fix:** `base.html` now checks `if (typeof window.jQuery === 'undefined')` and loads `lightbox.min.js` (without bundled jQuery) whenever jQuery is already present. **Preserve this guard.**

4. **Separating the 2015 Commodores Flag Ceremony from Normal Rally 40 Photos**
   - **Decision:** The 26 photos from the 40th Rally Commodores Flag Presentation live in `content/archive/people/commodores-gathering-2015.md` rather than inside the 888-photo `rally_2015.json` dump.
   - **Why:** Editorial tone — it is a landmark tribute to all living Commodores and their families. Linking to each Commodore's Welcome uses tiny, understated `"Read YYYY Welcome →"` pills below captions so the gallery stays warm and uncluttered rather than overly archival.

5. **Two-Place Sync for Brochures**
   - **Gotcha:** Brochure Google Drive IDs currently live in **two places**: `content/archive/artifacts/brochures.md` (the `magazines` JS array) **and** `generate_eras.py` (`BROCHURES_RAW`). Any new brochure (e.g., Rallies 45–49) must be added to both, followed by re-running `generate_eras.py`.

6. **Era Auto-Linking Regex (`generate_eras.py`)**
   - **Rule:** When adding cards to `content/archive/people/index.md` under `Our Commodores`, `Rally Memories`, `Rally Committees`, `Rally Photo Collages`, or `Snippets & Snapshots`, format the `.gallery-caption` starting with `Rally XX (YYYY): ...` (e.g., `Rally 26 (2001): ...`). `generate_eras.py` matches the first `Rally\s+(\d+)` to cross-link the item into the right Era JSON.

7. **Container Width Overrides for 4-Wide / 5-Wide Grids**
   - **Why:** `theme/static/css/style.css` defaults `.l-container` / `.l-measure` / `main` to a narrow reading column (~700px). Wide grid pages (`artifacts/index.md`, `brochures.md`, `plaques/index.md`, `people/index.md`, `commodores-gathering-2015.md`, `transcribed-boat-entries.md`) include an inline `<style>` block expanding `main, .l-measure, .l-container, .entry-content { max-width: 1200px !important; }` (with centered flexbox or responsive CSS grid).

8. **Multi-Page Document Lightbox Pattern**
   - **How:** To keep cards tidy (e.g., 3-card rows) when a document has multiple scanned pages (like Rally 5 Boat Entries, Rally 27 Entry Form, or Treaty Press Receipts 1980), render Page 1 as a visible `.gallery-item` card with a unique `data-lightbox="doc-group-id"` and place Pages 2..N directly after it as hidden `<a href="..." data-lightbox="doc-group-id" data-title="..." style="display: none;"></a>` tags.

9. **Pelican `{static}` vs `{filename}`**
   - Always use `{static}/images/...` and `{static}/audio/...` for static media assets, and `{filename}/archive/.../page.md` for links to other Markdown pages. (Older artifact pages still contain `{filename}/images/...`, which Pelican tolerates with build warnings.)

10. **No Local `output/` Commits**
    - `output/` and `output_public/` are gitignored. Never commit compiled HTML to `main`; GitHub Actions builds and publishes cleanly to `gh-pages` on every push.

---

## 6. Playbooks for Integrating Big Datasets & Dumps

### Playbook A: Adding a Bulk Rally Photo Dump (Google Drive → Website)
> **Full Photo Prep & Watermarking Runbook:** See [docs/LDRreport_public.html](docs/LDRreport_public.html) (`§9 Runbook`) for culling, `rename_and_watermark.py` (`--max-edge 2000 --quality 85`, automatic EXIF rotation straightening & GPS stripping), and OneDrive handling.

1. Upload the curated/watermarked photos to a public Google Drive folder (*"Anyone with the link — Viewer"*).
2. Run this Google Apps Script (`script.google.com`) against the Drive Folder ID to generate `rally_{YEAR}.json`:
   ```javascript
   function exportRallyPhotos() {
     const folder = DriveApp.getFolderById('PASTE_FOLDER_ID_HERE');
     const files = folder.getFiles();
     const list = [];
     while (files.hasNext()) {
       const file = files.next();
       list.push({
         id: file.getId(),
         alt: file.getName(),
         Caption: "", People: "", Boat: "", Location: "", Category: "", Memory_Story: "", Unknown: false
       });
     }
     list.sort((a, b) => a.alt.localeCompare(b.alt));
     DriveApp.createFile('rally_YYYY.json', JSON.stringify(list, null, 4));
   }
   ```
3. Save the file to `content/data/rally_{YEAR}.json`.
4. Generate a blank `rally_{YEAR}_metadata.csv` (with `Unknown=FALSE` so uncaptioned photos don't show a red `⚠ NEEDS ID` badge) and register the pair in `sync_csv_to_json.py`.
5. Run `./venv/bin/python sync_csv_to_json.py` (reverting `content/data/rally_2024.json` if touched!) to update `content/data/photo_counts.json`.
6. Run `./venv/bin/python generate_eras.py` to update the corresponding `content/data/era_{N}.json` (4 shuffled previews + `View All X Photos` link).
7. Commit and push to `main`.

### Playbook B: Integrating Large Structured Datasets (Boats, Entries, Results, Indexes)
When bringing large CSV / Excel / JSON datasets into the site:
1. **Store the canonical source data** in `content/data/` (CSV or JSON — clean UTF-8, normalized columns).
2. **Avoid huge raw Markdown/HTML tables for 500+ rows:** Instead, follow the `winners_data.js` or `rally_YYYY.json` pattern:
   - Write a small deterministic Python build script (`parse_<dataset>.py`) that validates/transforms the CSV into a static JSON file under `content/data/` (or a JS payload under `content/js/`).
   - Render the dataset client-side via `fetch('{{ SITEURL }}/data/<dataset>.json')` with **DataTables** (already proven on `hall_of_fame.html`) or lightweight Vanilla JS search + filter pills + pagination (as in `transcribed-boat-entries.md` and `rally_dynamic.html`).
   - **Why:** Keeps Pelican build times under a few seconds, keeps Markdown files small and readable, and gives visitors instant search/filtering across thousands of rows.
3. **Preserve uncertainty markers during OCR / transcription:** When transcribing archival documents or handwriting, **never silently skip unclear items** — tag them inline with a visible marker (e.g., `<span class="flag-uncertain">[#? ...]</span>`) so the project owner can verify spellings against scans.

### Playbook C: Updating Trophy Winners (Hall of Fame)
1. Edit `content/data/all_winners_template.csv` (columns correspond to trophy IDs in `generate_winners_page.py`).
2. Run `./venv/bin/python parse_winners.py` → regenerates `content/js/winners_data.js`.
3. If adding a brand-new trophy or editing a trophy's description/donor story, edit `trophies = [...]` in `generate_winners_page.py` and run `./venv/bin/python generate_winners_page.py` → regenerates `theme/templates/hall_of_fame.html` and `content/archive/artifacts/winners.md`.

### Playbook D: Processing Curated Local Images
Standard macOS `sips` workflow (preserves orientation/quality without bloating Git):
```bash
sips -s format jpeg -Z 1600 /path/to/source.heic --out content/images/<section>/<name>.jpg
sips -s format jpeg -Z 500  /path/to/source.heic --out content/images/<section>/<name>_thumb.jpg
```
*(Use `sips -r 270` for 90° counter-clockwise rotation if phone photos come in sideways.)*

---

## 7. Outstanding Work & Known Backlog

### Immediate / Ready to Execute
- [ ] **Connect `loughdergrallyarchive.com` to `burked9/rally50`:**
  - *Note:* Local uncommitted edits already exist in `publishconf.py` (`SITEURL = 'https://loughdergrallyarchive.com'`) and `.github/workflows/deploy.yml` (`cname: loughdergrallyarchive.com` + updated `sed` URL). Once GoDaddy DNS (`CNAME www → burked9.github.io` + 4 GitHub `A` records for `@`) is configured, commit/push those two files and enable **Enforce HTTPS** in `burked9/rally50` → Settings → Pages.
- [ ] **Replace 11 Live Rally 40 Photos Carrying GPS Data:** Clean copies are prepared locally (see [docs/LDRreport_public.html](docs/LDRreport_public.html) §7 & §9.5); upload them in-place via Google Drive *"Manage versions"* so Drive file IDs remain unchanged, then delete the older versions.
- [ ] **Update `photo_tracker_template.csv` & Reconcile 810 Unpublished Rally 40 Originals:** Move unused Rally 40 originals to `rally50_culled/rally40/` for external hard drive archive (see [docs/LDRreport_public.html](docs/LDRreport_public.html) §9.5 & §10).

### Content & Archival Backlog
- [ ] **Silverware vs. Rallies 1–10 Cross-Reference:** Cross-check trophy histories in `generate_winners_page.py` against `content/archive/magazines/lough-derg-rallies.md` and early brochures (Rallies 1–10) to capture any missing origins, donors, or early winners.
- [ ] **Fix Permissions on 14 Brochures (Rallies 01–44):** Request public Google Drive sharing from the folder owner for:
  - `Derg Rally 02`, `04`, `05`, `06`, `07`, `08`, `09`, `10`, `12`, `36`, `37`, `38`, `39`, `40`.
- [ ] **Add Recent Brochures (Rallies 45–49 / 2022–2026):** Add Drive IDs to both `content/archive/artifacts/brochures.md` and `generate_eras.py`, then regenerate Eras.
- [ ] **Deep Brochure Extraction:** Continue extracting historical articles, Commodore Welcomes, committees, and photo collages from remaining brochures (Rallies 29–49 and missing early issues).
- [ ] **Missing Actual Plaque Photos:** Still seeking real photographs of plaques for **Rally 7 (1982)**, **Rally 8 (1983)**, **Rally 9 (1984)** *(currently using brochure source artwork)*, and **Rally 11 (1986)**, plus confirming **Rally 4 (1978)**.
- [ ] **Empty / Sparse Sections:**
  - `Commodores Tankards` (empty) & `Commodores Plaques` (empty)
  - `Dinner Dance Artefacts` (currently 1 item)
  - `Generations` (2 placeholder cards)
  - `About Us / Committee` page (`content/pages/about.md`)
  - `Trophies and their Donors` & `Prizegiving Galleries` links currently stubbed in `hall_of_fame.html`
  - `Dave McCabe Award` description in `generate_winners_page.py` (currently `"Holding trophy. To be added."`)
- [ ] **Era Card Thumbnails:** Replace the generic `category_historical.png` thumbnail across all 10 Era cards in `generate_eras.py` with era-specific photos.
- [ ] **Additional Rally Photo Dumps & Optional Stage 2 Captioning:** Ingest remaining rally years via Playbook A; Stage 2 photo-by-photo captioning via `rally_YYYY_metadata.csv` is deferred / optional.

### Technical Debt & Polish
- [ ] **Reconcile `rally_2024_metadata.csv` with `content/data/rally_2024.json`:** Export the real 2024 captions back into `rally_2024_metadata.csv` so `sync_csv_to_json.py` can be run safely without overwriting 2024 data.
- [ ] **Accessibility Audit:** Review `#quick-nav` sidebar, header dropdown keyboard navigation, ARIA labels, contrast, and image alt attributes.
- [ ] **Static Path Cleanup:** Replace legacy `{filename}/images/...` references with `{static}/images/...` in `artifacts/index.md`, `plaques/index.md`, `pookas/index.md`, and `rally-mugs/index.md` to eliminate Pelican build warnings.
- [ ] **Consolidate Brochure Data Source:** Move `BROCHURES_RAW` into a single `content/data/brochures.json` read by both `brochures.md` and `generate_eras.py` to eliminate manual dual-editing.
