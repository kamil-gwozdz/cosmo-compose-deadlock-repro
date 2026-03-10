# `wgc router compose` Deadlock Reproduction

Minimal reproduction for [wundergraph/cosmo#2619](https://github.com/wundergraph/cosmo/issues/2619).

Fix PR: [wundergraph/cosmo#2620](https://github.com/wundergraph/cosmo/pull/2620)

## Bug

`wgc router compose` deadlocks when federation composition produces errors and the config references 4+ subgraphs. The process prints the error header but hangs indefinitely before rendering the error table.

### Root Cause

`cli-table3`'s built-in `wordWrap: true` option triggers an expensive code path through `string-width` → `emoji-regex` for every word in every table cell. With enough error content (4+ subgraphs), this blocks the Node.js main thread indefinitely.

## Reproduction

### Prerequisites

- Node.js 18+
- npm

### Steps

```bash
# Install wgc
npm install

# Run compose (this will hang with affected versions)
npx wgc router compose -i compose.yaml
```

**Expected:** Composition errors are printed in a table and the process exits with code 1.

**Actual:** The process prints the error header and hangs forever:

```
We found composition errors, while composing. Please check the errors below:
█  (cursor blinks here indefinitely)
```

### Schemas

The reproduction uses 4 subgraphs where `subgraph-b` overrides `description` from `subgraph-c`, and `subgraph-c` overrides `description` from `subgraph-b` — a circular override that produces composition errors.

- `subgraph-a.graphql` — Defines `Foo` type with `id` and `name`
- `subgraph-b.graphql` — Extends `Foo` with `description` overriding from subgraph-c
- `subgraph-c.graphql` — Extends `Foo` with `description` overriding from subgraph-b (circular)
- `subgraph-d.graphql` — Defines unrelated `Qux` type (4th subgraph triggers the bug)

### Verify the deadlock

```bash
# This will hang (Ctrl+C may not work, use Ctrl+\ or kill):
npx wgc router compose -i compose.yaml

# Workaround with timeout:
timeout 10 npx wgc router compose -i compose.yaml
```

### Verify the fix works

Once [PR #2620](https://github.com/wundergraph/cosmo/pull/2620) is merged, the compose command should render the error table and exit normally.

## Affected Versions

- `wgc@0.102.4`
- `wgc@0.108.0`

(Likely all recent versions.)

## Environment

Tested on:
- Linux (Debian/Ubuntu in GitHub Codespaces)
- Node.js v18+
