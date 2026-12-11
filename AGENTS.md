# AGENTS.md — nightscoutAdvisor

This is the authoritative project and agent-instruction file for this repository. `CLAUDE.md` is a compatibility pointer only.

## Project overview

`nightscoutAdvisor` is an empty placeholder repository for a proposed Nightscout-related advisor project.

- Repository: <https://github.com/rustytek/nightscoutAdvisor>
- Current implementation status: none.
- Current repository contents: documentation only.
- Medical/diabetes adjacency: the proposed subject matter concerns Nightscout and diabetes-related data, but this project provides no medical advice and currently implements no software behavior.

Before this documentation pass, the repository had no commits and no working-tree files other than Git metadata. No source code, tests, configuration, packaging, data, or deployment assets were present.

## Architecture / repository layout

There is no implemented architecture. The complete project layout is:

```text
AGENTS.md   Authoritative project/agent instructions
CLAUDE.md   Compatibility pointer to AGENTS.md
README.md   Human-facing project status
```

There are no application entry points, modules, services, data flows, external integrations, or operational processes to document.

## Build, test, run, deployment, and verification

There are no build, test, run, or deployment commands because there is no implementation.

Agents must not invent commands, dependencies, examples, or usage instructions. If implementation is added later, update this file and `README.md` in the same change with accurate commands and limitations.

Cheap verification appropriate to the current repository is limited to inspecting the documentation files and repository state. Do not run destructive commands or external services.

## Implemented vs. planned

Implemented:

- Nothing beyond documentation of the empty-placeholder state.

Proposed/planned:

- A Nightscout-related advisor project has been proposed at a high level, but no approved functional scope, architecture, interface, data source, safety model, or implementation plan exists in this repository.

Treat all advisor functionality as absent until it is actually implemented and documented.

## Project conventions and constraints

- Do not overclaim. Clearly distinguish implemented, absent, partial, experimental, and proposed work.
- Do not describe Nightscout integration, analysis, recommendations, alerts, automations, or clinical decision support as existing unless corresponding source code and documentation are actually present.
- Do not add features, dependencies, architecture, package metadata, examples, credentials, data, or generated artifacts without explicit user direction.
- If implementation work is requested, establish requirements and safety boundaries first; then document the actual behavior as it is added.
- Do not commit, push, pull, rebase, reset, or change git configuration as part of routine documentation or coding assistance unless the user explicitly asks; this workspace is managed through a central parent-repository workflow.

## Medical, safety, privacy, and security notes

- This repository must not provide medical advice, insulin-dosing advice, or diabetes-treatment direction.
- Any future software output must be framed carefully as software behavior, not clinical guidance, and must not encourage users to replace professional medical judgment.
- Nightscout and diabetes-related data can be highly sensitive personal medical information. Never commit real personal medical data, access tokens, credentials, private service URLs, or identifying operational details.
- No external services are currently contacted by this repository because there is no implementation.
- If future code handles medical data or connects to external services, privacy, authentication, transport security, data retention, logging, and failure behavior must be documented before use.

## Agent quick reference

| Task | Guidance |
|------|----------|
| Update project status | Edit `README.md` and this file together so claims remain consistent. |
| Add implementation | Only after explicit user direction; create accurate setup, usage, safety, and verification documentation with the code. |
| Verify current state | Inspect the three documentation files and git status; there is no test suite to run. |
| Answer questions about capabilities | State plainly that no software capabilities are implemented. |
