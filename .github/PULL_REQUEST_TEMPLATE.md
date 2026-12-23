<!-- One issue per PR, please. Put "Fixes #N" below. -->

## What this changes and why

## How it was tested
- [ ] `cargo fmt --all -- --check`
- [ ] `cargo clippy --all-targets -- -D warnings`
- [ ] `cargo test`
- [ ] If `ops/` changed: `cargo check -p smid-lab -p smid-storage -p smid-orchestrate -p vastai-client -p xtask` and `cargo test -p smid-storage -p smid-orchestrate -p vastai-client`
- [ ] On a GPU (say which, and the commands)

## Review bar
<!-- Say so at the top if this touches the .smid schema, exactness semantics, the evaluation protocol, or moves lab code into the default build. -->

## Checklist
- [ ] A line under `## [Unreleased]` in `CHANGELOG.md`
- [ ] A test that fails before and passes after (for bug fixes)
- [ ] `CLAIMS.md` updated if a number in the README or `docs/` changed
- [ ] No secrets, keys, bucket names or `.env` contents

Fixes #
