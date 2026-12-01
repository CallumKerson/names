# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this
repository.

## Project Overview

Vue 3 + TypeScript web application that analyzes UK baby name data (1996-2024) and calculates gender
scores. The gender score ranges from -1.0 (100% masculine) to +1.0 (100% feminine), calculated as
`(girls_total - boys_total) / total_count`.

## Development Commands

This project uses [mise](https://mise.jdx.dev/) for tools and tasks. Its config, lockfile and
the linter configs live in `.config/`; pnpm settings live in `pnpm-workspace.yaml`.

- `mise run dev` - Start Vite development server
- `mise run build` - Build for production (includes data processing and type checking)
- `mise run process-data` - Process the XLSX file into JSON
- `mise run fix` / `mise run fix-all` - Format and fix changed / all files with hk
- `mise run check` / `mise run check-all` - Check changed / all files with hk
- `mise run lint` - Lint with oxlint (type-aware)
- `mise run lint-fix` - Lint with oxlint (type-aware, auto-fix enabled)
- `mise run types` - Run Vue type checking only
- `mise run ci` - Run what CI runs: checks, lint and build
- `mise run install` - Install dependencies

**Before committing**: Run `mise run fix-all`, then `mise run check-all` and `mise run lint`.

## Data Pipeline Architecture

The project has a two-stage data architecture optimized for performance:

### 1. Data Processing (Build-time)

XLSX file `data/babynames1996to2024.xlsx` → `scripts/process-names-data.ts` → JSON files in
`public/data/`:

- **`names-aggregate.json`** (~2.2MB, ~320KB gzipped): Contains aggregate totals for all names (used
  for initial page loads)
- **`yearly/{letter}.json`**: Per-letter yearly breakdowns (loaded on-demand for charts)
- **`yearly-ranks/{letter}.json`**: Per-letter pre-computed yearly rankings by total count
- **`stats-changes.json`** (~5KB): The stats page's biggest risers, fallers and gender score shifts
  between the first and last year, computed with `computeStatsChanges()` in
  `src/utils/calculations.ts`

The processing script:

- Converts ONS XLSX data into optimized JSON
- Stores names with original capitalisation (e.g. "Oliver", "Aadam") — not lowercased
- Handles privacy redactions ('S' for counts ≤2) by converting to null
- Merges boys and girls data into unified records

### 2. Data Access Pattern (Runtime)

`src/composables/useNamesData.ts` implements a three-tier caching strategy:

1. **Module-level cache**: Data loaded once and shared across all component instances
2. **Aggregate-first loading**: Small aggregate file loads immediately
3. **Per-letter lazy loading**: Yearly data split by first letter, loaded on-demand per name and
   cached. Only the letters actually viewed are fetched, keeping typical session transfers small.

## Code Architecture

### Router Structure

Seven routes (defined in `src/router/index.ts`):

- `/` - Browse top names by total count (default page, name: "browse")
- `/popular` - Redirects to `/`
- `/score` - Filter names by gender score range
- `/nearest` - Names closest to a target score
- `/stats` - Dataset analytics and superlatives
- `/name/:name` - Individual name detail with charts
- `/name/:name/year/:year` - Specific year breakdown

### Key Utilities

- **`src/utils/calculations.ts`**: Pure functions for gender score calculations, rankings, and
  filtering
  - `calculateGenderScore()` - Core formula implementation
  - `computeRankings()` - Three-dimensional ranking (overall, girls, boys)
  - Filter helpers for feminine/masculine/neutral name categorization

- **`src/utils/formatters.ts`**: Display formatting functions (number/score/percent formatting,
  gender category/colour helpers)

- **`src/utils/concentration.ts`**: Name concentration analysis (Lorenz curve style datasets for
  Chart.js)

### Component Organization

- **Pages** (`src/pages/`): Route-level components
- **Components** (`src/components/`): Reusable UI components
  - `app-layout.vue` - Main layout wrapper with navbar and search
  - `chart-container.vue` - Chart.js line chart with clickable points
  - `names-table.vue` - Sortable name list with pagination support
  - `name-stats-table.vue` - Individual name statistics grid with rank links
  - `name-search.vue` - Real-time autocomplete search with keyboard navigation
  - `breadcrumb-nav.vue` - Breadcrumb navigation (small/large variants)
  - `score-slider.vue` - Interactive gender score filter with gradient

### Path Alias

`@` maps to `src/` directory (configured in `vite.config.ts`)

## Data Model

See `src/models/types.ts` for complete type definitions. Key interfaces:

- **NameData**: Raw name with totals (girls-first) and optional yearly breakdowns
- **NameDataComputed**: Extends NameData with calculated `genderScore` and `totalCount`
- **Ranks**: Three-dimensional ranking (overall, girls, boys)

## Tooling

- **Build**: Vite 8
- **Linting**: oxlint with TypeScript plugin and eslint-plugin-perfectionist
- **Formatting and checks**: hk, running oxfmt, rumdl, tombi, ryl, typos and jactionlint
- **Type checking**: vue-tsc with TypeScript 5.9
- **Package manager**: pnpm

## Colour Scheme

Gender score colours used throughout the app:

- **Feminine (score > 0.3)**: `#7c3aed` (purple)
- **Masculine (score < -0.3)**: `#059669` (green)
- **Neutral**: `#f59e0b` (amber — also the app's primary/accent colour)

## Important Notes

- Names are stored with original capitalisation in the JSON data (e.g. "Oliver", "A'isha") — always
  use case-insensitive comparison when searching/filtering
- Missing/redacted data is handled with null values (never 0)
- Rankings break ties by frequency (higher count wins)
- The `process-data` script must be run before building if CSV files change
- Girls-first convention: throughout the codebase, girls/feminine properties and UI elements are
  ordered before boys/masculine
