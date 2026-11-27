# Security

## Reporting a vulnerability

Email **hello@numbers.sg** with the subject “Security” and the details, with a proof of concept if you have one. Please don't open a public issue for a vulnerability.

We aim to acknowledge within two working days and to keep you updated while we fix it. If you'd like credit, say so.

## Scope

Everything published under this organisation, and the services it talks to: `numbers.sg`, the data API at `numbers.sg/api/v1/` and the MCP server at `numbers.sg/api/mcp`.

Out of scope: volumetric denial of service, rate limiting working as described on [numbers.sg/developers](https://numbers.sg/developers/#limits), and scanner findings with no demonstrated impact.

## Keys

There are none. The API and the MCP server are read-only and need no key, so there is nothing of yours to leak.
