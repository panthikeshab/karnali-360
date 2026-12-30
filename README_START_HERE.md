# KARNALI 360° — Unified Master Ecosystem (`v2.0.0`)

One unified repository combining the full-stack **Next.js 15 + Payload CMS v3 + MapLibre GL JS + PostgreSQL/PostGIS** application with all researched, cross-checked, and license-tracked data across all 10 districts of Karnali Province, Nepal.

## Quickstart
1. **Copy env config & start PostgreSQL + PostGIS**:
   ```bash
   cp .env.example .env.local
   docker compose up -d
   ```
2. **Apply database migrations & seeds in order**:
   - `db/migrations/001_initial_schema.sql`
   - `db/migrations/002_rbac_and_rls.sql`
   - `db/migrations/003_media_licenses_seed.sql`
   - `db/seed/001_karnali_districts.sql`
   - `db/seed/002_karnali_verified_baseline.sql`
   - `db/seed/003_karnali_expanded_destinations_and_roads.sql`
   - `db/seed/004_media_licenses_and_multilingual_glossary.sql`
   - `db/seed/005_conservation_and_species.sql`
3. **Install & run web app**:
   ```bash
   npm install
   npm run dev
   ```
4. **Run Python tooling tests**:
   ```bash
   python3 -m unittest discover -s tests -v
   ```

## Data & Documentation Highlights
- `public/data/karnali_destinations_and_hubs.geojson` — MapLibre-ready WGS84 points (9 destinations with sourced coordinates).
- `research/` — 10-district destination catalog, 7 major road corridors (all live statuses `unknown`).
- `official_cross_check/moitfe_master_plan_cross_check.json` — Verified cross-check against the official 211-page **MoITFE Karnali Province Tourism Master Plan (Jan 2020)**.
- `media/karnali_media_registry.json` — 6 Wikimedia Commons `documentary_original` assets (`CC BY-SA 4.0` / `CC BY 3.0`), kept strictly separate from `ai_generated_artwork`.
- `video/karnali_video_production_pipeline.json` — 9-stage video pipeline (`9:16`, `16:9`, `1:1`) with human approval gate.
- `i18n/karnali_multilingual_glossary.json` — 21 consistent keys in `en`, `ne`, `hi`, `zh` (`ai_suggested` pending review).
- `conservation/karnali_conservation_and_trekking.json` — Rara & Shey Phoksundo National Parks, endemic species, 3 unverified trekking stubs.
