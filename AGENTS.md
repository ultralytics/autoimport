# AGENTS.md

## Core Principles (CRITICAL)

**Less is more. The simplest solution is the best solution.** The action hierarchy for every change: **Delete > Replace > Add**.

1. **Solve at the owner**: Put behavior in the code path that owns or observes it. For fixes, never guard a symptom with a staleness check, initialization flag, skip-first-call branch, or `try/except` around broken logic; relocate the trigger and delete the wrong path. For features, extend the existing owner rather than creating a parallel abstraction.
2. **Search and reuse first**: Search the whole repository before creating a feature, component, helper, workflow, or utility. Reuse or adapt what exists, consolidate in-scope duplication in the shared owner, and delete duplicate paths. Three similar lines beat a helper nobody else calls.
3. **Delete and modify existing code before creating new code**: Bugfixes are net-negative by default unless deletion and relocation are demonstrably impossible. A new file must first prove it cannot fit cleanly in an existing owner.
4. **Keep scope minimal**: Implement only the simplest complete solution. Avoid impossible-state handling, speculative flags, compatibility shims, policy scaffolding, and unrelated cleanup. Tests are out of scope by default — rely on existing coverage and focused validation; only an uncovered, high-risk regression path justifies minimal new test code.
5. **Ship zero-regression, production-ready changes**: Understand what you remove instead of retaining broken code as insurance. Remove unused imports, functions, types, files, and comments; run relevant cleanup checks; and thoroughly debug and validate the changed owner. Do not break existing features or workflows unless the PR intentionally removes them with evidence.

**Review gate:** for every addition, the reviewer decides whether deleting or changing existing code would have fixed the problem instead — if it would, that is a blocking finding. A missing or thin PR description is never itself a finding.

NEVER push to `main`. NEVER force push. Always start work in a new git worktree (`git worktree add`) on a feature branch and open a PR — never edit the primary checkout directly, it may hold in-flight work.

## PR Workflow

After opening a PR:

1. Wait for the automated PR review and auto-format commit from Ultralytics Actions (`format.yml`), then pull and address every finding.
2. Review the full diff in-session against the Core Principles, performance, and the review gate above, then batch the fixes into one commit and push. After each round of bot or human commits, pull and resume the same reviewer on `<last-reviewed-sha>..HEAD` plus anything that delta could have invalidated. Repeat until the local head matches the live head.
3. Hand off or merge only on a clean final pass: one cold full-diff review returning LGTM with no findings, on a head that is still live at merge time.
4. Never fight other commits: Ultralytics Actions pushes auto-format and header commits, and multiple users may work on the same PR. `git pull --rebase` before pushing; never reset or revert commits you did not author.
5. After the PR merges, clean up: remove local worktrees and branches for it, then `git checkout main && git pull`.

## Commands

```bash
uv pip install -e .                                                  # zero runtime dependencies
python -m unittest discover tests -v                                 # full suite, matches ci.yml
python -m unittest discover tests -k test_returns_existing_module -v # single test
ruff format . && ruff check --fix .                                  # line length 120 (pyproject.toml)
```

- CI (`ci.yml`) runs `unittest` on Python 3.8, 3.13 and 3.15 across Ubuntu, macOS and Windows. `pyproject.toml` configures pytest with `--doctest-modules`, but CI never runs pytest.

## Where to look

- `lazy_import()`, `_LazyModule` (first-access execution, retry, `__delattr__`) and `_LazyLoader` → `autoimport/main.py`.
- Public API (`lazy_import` only) and `__version__` → `autoimport/__init__.py`.
- Tests → `tests/test_autoimport.py` (stdlib `unittest`, temporary module files).

## Conventions

- Stdlib only and Python 3.8–3.15: no runtime dependencies, syntax, or stdlib APIs outside that range.
- `lazy_import()` supports modules only by design; do not add proxies for classes, functions, constants, or `from ... import ...` semantics.
- Releases are version-driven: bump `__version__` in `autoimport/__init__.py`; pushes to `main` by `glenn-jocher` run `publish.yml`, which tags and publishes only when that version is newer than PyPI.

## Pitfalls

- The process-wide `_LOCK` (`RLock`) intentionally serializes every first execution so concurrent circular lazy imports cannot deadlock; README documents the lost parallelism. Do not flag it or replace it with per-module locks.
- `_LazyModule` must read its own state through `object.__getattribute__` (plain attribute access recurses into loading). A failed `exec_module()` restores the pre-load namespace plus attributes set on the module before the load and reverts the class so the next access retries; a module replaced in `sys.modules` during load raises `ValueError`.
- `lazy_import()` returns any module already in `sys.modules` unchanged, re-checks it after `find_spec()` (finding a dotted name can import the child), returns namespace packages eagerly, and sets the child attribute on the parent for dotted names.
- Ultralytics Actions lints Markdown `python` code blocks with Ruff `--target-version=py38`, so README examples of Python 3.15-only syntax (`lazy import`) must use `pycon` blocks.
