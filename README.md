# junaidrasheed.co.uk

Personal portfolio site for Junaid Rasheed, built with [Astro](https://astro.build) and
[Tailwind CSS](https://tailwindcss.com), and deployed to GitHub Pages.

## Editing content

All content lives in [`src/data/portfolio.json`](src/data/portfolio.json), typed by
[`src/types/index.ts`](src/types/index.ts). Each section has a component in
`src/components/`.

GitHub star counts for projects are refreshed weekly by a workflow that opens a PR.
Run `npm run update-stars` to refresh them locally.

## Development

| Command           | Action                                 |
| :---------------- | :------------------------------------- |
| `npm install`     | Install dependencies                   |
| `npm run dev`     | Start a dev server at `localhost:4321` |
| `npm run build`   | Build the site to `./dist/`            |
| `npm run preview` | Preview the build locally              |
| `npm run check`   | Check formatting and lint              |
| `npm run format`  | Format with Prettier                   |

## Deployment

Pushing to `main` runs the checks, builds the site and deploys it to GitHub Pages.
Pull requests run the same checks and a build.
