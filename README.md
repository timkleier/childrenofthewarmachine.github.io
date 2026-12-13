# childrenofthewarmachine.com

Book site for *Children of the War Machine* by A.R. Swift. Built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Develop

```sh
pnpm install
pnpm dev        # http://localhost:4321
pnpm build      # outputs to dist/
pnpm astro check
```

## Structure

- `src/data/books.ts`: all book copy, the buy link, reviews and rating. Edit content here.
- `src/components/Hero.astro`: the hero. It sets `--hero-progress` (0 → 1 as you scroll past the hero), so moon layers can be added inside `.hero__art` later and driven by that variable.
- `src/components/BackCover.astro`, `Reviews.astro`, `BuyBar.astro`: the page sections and the sticky buy bar.
- Elements with `data-reveal` fade in on scroll. Stagger them with `style="--reveal-delay: 0.15s"`.
- `public/CNAME` sets the custom domain. `public/og-image.jpg` is the social share image.

## Deploy

Every push to `main` deploys through `.github/workflows/deploy.yml`. In the repo's settings, set **Pages → Source** to **GitHub Actions**. Then point the domain's DNS at GitHub Pages.
