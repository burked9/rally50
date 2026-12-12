# IWAI Lough Derg Rally 50 — Digital Archive

The permanent digital archive celebrating **50 years of the IWAI Lough Derg Rally (1975–2027)**, built with [Pelican](https://getpelican.com/) and hosted on GitHub Pages via a single-codebase, dual-domain automated deployment pipeline.

- **Public Splash / Call for Material:** `https://loughdergrally50.com` *(auto-deployed to `burked9/loughdergrally50-public`)*
- **Internal Working Archive (Phase 1):** `https://burked9.github.io/rally50` *(planned cutover to `https://loughdergrallyarchive.com`)*

> **🔒 Security Note:** This repository is **public**. Never commit credentials, tokens, or `handover.html` (which is gitignored and stored locally).

---

## 📚 Documentation Map (Start Here — Humans & AI Agents)

| Document | Audience | What It Covers |
| :--- | :--- | :--- |
| **[PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)** | Humans & AI Agents | Complete technical handover: project scope, timeline (Phases 0–4), rally numbering rules, dual-domain CI/CD, full file structure, section-by-section inventory, architectural decisions & gotchas, playbooks for big datasets/dumps, and the outstanding backlog. |
| **[docs/LDRreport_public.html](docs/LDRreport_public.html)** | Humans & AI Agents | Comprehensive **Photo Archive & Watermarking Pipeline Report** (from `~/plaque_renamer/`): bulk rename/watermarking script (`rename_and_watermark.py`), EXIF/rotation/GPS-stripping rules, Decisions `D1–D18`, Rally 27/28/40/46/47 photo audits, and step-by-step bulk processing runbook. |
| `handover.html` *(local only, gitignored)* | Project Owner & Volunteers | Private account credentials (Gmail, GoDaddy, GitHub, Google Drive) and printable volunteer handover guide. |

---

## ⚡ Quick-Start Commands

All site content lives under `content/`, templates under `theme/`, and production builds happen automatically in GitHub Actions (`.github/workflows/deploy.yml`) on every push to `main`.

```bash
# Regenerate Hall of Fame trophy winners JS from CSV
./venv/bin/python parse_winners.py

# Regenerate all 10 Era JSONs & index pages (after adding photos, brochures, plaques, or People items)
./venv/bin/python generate_eras.py

# Rebuild photo_counts.json & sync volunteer caption CSVs
# ⚠️ CAUTION: Check `git diff content/data/rally_2024.json` afterward until rally_2024_metadata.csv is reconciled!
./venv/bin/python sync_csv_to_json.py

# Local Pelican build test (output/ is gitignored)
./venv/bin/pelican content -o output -s pelicanconf.py
```

---

## 🏗️ Repository Health Review & Structural Roadmap (Pre-Phase 2)

> **Overall Score: 7.8 / 10**  
> *(Product, Editorial Vision & Hosting Architecture: **8.5 / 10** · Repository Structure & Scalability for Large Content Dumps: **7.0 / 10**)*

### What Is Working Really Well
1. **Zero-Cost, Zero-Bloat Hosting Architecture:** Pelican + GitHub Pages + Google Drive JSON manifests (`1,693` live rally photos across 5 years without bloating Git) + dual-domain single-codebase CI/CD (`loughdergrally50.com` splash filter vs. full archive) is clean, fast, and sustainable through Rally 60.
2. **Cohesive Editorial & Archival Design:** Era auto-aggregation (`generate_eras.py`), interactive Hall of Fame DataTables, the separated 2015 Commodores tribute with discreet Welcome pills, embedded Martin Burke MP3 audio, and searchable transcribed boat entries give the archive strong character.
3. **Strong Handover Hygiene:** Combining `PROJECT_CONTEXT.md`, `docs/LDRreport_public.html`, and gitignored `handover.html` means any human collaborator or AI agent can pick up the project with full historical context.

### Structural Improvements Recommended Before Adding New Content Types

Because a large volume of **new content types and bulk datasets** will be added before the end of the year, making these targeted structural upgrades will prevent friction and make both human edits and AI-agent workflows significantly faster and safer:

1. **Declutter the Repository Root (`32` loose scripts/CSVs/files)**
   - **Current state:** Active core build scripts (`generate_eras.py`, `parse_winners.py`, `sync_csv_to_json.py`) sit mixed together at the repo root alongside ~15 one-off migration scripts (`process_plaques.py`, `build_gallery.py`, `map_photos.py`), CSV trackers, and stray files (`test.pdf`).
   - **Recommended structure:**
     ```text
     scripts/            # Active core pipelines (generate_eras.py, parse_winners.py, sync_csv_to_json.py, validate_site.py)
     scripts/media/      # Optional home for rename_and_watermark.py so photo tooling is version-controlled alongside the site
     scripts/archive/    # Retired one-off historical scripts
     metadata/           # Volunteer caption CSVs (rally_*_metadata.csv, *_ids_alts.csv, photo_tracker_template.csv)
     docs/               # Public reports & runbooks (LDRreport_public.html, future dataset specs)
     ```

2. **Move from Copy-Pasted Inline `<style>` Blocks to Shared CSS Utility Classes**
   - **Current state:** `16` Markdown pages duplicate inline `<style>` blocks (`max-width: 1200px !important`, `.gallery-grid`, `.gallery-item`, `.gallery-caption`) to override the narrow base column width.
   - **Recommended fix:** Add reusable utility classes to `theme/static/css/style.css` (e.g., `.layout-wide`, `.grid-5`, `.grid-4`, `.gallery-card`, `.filter-toolbar`) so every new content section inherits identical styling with zero CSS copy-pasting.

3. **Standardize a "Data-First" Pattern for All New Big Content Types**
   - **Current state:** Hand-editing HTML `<a class="gallery-item">` cards or `<tr>` table rows inside Markdown works for 10–30 items, but becomes slow and error-prone for hundreds of records, multi-year datasets, or new media collections.
   - **Recommended fix:** For every new bulk content type (large boat/entrant databases, new media collections, multi-year indexes, brochures):
     - Store canonical data in `content/data/<dataset>.json` or `.csv` (single source of truth).
     - Consolidate `BROCHURES_RAW` (currently duplicated in `brochures.md` and `generate_eras.py`) into `content/data/brochures.json`.
     - Render large collections client-side via reusable Jinja templates + Vanilla JS / DataTables (like `rally_dynamic.html` and `hall_of_fame.html`) with search, filter pills, and pagination.

4. **Eliminate the `sync_csv_to_json.py` Trap & Add a Single Rebuild Command**
   - **Current state:** `rally_2024_metadata.csv` holds old sample rows while `content/data/rally_2024.json` holds real captions, so running `sync_csv_to_json.py` can clobber 2024 captions unless reverted manually. Also, new years must be hardcoded into `sync_csv_to_json.py`.
   - **Recommended fix:**
     - Export the real 2024 captions from `content/data/rally_2024.json` back into `rally_2024_metadata.csv` so both match.
     - Update `sync_csv_to_json.py` to auto-discover `rally_*_metadata.csv` files dynamically.
     - Add a single `scripts/rebuild_all.py` (or `Makefile`) that runs winners parsing, CSV sync, Era generation, and a lightweight `validate_site.py` check (verifying valid JSON, non-broken local image paths, and thumbnail pairs) before every push.

5. **Clean Up Legacy Build Warnings & Open Photo Hygiene**
   - Bulk-replace the `162` legacy `{filename}/images/...` references across `content/` with `{static}/images/...` so Pelican builds cleanly with zero static-link warnings.
   - Complete the two housekeeping items flagged in [docs/LDRreport_public.html](docs/LDRreport_public.html): replace the **11 live Rally 40 Google Drive photos containing GPS coordinates** in-place via Drive's *"Manage versions"*, and update `photo_tracker_template.csv` to reflect Rallies 27, 28, and 40 as Live.
