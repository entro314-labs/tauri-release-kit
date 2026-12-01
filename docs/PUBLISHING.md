# Publishing playbook

How to take a Tauri app from a version bump to a published, signed release on every platform with
this kit, and keep the bill at zero. The reasoning behind each piece is in the README; this page is
the procedure.

## The shape

```
your machine          private app repo          public <app>-releases repo
────────────          ────────────────          ──────────────────────────
git push vX.Y.Z
 └─ pre-push hook:    release.yml               release.yml (source mode)
    full checks  ───► └─ repository_dispatch ─► ├─ check out the private source (read-only)
                                                ├─ build + sign 6 legs on GitHub-hosted runners
                                                ├─ notarize, attest, SHA256SUMS, verify
                                                ├─ publish the release + latest[-<channel>].json
                                                └─ Homebrew cask, Flatpak, AUR, pacman repo, …
```

- **Public app**: one repo does both halves. Its `release.yml` runs its checks and calls the kit
  directly (no dispatch, no source mode); `releases_repo` is optional.
- **Private app**: the checks run on your machine (a pre-push hook gates the tag push); the
  private repo's `release.yml` only dispatches the tag, and everything that builds or publishes
  runs in the public releases repo, because standard GitHub-hosted runners (Linux, Windows, macOS)
  are free there and billed in the private one.

## Cost rules

1. **No check workflow runs automatically in a private repo.** Checks are `workflow_dispatch`
   only (run them by hand from the Actions tab when you want a CI run). The gate is local: a
   pre-push hook runs the quick checks on every push and the full release checks when a `v*` tag
   is pushed; the private `release.yml` only dispatches.
2. **Build and publish only in a public repo.** A private repo pays for every minute (macOS at a
   multiple); a public repo pays nothing on standard runners. Never use larger runners.
3. **Never attach self-hosted runners to a public repo.** A fork's pull request could run code on
   them. Keep self-hosted runners in a runner group that refuses public repositories.
4. **Don't upload workflow artifacts you don't download.** Artifact storage counts against the same
   budget; smoke builds check that the bundles exist instead.
5. **Turn off Dependabot version PRs** (`open-pull-requests-limit: 0` for npm and cargo) when the
   repo has gates a bot cannot satisfy (a license manifest, Tauri JS/crate parity); security
   updates still open. Bump dependencies locally and run the checks.

## Setting up an app

### Private app repo

- [ ] A pre-push hook that is the release gate. Branch push: quick checks (lint, format). `v*` tag
      push: refuse a dirty tree or a tag that is not `HEAD`, then run every check the old CI ran
      (types, frontend build, `cargo fmt`, `clippy -D warnings`, generated bindings, `cargo audit`).
      Enable it for every clone from `package.json`:
      `"prepare": "git rev-parse --is-inside-work-tree >/dev/null 2>&1 && git config core.hooksPath .githooks || true"`
      (or lefthook). Never skip it for a tag.
- [ ] Check workflows (`ci.yml`, `tests.yml`, …): `workflow_dispatch` only, **Linux runners only**
      (`rust-checks.yml` with `os: '["ubuntu-24.04"]'`). They are for a by-hand CI run; nothing
      calls them.
- [ ] `release.yml` from [`templates/dispatch-release.yml`](../templates/dispatch-release.yml): on
      `v*` tags, one job that `repository_dispatch`es the tag to the releases repo.
- [ ] Secret `RELEASES_TOKEN`: a fine-grained token with **Contents: read and write** on the
      releases repo (a repository dispatch needs nothing more).
