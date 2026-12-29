<p align="center">
  <img src="assets/cover.png" alt="Cover: three cocktails in front of the Milan cathedral" width="100%" />
</p>

# Milan Cocktail Days

The website of **Milan Cocktail Days**. It is a static site in Italian and English, with pages for the event, the participating bars, sponsors and contacts.

## Stack

- [Astro 6](https://astro.build) as static site generator
- `@builder.io/sdk` for content management
- `@astrojs/sitemap` for the sitemap
- Plain CSS, with no UI framework

## Development

You need Node 22.12 or later.

```bash
npm install
cp .env.example .env   # then fill in the values
npm run dev
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the local development server |
| `npm run build` | Builds the site for production |
| `npm run preview` | Serves the production build locally |
| `npm run optimize-images` | Optimizes the images in `public/` |

## Configuration

The integrations are set with environment variables, listed in [`.env.example`](.env.example):

- Google Tag Manager and Google Analytics 4
- Facebook Pixel
- iubenda, for the cookie policy
- Tally, for the forms

## Structure

```
src/
  pages/        Italian pages (default language)
  pages/en/     English pages
  components/   Header, footer, hero and other components
  layouts/      BaseLayout.astro
  config/       Google Tag Manager and iubenda settings
  i18n/         Language utilities
  scripts/      Client-side tracking
scripts/        Image optimization, social preview image and icons
public/         Images, videos and logos
```

## License

Released under the [MIT License](LICENSE).
