# Filen Flatpak

[Filen](https://filen.io) as Flatpak! Isn't that cool? Lowering the dependance on AppImages everyday.

It's still technically AppImage but it was repackaged as Flatpak for immutable and atomic system users out there (like me). Hugely based on [Vesktop Flathub repo](https://github.com/flathub/dev.vencord.Vesktop).

## How this Flatpak is configured

### Base and changes from upstream

- Repackages the pinned `x86_64` and `aarch64` `FilenCloudDienste/filen-desktop` AppImages (SHA-256 verified) on `org.freedesktop.Platform` `26.08` and `org.electronjs.Electron2.BaseApp` `26.08`, with `separate-locales: false`.
- Extracts the AppImage into `/app/bin/filen` and removes `app-update.yml` and `dev-app-update.yml` (failing the build if any remain) so updates arrive through Flatpak instead of Electron's built-in updater.
- Launches through [`startfilen`](startfilen) and `zypak-wrapper`, sets `TMPDIR` to `$XDG_RUNTIME_DIR/app/io.filen.Filen`, enables Wayland flags when `$WAYLAND_DISPLAY` is set, and passes `--disable-gpu-sandbox` on NVIDIA Wayland sessions (`/dev/nvidia0`) (see [Wayland](#wayland)).
- Updates `Filen.desktop` (`Exec=startfilen %U`, `Icon=io.filen.Filen`), installs `16`–`512`px icons under `io.filen.Filen`, and ships `io.filen.Filen.metainfo.xml`.

### Default permissions

These are all `finish-args` in [`io.filen.Filen.yml`](io.filen.Filen.yml):

| Permission | Why |
|---|---|
| `--socket=pulseaudio` | Audio via PulseAudio |
| `--socket=wayland` | Native Wayland display (see [Wayland](#wayland)) |
| `--socket=fallback-x11` | X11 display when no Wayland session is available |
| `--share=ipc` | Shared memory for X11 and Electron |
| `--share=network` | Syncing files and connecting to Filen's servers |
| `--talk-name=org.kde.StatusNotifierWatcher` | System tray icons on KDE (and GNOME with AppIndicator; see [Tray icons](#tray-icons)) |
| `--talk-name=com.canonical.AppMenu.Registrar` | D-Bus global application menu export |
| `--filesystem=home` | Read/write access to your home directory for choosing and syncing local folders |
| `--env=XCURSOR_PATH=/run/host/user-share/icons:/run/host/share/icons` | Host cursor themes on Wayland |

### Left out by default

| Omitted | Notes / how to turn it on |
|---|---|
| Directories outside `$HOME` (e.g., `/mnt`, `/run/media`) | Grant per path with `flatpak override --user --filesystem=<path> io.filen.Filen` |
| Direct GPU/device access (`--device=dri`, `--device=all`) | Not granted; add `flatpak override --user --device=dri io.filen.Filen` if needed |
| Host keyring D-Bus names (e.g., `org.freedesktop.secrets`) | Not granted in the manifest |
| Electron's built-in updater (`app-update.yml`, `dev-app-update.yml`) | Removed at build time; update through Flatpak instead |
| Broad host/bus access (`session-bus`, `system-bus`, `org.freedesktop.Flatpak`) | Not granted; no arbitrary host command execution |

### Data and updates

- **App data:** no `--persist` overrides are used. Flatpak stores app config, data, and cache under `~/.var/app/io.filen.Filen/` and `TMPDIR` under `$XDG_RUNTIME_DIR/app/io.filen.Filen`. Synced folders under `$HOME` stay directly in your home directory because of `--filesystem=home`.
- **Client updates:** `flatpak update --user io.filen.Filen` pulls from the signed `filen` remote (`io.filen.Filen`, branch `master`, collection ID `io.filen.Filen.Repository`; see [Installation and automatic updates](#installation-and-automatic-updates)).
- **Automated upstream updates:** [`update-filen-appimage.yml`](.github/workflows/update-filen-appimage.yml) runs daily at `06:20 UTC` via [`scripts/update-filen-appimage.js`](scripts/update-filen-appimage.js) to fetch the latest `FilenCloudDienste/filen-desktop` release, verify the `x86_64` and `arm64` `.sha256.txt` checksums, commit `io.filen.Filen.yml` to `main`, and push a `filen-<tag>` tag. That triggers CI ([`build.yml`](.github/workflows/build.yml)), signed GitHub Pages publishing ([`pages-flatpak-repo.yml`](.github/workflows/pages-flatpak-repo.yml)), and GitHub Release `.flatpak` bundles with `SHA256SUMS` ([`release.yml`](.github/workflows/release.yml)).

## Wayland

Filen runs natively on Wayland when launched from a Wayland session
(`--ozone-platform-hint=auto`, `--enable-wayland-ime`, and
`--wayland-text-input-version=3`). On NVIDIA systems where `/dev/nvidia0` is
present, [`startfilen`](startfilen) also adds `--disable-gpu-sandbox`. X11 is
still available as a fallback on non-Wayland sessions through Flatpak's
`fallback-x11` socket.

## Tray icons

Tray icons work on KDE - To get a working Tray Icon on GNOME, install the [appindicator-support](https://extensions.gnome.org/extension/615/appindicator-support/) extension.

## Installation and automatic updates

This repository publishes a signed Flatpak repository at:

<https://0cwa.github.io/filen-flatpak/>

Add the remote and install Filen with:

```sh
flatpak remote-add --user --if-not-exists filen https://0cwa.github.io/filen-flatpak/filen.flatpakrepo
flatpak install --user filen io.filen.Filen
```

After installation, normal Flatpak updates discover new Filen releases from the
same remote:

```sh
flatpak update --user io.filen.Filen
```

The repository contains both `x86_64` and `aarch64` application refs. Flatpak
selects the matching ref for the client architecture, so the same remote and
application ID work on both supported architectures. The standalone
`filen.flatpakref` file is also available from the Pages site for clients that
support one-click Flatpak references.

## Repository publishing setup

The Pages workflow builds the two architectures natively, then a separate
trusted job imports the repository signing key, merges the unsigned build
repositories, signs the application commits and repository summary, and
deploys the result to GitHub Pages. It runs on pushes to `main` and can also be
started with `workflow_dispatch` from `main`; this lets the existing manifest
updater's `main` commit publish automatically while retaining a manual recovery
path.

Before enabling it for a fork or a fresh repository:

1. Create a dedicated GPG key for this Flatpak repository and back up the
   private key securely. Existing clients trust the public key embedded in the
   `.flatpakrepo` and `.flatpakref` files; rotating it casually can make those
   clients reject future updates. Plan key rotation as a migration with the old
   key still available.
2. Add repository secrets named `FLATPAK_GPG_PRIVATE_KEY` (ASCII-armored private
   key) and `FLATPAK_GPG_KEY_ID` (the signing key ID or fingerprint).
3. Add a `GH_TOKEN` repository secret for the existing updater workflow. It must
   be able to push commits and tags so those pushes trigger the CI, release, and
   Pages workflows; pushes made with the default `github.token` do not trigger
   downstream workflows.
4. Add the repository variable `PUBLISH_FLATPAK_REPO` with the value `true` to
   enable automatic publication from `main`. Manual dispatches remain available
   for setup and recovery even when the variable is absent.
5. Optionally add the repository variable `FLATPAK_REPO_URL` when using a custom
   domain. Its value must be an `https://` Pages site root (any trailing slash
   is stripped before appending `/repo/`). Without it, the URL is derived from
   the repository owner and name.
6. In repository Settings → Pages, set the source to **GitHub Actions**. A
   branch/folder Pages source will not deploy this workflow's artifact.

The workflow keeps disposable Actions caches for both the per-architecture
build repositories and the final aggregated OSTree repository so successive
releases can retain history and produce deltas. A cache miss is safe: the next
run creates a valid repository from the two current architecture builds.
