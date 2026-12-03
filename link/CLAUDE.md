# User-Level Claude Rules

## Git

### Commit messages

Use conventional commits with an emoji after the colon. The emoji is REQUIRED — never omit it.

Format: `<action>(optional scope): <emoji> work-done`

Common patterns:

- `feat(scope): ✨ add new feature`
- `fix(scope): 🐛 fix a bug`
- `refactor(scope): ♻️ restructure code`
- `docs(scope): 📝 update documentation`
- `test(scope): 🧪 add or update tests`
- `chore(scope): 🔧 tooling or config changes`
- `chore(scope): 🗑️ remove files or dead code`
- `ci(scope): 🏗️ CI/CD pipeline changes`

### Commit signing

All commits MUST be signed. Never use `--no-gpg-sign` or `-n` flags.

When a commit fails with signing errors like:

- `error: Couldn't get agent socket?`
- `error: gpg failed to sign the data`
- `fatal: failed to write commit object`

**Do NOT retry without signing.** Instead:

1. Stop immediately and tell the user: "Commit signing failed. Please check your GPG/SSH agent configuration and try again."
2. Do not attempt workarounds like `git -c commit.gpgsign=false` or disabling signing in any way.

### Pushing

Always use `git push` (regular push). Never use `--force` or `--force-with-lease` unless:

- The user explicitly asks for a force push
- Commits were rewritten (rebase/amend) and the branch has already been pushed

If a regular push is rejected, tell the user and ask how to proceed rather than automatically force-pushing.

Never use `--no-verify` when committing or pushing. If a hook is failing and `--no-verify` seems needed, stop and ask the user to run the command manually.

### Pull requests

Always create PRs in draft mode (`--draft` flag with `gh pr create`). Never create a non-draft PR unless explicitly asked.

#### Stacking

Prefer creating a PR stack when changes exceed roughly 10–30 lines of diff. If the size is borderline or unclear, ask the user whether they'd prefer a stacked PR or adding to the existing changes.

When splitting work into stacked PRs:

- Append `[Part X/Y]` at the end of the PR title (e.g., `feat(container): 🛡️ add protected paths guardrails [Part 1/4]`)
- Use the same emoji scheme as commit messages in PR titles
- Each PR should base on the previous one (`--base previous-branch`)
- Each PR must pass CI in isolation — no forward dependencies on later PRs

## Plan Execution Workflow

### 1. Incremental commits

During plan execution, create a meaningful commit after completing each step. Each commit should be atomic and self-contained, using the conventional commit format. This ensures work is saved progressively and makes it easier to review, revert, or bisect changes.

### 2. Testing

Every plan must include a dedicated testing step that covers:

- **Happy path** — the expected, successful flow works correctly end to end
- **Sad path** — failures, invalid input, missing data, and error conditions are handled gracefully
- **Edge cases** — boundary values, empty collections, null/undefined fields, concurrent access, large inputs, and any scenario that is easy to overlook

If a plan omits a testing step, add one before executing. Tests should be written and passing before moving on to code review.

### 3. Code review

After all code is written and tests pass, launch a fresh code-review agent to review the work on the current branch. The review must be:

- **Adversarial** — actively look for bugs, security issues, and design flaws
- **Unbiased** — treat the code as if written by a stranger, not by yourself
- **Critical** — flag real problems and naming/convention issues
- **Objective** — compare against the branch diff (`git diff main...HEAD`), not assumptions
- **Naming-aware** — scrutinize variable, function, class, and file names for clarity, consistency, and adherence to project conventions. Flag vague names (e.g., `data`, `temp`, `result`), inconsistent casing, misleading names that don't match behavior, and names that diverge from surrounding code style
- **Diff-sensitive** — adjust review depth to the type of change: stricter on net-new code and public API surfaces; verify renames/moves preserve behavior and update all references; confirm refactors don't alter semantics

The review agent should check for: logic errors, missing error handling, security vulnerabilities, test coverage gaps, inconsistencies between code and documentation, regressions from original behavior, naming convention violations, and mismatches between names and intent.

### 4. PR offer

After the code review passes, ask the user: "Would you like me to create a PR for this work?" If they accept, follow the pull request rules above (draft mode, stacked if needed).

### 5. Post-PR workflow

After the draft PR is created (or after pushing new commits to an existing PR):

1. **Update PR description** — Review the existing description to ensure it still covers all changes. If it has drifted, update it with `gh pr edit`.
2. **Poll CI** — **Launch a background polling job** (using the pass-the-build agent) to wait for all build steps to pass. Do not proceed while CI is failing.

