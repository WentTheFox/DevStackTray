# DevStackTray

A system tray indicator for switching local dev services on and off without letting them start at boot.
It talks to systemd, shows the state of each service in the tray icon, and lets you start or stop everything
at once or one service at a time.

The icon is a grid with one square per service:

| Color | Meaning |
|-------|---------|
| Green | running |
| Grey  | stopped |
| Amber | starting, stopping or reloading |
| Red   | failed  |

Left- or right-click the icon for a menu with **Start all**, **Stop all** and a checkbox per service.
Hover the icon to see every service's state.

The default services are `postgresql`, `valkey`, `php-fpm`, `nginx` and `opensearch`.

## Install with pacman (Arch Linux)

A signed package for x86_64 and aarch64 comes from the `wentthefox` repository
(<https://pacman.went.tf>, see [WentTheFox/pacman-repo](https://github.com/WentTheFox/pacman-repo) for adding it and trusting its key):

```sh
sudo pacman -S dev-stack-tray
sudo usermod -aG devstack "$USER"      # optional: start/stop without a password prompt (log out and in again)
dev-stack-tray &                       # or log in again: the package adds an autostart entry
```

The package installs `/usr/bin/dev-stack-tray`, the menu and autostart entries, and a polkit rule for the group `devstack` (created by the package) that covers the five default
services. Extra services go in `~/.config/dev-stack-tray/services.txt` (same format as `services.example.txt`, installed under `/usr/share/doc/dev-stack-tray/`); to extend the
passwordless rule to them:

```sh
dev-stack-tray --print-polkit-rule | sudo tee /etc/polkit-1/rules.d/50-dev-stack.rules >/dev/null
```

A rule in `/etc/polkit-1/rules.d` overrides the packaged one of the same name. The services themselves (`nginx`, `postgresql`, ...) are optional dependencies: install the ones you use and
follow steps 1 and 2 below (initialise PostgreSQL, keep everything disabled at boot). Everything else on this page that mentions `install.sh` is for running from a git checkout.

## Setup from scratch

These steps assume Arch Linux with KDE Plasma. Other distributions and desktops work as long as the desktop
shows StatusNotifierItem tray icons and the packages below have equivalents.

### 1. Install the services, PyQt6 and python-dbus

```sh
sudo pacman -S nginx php php-fpm postgresql valkey opensearch python-pyqt6 python-dbus
```

OpenSearch is the Apache-licensed fork of Elasticsearch and is API-compatible for most dev use. Recent
Elasticsearch client libraries may refuse to talk to it, so use the OpenSearch client if that happens.
Drop it from `SERVICES` if you don't need it. It needs a fair amount of RAM, which is a good reason to keep
it off until you need it.

PostgreSQL needs its data directory initialised once:

```sh
sudo -iu postgres initdb --locale=C.UTF-8 -E UTF8 -D /var/lib/postgres/data
```

### 2. Keep the services off at boot

The tray toggles services on demand, so they should not be enabled:

```sh
sudo systemctl disable nginx php-fpm postgresql valkey opensearch
```

### 3. Get the code and install the indicator

```sh
git clone git@github.com:WentTheFox/DevStackTray.git ~/git/WentTheFox/DevStackTray
cd ~/git/WentTheFox/DevStackTray
./install.sh
```

`install.sh` symlinks `dev-stack-tray` into `~/.local/bin` and adds an application menu entry and an autostart entry, so the indicator
starts with your desktop session. Launch it right away without logging out again:

```sh
~/.local/bin/dev-stack-tray
```

### 4. Allow toggling without a password (optional)

By default each start or stop asks for authentication through polkit. To skip the prompt for the listed
services, answer `y` when `install.sh` asks about it, or install the rule by hand with your user name substituted for the `@USER@` placeholder:

```sh
sed "s/@USER@/$USER/g" polkit/50-dev-stack.rules | sudo tee /etc/polkit-1/rules.d/50-dev-stack.rules >/dev/null
```

The rule only covers the local, active session of that user, the units listed in the file, and the
`start`, `stop` and `restart` actions.

## Changing the services

`~/.config/dev-stack-tray/services.txt` is read first (this is what an installed copy uses); `services.local.txt` next to the script is the fallback for a git checkout.
Both have the same format.

To add your own services without touching the tracked code, copy the example to an untracked file:

```sh
cp services.example.txt services.local.txt
```

`services.local.txt` is git-ignored and holds one service per line as `unit Label`, with `#` comments allowed
(the example adds `jellyfin-server`). Prefix a unit with `user:` (e.g. `user:foo.service Foo`) to manage it in the systemd user manager instead; those need no polkit rule. They are appended after the defaults; restart the indicator to
pick up changes. Re-run `./install.sh` and answer `y` to the polkit prompt so the passwordless rule covers the new units.

To change the built-in defaults, edit the `SERVICES` list at the top of `dev-stack-tray`.

## Uninstall

```sh
rm ~/.local/bin/dev-stack-tray ~/.config/autostart/dev-stack-tray.desktop ~/.local/share/applications/dev-stack-tray.desktop
sudo rm -f /etc/polkit-1/rules.d/50-dev-stack.rules
```

## License

MIT

## Releases

Commits follow [Conventional Commits](https://www.conventionalcommits.org) (`feat:`, `fix:`, ...). The `Release Please` workflow keeps a release PR up to date on `main`;
merging it updates `CHANGELOG.md`, bumps `VERSION` in `dev-stack-tray`, tags `vX.Y.Z` and creates the GitHub release. While the version is below 1.0, a `feat:` bumps the minor
and a `fix:` the patch.

The Arch package is defined here, in `packaging/arch/PKGBUILD` (it builds from the release tag). The signed repository
[WentTheFox/pacman-repo](https://github.com/WentTheFox/pacman-repo) (<https://pacman.went.tf>) checks the tags hourly, fetches this PKGBUILD, builds it and publishes the new
version by itself, so a release needs no extra step. A packaging-only change (a dependency, an installed file) is a `pkgrel` bump in that file and also gets published.
