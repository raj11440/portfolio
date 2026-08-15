# Raj Gandhi Kumar — Portfolio Complete Resources

This package contains the complete portable source code, production build, and visual resources for Raj Gandhi Kumar's portfolio website. The portable source has been adjusted to use bundled local media instead of Manus-hosted asset URLs.

## Package contents

| Folder | Contents |
|---|---|
| `source/` | Complete React 19 + TypeScript + Tailwind 4 application source |
| `source/client/public/resources/` | All locally bundled images, logos, skill icons, and generated portraits used by the portable source |
| `resources/` | A separate, convenient copy of all visual resources, including the original uploaded profile photo |
| `production-build/` | Prebuilt production output that can be served directly |
| `FILE-LIST.txt` | Full inventory of packaged files |
| `ATTRIBUTION.md` | Asset and trademark notes |

## Run locally

Requirements: Node.js 22 or later and pnpm 10 or later.

```bash
cd source
pnpm install
pnpm dev
```

Open the local address printed by Vite, normally `http://localhost:3000`.

## Build for production

```bash
cd source
pnpm install
pnpm build
pnpm start
```

The production files are generated under `source/dist/`. A verified build is also supplied in `production-build/`.

## Important source files

| File | Purpose |
|---|---|
| `source/client/src/pages/Home.tsx` | Portfolio content, navigation, education, skills, projects, experience, contact details, hero, and star animation |
| `source/client/src/index.css` | Theme tokens, typography, colors, spacing, and global styling |
| `source/client/src/App.tsx` | App shell, routing, theme provider, and error boundary |
| `source/client/index.html` | Page metadata, title, viewport, and font loading |
| `source/package.json` | Dependencies and development/build commands |

## Editing content

Most personal information is stored directly in `source/client/src/pages/Home.tsx`. Search for these sections to update the portfolio:

- `skills`
- `projects`
- `education`
- `experience`
- `additionalQualifications`
- `About Section`
- `Contact Section`

All visual assets are referenced from `/resources/...` and are stored in `source/client/public/resources/`.

## External links retained intentionally

The portfolio still links to Raj's public profiles and documents:

- GitHub: `https://github.com/raj11440`
- LinkedIn: `https://www.linkedin.com/in/raj-gandhi-k-141756199/`
- Resume: Google Drive URL configured in `Home.tsx`
- Location: Google Maps search URL configured in `Home.tsx`
- Fonts: Google Fonts (`Inter` and `Sora`)

These are navigation links, not required media dependencies.

## Deployment options

The `source/` folder can be deployed to a Node-compatible host after running `pnpm build`. For a static host, deploy the contents of `source/dist/public/` and configure unknown routes to return `index.html`. The included Express server already handles this behavior when running `pnpm start`.

Current published site at package time: `https://rajgportfoli-jtlnnc3i.manus.space`

## Verification

The source passed `pnpm check` and `pnpm build` before packaging. The portable local-asset version was rebuilt and verified again during export.
