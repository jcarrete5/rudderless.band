# rudderless.band

This repository hosts the source code for the Rudderless band website. View the
production site at: <https://rudderless.band/>.

## Development

This project uses [Vite](https://vite.dev/) for it's build system and production
and preview sites are deployed to [Cloudflare](https://dash.cloudflare.com/).

To get started developing the site, use

```bash
npm ci
npm run dev
```

This will install development dependencies and start a development server to
Vite the site and any changes while developing.

### Structure

The main entry point for the website is `index.html`.

This project is structured as a Vite project. Consult `vite.config.ts` and the
[Vite documentation](https://vite.dev/config/) to understand how the project is
organized.

## Deployment

Deployment is managed automatically through Cloudflare. The site is
automatically deployed when changes are pushed to the `main` branch. Preview
builds are deployed on pull requests targeting the `main` branch.
