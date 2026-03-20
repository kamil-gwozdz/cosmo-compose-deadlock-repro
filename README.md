# `wgc router compose` Deadlock Reproduction

Reproduction for [wundergraph/cosmo#2619](https://github.com/wundergraph/cosmo/issues/2619).

Fix PR: [wundergraph/cosmo#2620](https://github.com/wundergraph/cosmo/pull/2620)

## Bug

`wgc router compose` hangs indefinitely when federation composition produces errors with enough combined text volume. The process prints the error header but never renders the error table.

## Quick Start

```bash
git clone https://github.com/kamil-gwozdz/cosmo-compose-deadlock-repro.git
cd cosmo-compose-deadlock-repro
npm install
timeout 60 npx wgc router compose -i compose.yaml
# Exit code 124 = timed out (deadlock confirmed)
```

## How It Works

### The Hang Mechanism

1. **Composition fails** with 29 errors totaling **~9 MB of error text** (deeply nested path resolution failures, each 100-430 KB)
2. The CLI renders errors into a `cli-table3` table with `wordWrap: true`
3. `cli-table3` calls `string-width` for **every word** in every cell to calculate wrapping
4. `string-width` executes `emoji-regex` (a 40 KB Unicode regex pattern) on each word
5. With ~9 MB of text, this means **millions of expensive regex evaluations** in a tight synchronous loop
6. The process hangs on `table.toString()` and never completes

### The Error Text Volume Threshold

The time `cli-table3` takes to render grows **super-linearly** with text volume:

| Error text volume | `table.toString()` time |
|---|---|
| 0.1 MB | 0.2s |
| 0.5 MB | 3s |
| 1.0 MB | 13s |
| 2.0 MB | ~90s |
| **9+ MB** | **hours (effectively infinite)** |

### Why These Schemas Trigger It

The schemas model a common federation pattern:

- **subgraph-a** (19K lines): Large primary API with ~300 entity types, heavily interconnected via Connection/Edge patterns. Each type references 5-15 other types.
- **subgraph-b** (1.2K lines): Interface resolver that claims `@key(fields: "id")` on ~295 types
- **subgraph-c/d**: Small domain services that `@override` fields from subgraph-a

The composition engine tries to resolve fields like `id` and `fullDatabaseId` through every possible path in subgraph-a's type graph. With ~300 interconnected entity types, the engine walks paths **hundreds of levels deep**, producing individual error messages of 300-430 KB each.

## Affected Versions

- `wgc@0.102.4`
- `wgc@0.108.0`
- `wgc@0.109.0`

(Likely all versions using `cli-table3` with `wordWrap: true`.)

## Workaround

```bash
timeout 60 npx wgc router compose -i compose.yaml
```
# test v2
