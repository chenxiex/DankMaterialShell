# Dev Container

This container uses Arch Linux so local PKGBUILDs can be built with
`makepkg` as the non-root `vscode` user.

The image installs the minimal project toolchain:

- `base-devel`, `git`, `go`, and `sudo` for Arch package builds
- DMS package dependencies from `packages/dms-shell-git/PKGBUILD`
- Go development tools: `gopls`, `delve`, `go-tools`, `staticcheck`
- QML/Qt tools: `quickshell`, `qt6-declarative`, `qmllint`, and `qmlls`
- Lightweight lint helpers: `shellcheck` and `shfmt`

Build the project:

```bash
make
```

Build the AUR package reference:

```bash
cd packages/dms-shell-git
makepkg -s
```

Install the built package inside the container:

```bash
makepkg -si
```
