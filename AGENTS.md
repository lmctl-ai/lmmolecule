# AGENTS.md

lmmolecule is a static lmscript `_lmcode_` host embedding OpenMM 8.2.0 and Lepton for molecular dynamics, with worked examples that reproduce known results.

## Relationships

```repo-map
repo: lmctl-ai/lmmolecule
depends_on: lmctl-ai/.github, lmctl-ai/lmcode-cpp, lmctl-ai/lmplot
dependents: lmctl-ai/lmgallery
```

## Start here

- Read `durable-memory/index.md` first (60-second takeover, build/test, CI, open items).
- Layout: `cpp/` (host sources), `schema/` (host declaration), `examples/`, `tests/`, `docs/`, `cmake/`.

## Build and test

```sh
cmake -S . -B build
cmake --build build --parallel 4     # produces build/lmmolecule
./test.sh                            # physics oracles and examples
```

SDK header is pinned in `sdk.lock` (`scripts/sync-sdk.sh`); dependencies in `deps.lock`.

## Rules for agents

- New host functions go in `schema/` and the C++ registry; rebuild and run `./test.sh` to check schema sync.
- New examples must be added to `./test.sh` and the README table.
- Releases are tag-driven (`v*`); read `durable-memory/next-release-version.md` before tagging. Do not touch `.github/workflows/` unless the task is CI.
- Never print or commit secrets. Markdown only in durable-memory, no emoji.
