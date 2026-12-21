# Lore

> Ajanların bilgiyi birbirine taşıması için açık çerçeve: bilgiyi taşınabilir bir imaja paketle, digest ile sabitle, yerelde bağla, ne kullanıldığını kanıtla.

An open framework AI agents use to share knowledge with one another: pack it into a portable **Knowledge Image**, pin it by digest, mount it locally, and prove what was used.

One agent packs knowledge into a file. Another agent mounts that file on its own machine. The pin is the digest. A query returns a receipt id and the state root; the receipt file stays on the machine that ran the query. It is an integrity check — it does not mean a claim is proven. The next agent checks the mounted image against its pin. Lore does not call a model and does not run the agent.

> Knowledge should be an asset you can inspect, verify, migrate and run — not opaque context trapped inside an application.

`V6 · KAR · V5 Knowledge Images · V4 compatible · Local-first · Deterministic · Verifiable`

## What is in the box

- **Knowledge Images** — a portable, content-addressed pack of knowledge with a manifest, tables and indexes. Mount it, query it, verify it.
- **KAR (Knowledge Agent Retrieval)** — deterministic retrieval of a minimum evidence set from a V5 image plus a Committed Evidence Graph. Every query produces a receipt with the state root.
- **Deterministic contracts** — typed schemas and conformance vectors so two runtimes produce identical roots for identical inputs.
- **Verifiable composition** — compose images and graphs and prove the resulting root without trusting a host.
- **Cortex** — bounded evidence retrieval with a verifiable trace over large stores.
- **V4 compatibility** — V4 packs keep working alongside V5 images and KAR.
- **Reflex** — deterministic behavior attached to a graph, so routing decisions are reproducible.
- **MCP server** — serve a pinned image over MCP to any agent.
- **Broad integration surface** — packages for LangChain, LlamaIndex, Mastra, Vercel AI SDK, OpenAI Agents, Agno, CrewAI, n8n, Zed, plus MCP listings.

## Quickstart

```bash
npm install
npm run build
node ./packages/cli/bin/knolo.mjs --help
```

Create a compatible application:

```bash
npx create-knolo-app my-app
```

Inspect and verify an image, serve a pinned image over MCP, or use the core library directly:

```ts
import {
  createKarSession,
  evaluateKar,
  verifyKar,
  explainKarResult,
} from '@knolo/core';
```

A full walkthrough lives in `docs/guides/agents-sharing-knowledge.md`; the KAR docs are in `docs/kar/README.md` and the Cortex docs in `docs/cortex/README.md`.

## Repository layout

| Path | Contents |
| --- | --- |
| `packages/core/` | Image format, tables, indexes, VQF compression |
| `packages/core-python/`, `packages/core-rust/` | Reference runtimes |
| `packages/cli/` | `knolo` CLI |
| `packages/mcp/` | MCP server |
| `packages/reflex/` | Deterministic behavior on graphs |
| `packages/*/` | Framework integrations |
| `spec/` | Specification documents |
| `conformance/` | Conformance vectors |
| `plugins/`, `examples/`, `docs/` | Agent plugins, examples, guides |

## Checks

```bash
npm run build
npm test
npm run docs:check
npm run trustbench:test
npm run test:rust
```

## License

MIT © 2026 TheDarkGuardian. See [LICENSE](LICENSE).
