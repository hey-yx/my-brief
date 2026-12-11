# Local workspace rules

## Output

- When the user communicates in Chinese, write all UI-facing progress and summary strings in Chinese as well — including `update_steps` step titles, `update_focus` status phrases, `toolSummary` in `run_command`, and `swarm` titles.

## Deployment conventions

- Always read `[服务器手册路径]` (e.g., `server-ports.md`) and `[运维手册路径]` before deploying, inspecting, modifying, or retiring services on any server. Server hosts, port allocations, compose/static paths, proxy routes, certificates, and rollback points are governed by that manifest.
- After any deployment or server change that adds, modifies, migrates, or retires a service, port, route, compose stack, or deploy path, immediately sync `[服务器手册路径]` (only ports, routes, compose and deploy paths; refresh the top timestamp, keep it short; release/version details belong in the project's own docs, not in the manifest) so it always matches the live server state.
- When the operator asks to deploy a project, proceed directly without asking how to deploy (except major or destructive changes on `[生产机别名]`, which require confirmation first).
- Connect via SSH using configured aliases in `~/.ssh/config` (e.g., `[服务器别名]`). Check the server manifest first for existing project paths and ports; inspect the target server only if the entry is missing or needs live verification.
- Default workflow for server-built / Docker Compose projects: sync source code to the server (`rsync`) and run build/restart (`docker compose build && docker compose up -d`, etc.) on the server.
- When pushing or deploying a project that has a release/version script (e.g., `scripts/release.ts` / `bun run release`) or tagged releases, bump/sync the version and push the new tag before deploying so the release tag and deployed version stay aligned.
- Always verify the live endpoint (`curl` / container health) after deploying.
