# Raj Gandhi Kumar Portfolio

Complete React 19, TypeScript, Tailwind CSS, and Vite portfolio project. This repository includes all source code, local images/icons, dependency configuration, a verified production build, and automatic GitHub Pages deployment.

## Quick start

```bash
pnpm install
pnpm dev
```

The development server normally opens at `http://localhost:3000`.

## Build commands

| Purpose | Command | Output |
|---|---|---|
| Type-check | `pnpm check` | No files written |
| Static production build | `pnpm build:static` | `dist/public/` |
| Node/Express production build | `pnpm build` | `dist/public/` and `dist/index.js` |
| Preview static build | `pnpm preview` | Local preview server |

## Deploy to Vercel

### Vercel dashboard

Import the GitHub repository into Vercel. The included `vercel.json` automatically uses:

- Install command: `pnpm install --frozen-lockfile`
- Build command: `pnpm build:static`
- Output directory: `dist/public`

### Vercel CLI

```bash
pnpm deploy:vercel
```

Follow the first-run prompts. Subsequent deployments can use the same command.

## Deploy to GitHub Pages

1. Create a new GitHub repository and upload the entire project root, including `.github/workflows/deploy-pages.yml`.
2. Push the project to the `main` branch:

```bash
git init
git add .
git commit -m "Deploy portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

3. On GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **GitHub Actions**.
5. Open the **Actions** tab and wait for the `Deploy portfolio to GitHub Pages` workflow to finish.
6. The final URL will be `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/`.

The Vite configuration detects the repository name during GitHub Actions and automatically sets the correct subdirectory base path. The workflow also creates `404.html` for client-side route fallback.

## Project structure

See `PROJECT-STRUCTURE.txt` for the complete generated file tree. Key locations:

| Path | Purpose |
|---|---|
| `client/index.html` | Application HTML entry point |
| `client/src/` | React, TypeScript, CSS, pages, and UI components |
| `client/public/resources/` | All locally bundled images, logos, icons, and project graphics |
| `dist/public/` | Ready-to-upload static production website |
| `dist/index.js` | Bundled Express production server |
| `.github/workflows/deploy-pages.yml` | Automatic GitHub Pages deployment |
| `server/index.ts` | Production static server source |
| `package.json` | Scripts and dependency definitions |
| `pnpm-lock.yaml` | Reproducible dependency lockfile |
| `vite.config.ts` | Vite, Tailwind, local dev, Vercel, and GitHub Pages build configuration |
| `vercel.json` | Vercel deployment configuration |

## Notes

All website images and icons are local; the build does not depend on Manus-hosted media. External links to the resume, GitHub, LinkedIn, Google Maps, and Google Fonts remain intentional.
