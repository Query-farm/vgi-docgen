<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Mail-Merge SQL Data into DOCX & PDF in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-docgen/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-docgen/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-docgen/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-docgen?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/docgen/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-docgen</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **mail-merge at scale from SQL**
to DuckDB: merge query data *into* DOCX templates to produce filled documents —
invoices, contracts, statements, letters — each returned as a **BLOB**. It is the
inverse of [vgi-tika](https://query.farm) / [vgi-pdf](https://query.farm): those
pull text/structure *out* of documents; this fills documents *up*.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/docgen/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'docgen' AS docgen (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-docgen@v0.5.0 vgi-docgen'
);

-- Discover the bundled sample_invoice template and render a filled preview
-- from its path in the same query, alongside the placeholder fields it
-- expects.
SELECT t.name, t.fields,
  octet_length(
    docgen.main.docgen_render(
      t.path,
      {customer: 'Ada Lovelace',
      total: '99.50'}
    )
  ) > 0 AS rendered
FROM docgen.main.sample_templates AS t
WHERE t.name = 'sample_invoice'
ORDER BY t.name;

-- Non-DOCX inline bytes degrade to a clean NULL rather than crashing the
-- worker.
SELECT docgen.main.docgen_render(
  'not a docx'::BLOB,
  {customer: 'Ada'}
) AS doc;

-- Request PDF output (pdf=true) from the bundled sample template via
-- headless LibreOffice; NULL when LibreOffice is absent.
SELECT docgen.main.docgen_render(
  (
    SELECT path FROM docgen.main.sample_templates WHERE name = 'sample_invoice'
  ),
  {customer: 'Ada',
  total: '99.50'},
  true
) AS doc;
```

## Documentation

- **[Orchard: Mail-Merge SQL Data into DOCX & PDF](https://query.farm/products/orchard/connectors/docgen/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/docgen/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test       # unit tests + SQL tests
make test-unit  # pytest
make test-sql   # haybarn-unittest SQL E2E
make lint       # static checks (ruff)
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
