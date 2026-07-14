# AI301 Contribution Log — Lance `slice()` Method

**Status:** Phase II in progress
**Issue:** [lance-format/lance#1808 — Add `slice()` method to `LanceDataset`](https://github.com/lance-format/lance/issues/1808)
**Fork:** https://github.com/Sapnilb15/lance
**Branch:** [`fix-issue-1808`](https://github.com/Sapnilb15/lance/tree/fix-issue-1808)

---

## Phase I: Issue Selection

### Issue
[lance-format/lance#1808](https://github.com/lance-format/lance/issues/1808) — Add `slice()` method to `LanceDataset`. Labels: `enhancement`, `good first issue`, `rust`.

### Why I Chose This Issue
I chose issue #1808, "Add `slice()` method to `LanceDataset`," because it's a small, well-scoped API addition to Lance, an actively maintained open lakehouse format library for multimodal AI (daily commit activity, 1,200+ open issues). It's labeled `good first issue` and `enhancement`, is unassigned, and has no competing PR. I'm using this cycle to build Rust fluency in a real production codebase with AI assistance, and this issue's narrow scope makes it a reasonable entry point. The two maintainer comments left in 2024 raised an unresolved design question — whether `slice()` should return `Self` or delegate to `take()` — which I'm addressing directly in my intro comment on the issue.

---

## Phase II: Reproduce & Plan

### Reproduction Process

#### Environment Setup

Setting this up on Windows surfaced several real gotchas worth documenting for future contributors on this platform:

| Problem | Fix |
|---|---|
| No Rust toolchain installed | Installed via `rustup-init.exe -y --default-toolchain stable --profile default` (winget's non-interactive install of `Rustlang.Rustup` failed with exit code `3221225786` because the bundled installer expects an interactive TTY prompt — downloading `rustup-init.exe` directly and passing `-y` avoided that) |
| No MSVC C++ toolchain (required for linking Rust on Windows) | Installed via `winget install --id Microsoft.VisualStudio.2022.BuildTools --override "--quiet --wait --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"` |
| `make` not found (Windows has no built-in `make`) | `python/Makefile`'s `install` target is just `uv sync` under the hood — ran that directly instead of installing a Make port |
| `protoc` not found (`Could not find protoc`) | CONTRIBUTING.md said 3.20+; installed via `winget install --id Google.Protobuf` and set `PROTOC` env var to the installed binary's path |
| **`protoc failed: Could not make proto path relative: ./protos/encodings_v2_0.proto`** | Root cause: the repo tracks several `protos` directories (`rust/lance/protos`, `rust/lance-encoding/protos`, `rust/lance-file/protos`, `rust/lance-index/protos`, `rust/lance-table/protos`, `rust/lance-datafusion/protos`) as **git symlinks** pointing at a shared top-level `protos/` folder. With `core.symlinks=false` (Windows default without admin/Developer Mode), git checks these out as plain text files *containing* the link target path instead of actual symlinks, so the proto compiler can't find the real directory. Fixed locally by deleting the placeholder files and creating NTFS junctions instead (`New-Item -ItemType Junction`), which — unlike true symlinks — don't require admin rights or Developer Mode on Windows. Same root-cause issue affected `python/rust-toolchain.toml` (a file symlink to `../rust-toolchain.toml`), fixed by copying the real file content in directly. **These are local-only workarounds and will not be committed** — `git status` shows them as deletions, which I'll leave unstaged. |

Toolchain versions used: Rust 1.97.0 (stable-x86_64-pc-windows-msvc), MSVC Build Tools 17.14.35 (VC Tools 14.44.35207), protoc 35.0, uv 0.11.28, Python 3.13.5.

Build in progress via `uv sync` from `python/` (builds the `pylance` PyO3 extension against the Rust workspace).

#### Steps to Reproduce

The issue is a feature gap, not a crash — "reproducing" it means demonstrating the missing convenience method and today's required workaround:

1. Open a Python shell with `pylance` built and installed (see Environment Setup).
2. Create or open any `LanceDataset`, e.g.:
   ```python
   import lance
   import pyarrow as pa

   tbl = pa.table({"id": range(100)})
   ds = lance.write_dataset(tbl, "/tmp/demo.lance")
   ```
3. Attempt to slice a contiguous range of rows the way you would with an array or table:
   ```python
   ds.slice(10, 20)
   ```
   **Expected:** returns the rows in range `[10, 20)`, analogous to slicing a `pa.Table`.
   **Actual:** `AttributeError: 'LanceDataset' object has no attribute 'slice'` — the method does not exist.
4. Confirm the only current workaround is going through `take()` with a manually constructed index list:
   ```python
   ds.take(list(range(10, 20)))
   ```
   This works, but requires the caller to materialize the full index list themselves, and it routes through the index-based `take` path in Rust rather than the more efficient offset/limit scan pushdown that already exists in the scanner (see Solution Approach below).

*(Actual console output from steps 3–4 will be pasted here once the local build — currently running — completes.)*

#### Branch Link
https://github.com/Sapnilb15/lance/tree/fix-issue-1808

### Solution Approach

#### Implementation Plan (UMPIRE)

**Understand:** `LanceDataset` has no method to fetch a contiguous row range directly. Users must build `list(range(start, end))` themselves and call `.take()`, which is both inconvenient and, in Rust, takes an index-based path rather than a range/offset-based one. The maintainers (westonpace, wjones127) flagged in the issue that the return type is an open question: should `slice()` behave like slicing an array/table (returning a new object representing the range, i.e. something `Self`-like), or should it simply be sugar over `take(range(start, end))` returning a materialized `pa.Table`? I'm asking for their preference directly in my issue comment, and will default to the `pa.Table`-returning approach (below) if there's no response, since it has a direct precedent in the codebase.

**Match:** The codebase already has the building blocks for an efficient, offset-based implementation:
- [`LanceDataset.head(num_rows)`](https://github.com/lance-format/lance/blob/main/python/python/lance/dataset.py) is implemented as a one-line wrapper: `self.scanner(limit=num_rows).to_table()`. This is the direct precedent for a thin convenience method.
- `LanceDataset.scanner(...)` already accepts `limit` and `offset` parameters.
- The Rust core's `Scanner::limit(limit, offset)` (`rust/lance/src/dataset/scanner.rs`) already implements offset/limit pushdown — no new Rust logic is needed for this path.
- By contrast, `LanceDataset.take()` (`python/python/lance/dataset.py`) and `Dataset::take()` (`rust/lance/src/dataset.rs`) take an explicit index array and go through the index-based take path (`rust/lance/src/dataset/take.rs`) — this is what the issue describes as the current workaround, and is less efficient for a contiguous range than offset/limit scan pushdown.

**Plan:**
1. Await maintainer input on the return-type question (posted in my issue comment).
2. If `pa.Table`-returning (matching `head()`'s precedent): add `LanceDataset.slice(start, end, columns=None)` in `python/python/lance/dataset.py`, implemented as `self.scanner(offset=start, limit=end - start, columns=columns).to_table()`. Likely no Rust changes required.
3. If `Self`/offset-based (per westonpace's suggestion): this is a larger change — would need to introduce an offset/range-carrying wrapper at the `Dataset` level in Rust (`rust/lance/src/dataset.rs`) and expose it through `python/src/dataset.rs`. I'll scope this down further with the maintainers before starting if this is the preferred direction.
4. Add input validation: reject `start > end`, negative indices, or `end` beyond `len(dataset)`, with a descriptive error (per `AGENTS.md`'s "Validate inputs... reject invalid values with descriptive errors" standard).
5. Add unit tests in `python/python/tests/test_dataset.py` covering: empty range, full-dataset range, out-of-bounds range, and a multi-fragment dataset (per `AGENTS.md`'s "Include multi-fragment scenarios for dataset operations").

**Implement:** (Phase III — branch is ready at [`fix-issue-1808`](https://github.com/Sapnilb15/lance/tree/fix-issue-1808))

**Review:** Before opening the PR, I'll self-review against `AGENTS.md` / `CONTRIBUTING.md`: run `cargo fmt --all` and `cargo clippy --all --tests --benches -- -D warnings` for any Rust changes, `uv run make lint` for Python changes, ensure the PR title follows Conventional Commits (`feat: ...`) since `.github/workflows/pr-title.yml` validates it via commitlint, and keep the change scoped — no drive-by refactors.

**Evaluate:** New unit tests covering the slice ranges listed in Plan step 5 above. Per `AGENTS.md`, "we do not merge code without tests," so this is a hard requirement, not optional. Will run `uv run make test` locally before opening the PR.

---

