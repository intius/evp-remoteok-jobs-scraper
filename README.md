# RemoteOK jobs Scraper & Unofficial API (Python, Node.js, MCP)

[Run RemoteOK Jobs Scraper on Apify](https://apify.com/evpp/remoteok-jobs) to export RemoteOK jobs data as clean JSON, CSV, Excel, or an API feed. This repository is a developer quick-start kit with working Python and Node.js clients, an MCP configuration, a real sample dataset, and an n8n automation template.

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-orange)](https://apify.com/evpp/remoteok-jobs)

[Open the documentation and crawlable sample explorer](https://intius.github.io/evp-labs-data-extractors/actors/remoteok-jobs/) for quick inputs, integration links, real sample rows, and ready-made task examples.

## Why use this RemoteOK jobs scraper?

- Export RemoteOK jobs data without building or maintaining a custom scraper
- Get flat, schema documented JSON ready for analytics, lead generation, market research, and AI agents
- Run manually, on a schedule, through the Apify API, or through MCP compatible AI tools
- Use the included 25+ row sample dataset to prototype before running the live Actor

Built for Remote-work recruiters, HR tech, job aggregators, AI agent builders.

## Quick start on Apify

Open [https://apify.com/evpp/remoteok-jobs](https://apify.com/evpp/remoteok-jobs) and use this input:

```json
{
  "tag": "dev",
  "maxItems": 10
}
```

## Python

```bash
pip install -r requirements.txt
export APIFY_TOKEN=your_apify_token
python python/run.py
```

On Windows PowerShell, use `$env:APIFY_TOKEN="your_apify_token"` instead of `export`.

## Node.js

```bash
npm install
export APIFY_TOKEN=your_apify_token
node node/run.mjs
```

## MCP and AI agents

Add the hosted Apify MCP server from `mcp-config.json` to your MCP client:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=evpp/remoteok-jobs"
    }
  }
}
```

Then ask your agent to run `evpp/remoteok-jobs`, inspect the output schema, or export the latest dataset. The direct MCP URL is `https://mcp.apify.com/?tools=evpp/remoteok-jobs`.

For multi-source public data agents, use the [EVP Public Data MCP server](https://github.com/intius/evp-public-data-mcp). It is published in the Official MCP Registry as `io.github.intius/evp-public-data-mcp` and is also available as a one-click Claude Desktop MCPB release.

## n8n automation

Import `n8n-workflow.json` into n8n, select your Apify credential, replace the webhook placeholder, and activate the schedule. The workflow runs the Actor every morning and posts fresh dataset items to your webhook.

## Output schema

| Field | Type | Description |
|---|---|---|
| `id` | string | RemoteOK job ID |
| `position` | string | Job title |
| `company` | string | Hiring company name |
| `url` | string | Canonical RemoteOK job page URL |
| `applyUrl` | string | Application URL (RemoteOK redirect or external ATS link) |
| `location` | string | Location restriction stated on the listing |
| `tags` | string[] | RemoteOK tags assigned to the job (dev, marketing, devops, ...) |
| `salaryMin` | integer | Lower bound of the stated yearly salary range in USD (omitted when not disclosed) |
| `salaryMax` | integer | Upper bound of the stated yearly salary range in USD (omitted when not disclosed) |
| `datePosted` | string | Posting timestamp in ISO 8601 (UTC) |
| `description` | string | Plain-text excerpt of the job description (HTML stripped, up to ~500 characters) |
| `logoUrl` | string | Company logo image URL |
| `verified` | boolean | Whether RemoteOK marks the company as verified |
| `source` | string | Data source identifier (always 'remoteok') |

## Real sample output

The first sanitized row from the included sample dataset:

```json
{
  "id": "1138104",
  "position": "Intermediate Security Engineer, Security Incident Response Team (SIRT)",
  "company": "GitLab",
  "url": "https://remoteok.com/remote-jobs/remote-intermediate-security-engineer-security-incident-response-team-sirt-gitlab-1138104",
  "applyUrl": "https://remoteok.com/remote-jobs/remote-intermediate-security-engineer-security-incident-response-team-sirt-gitlab-1138104",
  "location": "US Only",
  "tags": [
    "devops"
  ],
  "datePosted": "2026-11-25T00:20:28.000Z",
  "description": "GitLab is the intelligent orchestration platform for DevSecOps. GitLab enables organizations to increase developer productivity, improve operational efficiency, reduce security and compliance risk, and accelerate digital transformation. More than 50 million registered users and more than 50% of the Fortune 100* trust GitLab to ship better, more secure software faster. The same principles built into our products are reflected in how our team works: we embrace AI as a core productivity",
  "source": "remoteok"
}
```

## Files in this kit

| File | Purpose |
|---|---|
| `python/run.py` | Working Python Apify API example |
| `node/run.mjs` | Working Node.js Apify API example |
| `mcp-config.json` | MCP server configuration for AI agents |
| `sample-output.json` | First five sanitized sample rows |
| `dataset-snapshot.csv` | 25+ row evaluation snapshot |
| `DATASET_CARD.md` | Dataset documentation and provenance |
| `n8n-workflow.json` | Scheduled n8n automation template |

## Fresh data

This repository contains a static evaluation sample. For current data, run the live Actor: https://apify.com/evpp/remoteok-jobs

## Responsible use

The Actor reads public data from `remoteok.com`. Review the source site's terms and applicable privacy rules before production use.
