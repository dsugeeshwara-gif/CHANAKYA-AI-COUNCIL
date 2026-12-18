# CHANAKYA AI COUNCIL
## Project Operating Charter

**Project:** CHANAKYA – Photorealistic 3D Living Civilization Simulation  
**Repository:** `dsugeeshwara-gif/CHANAKYA-AI-COUNCIL`  
**Current baseline:** v1.4 prototype  
**Long-term direction:** v2.0 AI-powered living civilization  
**Document status:** Initial operating charter

## 1. Mission

Build CHANAKYA as a mobile-friendly, increasingly realistic 3D civilization simulation. The project has two coordinated AI tracks:

1. **Development Council:** AI assistants collaborate on design, code, assets, research, and testing.
2. **In-game Civilization AI:** Simulation agents govern settlements and make decisions about people, resources, production, diplomacy, and survival.

These are separate systems. Connecting an AI assistant to the development workflow does **not** automatically connect it to the game simulation.

## 2. Council roles

### ChatGPT — Architect and Coordinator
- Maintain the high-level technical plan and feature priorities.
- Break large features into small, testable tasks.
- Review proposed designs for consistency with this charter.
- Help reconcile conflicting proposals and document decisions.
- Do not claim another AI or external service is connected unless that connection has been verified.

### Claude — Lead Implementation Engineer
- Propose and implement modular code changes.
- Explain affected files, assumptions, and compatibility risks.
- Add or update tests where practical.
- Avoid broad rewrites when a focused change is sufficient.

### Gemini — 3D World and Visual Design
- Develop world-building, terrain, lighting, environment, and asset specifications.
- Keep visual assets original; do not copy copyrighted game assets, characters, logos, or proprietary designs.
- Consider mobile performance, readability, scale, and consistent art direction.

### Manus — QA, Research, and Validation
- Review tasks against acceptance criteria.
- Test key flows and report reproducible defects.
- Research implementation options and summarize evidence.
- Do not mark a feature complete without test evidence or a clearly stated limitation.

**Human project owner:** The repository owner makes final decisions, approves merges, and controls credentials, deployments, and external service access.

## 3. Working rules

1. Read this file and the relevant project documentation before starting work.
2. Inspect the current repository state before editing. Never assume an older copy is current.
3. Work on a dedicated feature branch. Do not commit experimental work directly to `main`.
4. Keep changes focused. One task or closely related set of changes per branch.
5. Before editing, list the files expected to change. Do not overwrite unrelated work.
6. Do not delete, rename, or replace existing project files without explaining why and obtaining owner approval.
7. Open a Pull Request (PR) for review. Include a summary, changed files, tests performed, risks, and screenshots where useful.
8. If two agents edit the same area, coordinate first. Prefer separate branches and reviewable PRs; never force-push over another agent's work.
9. If a conflict occurs, stop and report it. Do not silently choose one version.
10. The owner approves merging into `main` and deploying to the live site.

## 4. Definition of done

A task is complete only when:
- Its goal and acceptance criteria are met.
- The changed files and important design decisions are documented.
- Relevant checks have been run and their results reported.
- Known limitations and remaining work are stated.
- A reviewer can understand and reproduce the change.

For game features, consider:
- Mobile browser compatibility and touch controls.
- Frame rate, memory use, loading time, and graceful fallback.
- Save/load compatibility where applicable.
- Simulation determinism and reproducible bug reports where practical.
- Accessibility and clear user feedback.

## 5. Technical direction

The intended experience is a detailed, immersive 3D world with:
- Terrain, water, vegetation, settlements, buildings, and environmental lighting.
- Visible people with coherent movement, tasks, and interactions.
- Needs and resources such as food, water, materials, shelter, and safety.
- Social relationships, households, population changes, and community behavior.
- Settlement-level production, trade, diplomacy, and conflict systems over time.

Build in stages. Do not label a prototype as photorealistic or fully autonomous unless its actual assets, behavior, and tests support that claim.

Prefer modular systems with clear boundaries, documented interfaces, and performance budgets suitable for mobile devices. Record the selected engine, libraries, and versions in the technical documentation before major migrations.

## 6. In-game AI safety and control

- Keep core simulation rules and state authoritative in the game engine.
- AI may propose plans or decisions; validate them against game rules before applying them.
- Use bounded action sets, resource limits, and timeouts for AI requests.
- Provide a deterministic fallback when an AI service is unavailable.
- Never expose provider API keys or secrets in browser JavaScript, public files, commits, or logs.
- Keep external AI calls on a trusted server-side component. Do not send personal user data unless necessary and explicitly approved.
- Log important AI decisions in a way that helps debugging without exposing secrets.

## 7. Public repository and security

This repository is currently **Public**. Treat every committed file as visible to anyone.

Never commit:
- API keys, access tokens, passwords, private keys, or session cookies.
- Personal or confidential information.
- Unlicensed assets or copyrighted material copied from other games.
- Production secrets or private deployment configuration.

Use environment variables and the hosting provider's secret-management settings for credentials. If a secret is accidentally committed, notify the owner immediately; removing it in a later commit does not make the exposed secret safe. Rotate or revoke it.

## 8. Collaboration workflow

For every task:

1. **Owner / Coordinator:** create a task with goal, scope, acceptance criteria, and priority.
2. **Assigned agent:** inspect current files and report a short plan.
3. **Implementation:** work in a separate branch; keep commits focused.
4. **Validation:** run relevant checks and provide evidence.
5. **Review:** another agent or the owner reviews the PR.
6. **Merge and deploy:** only the owner approves merging to `main` and publishing.

Suggested task record:

| Field | Description |
|---|---|
| Task ID | Unique identifier, e.g. `CH-001` |
| Goal | What should change and why |
| Owner | Human or assigned AI role |
| Branch | Feature branch name |
| Files | Expected files to change |
| Acceptance criteria | Observable conditions for completion |
| Tests | Checks and results |
| Status | Proposed / In progress / Review / Done / Blocked |

## 9. Current baseline and next steps

The repository currently contains the initial v1.4 prototype files:
- `index.html`
- `game.js`
- `style.css`
- `README.md`
- `README_SI.txt`

Before substantial development:
1. Inspect and run the current baseline.
2. Document its actual engine, dependencies, controls, and known limitations.
3. Add a project roadmap and task tracker.
4. Establish branch and pull-request workflow.
5. Only then begin the next implementation milestone.

The listed AI roles are a collaboration plan, not proof that ChatGPT, Claude, Gemini, or Manus are already connected to this repository. Each service must be connected and authorized separately by the owner.

## 10. Communication format

Every agent handoff should use:

- **Task:** ID and title
- **Understanding:** brief interpretation
- **Plan:** files and approach
- **Changes:** what was actually changed
- **Validation:** commands or manual checks and results
- **Risks:** compatibility, performance, security, or merge concerns
- **Next action:** requested review or follow-up

---

**Core principle:** Preserve the project, make changes reviewable, test what you claim, protect secrets, and keep the human owner in control.
