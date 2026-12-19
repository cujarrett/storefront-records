# storefront-records

One subgraph of the `storefront-homelab` federated graph, owned by one team. See [Platform Graph](https://github.com/cujarrett/homelab/blob/main/platform/docs/graph.md) in the `homelab` repo for how it reaches the graph.

## Rules

- **Never run `git add`, `git commit`, `git push`, or any git command that writes to or modifies the index, repository history, or remotes.** Output the commands for the user to run - staging is part of their review, and running it for them removes the checkpoint.
- **Never add a `Co-Authored-By` trailer or a "Generated with Claude Code" line** to commit messages or PR descriptions, including in suggested commit messages. Commits are authored by the user alone.
- **Whenever a task requires a commit, always give a suggested commit message** - never leave the user to write it themselves.
- **Give `git add` and the commit as two separate steps, listing every file explicitly.** Never `git add .` or `git add -A`.
- **Never output a `git push` command.** The user pushes as a deliberate human step.
- **Main is protected, so every change merges by PR.** Start the commands with `git checkout -b <branch>`. Never commit on main.
- **Go, stdlib first.** `net/http` and `slog`. gqlgen is the one exception. It generates the GraphQL layer from `schema.graphql`.
- **Edit `schema.graphql`, then run `just generate`.** gqlgen rewrites `graph/` and adds a stub for any new field. `graph/resolver.go` and `graph/data.go` are the only hand-written files there.
- **The platform publishes the schema from the deployed image.** Nothing in this repo runs `rover subgraph publish`. The image ships `schema.graphql` at `/schema.graphql`. See [How the schema reaches the registry](https://github.com/cujarrett/homelab/blob/main/platform/docs/graph.md#2-how-the-schema-reaches-the-registry).

### Pre-commit safety check

Before telling the user to commit, always run `/security-review`. Once it confirms the changes are safe, offer a suggested commit message - do not run `git commit` yourself.

## Philosophy: Grug-Brained Development

> "Complexity very, very bad." - [grugbrain.dev](https://grugbrain.dev/)

- **Say no.** No new feature, no new abstraction, until it earns its place.
- **Scrutinize every new piece of complexity.** Each new dependency, file, setting, hook or abstraction has to earn its place. Before adding one, ask whether you can skip it or reuse what's already here. If something feels too complex, say so.
- **80/20 solutions.** Ugly but working beats elegant but over-engineered.
- **No FOLD** (Fear Of Looking Dumb). If something is too complex, say so.

## Build tool: `just`, not `make`

`just --list` shows every recipe. `just ci` before pushing. `just check` runs the schema check against the test variant, the same one CI runs. gqlgen output is gitignored except `graph/model/`, which Renovate needs. Every recipe regenerates it first. Commit `graph/model/` when the schema changes.

## CI

`ci.yml` calls the homelab's shared [subgraph workflow](https://github.com/cujarrett/homelab/blob/main/.github/workflows/subgraph.yml). It runs `test` and `schema-check` on every PR, both required by branch protection as `subgraph / test` and `subgraph / schema-check`. On main, it pushes `ghcr.io/cujarrett/storefront-records:sha-<commit>` with signed provenance. Kargo finds that image, deploys it to `graph-test`, checks it against prod, and promotes it to `graph-prod` when someone clicks Promote. See the `kargo-storefront` project at `kargo.local.lab`. On a PR, it pushes `pr-<number>-<head commit>` instead, and the homelab gives that PR its own environment, `graph-pr-records-<number>`.

## Required secrets (GitHub → repo settings → Secrets)

- `APOLLO_KEY`: a GraphOS key that can run schema checks. Rotate with `gh secret set APOLLO_KEY -R cujarrett/storefront-records`, which prompts for the value.
