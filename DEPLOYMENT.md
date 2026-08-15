# Deployment Reference

## Build command

```bash
pnpm install --frozen-lockfile
pnpm check
pnpm build:static
```

Static production output: `dist/public/`.

For the bundled Express server, run:

```bash
pnpm build
pnpm start
```

## Vercel deploy command

```bash
pnpm deploy:vercel
```

Alternatively, import the GitHub repository in Vercel. The included `vercel.json` supplies the install command, build command, output folder, and SPA rewrite.

## GitHub Pages deployment

1. Upload the complete project root to a GitHub repository.
2. Push to the `main` branch.
3. Open **Repository Settings → Pages**.
4. Set **Source** to **GitHub Actions**.
5. The included `.github/workflows/deploy-pages.yml` installs dependencies, type-checks, builds with the repository subpath, creates `404.html`, and publishes `dist/public`.
6. View deployment status under **Actions**. The site URL will be `https://YOUR_USERNAME.github.io/YOUR_REPOSITORY/`.

No manual Vite base-path edit is needed. `vite.config.ts` reads the repository name automatically in GitHub Actions.
