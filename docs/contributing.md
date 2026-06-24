# Contributing to smile4money

Thank you for your interest in contributing. This guide covers everything you need to get started.

## Prerequisites

- **Rust** 1.70+ with the `wasm32-unknown-unknown` target
- **Stellar CLI** — [install guide](https://developers.stellar.org/docs/tools/developer-tools/cli/install-cli)
- **Git**

Install the WASM target if you haven't already:

```bash
rustup target add wasm32-unknown-unknown
```

## Local Setup

```bash
git clone https://github.com/obajecollinsmicheal-cmd/smile4money.git
cd smile4money
cp .env.example .env
```

## Build

```bash
./scripts/build.sh
# or directly:
cargo build --target wasm32-unknown-unknown --release
```

## Test

```bash
./scripts/test.sh
# or directly:
cargo test
```

Run clippy before opening a PR:

```bash
cargo clippy -- -D warnings
```

## Branch Naming

| Type | Pattern | Example |
|------|---------|---------|
| Bug fix | `fix/issue-<N>-short-description` | `fix/issue-1-double-initialize` |
| New test | `test/issue-<N>-short-description` | `test/issue-21-unauthorized-deposit` |
| Documentation | `docs/issue-<N>-short-description` | `docs/issue-104-contributing-guide` |
| Feature | `feat/issue-<N>-short-description` | `feat/issue-17-update-oracle` |

Always branch off `master`:

```bash
git checkout master
git pull
git checkout -b fix/issue-<N>-short-description
```

## Commit Style

Use the conventional commits format:

```
<type>: <short summary>
```

Common types: `fix`, `feat`, `test`, `docs`, `refactor`, `chore`.

Examples:
```
fix: guard initialize against double-call
test: add unauthorized deposit test for issue #21
docs: add contributing guide
```

## Opening a Pull Request

1. Push your branch and open a PR against `master`.
2. Link the issue in the PR body using `Closes #<N>`.
3. Keep the PR title under 70 characters.
4. Ensure `cargo test` and `cargo clippy -- -D warnings` pass — CI will check both.
5. Add a brief description of what changed and how it was tested.

## Branch Protection Rules

The `master` branch is protected. The following rules are enforced on GitHub:

### Required Status Checks

All of the following CI jobs must pass before a PR can be merged:

| Check | Description |
|-------|-------------|
| `Escrow Tests` | Runs `cargo test -p smile4money-escrow` |
| `Oracle Tests` | Runs `cargo test -p smile4money-oracle` |
| `Coverage` | Runs `cargo tarpaulin` and enforces ≥ 80% line coverage |
| `Clippy` | Runs `cargo clippy -- -D warnings` |
| `Format` | Runs `cargo fmt -- --check` |
| `Build` | Builds WASM contracts in release mode |
| `Frontend` | Type-checks and tests the React frontend |

### Required Reviewers

At least **1 approving review** from a repository maintainer is required before merging.

### Merge Policy

- **Squash merging** is the preferred strategy to keep `master` history clean.
- Direct pushes to `master` are **not allowed**. All changes must go through a pull request.
- Branches must be **up to date** with `master` before merging.

### Setting Up Branch Protection on a Fork

If you are working on a fork and want to mirror these protections:

1. Go to your fork on GitHub → **Settings** → **Branches**.
2. Click **Add branch protection rule** and set the branch name pattern to `master`.
3. Enable **Require a pull request before merging** and set the required reviewer count.
4. Enable **Require status checks to pass before merging** and add the job names listed above.
5. Enable **Require branches to be up to date before merging**.
6. Enable **Do not allow bypassing the above settings**.

See [GitHub's branch protection documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches) for full details.

---

## Reporting Issues

Open a GitHub issue with:
- A clear title matching the category (`Fix:`, `Test:`, `Doc:`, etc.)
- Steps to reproduce (for bugs)
- Expected vs actual behaviour

For security vulnerabilities, add the `security` label and contact the maintainers before public disclosure.