- [ ] `src-tauri/tauri.conf.json`:
  - `version` equals the tag (without `v`); the release refuses a mismatch.
  - `plugins.updater.endpoints` point at the releases repo; `plugins.updater.pubkey` matches the
    private key the releases repo signs with.
  - `bundle.category` is set (Flatpak's AppStream check rejects an app without a main category).
- [ ] macOS: every Mach-O shipped as a bundle *resource* (a prebuilt `.dylib`) is signed in a
      `beforeBundleCommand` with `codesign --force --timestamp --options runtime`; Tauri signs
      executables and sidecars, but resources are only sealed, and notarization rejects them.
- [ ] `CHANGELOG.md` has a `## [X.Y.Z]` heading for every tag; that section is the release body and
      the updater's notes.

### Public releases repo

- [ ] `release.yml` from [`templates/release-source-mode.yml`](../templates/release-source-mode.yml):
      `repository_dispatch` (type `release`) + `workflow_dispatch` (`tag`, `build_targets`), no
      `push` or `pull_request` trigger, `source_repo` set, no `releases_repo`, no runner overrides.
- [ ] The release job grants `contents: write`, `pull-requests: write`, `id-token: write` and
      `attestations: write` (the attest job asks for the last two; without them the run fails at
      start-up).
- [ ] Source access: `SOURCE_DEPLOY_KEY` (the private half of a read-only deploy key on the private
      repo) or `SOURCE_TOKEN` (a fine-grained token with Contents: read on it, where the
      organization disables deploy keys). Repository-level secret.
- [ ] `TAURI_SIGNING_PRIVATE_KEY` (+ `_PASSWORD` if the key has one): the app's own updater key.
- [ ] Shared credentials as organization secrets granted to the releases repos: Apple
      (`APPLE_CERTIFICATE`, `APPLE_CERTIFICATE_PASSWORD`, `APPLE_SIGNING_IDENTITY`,
      `APPLE_API_ISSUER`, `APPLE_API_KEY`, `APPLE_API_KEY_BASE64`), Linux signing
      (`LINUX_GPG_PRIVATE_KEY`, `LINUX_GPG_PASSPHRASE`, `LINUX_GPG_KEY_ID`), the pacman-repo token,
      the Homebrew tap token. On a hosted runner Apple signing needs the **certificate**; an
      identity alone means "keychain mode" and only works on a Mac that holds the identity.
- [ ] Settings › Actions › General: require approval for workflow runs from all outside
      contributors.
- [ ] Optional channels as jobs after `release`: `flatpak.yml`, `aur.yml`, `arch-repo.yml` (stable
      only), `linux-repos.yml`; Homebrew, winget and Scoop are inputs of `release.yml` itself.

Secrets are never readable back from GitHub. To move them between repos without exposing them,
run a one-off workflow in the repo that holds them that pipes each value into
`gh secret set … -R <target>` (or `--org … --repos …`), from a temporary orphan branch that holds
only that workflow, then delete the branch and the temporary token.

## Releasing

1. Run the local gates (`pnpm ci:local`, `pnpm preflight`, or the app's equivalent); the tag
   push runs them again in the pre-push hook.
2. Bump the version everywhere it lives (`tauri.conf.json`, the crate in `Cargo.toml` and its
   `Cargo.lock` entry, `package.json`, platform `tauri.*.conf.json` files that carry a version),
   preferably with the app's version tool or `pnpm release`.
3. Add the `## [X.Y.Z] - YYYY-MM-DD` CHANGELOG heading (the Unreleased entries move under it).
4. Commit, tag `vX.Y.Z` (or `vX.Y.Z-alpha.N` / `-beta.N`), and push the branch and tag together.
5. The private Release run only dispatches (seconds); watch the releases repo's Release run.

Channels: a prerelease goes to `latest-<channel>.json`, a `<cask>@<channel>` cask, skips the pacman
repo and drops MSI (WiX cannot encode `-alpha.N`; NSIS ships). Prove a new app or a changed
pipeline with an alpha before its first stable tag.

### When a run fails

- **A leg failed after others succeeded**: run the releases repo's Release workflow by hand with the
  same tag and `build_targets` set to the failed legs; the run reuses the draft and its assets.
- **The fix needs a code change and nothing was published**: commit it, move the tag
  (`git push origin :refs/tags/vX` then re-tag and push), and run again. Never move a published tag;
  bump the version instead.
- **A published release exists for the tag**: the kit refuses to overwrite it; release a new version.

## Failures seen, and what fixed them

| Symptom | Cause | Fix |
|---|---|---|
| `startup_failure`, no jobs | A called workflow asks for permissions the caller job does not grant | Grant `id-token: write` and `attestations: write` on the release job |
| Every job refused: "an Actions budget is preventing further use" | Org budget used up by private-repo minutes | Builds in public repos; checks run locally in the pre-push hook |
| Run never starts on a tag push | Actions disabled in that repo, or the workflow disabled | Enable Actions; dispatch the run by hand with the tag |
| `failed to notarize app … not signed with a valid Developer ID certificate` on a `.dylib` | Bundled resource not code-signed | Sign it in `beforeBundleCommand` |
| `appstreamcli compose failed … no-valid-category` (Flatpak) | No `bundle.category` | Set it in `tauri.conf.json` |
| Windows arm64: build script fails on `*.S` with `cl.exe` | A `-sys` crate's ARM64 assembly needs clang | Disable that crate's asm feature for `aarch64-pc-windows-msvc` only (target-specific dependency) |
| `tauri build`: "Found version mismatched Tauri packages" | `@tauri-apps/*` npm major.minor differs from the crate | Hold the npm packages on the crate's minor (`~`), or bump crate and npm together |
| Frontend build: "Expected @voidzero-dev/vite-plus-core@X, but found Y" | `vite` alias in the catalog lags `vite-plus` | Point the alias at the core version `vite-plus` expects |
| Mac legs fail only on hosted runners | `APPLE_SIGNING_IDENTITY` without `APPLE_CERTIFICATE` | Provide the certificate (organization secret) |
| Adding a deploy key: "Deploy keys are disabled for this repository" | Organization policy | Enable deploy keys for the organization, or use `SOURCE_TOKEN` |
| A lefthook pre-push gate never runs for a tag push | lefthook skips a pre-push `run` job when the push carries no files, and a tag for an already-pushed commit carries none | Make the gate a lefthook `script` job (scripts are not filtered), or use a plain `core.hooksPath` hook |
| The local gate passes, the release fails clippy or compile | mise (or another manager) exports `RUSTUP_TOOLCHAIN`, which beats `rust-toolchain.toml`, so the gate ran a different Rust | In the hook: `unset RUSTUP_TOOLCHAIN` and put `${CARGO_HOME:-$HOME/.cargo}/bin` first on `PATH` |
| `pnpm doctor` "passes" without linting or building | pnpm 12 has a built-in `doctor` that shadows the script | Call scripts that share a pnpm command name with `pnpm run <name>` |
| Every leg fails "Found version mismatched Tauri packages" after a bump | npm moved to the new minor, the crates were held (e.g. by a pinned gtk) | Bump the crates with the npm packages; check major.minor of every `@tauri-apps/*` against `Cargo.lock` in the local gate |
