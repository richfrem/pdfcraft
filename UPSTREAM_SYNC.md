# Upstream Sync Protocol (`storytold/pdfcraft` -> `richfrem/pdfcraft`)

This repository is a fork of `https://github.com/storytold/pdfcraft` that adds `crates/sdk` (`pdfcraft-sdk`), `crates/pyo3` (`pdfcraft-pyo3`), `crates/rest` (`pdfcraft-rest`), and related SDK/REST/MCP documentation.

## Sync Steps

1. **Ensure clean working tree & remotes**:
   ```bash
   git status -s
   git remote add upstream https://github.com/storytold/pdfcraft.git  # if missing
   git fetch --all --prune
   ```
2. **Merge `upstream/main` on a sync branch**:
   ```bash
   git checkout main
   git checkout -b chore/sync-upstream
   git merge upstream/main --no-commit
   ```
3. **Resolve expected conflicts**:
   - `Cargo.toml`: Take `upstream/main` (`git checkout --theirs Cargo.toml`), then ensure `pdfcraft-sdk`, `pdfcraft-pyo3`, and `pdfcraft-rest` are listed in `[workspace.dependencies]`.
   - `Cargo.lock`: Take `upstream/main` (`git checkout --theirs Cargo.lock`), then regenerate with `cargo metadata --format-version 1 >/dev/null` (or `cargo check --workspace`).
   - `deny.toml`: Keep both `upstream/main` advisories and the fork's `RUSTSEC-2025-0020` / `RUSTSEC-2026-0177` PyO3 entries.
   - `docs/development.md`: Keep both `upstream/main` sections and the fork's `## Related documentation` links (`sdk.md`, `mcp.md`).
   - `AGENTS.md`: Take `upstream/main` (`git checkout --theirs AGENTS.md`).
4. **Verify & merge**:
   ```bash
   cargo check -p pdfcraft-sdk -p pdfcraft-rest -p pdfcraft-pyo3
   git commit -m "chore(sync): merge upstream/main"
   git checkout main && git merge --ff-only chore/sync-upstream
   git branch -d chore/sync-upstream
   ```

## Automation

`.github/workflows/sync-upstream.yml` runs every Monday (and on demand from the Actions tab). It opens a PR merging `upstream/main` when the merge is clean, or an issue listing conflicting files when it is not. The fork does not need upstream to accept pull requests; this only pulls their changes in.
