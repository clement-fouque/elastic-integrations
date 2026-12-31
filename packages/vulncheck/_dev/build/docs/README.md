{{- generatedHeader }}
# VulnCheck KEV Integration for Elastic

## Overview

The VulnCheck KEV integration collects the [VulnCheck Known Exploited Vulnerabilities (KEV) catalog](https://docs.vulncheck.com/community/vulncheck-kev/introduction) with Elastic Agent. VulnCheck KEV lists CVEs that are reported as exploited in the wild. It is a superset of the CISA KEV catalog, and it adds exploit references (XDB) and links to reports of exploitation.

This integration pulls the catalog from the VulnCheck API and keeps one up-to-date entry per CVE in a lookup index, so that you can enrich vulnerability findings with ES|QL `LOOKUP JOIN` on `vulnerability.id`.

The data comes from VulnCheck (https://vulncheck.com). VulnCheck asks for prominent attribution when you use VulnCheck KEV data: please credit VulnCheck as the source wherever you show it.

### Compatibility

This integration works with the VulnCheck API v3, index `vulncheck-kev`. A free Community account is enough.

### How it works

Elastic Agent polls `GET /v3/index/vulncheck-kev` with a CEL input and pages through the results with the API cursor. After the first run, each poll asks only for records modified since the day of the newest `_timestamp` it stored, sorted by `_timestamp` descending. It stops at the first record that it already collected, and moves the stored `_timestamp` forward only after every page of the run succeeded. A failed run leaves the stored value unchanged and writes one error document.

The API filters on whole UTC days, so a poll can read records that it collected before. Each document `_id` is a fingerprint of `vulnerability.id` and `vulncheck.kev.timestamp`: an unchanged record that is read again is rejected as a duplicate (HTTP 409 from Elasticsearch), and a record that VulnCheck changed (a new `_timestamp`) is indexed as a new version.

## What data does this integration collect?

The integration collects one document per VulnCheck KEV record and version, in the `kev` data stream, with these ECS fields: `vulnerability.id`, `vulnerability.enumeration`, `vulnerability.description`, `vulnerability.reference` and `@timestamp` (the date the CVE entered the catalog). All other source fields are under `vulncheck.kev.*`.

A `latest_kev` transform keeps the newest version of each CVE in the lookup index `logs-vulncheck_latest.kev`. The dashboard reads from that index.

Keep the source data stream (`logs-vulncheck.kev-*`) without a deleting retention: unchanged records are collected only once, and a rebuild of the transform reads them from that data stream.

### Supported use cases

- Enrich vulnerability scanner findings with `LOOKUP JOIN` on `vulnerability.id`.
- Track which CVEs are exploited, linked to ransomware, reported by VulnCheck canaries or also listed by CISA.
- Follow newly added entries and upcoming CISA due dates.

## What do I need to use this integration?

- A VulnCheck account. The free Community tier is enough for the `vulncheck-kev` index.
- A VulnCheck API token.
- Outbound HTTPS (443) access from Elastic Agent to `api.vulncheck.com`.

## How do I deploy this integration?

### Agent-based deployment

Elastic Agent must be installed. For more details, check the Elastic Agent [installation instructions](https://www.elastic.co/guide/en/fleet/current/elastic-agent-installation.html). You can install only one Elastic Agent per host.

### Set up steps in VulnCheck

1. Create a free Community account at [vulncheck.com](https://vulncheck.com).
2. Sign in to the VulnCheck portal and create an API token in the token settings.
3. Copy the token. A new token can take about 30 minutes before the API accepts it.

#### Vendor resources

- [VulnCheck KEV introduction](https://docs.vulncheck.com/community/vulncheck-kev/introduction)
- [VulnCheck KEV schema](https://docs.vulncheck.com/community/vulncheck-kev/schema)
- [VulnCheck API v3 index endpoint](https://docs.vulncheck.com/api/v3/indice)
- [Community rate limits](https://docs.vulncheck.com/community/rate-limits)

### Set up steps in Kibana

1. In Kibana, go to **Management** > **Integrations** and search for **VulnCheck KEV**.
2. Click **Add VulnCheck KEV**.
3. Paste the token in **API token**.
4. Set **Interval** (default `15m`).
5. Optional: set **Initial interval** (for example `720h` for 30 days; supported units are `h`, `m` and `s`) to collect only records modified in that window on the first run. Leave it empty to ingest the whole catalog (about 6,600 records, about 100 MB) on the first run. The API filters on whole UTC days, so the window is rounded down to a date.
6. Optional: under advanced options, change **Page size** (1 to 2000, default 100), **HTTP client timeout**, proxy and SSL settings.
7. Save and deploy the policy to an Elastic Agent.

### Validation

1. In Kibana, open **Discover** and select the `logs-*` data view and filter on `data_stream.dataset: vulncheck.kev`.
2. Check that documents arrive and that none has `error.message`.
3. Open the **VulnCheck KEV** dashboard, which reads from `logs-vulncheck_latest.kev`.

## Troubleshooting

- No data and `401` in an error document: the token is wrong or not yet active at the VulnCheck edge. Wait up to 30 minutes after creating a token, then check it.
- `429` responses: the Community tier allows 1,000 requests per minute. The CEL input waits for the `Retry-After` interval and retries.
- Duplicate document warnings (409): expected. An unchanged record that a poll reads again is rejected as a duplicate by the fingerprint `_id`.
- Large first run: with `initial_interval` empty, the first run requests the whole catalog. Set `initial_interval` (for example `720h`) to collect only recent changes. A value that is not a valid duration, such as `30d`, makes the first run write an error document and no request is sent.

## Performance and scaling

Records are large: 15 KB on average and up to about 290 KB. The default page size of 100 keeps a page below a few megabytes. The API filters on whole UTC days, so a poll can read records that it collected before. A run stops at the first record that it already collected, which is normally on the first page, and the fingerprint `_id` rejects any repeat. For more information on architectures that can be used for scaling this integration, check the [Ingest Architectures](https://www.elastic.co/docs/manage-data/ingest/ingest-reference-architectures) documentation.

## Reference

### Inputs used

{{ inputDocs }}

### API usage

This integration uses `GET https://api.vulncheck.com/v3/index/vulncheck-kev` with the parameters `limit`, `sort`, `order`, `start_cursor`, `cursor` and `lastModStartDate`.

### Data streams

#### kev

The `kev` data stream provides one document per VulnCheck KEV record version.

##### kev fields

{{ fields "kev" }}

##### kev sample event

{{ event "kev" }}

{{ ilm }}

{{ transform }}
