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

## Check the deployment and recover a version

Before merging a website change, open **Workers & Pages** in Cloudflare.
Select `assets-management-support` and open **Deployments**.
Record the version ID serving the working site and confirm it receives all traffic.
If two versions serve traffic, pause the deployment and review the split.
In [worker-sites](https://github.com/34dipity/worker-sites/blob/main/docs/import-existing-settings.md), run `mise x -- just plan worker-site-assets-management` and require an empty plan.

If publication stops or the public checks fail, compare the active version with the recorded ID.
If the working version still serves all traffic, investigate the failure before retrying.
If the failed release is active, request approval to [roll back](https://developers.cloudflare.com/workers/versions-and-deployments/rollbacks/).
Stop if another deployment has superseded the failed release.
After approval, select **Rollback** from the recorded version's menu and confirm the version ID.
Leave the Custom Domain and the workflow unchanged.

Confirm the recorded version receives 100% of traffic.
Run the public browser checks again and confirm the domain plan remains empty.
If the checks fail, pause further deployments and investigate the active version and domain binding.
