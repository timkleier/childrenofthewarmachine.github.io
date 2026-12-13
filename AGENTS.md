## Development

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)

## SEO is a priority

This site exists to help readers find and buy the books, so search visibility comes first. Every change should keep or improve SEO. Before you finish a change, check:

- **One `<h1>` per page**, with a logical `h2` → `h3` order. Headings describe the content, not decoration.
- **Title and description:** each page passes a unique `title` (about 60 characters, book title and author first) and `description` (about 155 characters) to `BaseLayout`.
- **Structured data:** the JSON-LD `@graph` in `src/pages/index.astro` (WebSite, WebPage, Person, BookSeries, Book) stays in sync with `src/data/books.ts`. When a new book ships, add it as its own `Book` with `isPartOf` the series, and add it to the series' `hasPart`. Validate with https://validator.schema.org and Google's Rich Results Test.
- **Don't mark up third-party ratings or reviews** (Amazon, Goodreads) as `AggregateRating` or `Review`. Google's guidelines forbid it and it can trigger a manual action. Showing them on the page is fine.
- **Images** use `astro:assets` (`<Image>` or `<Picture>`) with descriptive `alt` text, and explicit sizes to avoid layout shift. The above-the-fold hero image stays `loading="eager"` with `fetchpriority="high"`.
- **Performance is SEO.** Keep the site static. Don't add client frameworks or third-party scripts without a strong reason. Watch Core Web Vitals (LCP, CLS, INP).
- **Analytics** is Umami (cookieless, no consent banner), loaded in `BaseLayout` in production only. Every outbound "buy" link carries `data-umami-event="buy-click"` and a `data-umami-event-location`, so new ones must too. Don't add heavier trackers such as GA4.
- **Social previews:** keep `public/og-image.jpg` at 1200×630. New pages can pass their own `image`.
- **Crawling:** `@astrojs/sitemap` builds the sitemap automatically, and `public/robots.txt` points to it. Pages that shouldn't be indexed pass `noindex` to `BaseLayout`.
- **Keywords:** `docs/keywords.md` holds the keyword research and content plan. Check it before writing new pages, and update it after new research.
- **Content:** real, useful text beats keyword stuffing. Use the book's genre terms naturally (YA, military space opera, science fiction).
