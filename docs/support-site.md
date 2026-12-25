# Publish support pages

The app repository contains the public support and privacy pages under `website/`.
The public hostname is `assets-management.yasunobu.dev`.
The static build runs on Cloudflare Workers.
Cloudflare manages the hostname's certificate and Domain Name System (DNS) record.
The [hosting decision](adr/serve-support-pages-on-cloudflare-workers.md) keeps website publication independent of the app release.

From the repository root, run `mise x -- just website-check`.
The gate installs dependencies, checks types, builds static assets, scans dependencies, and rehearses deployment.
Run the browser tests and accessibility audit with `mise x -- just website-ui-test`.
The journeys check the palette, keyboard navigation, narrow layouts, and enlarged text.
The website runs no client scripts and receives no property records from the app.
Static response headers prevent automatic script injection with the documented [no-transform directive](https://developers.cloudflare.com/web-analytics/faq/).
Workers logging, traces, dependency instrumentation, Logpush, and deployment metrics are off in the configuration.
Response headers cancel browser network error reporting policies.

The [website workflow](../.github/workflows/website.yml) verifies pull requests and changes on the default branch.
The verification job packages `dist/` and `wrangler.jsonc` without deployment credentials.
On `main`, the [shared publisher](https://github.com/34dipity/worker-sites/blob/main/docs/publish-static-sites.md) checks the archive and deployment rules before reading credentials.
Terraform manages the Custom Domain and the GitHub environment through the [site definition](https://github.com/34dipity/worker-sites/blob/main/catalog/assets-management.json).
Keep the read-only Doppler Service Token in the `website-production` environment as `DOPPLER_TOKEN`.
Pass the secret by name in the calling job.
The publication job needs [Editor access to the Worker](https://developers.cloudflare.com/workers/authorization/workers/#routes-and-custom-domains).
Keep route changes out of Wrangler.
After deployment, check the public pages with `SUPPORT_ORIGIN=https://assets-management.yasunobu.dev mise x -- just website-ui-test`.
The maintained HTML and styles live in `public/`.
The generated deployment assets live in `dist/`.
