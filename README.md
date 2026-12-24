# <img src="crates/app/icons/icon.svg" width="32" height="32" alt="" align="absmiddle"> git-tabs

**English** | [繁體中文](README.zh-TW.md)

> [!WARNING]
> **The app is not code-signed**, so the system blocks it the first time. Do this once:
> - **Windows**: "Windows protected your PC" → **More info** → **Run anyway**
> - **macOS**: System Settings → Privacy & Security → find git-tabs and click **Open Anyway**, or run `xattr -cr /Applications/git-tabs.app` in Terminal
> - **Linux**: run `chmod +x` on the AppImage first; the .deb installs as usual
>
> Because there is no signature, check what you downloaded: see [Verify your download](#verify-your-download).

A desktop git client with one tab per repository, built for reviewing changes quickly.

## Download

Grab the file for your system from the [latest release](https://github.com/pg56714/git-tabs/releases/latest).

| System | File | Notes |
|---|---|---|
| Windows | `git-tabs_*_x64-setup.exe` | Installer |
| Windows | `git-tabs_windows_x64.exe` | Portable, runs without installing |
| macOS | `git-tabs_*_universal.dmg` | Intel and Apple Silicon |
| Linux | `git-tabs_*_amd64.AppImage` | Runs anywhere, `chmod +x` first |
| Linux | `git-tabs_*_amd64.deb` | Debian / Ubuntu: `sudo apt install ./git-tabs_*.deb` |

`git-tabs_*_universal.app.tar.gz` is the same macOS app zipped; most people want the `.dmg`.

## Verify your download

Every release carries a `SHA256SUMS` file and a build attestation (GitHub's signed record that the file was built by this repository's release workflow). Either one tells you the file is the one the workflow produced.

```powershell
# Windows: compare with the line for your file in SHA256SUMS
Get-FileHash .\git-tabs_windows_x64.exe -Algorithm SHA256
```

```bash
# macOS / Linux, with SHA256SUMS in the same folder
sha256sum -c --ignore-missing SHA256SUMS      # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS

# Stronger: needs the GitHub CLI
gh attestation verify <file> --repo pg56714/git-tabs
```

`SHA256SUMS` sits next to the files on the release page, so it catches a damaged or swapped download but not a compromised GitHub account; the attestation is the check that does. Neither replaces a code signature, so the system warning above stays. The in-app update checks its download against `SHA256SUMS` too, when the release has one.

## What it does

- **Repo tabs**: each tab shows the branch, ahead/behind, uncommitted changes and which identity the repo uses. Drag to reorder, `Ctrl+1…9` / `Ctrl+Tab` to switch.
- **Review**: file tree with a "reviewed" checkbox and progress, unified or side-by-side diff, syntax colors, changed words highlighted inside a line. `↑`/`↓` next/previous file, `←`/`→` previous/next hunk, `Enter` mark reviewed (and jump to the next unreviewed file), `S` stage/unstage.
- **Staging**: stage, unstage or discard a whole file, one hunk, or selected lines (click the line, drag or Shift-click for more, then `S`).
- **Commit**: commit, commit and push, amend (`Ctrl+Enter`, `Ctrl+Shift+Enter`).
- **History** (laid out like Fork's All Commits: list on top, Commit / Changes / File Tree tabs below): commit graph across all branches, drawn the way Fork draws it; commits the checked-out branch does not have are greyed, commits no remote has yet carry a dot, and a merge's dot folds away what it brought in. Search by message or SHA, commit details, per-file diff, the whole file tree of a commit with each file as it was then, cherry-pick, revert, checkout (also by double-click), reset (soft / mixed / hard), tag, new branch. For commits of the branch itself: edit the message, squash into the previous commit, drop. Branch labels switch on double-click and have the branch menu. File history and blame.
- **Remotes**: Sync (fetch → pull → push), fetch, pull (fast-forward, rebase or merge), push (normal or `--force-with-lease`), background fetch. Add, re-point or remove a remote; delete a branch on the remote.
- **Branches, remotes, tags, stashes, worktrees, submodules, reflog** in the sidebar, with a filter box. Branches with a `/` in their name are grouped into folders; a branch can be renamed. Clicking a stash shows what it holds. A worktree is added from the sidebar and opens as its own tab; so does a submodule.
- **Conflicts**: a banner while a merge/rebase/cherry-pick is in progress, conflict regions highlighted, "use mine" / "use theirs" / "mark resolved", continue or abort.
- **Identities**: several SSH keys / names / emails, chosen by hand for each repo. A repo with none chosen has no identity, and committing there first shows the author git would use. Test a key against GitHub, generate a new ed25519 key.
- Panes can be resized by dragging the dividers; their sizes are remembered, and so are the window's size and place. Lots of tabs scroll sideways with the mouse wheel.
- **Command palette** (`Ctrl+K`), command log of every git command that changed something, light/dark theme.

On macOS, the command palette and commit shortcuts use `Cmd` instead of `Ctrl` (`Cmd+K`, `Cmd+Enter`).

## How identities work

You choose an identity for each repo (the identity button in the toolbar). Choosing writes `user.name`, `user.email` and `core.sshCommand = ssh -i "<key>" -o IdentitiesOnly=yes` into that repo's own `.git/config`, so plain `git` in a terminal uses the same identity as the app.

Nothing is written to your global gitconfig. Versions before 0.10 picked identities by rules and wrote `includeIf` lines there; on first start the app pins each repo those rules covered, then removes the lines it had added.

## Languages

The interface is available in English and Traditional Chinese. It follows the language of your system at the first start; change it any time in **Settings → General → Language**.

## Layout

```
crates/gitcore   all git logic (runs the system git), typed operations, tests
crates/app       the desktop app, built on GPUI Kit (GPU-rendered, no web view)
```

## Development

Requirements: Rust (the version in `rust-toolchain.toml`), git. On Linux also the packages installed in the build job of `.github/workflows/release.yml`.

```bash
cargo run -p git-tabs          # run the app
cargo test --workspace         # unit and end-to-end tests, including the release helper
```

Useful flags while developing: `--config-dir <dir>` keeps the settings in a scratch folder and `--git-global <file>` points git at a scratch global config, so testing never touches your real settings. `--check <repo>` prints a repo's branch and changed files without opening a window.

### Releasing

Actions → **Release** → **Run workflow**. It picks the next version from the Conventional Commits since the last tag (`feat` → minor, `fix`/`perf` → patch, breaking → minor before 1.0), writes `CHANGELOG.md`, commits and tags `chore(release): vX.Y.Z`, builds Windows (installer + portable exe), macOS (universal dmg) and Linux (AppImage + deb), and publishes the release when all three have uploaded. With nothing new since the last tag it stops without releasing. `cargo run -p release -- --dry-run` shows what it would do.

If a build fails, the release stays a draft. Fix the cause on `main`, then run the workflow again with that version's tag (e.g. `v1.2.3`) in the **tag** field: it builds all three again from the tagged code and publishes the draft.


### Toolchain

Rust, [GPUI Kit](https://github.com/longbridge/gpui-kit) (the UI framework behind the Zed editor, with its diff, list and input components), installers by [cargo-packager](https://github.com/crabnebula-dev/cargo-packager).

## License

[Apache License 2.0](LICENSE)
