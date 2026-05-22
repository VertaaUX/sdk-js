# @vertaaux/sdk-js

Thin JS/TS client for the [VertaaUX API](https://vertaaux.ai) — automated UX, accessibility, and clarity audits. Generated from `docs/vertaaux-api.yaml`.

## Install

```bash
npm install @vertaaux/sdk-js
```

## Quick start

```ts
import { createVertaauxClient } from "@vertaaux/sdk-js";

const client = createVertaauxClient({
  apiKey: process.env.VERTAAUX_API_KEY!,
  baseUrl: "https://vertaaux.ai/v1",
});

const audit = await client.createAudit({
  url: "https://example.com",
  mode: "basic",
});

const status = await client.getAudit(audit.job_id);
console.log(status.status, status.progress);
```

The published README on npm has the full reference: webhook signature verification, pagination helper, typed errors (`ApiError`, `RateLimitError`, `AuthError`, `ValidationError`), and `AbortController` + per-request `timeoutMs` support.

## Links

- **npm:** [@vertaaux/sdk-js](https://www.npmjs.com/package/@vertaaux/sdk-js)
- **API docs:** https://vertaaux.ai/developer-docs
- **Issues:** [open one here](https://github.com/VertaaUX/sdk-js/issues)
- **Other distribution surfaces:** [`@vertaaux/cli`](https://github.com/VertaaUX/cli) · [`@vertaaux/mcp-server`](https://github.com/VertaaUX/mcp-server) · [`VertaaUX/audit-action`](https://github.com/VertaaUX/audit-action)

## Source

This package is built and published from the VertaaUX monorepo. Open issues or feature requests here; pull requests touching SDK behavior need to land in the upstream repo. We're happy to route them.

## License

MIT
