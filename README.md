# Sayani Ghosh — Portfolio

Portfolio website of **Sayani Ghosh**, a graphic and visual designer based in Kolkata. It shows ten projects (108 pieces): e-commerce listings, social campaigns, logos and brand identities, print, one app UI and personal illustration.

**Live site:**

- Vercel: https://sayani-portfolio-website.vercel.app/
- GitHub Pages: https://sayanighosh2801-tech.github.io/sayani-portfolio-website/

## Pages

| Route | What's there |
| --- | --- |
| `/` | Hero slideshow, intro, featured projects, services, about, brands, contact |
| `/works/` | All ten projects |
| `/works/<project>/` | Project gallery with a full-screen image viewer (arrow keys, Esc) |

The CV can be downloaded from the menu and the footer.

## Built with

Next.js 16 (static export), React 19, TypeScript, CSS Modules, [GSAP](https://gsap.com/) and [Lenis](https://github.com/darkroomengineering/lenis) for animation and smooth scrolling. The Switzer typeface is self-hosted.

## Run locally

Needs Node.js 24 (see `.nvmrc`).

```bash
npm install
npm run dev        # http://localhost:3000
npm run check      # lint + typecheck + build
```

`npm run build` writes the static site to `out/`.

## Deploy

Every push to `main` publishes the site in two places:

- **Vercel** builds it from the repository at the domain root. No settings are needed.
- **GitHub Pages** is built by `.github/workflows/deploy.yml`. The workflow sets `NEXT_PUBLIC_BASE_PATH=/sayani-portfolio-website` so asset links work under the repository subpath.

## Editing content

- Text, projects, clients and experience: `src/components/sites/sayani/data.ts`
- Image list per project: `src/components/sites/sayani/manifest.json`
- Images: `public/sites/sayani/work/<project>/` (full size) and `.../thumb/`

## Copyright

© 2026 Sayani Ghosh. All rights reserved.

All designs, artwork, photographs, the CV and other portfolio content on this site and in `public/` belong to Sayani Ghosh. They may not be copied, reused or redistributed without her written permission.

The source code is released under the MIT License. See [LICENSE](LICENSE) for details.
