# Vansh Goyal — Creative Developer Portfolio

A responsive, editorial-style portfolio built with **Next.js App Router, React 19, TypeScript and custom CSS**. Features include a motion-led landing page, project case studies, accessible navigation, and a portfolio-aware assistant.

## Getting started

Requirements: Node.js 20+ and npm.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

```bash
npm run typecheck
npm run build
npm start
```

## Structure

- `app/page.tsx` — homepage, selected work, about, expertise and contact
- `app/projects/[slug]/page.tsx` — statically generated project case studies
- `app/api/assistant/route.ts` — assistant API with FAQ fallback, optional AI, input validation and basic request throttling
- `app/globals.css` — custom responsive visual system, motion and reduced-motion support
- `components/` — navigation, reveal animation and assistant widget
- `lib/data.ts` — verified profile facts, project descriptions and capabilities
- `app/sitemap.ts`, `app/robots.ts`, `app/layout.tsx` — SEO and structured metadata

## Content updates

Edit `lib/data.ts` to add or refine projects. Do not claim production outcomes or technologies without evidence. The indoor-navigation and coursework case studies are currently marked as exploratory until their artifacts are verified.

## Optional AI

The assistant runs in grounded, deterministic FAQ mode without external services. To enable model-generated answers, configure server-side `OPENAI_API_KEY` and optionally `OPENAI_MODEL` (default: gpt-4o-mini). Do **not** use `NEXT_PUBLIC_` for secrets. A simple in-memory request limiter is included; for public production use, add distributed rate limiting and abuse monitoring.

## SEO and deployment

Set `NEXT_PUBLIC_SITE_URL` to the actual HTTPS production origin before deployment so canonical metadata, robots and sitemap are correct. Deploy as a standard Next.js application to Vercel.

## Status

Source files have been committed to GitHub. Dependency installation, browser review, and a production build must still be run before claiming production readiness. No deployment is configured.
