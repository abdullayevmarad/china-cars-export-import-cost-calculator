# Local validation — 17 December 2026
- Node.js 22: 14 automated tests passed (cost logic, rates, thresholds, containers, terminal fees, taxes, missing costs, validation).
- Six synthetic input scenarios executed using the CLI/engine. Not actual customer quotations.
- REST `/health` and `/api/v1/compare` verified locally with Node fetch on a free port; no production deployment.
- MCP `tools/list` returned tool metadata over local stdio. Full third-party MCP client integration unverified.
- Chromium via Playwright: standalone document injected via set_content, FX response mocked, calculation, language switch, JSON and XLSX downloads verified; no JS runtime errors. Direct file/HTTP navigation blocked by test environment policy. Actual live external FX requests, print-to-PDF, share-link navigation and hosted deployment are not verified end-to-end.
- Tax rules and commercial data need final customs broker/owner review, as described in release checklist. This release intentionally does not output a firm all-in price.

## RC3 publication package validation (17 December 2026)
- 17/17 Node tests: original 14 engine tests plus 3 static site build tests (sitemap, reciprocal hreflang, demo/primary canonical, lead-button separation, JSON).
- Commercial build generated 14 HTML pages. Parsed HTML title, H1, canonical, Open Graph and sitemap XML validated. Site generator tested with demo URLs and optional primary canonical. No deployment to GitHub or Myron Cars has been executed.
- Chromium: direct HTML injection, all external network requests blocked; automatic dated FX fallback, route calculation, route detail modal and recalculation after input edit passed; no browser JS errors. Live FX from customer browser is still unverified.
- Checked source for private partner name and account email; neither found. The publicly approved rates and margin remain in source. No original private spreadsheets included.
- GitHub Actions workflow supplied but not executed against a live repository. SEO indexing, lead analytics, actual HTTPS API and remote MCP remain unverified/unconfigured.