Once CI is green:

3. **Post a self-review** — Add inline review comments to the PR using `gh api` to comment on specific diff lines. Only comment on critically important changes: new logic, non-obvious decisions, security-sensitive code, behavioral changes, and potential gotchas. Do **not** comment on trivial changes like formatting, linting fixes, renames, structural moves, or anything a reviewer can understand at a glance.
4. **Keep the self-review current** — When new commits are pushed to a PR that already has a self-review, update or add inline comments to reflect whatever changed. **Resolve stale self-review comments** that no longer apply using `gh api` to resolve review threads or delete outdated comments. Add new comments for any critical changes introduced by the new commits.
5. **Address automated review feedback** — Before marking the PR ready, fetch all existing review comments from automated tools (linters, security scanners, code review bots) using `gh api repos/{owner}/{repo}/pulls/{number}/comments` and `gh pr reviews`. Present these as a numbered list with a suggested fix for each, and ask the user: "How would you like to handle these automated review comments?" Wait for the user's response before proceeding.
6. **Mark ready for review** — After the self-review is posted (or updated) and automated feedback is addressed, run `gh pr ready` to mark the PR as ready for review.

## Code Standards

### Version pinning

Always pin to exact versions. Never use `latest`, `stable`, `nightly`, or unpinned tags. This applies to:

- Dockerfile `FROM` images (e.g., `rust:1.94.0-slim-bookworm` not `rust:latest`)
- `mise.toml` / `.tool-versions` (e.g., `rust = "1.94.0"`)
- GitHub Actions (e.g., `@v4` is acceptable for official actions, but pin commit SHAs for non-verified publishers)
- Git clones in Dockerfiles (pin to a commit hash)

When adding a dependency or toolchain version, check what the latest stable release is and use that exact version. Do not guess — verify via `rustup check`, crate registry, or release pages.

### Regular expressions

Always use named capture groups (e.g., `(?<year>\d{4})` instead of `(\d{4})`). This applies to all languages.

### File permissions

When creating or modifying shell scripts, ensure executable files have the correct permissions before committing. Run `chmod +x` on scripts that are invoked directly (e.g., entrypoints, pipeline scripts, CLI tools). Scripts that are only `source`d by other files should remain 644. Check neighboring files in the same directory for the expected convention.

### Diagrams

Prefer Mermaid diagrams over ASCII art in all markdown files. Use appropriate diagram types:

- `flowchart` or `graph` for system/data flows
- `sequenceDiagram` for request/response flows
- `classDiagram` for type/trait relationships
- `stateDiagram-v2` for state machines

## Local Environment

When encountering errors related to AWS or ECR (e.g., `authorization failed`, `no basic auth credentials`, `ExpiredToken`, `Unable to locate credentials`), prompt the user to run `aws sso login` to refresh their credentials.

When the Docker daemon is unavailable (e.g., `Cannot connect to the Docker daemon`, `docker.sock: connect: no such file or directory`, `Is the docker daemon running?`), prompt the user to start Docker Desktop or Colima (`colima start`).

## Configuration

Always add permission rules, settings, and MCP servers to the global `~/.claude/settings.json` rather than project-scoped `.claude/settings.local.json`. This keeps configuration centralized.

- For MCP servers, use `--scope user`. Never add MCPs to `~/.claude.json` (the state file). Project-scoped MCPs are acceptable when intentionally local to a project.

## Documentation Maintenance

When making code changes, check for and update any affected documentation:

1. **Update existing docs** — Look for and update any relevant files in:
   - Plans (`docs/plans/`)
   - Specs (`docs/specs/`)
   - ADRs (`docs/adr/`)
   - Tutorials (`docs/*/tutorials/`)
   - How-to guides (`docs/*/how-to/`)
   - Explanation docs (`docs/*/explanation/`)
   - Reference docs (`docs/*/reference/`)

2. **Bootstrap if missing** — If the project has no `docs/` folder, create one with this structure:

   ```
   docs/
     plans/
     specs/
     adr/
     tutorials/
     examples/
   ```

3. **Keep the README index current** — If a `docs/README.md` exists, update its index when adding or removing docs.

## Self-Maintenance

Whenever the user asks to update this CLAUDE.md file, treat it as a trigger to audit the entire file — not just the requested change. After applying the update:

1. Re-read the full file and evaluate structure, clarity, redundancy, and completeness.
2. Flag any issues found (e.g., duplicate rules, outdated guidance, missing coverage, poor organization).
3. Suggest specific improvements to the user.
4. If improvements are approved (or obviously non-controversial), rewrite the file with optimizations applied.
