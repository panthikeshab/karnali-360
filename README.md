# KARNALI 360° — Discover the Hidden Himalayas (v1.0.0)

Unified, provenance-tracked tourism intelligence platform for all 10 districts of Karnali Province, Nepal—built on one Next.js (TypeScript) codebase and one PostgreSQL + PostGIS database.

## Complete Phase Summary
- **Phase 1:** PostGIS 23-entity schema (`db/migrations/001_initial_schema.sql`), 10-district seed (`pending_review`), baseline Next.js + MapLibre starter.
- **Phase 2:** 6-role RBAC & RLS (`db/migrations/002_rbac_and_rls.sql`), Payload CMS v3 config, Docker Compose (`postgis` + optional `umami`/`n8n` profiles), Zod-validated API routes, `/admin` shell.
- **Phase 3:** Editorial homepage, `/districts` & `/districts/[slug]` (10 districts), `/map` (district fly-to + Maptoolkit/OSM layer toggle), `/explore`, `/roads`.
- **Phase 4:** License registry (`db/migrations/003_media_licenses_seed.sql`), `/gallery` (documentary vs. AI artwork separation), `/videos` (`9:16`, `16:9`, `1:1`), `scripts/render_video_pipeline.py`.
- **Phase 5:** AI Research Engine (`src/lib/research-engine.ts`), `/api/research/{analyze,extract}`, `/research`, `scripts/extract_pdf_research.py`.
- **Phase 6:** Trekking geospatial helpers (`src/lib/trekking-geo.ts`), `/api/trekking` (JSON stats + GPX 1.1 export), `/trekking`, `/wildlife`, `scripts/gpx_summary.py`.
- **Phase 7:** 4-language `next-intl` bundles (`messages/{en,ne,hi,zh}.json`), `src/lib/translation-guard.ts`, `/api/marketing/campaigns`, `n8n/karnali_campaign_approval_workflow.json`.
- **Phase 8:** Security headers (`next.config.mjs`), `.gitignore`, `Dockerfile`, `.github/workflows/ci.yml`, `tests/test_python_tools.py`, `THIRD_PARTY_NOTICES.md`, `docs/LAUNCH_CHECKLIST.md`.

## Verify Locally
```bash
cp .env.example .env.local
python3 -m unittest discover -s tests -v
npm run db:up
npm install
npm run typecheck && npm run build && npm run dev
```
