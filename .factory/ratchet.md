# Ratchet
Check: `cargo clippy --message-format=json` (no `--all-targets`; no_std crate)
Baseline: 2026-12-13, 4 warnings.
| lint | count | status |
|---|---|---|
| clippy::new_without_default | 2 | open |
| clippy::only_used_in_recursion | 1 | open |
| clippy::ptr_arg | 1 | open |