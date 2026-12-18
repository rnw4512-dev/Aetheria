# Rules for coding agents working on Aetheria

Aetheria is the published mirror of `rnw4512-dev/majick-studies-assets` (its `app/` folder).

## Releasing is Claude's job only

- Only Claude releases. A release happens when Claude, after reviewing every change on upstream `main`,
  sets `APPROVED` in `.github/workflows/sync-upstream.yml` to that exact upstream commit.
- The approving commit must contain the trailers `Reviewed-by: Claude` and `Reviewed-upstream: <sha>`.
  The workflow refuses to publish without them.
- Other agents (including ChatGPT/Codex) must not edit `sync-upstream.yml`, `UPSTREAM_COMMIT`, `README.md`
  or `app/` here, must not add those trailers, and must not run the publish workflows. Open or merge your
  PR in `majick-studies-assets`, then ask the owner to have Claude review and release it.
