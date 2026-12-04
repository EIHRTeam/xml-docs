# SKLAND Wiki XML Docs

Documentation for the SKLAND Wiki XML format and its toolchain. The site is available at [xml.eihrteam.org](https://xml.eihrteam.org) and [xml.endfield.org.cn](https://xml.endfield.org.cn). It uses the [EIHRTeam documentation framework](https://github.com/EIHRTeam/documents).

## Develop locally

Use Node.js 26.13 or later and pnpm 12.26.0. Install `xmllint` for XSD checks. macOS provides it at `/usr/bin/xmllint`. On Debian or Ubuntu, install `libxml2-utils`.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open <http://localhost:3000/>. Edit pages under `content/en/`, `content/zh-cn/`, and `content/zh-hant/`. Keep translated pages at matching relative paths. Site settings live in `docs.config.json`. The downloadable XSD is in `public/schema/`, and the draft in `temp/` is outside the published content tree.

Run `pnpm check:schema` to verify the XSD and its examples. Run `pnpm check:docs` to validate the documentation examples, routes, and links, and `pnpm typecheck` to check the site project.

## Build and preview

| Build command | Output | Preview command |
| --- | --- | --- |
| `pnpm build` or `pnpm build:spa` | `dist/static/` | `pnpm preview --target static` |
| `pnpm build:ssr` | `dist/node/` | `pnpm preview --target node` |
| `pnpm build:worker` | `dist/cloudflare/` | `pnpm preview --target cloudflare` |
| `pnpm build:vercel` | `.documents/vercel/.next/` | `pnpm preview --target vercel` |

The [deployment workflow](.github/workflows/deploy-worker.yml) deploys the `skland-xml-docs` Worker on pushes to `main` and manual runs from `main`. Set the `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN` GitHub Actions secrets before enabling deployment in the new repository.

## Deploy to Vercel

Import this repository into Vercel with the repository root as the project root. [`vercel.json`](vercel.json) selects the Next.js preset and uses pnpm 12.26.0 for installation and `pnpm build:vercel`.

Set the Vercel **Output Directory** to `.documents/vercel/.next` relative to the repository root. Vercel packages the Next.js output into functions and static assets, including the server-rendered documentation pages and the locale redirect.

The [documentation workflow](.github/workflows/check.yml) runs the XSD checks separately with `xmllint`.

## License

Copyright © 2026 Endfield Industries Human Resource Team.

The SKLAND XML documentation is licensed under [Creative Commons Attribution-ShareAlike 3.0 China Mainland](https://creativecommons.org/licenses/by-sa/3.0/cn/). See the site's About page for attribution and license details for third-party material. The documentation framework is [Apache-2.0 licensed](https://github.com/EIHRTeam/documents/blob/main/LICENSE), and the XML converter is [MIT-licensed](https://github.com/EIHRTeam/xml/blob/main/LICENSE).
