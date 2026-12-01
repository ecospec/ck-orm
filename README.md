## ⚠️ Before version 0.1.0, there will be significant API adjustments. If needed, please pin the version number.


# CK-ORM

<p align="center">
  <img src="bunner.png" alt="ck-orm - TypeScript ORM for ClickHouse" width="100%" />
</p>

<p align="center">
  <a href="https://npmjs.com/package/@ecospec/ck-orm"><img src="https://img.shields.io/npm/v/%40ecospec%2Fck-orm?style=flat-square&labelColor=%23151A1F&color=%23151A1F" alt="npm package"></a>
  <a href="https://npmjs.com/package/@ecospec/ck-orm"><img src="https://img.shields.io/npm/dm/%40ecospec%2Fck-orm?style=flat-square&labelColor=%23151A1F&color=%23151A1F" alt="monthly downloads"></a>
  <a href="https://github.com/ecospec/ck-orm/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/ecospec/ck-orm/ci.yml?branch=main&style=flat-square&labelColor=%23151A1F&color=%23151A1F" alt="build status"></a>
  <a href="https://github.com/ecospec/ck-orm/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ecospec/ck-orm?style=flat-square&labelColor=%23151A1F&color=%23151A1F" alt="license"></a>
</p>

<p align="center">
  A typed ClickHouse query layer for modern JavaScript runtimes.
</p>

It gives you:

- a schema DSL for ClickHouse tables and columns
- a typed query builder for the common path
- raw SQL when ClickHouse-specific syntax is the better tool
- session helpers for temporary-table workflows
- observability through a logger and query lifecycle plugins, with OpenTelemetry tracing in `@ecospec/ck-orm/otel`

## Installation

```bash
bun add @ecospec/ck-orm
npm install @ecospec/ck-orm
pnpm add @ecospec/ck-orm
yarn add @ecospec/ck-orm
```

ck-orm has no required dependencies. OpenTelemetry tracing is a separate entry point, `@ecospec/ck-orm/otel`, and `@opentelemetry/api` is an optional peer dependency used only by it. The main `@ecospec/ck-orm` entry never imports OpenTelemetry, so an application, browser bundle or edge worker that does not trace installs and bundles none of it. To trace queries, install the API and an SDK, then follow the [OpenTelemetry plugin setup](https://ck-orm.lyz.cloud) in the reference.

## Example

```ts
import { ck, ckTable, ckType, clickhouseClient, fn } from "@ecospec/ck-orm";

const probes = ckTable("probes", {
  probeId: ckType.string("probe_id"),
  signal: ckType.decimal({ precision: 20, scale: 5 }),
  status: ckType.int16(),
});

const db = clickhouseClient({ host: "http://127.0.0.1:8123" });

const rows = await db
  .select({ probeId: probes.probeId, total: fn.sum(probes.signal).as("total") })
  .from(probes)
  .where(ck.eq(probes.status, 1))
  .groupBy(probes.probeId);
// rows: { probeId: string; total: string }[]
```

## Documentation

- **[ck-orm.lyz.cloud](https://ck-orm.lyz.cloud)**: the full reference, covering the schema DSL, query builder, writes, raw SQL, sessions, observability, errors and security.
- **[llms.txt](https://ck-orm.lyz.cloud/llms.txt)**: the same reference for AI coding agents, with one markdown file per section.
- **[`examples/`](./examples)**: runnable examples, each a `main.ts` with a `main.test.ts` and a `package.json`; the site shows the SQL each one sends.
- **[`e2e/`](./e2e)**: runnable scenarios against a real ClickHouse server.

The documentation source lives in [`docs/`](./docs).

## License

[MIT](./LICENSE)
