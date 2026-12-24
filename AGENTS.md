# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Commands

```bash
pnpm dev          # Start development server
pnpm build        # Build for production (static export to /out)
pnpm lint         # Run Biome linter
pnpm format       # Format code with Biome
pnpm check        # Lint and format with auto-fix
```

## Architecture

This is a Next.js 16 static site for JeJune Moon (a music/art project showcase). It exports as a static site (`output: 'export'`).

### Key Patterns

- **Path alias**: `@/*` maps to `./src/*`
- **Fonts**: MuseoModerno (headings via `font-header`) and Lato (body via `font-body`) loaded via `next/font/google`
- **Styling**: Tailwind CSS v4 with custom utilities defined in `globals.css` (perspective-1000, preserve-3d, backface-hidden, rotate-y-180)
- **Utility function**: `cn()` in `src/lib/utils.ts` merges Tailwind classes using clsx + tailwind-merge
- **Data validation**: Zod schemas in `src/lib/schemas.ts` validate project data from JSON

### Component Structure

- `src/app/` - Next.js App Router pages and layout
- `src/components/` - React components (Header, Menu, Slider use framer-motion for animations)
- `src/lib/` - Utilities and schemas
- `src/app/projects.json` - Project data (validated by ProjectsListSchema)

### Adding Releases

Use the [add-release skill](.agents/skills/add-release/SKILL.md) when adding a music release. It covers finding platform links, selecting supplied or local artwork, making MP3 snippets, uploading assets to Google Cloud Storage, and updating the catalog.

### Styling Conventions

Biome enforces:
- 4-space indentation
- Single quotes, semicolons, ES5 trailing commas
- 150 character line width

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
