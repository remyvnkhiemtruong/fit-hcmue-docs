# FIT HCMUE Docs

Vietnamese course materials and documentation hub for the **Faculty of Information Technology, Ho Chi Minh City University of Education (FIT HCMUE)**, built with VitePress and structured by **Program → Semester → Course → Resource**.

- **Repository:** https://github.com/remyvnkhiemtruong/fit-hcmue-docs
- **Live Site:** https://remyvnkhiemtruong.github.io/fit-hcmue-docs/
- **Tech Stack:** VitePress, TypeScript, Vue 3, MathJax (build-time SVG), Playwright
- **Author:** Truong Minh Khiem (`RemyVN`)

---

## Architecture & Directory Structure

- `docs/.vitepress/data/catalog.mts` — Single source of truth for courses, programs, curriculum versions, placements, cohorts, and resources.
- `docs/.vitepress/page-content.mts` — Markdown templates for course, program, and semester pages.
- `docs/mon-hoc/[course]/index.paths.ts` & `docs/chuong-trinh/[program].paths.ts` — Dynamic static-page generators driven by catalog data.
- `docs/.vitepress/theme/components/` — Home page, filters, lesson context, quizzes, checklists, `BrandIdentity.vue`, and `ThemeToggle.vue`.
- `calculus/`, `algebra/`, `discrete-math/`, `exams/`, `exams-discrete/`, `exercises/`, `cheatsheet/` — Original Markdown content directories (preserving legacy paths).
- `docs/bo-sung/` — Supplemental Markdown & LaTeX materials indexed via `docs/.vitepress/data/imported-resources.json` (merged into `resources`).
- `content-archive/` — Original 77 pages, checksums, migration logs, and source extracts (excluded from published site).

---

## Getting Started

Requires **Node.js 24+**.

```bash
git clone https://github.com/remyvnkhiemtruong/fit-hcmue-docs.git
cd fit-hcmue-docs
npm ci
npm run dev
```

---

## Testing, Build & Verification

```bash
npm run check          # Validate catalog relations, 3 programs x 8 semesters, Vietnamese search, filters & 77 legacy routes
npm run check:types    # TypeScript and Vue component type checks
npm run build          # Production VitePress build
npm run check:links    # Verify built HTML links, anchors, assets, and GitHub Pages base prefix
npm run test:browser   # Playwright checks (flows, search, quiz, checklist, 360-1440px light/dark contrast)
npm run preview        # Preview production build on port 4173
```

- `test:browser` runs after `build` using local Chrome on port `4173`. Set `PORTAL_TEST_PORT` if port 4173 is in use. On CI, set `PLAYWRIGHT_CHANNEL=chromium` and run `npx playwright install --with-deps chromium`.
- Restart `npm run preview` after each rebuild so hashed JS asset manifests stay in sync.

---

## Content Maintenance Guidelines

### Adding or Updating Courses
1. Add the course to `courses` with a unique code, title, description, and path `/mon-hoc/{lowercase-code}/`.
2. Add program placements in `placements` (credits and course type belong to each program version, not hardcoded to the course).
3. Do not duplicate course pages across programs; shared course codes point to a single page.

### Adding Learning Resources
1. Write a Markdown file in the appropriate content directory using LaTeX for math formulas (do not embed PDFs).
2. Register the item in `resources` with a stable `id`, course code, type (`ly-thuyet`, `bai-tap`, `de-thi`, `trac-nghiem`, `cong-thuc`), order, path, source, and verification status.
3. Preserve heading anchors (`{#old-id}`) checked against `editorial-anchors.json` and `data-task-key` in `roadmap.md`.
4. Do not rerun `scripts/migrate.py` or modify `original-pages.json`.

### Math Rendering & Branding
- Formulas are pre-rendered at build time with MathJax (no client-side MathJax runtime).
- Official university (`#0054A6`) and faculty (`#00668F`) brand colors and original logos (`docs/public/brand/logo-truong.png`, `logo-khoa.png`) are preserved across light and dark themes without inversion filters.

---

## Deployment

Deployed automatically to GitHub Pages via `.github/workflows/deploy.yml` on pushes to `main` (runs data, type, build, and link checks before publishing).

> **Note:** Ensure VitePress `base` is configured as `/fit-hcmue-docs/` to match the repository URL.

---

## License

Code and portal infrastructure are maintained for FIT HCMUE students. Usage rights for individual study materials belong to their respective authors and sources.
