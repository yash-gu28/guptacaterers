# The Pride Saga by Gupta Caterers & Event Management

Static website ready for zero-config deployment on Vercel.

## Project Structure

- `public/index.html` — Production site entry point
- `public/404.html` — Branded 404 fallback page
- `public/favicon.png` — Site crest favicon icon
- `public/robots.txt` — Search engine crawl rules
- `vercel.json` — Vercel static output (`public`), clean URLs, and security headers
- `.vercelignore` — Excludes original Stitch export artifacts and screenshots from CLI uploads

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
npx vercel --prod
```

### Option 2: Git Integration
Push this repository to GitHub, GitLab, or Bitbucket and import it in the Vercel dashboard. Vercel automatically reads `vercel.json` and serves `public/` with no build step required.

## Local Preview

```bash
python3 -m http.server 3000 -d public
```
Then open `http://localhost:3000`.
