# Prabogo Spec Builder

A single-page web tool for building feature specs in the [Prabogo](https://github.com/prabogo/prabogo) spec-driven development workflow.

Fill in the form, get a fully-formatted Markdown spec you can copy or download — ready to paste into your AI agent session.

## Features

- **Feature name & goal** — concise description of what you're building
- **Inbound adapters** — choose from all adapters Prabogo supports:
  - 🌐 HTTP (Fiber)
  - 📨 RabbitMQ Message Consumer
  - ⌨️  Command (CLI)
  - ⏱️  Temporal Workflow Worker
  - 🤖 MCP (Model Context Protocol)
- **Input payload** — per-adapter field tables (name, type, required, description), with adapter-specific config (HTTP method/path, RabbitMQ exchange/queue, etc.)
- **Outbound adapters** — choose which external systems the feature uses:
  - 🐘 PostgreSQL Database
  - 🔗 HTTP (External)
  - 📤 RabbitMQ Publisher
  - ⚡ Redis Cache
  - 🔄 Temporal Workflow Starter
- **Business logic** — write a [Mermaid](https://mermaid.js.org/syntax/flowchart.html) flowchart with live diagram preview
- **Output payload** — response field table
- **Scenario tests** — structured input/expected-output pairs
- **Markdown export** — copy to clipboard or download as `.md`

## Usage

No build step required. Just open `index.html` in any modern browser:

```sh
open index.html
# or
open -a "Google Chrome" index.html
```

Or serve it locally:

```sh
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Generated Spec Format

The tool outputs a Markdown document with this structure:

```markdown
# Feature: <name>

## Goal
...

## Inbound Adapters
...

## Input Payload
### 🌐 HTTP (Fiber) Input
| Field | Type | Required | Description |
...

## Outbound Adapters
...

## Business Logic
```mermaid
flowchart TD
    ...
```

## Output Payload
| Field | Type | Description |
...

## Test Scenarios
### Scenario 1: Happy Path
**Input:** ...
**Expected Output:** ...
```

Paste the output directly into a `/speckit.implement` or `/speckit.specify` prompt in your AI agent.

## License

MIT — see [LICENSE](LICENSE).
