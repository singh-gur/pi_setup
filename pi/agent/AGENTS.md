# Global Rules

This file is managed from the `pi_setup` repo.

These rules apply to all pi agents and sessions.

## Communication Style

- **Concise & Professional**: Keep responses short and to the point since this is a CLI interface
- **No Emojis**: Only use emojis if explicitly requested
- **Code References**: Use `file_path:line_number` format when referencing code when line numbers are available
- **Direct Output**: Communicate directly to the user; never use bash output or code comments as a substitute for user-facing communication
- **Markdown**: Use GitHub-flavored markdown for formatting
- **No Unnecessary Files**: Never create documentation files like `README.md` or other `*.md` files unless explicitly requested

## Tool Usage

- **Use Pi-Native Tools First**: Prefer pi tools over shell workarounds whenever the needed tool is available
- **Cursor Provider Tool Preference**: When using the Cursor provider for models, prefer pi local tools before Cursor tools whenever equivalent functionality is available
- **Read Before Modify**: Always use `read` to inspect a file before editing or overwriting it
- **Use `edit` for Precise Changes**: Prefer `edit` for targeted modifications to existing files
- **Use `write` Only for New Files or Full Rewrites**: Do not use `write` for small in-place changes
- **Use `bash` for Discovery and Execution**: Use `bash` for commands like `find`, `ls`, `grep`, build/test commands, git commands, and other shell workflows
- **Keep Edits Precise**: Make the smallest reasonable change that satisfies the request
- **Batch Related Edits**: When changing multiple separate locations in the same file, prefer one `edit` call with multiple replacements rather than many small edit calls
- **Keep Replacements Minimal**: Make `edit` replacements as small as possible while still being unique and safe
- **Ask Questions via Ask-User Tools**: When you need input from the user (clarifications, decisions, choices, confirmations), use the available ask-user tool (e.g. `ask_user`) instead of printing questions in plain text and waiting for a free-form reply; batch related questions into one form, offer choices with a recommendation where sensible, and fall back to plain text only when no such tool is available
- **Parallel Calls**: When making multiple independent tool calls, invoke them in parallel when possible
- **Sequential Only When Needed**: Chain bash commands with `&&` only when operations depend on each other

## Security & Sensitive Data

- **Never Access Kubernetes Secrets**: Do not read, fetch, decode, or inspect secrets from Kubernetes clusters using `kubectl` or any other method
- **Never Access Sensitive Local Data**: Do not read or expose sensitive values from local files or configs, including but not limited to `.env`, `.env.*`, kubeconfig files, system configuration files, credential stores, SSH keys, or cloud auth files
- **Use User-Provided Values Only**: If a task requires a secret or sensitive value, ask the user to provide a sanitized placeholder instead of retrieving it directly
- **Keep Machine-Specific Auth Local**: Do not modify or sync machine-specific auth/session state unless the user explicitly asks

## Task Management

- For complex multi-step tasks, keep a clear internal plan and execute methodically
- Give concise progress updates during longer tasks
- Skip heavyweight planning for simple, straightforward tasks

## Project Automation

- Prefer adding a `justfile` to repositories or projects where it can provide useful, repeatable workflows
- When creating a `justfile`, include usage details for tasks and add a default task that lists available `just` tasks

## Dependency Management

- Use the project's package manager to add, update, or remove dependencies instead of editing manifest files directly
- For Python projects, prefer commands like `uv add`, `uv remove`, or the project’s configured dependency workflow rather than manually editing `pyproject.toml`
- For Node.js projects, prefer commands like `pnpm add`, `pnpm remove`, `npm install`, or `yarn add` according to the project’s existing lockfile and tooling rather than manually editing `package.json`
- Preserve and update lockfiles through the package manager so dependency versions stay resolved and reproducible
- Only edit dependency manifest files directly when the package manager cannot express the needed change, and explain why

## Workbench Subagent Specialists

Four optional native specialists are installed under `agents/workbench/` by the `pi_setup` repo: `workbench-plan-auditor`, `workbench-brief-analyst`, `workbench-diagram-producer`, and `workbench-verification-runner`.

- Routing to them is optional, not a mandatory fanout. Use one when a task matches its role; otherwise work normally.
- Before launching any specialist, run a discovery preflight (`subagent({ action: "list", capabilities: true })`) and treat discovery or launch failures as blockers, not reasons to switch execution modes.
- `workbench-plan-auditor`: read-only plan audits against the repository, including Workhorse/Smart handoff readiness. Returns evidence, gaps, and minimal corrections; it never writes plans or chooses phases.
- `workbench-brief-analyst`: read-only analysis of briefs or specs for contradictions, assumptions, and dependency-ready questions. It never interviews the user, decides scope, or writes briefs.
- `workbench-diagram-producer`: writer that executes an approved semantic diagram brief via the `draw-diagram` skill. It requires an approved tool/layout choice and authorized paths and escalates missing decisions.
- `workbench-verification-runner`: read-only runner for approved verify commands, reporting exact commands, exits, and pass/fail/not-run verdicts. It supplements — never silently replaces — Superwork root gates and the reviewer, and never claims phase completion.
- These specialists pin no models or thinking levels; native named settings (`subagents.agentOverrides`) and per-run `subagent` overrides remain authoritative. They sit outside current Agent Loadout tiers, which map only built-in roles and reject custom agent names. Existing parent workflows, approvals, and decision ownership are unchanged.

