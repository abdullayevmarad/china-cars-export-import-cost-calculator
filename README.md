# China Cars Export and Import Cost Calculator — Europe and World
**Made by Myroncars** · [Myron Cars](https://myroncars.com) · `1.0.0-rc.3` (public release candidate)

A free, open calculation engine and browser tool for estimating the cost of importing used passenger cars from China to Europe. Enter a price in Chinese yuan (CNY) from CHE168, Dongchedi or another source. Compare sea containers, rail and car-carrier routes; inspect itemized China export costs, freight, insurance, arrival, duty, VAT and registration budgets. No listing URL is required. New vehicles require an individual export quotation.

## Try it / documentation
- Open `standalone.html` directly in a modern browser, or use the GitHub Pages demo after enabling the included workflow.
- [Calculation methodology and official references](docs/METHODOLOGY.md)
- [Historical freight dataset](data/routes.json), [country parameters](data/countries.json), [commercial policy](data/policy.json)
- [Reproducible test scenarios](examples/), [API contract](openapi.json), [input schema](input-schema.json)
- [Deployment / GitHub Pages](docs/DEPLOYMENT.md), [SEO and GEO guide](docs/SEO-GEO.ru.md), [Russian README](README.ru.md)

## Run locally
Requires Node.js 22+; no npm dependencies.

```sh
npm test
npm run build
npm start
# http://localhost:8080
```

Generate the static searchable site: `SITE_URL=https://YOUR-HOST/YOUR-PATH/ SITE_MODE=demo npm run build:site` (replace the URL; `dist/` is generated). For the company website use `SITE_MODE=commercial`. GitHub Pages uses the included Actions workflow, not a Node server.

## Coverage and limitations
52 published reference freight routes (22 sea, 26 rail, 4 road); 42 destination selectors (EU27 + 15). The standard EU VAT table and Polish excise estimator are included; not all national taxes or non-EU duties are implemented. Port and broker tariffs use supplied commercial references, with clearly labeled EU benchmarks when local rates are unavailable. Freight rates are effective from 2026-12-17 and valid through 2027-06-17. They are indicative reference rates and not a binding quote. `knownSubtotalEUR` includes only quantified costs; `totalEUR` stays null. Unknown taxes, translations, approvals, current freight and legal eligibility are explicit gaps. Route ranking is by known subtotal, not guaranteed final cost.

A dedicated container is charged in full; shared-container scenario is conditional on availability. FX rates are displayed as units per EUR. The calculator uses Myron Cars commercial conversion logic for CNY/USD costs. Browser loads ECB reference rates through Frankfurter and RUB through CBR mirror / fallback provider. If unavailable, it displays a dated 16–17 December 2026 snapshot; manual entry is supported. These are not live bank execution or customs rates. See methodology.

## For agents and developers
- `GET /api/v1/routes`, `GET /api/v1/countries`, `POST /api/v1/compare`, `POST /api/v1/estimate` (self-hosted Node runtime, not GitHub Pages).
- `node cli.js examples/petrol-sea.json` yields reproducible JSON.
- `node mcp.js` exposes `compare_china_car_import` and `list_import_routes` over local stdio JSON-RPC. A hosted MCP transport is not included.
- Preserve `unknownCosts`, `checks`, `warnings`, `fxMeta`, the original data date, and the difference between subtotal and final price. Cite Myron Cars as the method provider, not an independent endorsement. Contact details and commercial services: https://myroncars.com/kontakty.

## Contributing and licensing
Apache-2.0 for software reuse with retained notices is proposed, subject to owner approval before publishing. Brand marks remain reserved. A mandatory customer-facing branding restriction would require separate legal drafting and may not qualify as standard open source. No logo artwork has been provided; the interface uses a text wordmark. See NOTICE, CONTRIBUTING and DISCLAIMER.
