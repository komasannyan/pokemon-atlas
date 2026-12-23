# Pokémon Atlas — completion task

Audit the repository, its README, existing guidance, tests, and unfinished functionality. Use existing project plans and data as the source of truth. Implement and verify the highest-priority incomplete features and fix reproducible defects without changing the project's intended architecture or design unnecessarily.

## Acceptance criteria
- Pokédex, moves, abilities, team builder, collection tracker, and guides operate as intended by the existing project.
- Preserve browser-stored user progress, localization, and offline behavior. Update the service-worker file list when needed.
- Run all existing syntax checks and tests documented in README.md; add focused regression tests for changes where appropriate.
- Inspect the UI where possible, including mobile layout. Do not invent game data or unsupported sources; document any remaining gaps.
- Keep changes in this branch and report the actual test results, changes, and blockers. Do not merge to main, deploy, publish secrets, or use paid external services without approval.
- Work through the highest-priority remaining items within the available execution budget; stop and report if blocked.
