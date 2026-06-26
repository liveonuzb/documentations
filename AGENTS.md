# Repository Guidelines

## Project Structure & Module Organization

This repository is a documentation workspace for Live On product modules. All content currently lives as root-level Markdown files:

- `0.Main Modules.md` summarizes the full platform module map.
- `1.0 Auth & Access Control.md` through `5.0 Gym & Studio.md` document major modules in detail.

Keep new module documents in the same numbered pattern: `N.0 Module Name.md`. Put high-level module indexes near the top, then detailed submodule sections below. Use tables for submodule lists and short sections for goals, rules, and outputs.

## Build, Test, and Development Commands

No application build system, package manager, or automated test runner is configured in this directory. Useful local documentation checks:

- `rg "term" .` searches all Markdown specs.
- `wc -w *.md` checks approximate document size.
- `sed -n '1,120p' "2.0 User Member.md"` previews a file without opening an editor.

Before submitting changes, preview the Markdown in your editor and verify headings, tables, and code fences render correctly.

## Coding Style & Naming Conventions

Write documentation in clear, direct Uzbek/English product language consistent with nearby files. Preserve product terms such as `Live On`, `Live Coin`, `workspace`, `booking`, `wallet`, and `AI Bot`.

Use Markdown headings in numeric order. Prefer concise bullet lists for rules and responsibilities. Use fenced `txt` blocks for rule matrices or decision examples. Keep table columns aligned enough to remain readable in plain text.

## Testing Guidelines

There are no code tests. Treat review as documentation QA:

- Check that each submodule has a clear purpose and actionable responsibilities.
- Confirm cross-module references match existing names in `0.Main Modules.md`.
- Ensure sensitive flows mention consent, permissions, audit logs, or verification where relevant.

## Commit & Pull Request Guidelines

This folder does not expose local Git history, so no repository-specific commit pattern can be inferred. Use concise, scoped commit messages such as `docs: add gym module details` or `docs: clarify auth access rules`.

Pull requests should include a short summary, list changed module files, explain any renamed modules or submodules, and attach screenshots only when Markdown rendering or diagrams are important.

## Security & Configuration Tips

Do not add secrets, real user health data, payment credentials, or private partner information. Keep examples generic and document privacy-sensitive behavior through consent-based access and role permissions.
