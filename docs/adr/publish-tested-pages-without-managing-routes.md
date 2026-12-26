---
date: 2026-12-25
status: proposed
---

# Publish tested pages without managing routes

## Context

[Serve support pages from the app repository](serve-support-pages-on-cloudflare-workers.md) keeps site checks with the app.
Updating a [Custom Domain](https://developers.cloudflare.com/workers/authorization/workers/#routes-and-custom-domains) requires permissions beyond publishing a Worker.

## Decision

Keep the tests and static build in the app repository.
Package the tested files and Worker configuration together.
Call the [shared publisher](https://github.com/34dipity/worker-sites) at a fixed commit with the artifact ID.
Manage the domain in Terraform and keep credentials in the existing publication environment.

## Alternatives

Keeping the route in Wrangler simplifies initial setup but grants the publisher authority over routing.

## Consequences

A site move requires a separate domain change.
Review publisher updates before merging them.

## Confirmation

Require an empty domain plan, browser tests, and a Wrangler dry run from the archive.
Check the public pages after an approved deployment.
Revisit the split if the site needs server code.
