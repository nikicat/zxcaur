# zxcaur

Prebuilt AUR packages as a pacman repository, for x86_64 and aarch64.
GitHub Actions checks the AUR daily, rebuilds what changed, and publishes
packages plus the repo database as GitHub release assets. Made for AUR
packages with long build times, so each host runs `pacman -S` instead of
compiling.

## Use it

Append to `/etc/pacman.conf`:

    [zxcaur]
    SigLevel = Optional TrustAll
    Server = https://github.com/nikicat/zxcaur/releases/download/repo-$arch

Then `pacman -Syu`.

## Add a package

Add the AUR package base name to `packages.txt` and push. The workflow
builds anything listed that is missing or outdated in the published repo.

- VCS packages (`-git` & co.) are first-class: the daily check runs their
  `pkgver()` against live upstream sources and compares with `vercmp`, so a
  new upstream commit triggers a rebuild without any AUR-side bump.
- Split packages: list the pkgbase; all split packages get published.
- `arch=any` packages are built once and published to both arches.
- `pkg@x86_64,aarch64` in `packages.txt` forces those build targets
  regardless of the declared `arch=` (built with `--ignorearch`) -- for
  PKGBUILDs that wrongly declare `any`, or x86_64-only labels that build
  fine on other arches.
- `pkg VAR=VAL ...` passes those variables into makepkg's environment for
  that package -- for build scripts that prompt unless a knob is set (e.g.
  `osxcross-git ... BUILD_FLAVOR=stable`). Combines with `@arch`.
- A git URL instead of a name (`https://github.com/you/foo-bin.git`) builds
  a PKGBUILD kept outside the AUR; its pkgbase comes from the repo's
  `.SRCINFO` (that is the name `-f package=` takes). Suffixes
  (`@arch`, `VAR=VAL`) work the same. A `pkgver()` that asks upstream for its
  version without downloading the payload keeps the check cheap.
- AUR dependencies must be listed too. Build containers have this repo in
  their pacman.conf, so already-published packages resolve as dependencies.
  A package whose dependency is rebuilt in the same run waits for the job
  that builds it, and those jobs come first so they get runners first. It
  waits inside its own job rather than in a later wave of jobs, because a
  dependency chain can be many packages deep, and each wave would be another
  copy of the build job.

## Rebuild on demand

    gh workflow run build -f package=<name>   # one package, forced
    gh workflow run build -f force=true       # everything, forced

## Notes

- Packages are unsigned (`SigLevel = Optional TrustAll`); the trust chain is
  the AUR PKGBUILD plus public GitHub Actions build logs.
- Removing a package from `packages.txt` stops updates but does not delete
  published files; clean its release assets and db entry (`repo-remove`)
  manually if it matters.
- aarch64 builds run natively on `ubuntu-24.04-arm` runners in an
  Arch Linux ARM container.
- `visual-studio-code-electron-bin` is built from
  [a fork](https://github.com/nikicat/visual-studio-code-electron-bin) whose
  `pkgver()` asks the VS Code update API, so new releases rebuild without an
  AUR bump. It runs on the system Electron, which Arch Linux ARM does not
  package: aarch64 gets `electronNN-bin` from here. When VS Code moves to a new
  Electron major, bump `_electronversion` in the fork and the `electronNN-bin`
  line in `packages.txt` together.
- `antigravity` and `antigravity-cli` are built from forks
  ([aur-antigravity](https://github.com/nikicat/aur-antigravity),
  [aur-antigravity-cli](https://github.com/nikicat/aur-antigravity-cli)) that
  take the latest release from Google's updater (`/releases`), because the AUR
  packages lag behind. Their committed `pkgver=0` is a placeholder.
