## Purpose

Help an AI coding agent become productive quickly in this repository by describing the architecture, conventions, developer workflows, and concrete examples to follow.

## Big Picture

- This is a Next.js (app directory) project using the experimental/Canary Next 16 app-router pattern. Routes live under `app/` and may include nested route groups (e.g. `app/(auth)/...`).
- Server components are the default. Add `"use client"` at the top of a file when you need client-side features (hooks, state, event handlers).
- Styling is Tailwind CSS (v4) with a custom `tailwind.config.ts`. Utility helpers (`cn`) and `class-variance-authority` (`cva`) are used for component styling.

## Key Files & Locations

- `app/layout.tsx` - global/root layout and font/theme metadata.
- `app/(auth)/sign-in/page.tsx` and `app/(auth)/sign-up/page.tsx` - examples of grouped/nested routes.
- `app/(root)/page.tsx` - main app landing route (example of route structure).
- `components/ui/` - atomic UI components (see `components/ui/button.tsx` for `cva` + `cn` example).
- `lib/utils.ts` - shared helpers (`cn`, date/amount formatting, simple encrypt/decrypt helpers) — use `cn` when composing Tailwind class strings.
- `tailwind.config.ts` - color palette, animations, and plugin usage (`tailwindcss-animate`).
- `public/icons/` - static icons and assets referenced from layouts and components.
- `types/index.d.ts` - project-wide type augmentations.

## Conventions & Patterns (Concrete)

- Styling helpers: use `cn(...classNames)` from `lib/utils.ts` to merge classes. This internally uses `clsx` + `twMerge`.
- Component variants: `components/ui/button.tsx` demonstrates `class-variance-authority` (`cva`) patterns. Follow the same `variants` + `defaultVariants` shape for new UI components.
- Fonts & metadata: `app/layout.tsx` registers fonts via `next/font/google` and sets `metadata`. Keep metadata updates here.
- Server vs Client: files in `app/` are server components by default. Add `"use client"` only when necessary. If a component uses `useState`, `useEffect`, or browser-only APIs (like `window`), convert it to client component.
- Routing & layouts: add new nested routes by creating a folder under `app/` with `page.tsx` (route), optional `layout.tsx` (nested layout), and `loading.tsx` (loading UI).

## Developer Workflows & Commands

- Start dev server (uses Turbopack): `npm run dev` (expands to `next dev --turbopack`).
- Build for production: `npm run build` (`next build --turbopack`).
- Start production server locally: `npm run start`.
- Lint: `npm run lint` (uses `eslint` and `eslint-config-next`).

Notes: Turbopack is enabled via CLI flags in `package.json` scripts — mind that some third-party tooling or plugins may behave differently under Turbopack.

## Integration Points & External Dependencies

- `next-themes` for theme management (dark/light class toggling). Check `app` layouts for how theme class is applied.
- `tailwindcss-animate` plugin is used in `tailwind.config.ts` for animations.
- `@radix-ui/react-slot`, `class-variance-authority`, `tailwind-merge`, and `clsx` are commonly used for building accessible, variant-driven components.

## Editing Guidelines for AI Agents (Actionable)

- Keep PRs small and focused: change one route or component per PR.
- Follow the `cva` + `cn` pattern when adding new UI components. Example: `components/ui/button.tsx`.
- Prefer server components. Only add `"use client"` when component needs client-only behavior. If converting, ensure props passed from server components remain serializable.
- Update `tailwind.config.ts` only when you need new theme colors or utilities; reuse existing palette for consistency.
- If touching global layout, update `app/layout.tsx` (fonts/metadata) rather than sprinkling font imports across components.

## Troubleshooting & Debugging Tips

- If a component behaves differently in dev vs build, try `npm run build` then `npm run start` to reproduce production behavior (Turbopack differences).
- Missing styles usually mean Tailwind `content` paths need updating in `tailwind.config.ts` — ensure new folders are included.
- When runtime errors reference `window` or `document`, check whether the component is accidentally a server component; add `"use client"` if needed.

## Where to Look for Examples

- Component pattern: `components/ui/button.tsx` (cva, cn, variants).
- Shared helpers: `lib/utils.ts` (formatting, `cn`).
- App structure & fonts: `app/layout.tsx`.
- Styling & tokens: `tailwind.config.ts`.

---

If any area is incomplete or you'd like more detail (examples for a new component, route, or a suggested PR template), tell me which section to expand. I can iterate on this file.
