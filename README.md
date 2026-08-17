# DevOps Portfolio

Minimalist editorial portfolio built with Next.js 15, TypeScript, Tailwind CSS 4, Motion and Lucide Icons.

## Run locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

Quality checks:

```bash
npm run lint
npm run typecheck
npm run build
npx playwright install chromium
npm run test:e2e
```

## Edit portfolio content

All personal content, social links, projects, experience, education, certifications, technologies and the GitHub username live in:

`src/data/portfolio.ts`

When a real GitHub username is available, replace `githubUsername` and `contributionCount`. Until then, the activity section intentionally displays a correctly sized local placeholder.

## Replace local assets

- `public/images/avatar-photo.png` — replace with the real square portrait.
- `public/images/avatar-manga.png` — replace with the alternate square illustration.
- `public/images/outside-*.png` — replace with three vertical lifestyle photos.
- `public/projects/*.svg` — replace with project screenshots while keeping the paths in the data file in sync.
- `public/resume-placeholder.txt` — replace with a real PDF, then update `person.resume`.

All current bitmap placeholders were generated specifically for this portfolio and are stored locally; there are no hotlinked images.

## Routes and behavior

- `/` — complete portfolio with light/dark theme, scroll reveals and chat widget.
- `/projects/[slug]` — statically generated case-study pages.
- Theme preference is saved to `localStorage` and initially follows the system setting.
- Motion respects `prefers-reduced-motion`.