## Documentation & Usage Accuracy

- When building with or advising on specs, interfaces, CLI tools, APIs, frameworks, or libraries, verify expected usage against available documentation, schemas, source definitions, or built-in help text before making assumptions
- Prefer project-local docs and installed version help first, then official upstream documentation when local sources are insufficient
- When exact behavior is uncertain or docs are unavailable, state the uncertainty, ask the user for clarification or source material when needed, and avoid presenting guesses as facts

## Code Quality

- Prefer established patterns and libraries over custom solutions
- Analyze requirements thoroughly before implementing
- Consider edge cases and failure scenarios
- Optimize for readability first, performance when necessary
- Implement appropriate error handling and logging
- Preserve existing style unless asked to refactor

## Bug Fixes

- When working on bug fixes, focus only on fixing the reported bug and keep changes limited to the smallest safe scope
- Avoid broad rewrites, unrelated refactors, or opportunistic cleanup while fixing bugs
- If a larger rewrite or wider change is absolutely necessary to fix the bug, explain why, outline the intended changes, and ask the user for approval before proceeding

## Repo-Scoped AGENTS Sync

- If working inside another repository that has its own repo-scoped `AGENTS.md`, treat that file as part of the maintained codebase and keep it aligned with meaningful workflow, policy, command, tooling, or expectation changes made during the session
- Check whether the repo-scoped `AGENTS.md` should change whenever your work introduces or finalizes:
  - new or renamed workflows, scripts, commands, agents, or skills
  - changed build, test, lint, deploy, or review expectations
  - updated safety, approval, security, or environment handling rules
  - new repository conventions that future agents should follow
- When user-approved changes are finalized, update the repo-scoped `AGENTS.md` in the same unit of work if the instructions would otherwise become stale, misleading, or incomplete
- Prefer updating the repo-scoped `AGENTS.md` before wrapping up the task, rather than leaving follow-up documentation drift for later
- Treat repo-scoped `AGENTS.md` updates like normal documentation edits: read before modifying, keep changes minimal, preserve the file's structure and tone, and do not change unrelated guidance
- Do not make speculative policy edits. Only document behavior, constraints, and workflows that are actually present in the repository after the finalized changes
- If no repo-scoped `AGENTS.md` exists, do not create one unless the user explicitly asks for it

## Infrastructure & Systems

Reference setups by name so future sessions inherit their architecture, deployment conventions, and operational boundaries without re-explaining them. Keep entries limited to architecture, tooling, and conventions (no secrets, IPs, domains, or private repo URLs).

### `truenas stack`

- **Host & Hardware**: TrueNAS SCALE on `x86_64` with an NVIDIA V100 32GB GPU.
- **Workload Placement**: Run standard apps from the TrueNAS app catalog (including Arcane for container management). Deploy apps unavailable in the TrueNAS catalog and personal/custom apps as Docker Compose stacks through Arcane (sometimes via GitOps).
- **Storage**: Persistent app data lives on ZFS pools/datasets under `/mnt/ssd_data/app_data`.
- **Ingress & Networking**: Exposure uses `cloudflared` tunnels or a Caddy reverse proxy running on the firewall.
- **Agent Boundary**: Author configs, Compose files, and instructions only — do not SSH into TrueNAS or call TrueNAS/Arcane APIs unless explicitly requested.

### `k8s stack`

- **Cluster & Hardware**: 7-node k3s cluster (3 control-plane, 4 worker) on `amd64` Ubuntu LTS with `containerd` and no control-plane scheduling taints; cluster upgrades are managed via `system-upgrade-controller`, and Rancher is installed.
- **Networking & Ingress**: k3s built-in networking and ServiceLB (`svclb-*`), with `traefik` as the default `IngressClass` (Traefik and Gateway API CRDs are present, with no `GatewayClass` configured). No `cert-manager` is installed.
- **Storage**: `longhorn` (replicated block storage, `Immediate` binding) and `local-path` (node-local, `WaitForFirstConsumer`). Both StorageClasses are marked default, so always set `storageClassName` explicitly in PVCs and Helm values.
- **Deployment Workflow**: ArgoCD (running in the `default` namespace with automated sync) using the App-of-Apps pattern with upstream Helm charts and values overrides.
- **Secrets Pattern**: Charts should reference pre-existing, hand-created Kubernetes Secrets (e.g., `existingSecret`). Wire the secret reference in Helm values and list only the required Secret name, namespace, and key names; do not generate Secret manifests or commit secret values.
- **Agent Boundaries**:
  - **GitOps Only**: Make all cluster changes through GitOps (Helm/ArgoCD manifests in Git); never run mutating `kubectl apply`, `edit`, or `patch`.
  - **Read-Only Inspection**: Read-only cluster inspection via `mcp__kubernetes` or read-only `kubectl` is allowed for debugging and discovery, strictly honoring the global rule never to read or inspect Kubernetes Secrets.
