# warpsearch-woocommerce

WooCommerce plugin for WarpSearch. See [README.md](README.md) and `readme.txt` (WordPress.org listing).

- Tests: `composer test` (PHPUnit).
- Releases deploy to WordPress.org via `.github/workflows/wporg-deploy.yml` on tag; never tag without approval.
- Behavior must match the connector contract `connector-shared/SPEC.md` in the WarpSearch workspace.

## Linear workflow

Issues for this repo are in Linear team WarpSearch (WRP) with the label `repo:warpsearch-woocommerce`. Gating, the agent
procedure and per-repo rules are in the workspace `AGENTS.md` (the folder that holds all WarpSearch
repos) and the [WRP Engineering Handbook](https://linear.app/data-ops-pulse/document/wrp-engineering-handbook-c71e1c69e7d3).

- Branch: the issue's Linear branch name. Commits: a short imperative sentence. PR body ends with `Fixes WRP-NNN`.
- Never name or credit an AI tool or model in commits, PRs, comments or code.
