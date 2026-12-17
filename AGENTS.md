# Sway — Agent Guide

## Project overview

Sway is an i3-compatible Wayland compositor written in C (C11 + POSIX). This
repository contains the compositor and its companion executables:

- `sway` — the compositor. When invoked with a positional command and
  `SWAYSOCK` set, it also acts as a small IPC client (like `i3-msg`).
- `swaymsg` — CLI client for the sway IPC socket.
- `swaybar` — i3bar-compatible status bar, implemented as a Wayland client
  using layer-shell. Optional system tray support (`swaybar/tray/`).
- `swaynag` — layer-shell warning/confirmation dialog used for config errors
  and warnings.
- Static helper libraries: `lib_sway_common` (`common/`) and
  `lib_sway_client` (`client/`).

Current version is `1.13-dev` (set in `meson.build`), MIT licensed. The
compositor is built on top of **wlroots 0.21.x** (`wlroots-0.21`), uses
`wlr_scene` for rendering, and implements the i3 IPC protocol plus sway
extensions.

User-facing documentation is written in scdoc (`*.scd`) and compiled to man
pages: `sway(1), sway(5), sway-bar(5), sway-input(5), sway-output(5),
sway-ipc(7)`, `swaymsg(1)`, `swaybar-protocol(7)`, and `swaynag(1), swaynag(5)`.

## Build and dependencies

Build system: Meson (`>=1.3`) + Ninja, C11, `warning_level=2`, `werror=true`,
`wrap_mode=nodownload`, `-D_POSIX_C_SOURCE=200809L`, `-Wundef`, `-Wvla`.
wlroots is required as `wlroots-0.21` (`>=0.21.0, <0.22.0`); a fallback
subproject at `subprojects/wlroots` (often a symlink to a sibling checkout) is
supported. The build reads wlroots pkg-config features (`xwayland`,
`libinput_backend`, `session`) and conditionally adds sources such as
`sway/desktop/xwayland.c`, `sway/input/libinput.c`, and XCB dependencies.

Core compile-time dependencies: wayland-server/client/cursor,
wayland-protocols `>=1.41`, xkbcommon `>=1.5.0`, json-c `>=0.13`, libpcre2-8,
cairo, pango, pangocairo, pixman-1, libdrm, libevdev, libm, threads; plus
libinput `>=1.26.0` and libudev when wlroots has the libinput backend, and
xcb/xcb-icccm when wlroots has xwayland.

Optional dependencies:

- `gdk-pixbuf-2.0` — extra image formats in the swaybar tray
  (`-Dgdk-pixbuf=auto|enabled|disabled`).
- `scdoc >=1.9.2` — man page generation (`-Dman-pages`).
- `libsystemd`, `libelogind`, or `basu` — sd-bus provider for swaybar tray
  (`-Dsd-bus-provider=auto|libsystemd|libelogind|basu`).
- `bash-completion`, `fish`, zsh completions installed by `completions/`.

Meson options (`meson_options.txt`): `default-wallpaper`, `zsh-completions`,
`bash-completions`, `fish-completions`, `swaybar`, `swaynag`, `tray`,
`gdk-pixbuf`, `man-pages`, `sd-bus-provider`.

Standard commands (from README):

```sh
meson setup build/
ninja -C build/
sudo ninja -C build/ install
```

`build/` and `build-*/` are gitignored. On FreeBSD the build adds
`-D_C11_SOURCE`. `sway` embeds `SWAY_VERSION` from the Meson version plus git
commit/branch/date when git is available, and strips source path prefixes from
log messages.

## Verification and testing

There is **no automated test suite** in this repository: no Meson `test()`
targets, no unit/integration test directory (`test/` is gitignored). CI
manifests in `.builds/` (SourceHut Builds: Alpine, Arch Linux, FreeBSD) only
build the project. Verification therefore relies on the build plus manual
runtime testing.

Build verification (pass criteria: exit status 0 with no warnings, since
`werror=true`):

```sh
meson setup build --fatal-meson-warnings
ninja -C build
```

CI additionally exercises build configurations that changes must not break:

- `-Dauto_features=enabled -Dtray=disabled` (Alpine)
- wlroots built with xwayland disabled, followed by a sway rebuild
- static build with wlroots as a forced fallback subproject:
  `--default-library=static --force-fallback-for=wlroots`
- `-Dsd-bus-provider=libsystemd` (Arch) and `basu` on FreeBSD
- `-Dtray=enabled` (FreeBSD)

Config validation (pass criteria: exit 0 for a valid config, non-zero for an
invalid one, with error messages on stderr):

```sh
./build/sway/sway -C -c path/to/config
```

Runtime checks, in a nested/replace compositor session (pass criteria: the
tested behavior works and no errors or crashes appear in logs):

- Run `sway -d 2>sway.log` for full debug logging, or `-V` for info-level.
- Extended debug options via `-D`: `noatomic`, `txn-wait`, `txn-timings`,
  `txn-timeout=<ms>` (`enable_debug_flag()` in `sway/main.c`).
- Query state with `swaymsg -t get_tree`, `get_version`, `get_workspaces`,
  `get_outputs`, etc. The IPC socket is exported as `SWAYSOCK` (and
  `I3SOCK`).
- `sway -C -c config` can validate configuration without running a session.
- Changes should come with a manual test plan in the PR description/commit
  message, per `CONTRIBUTING.md`.

Update the relevant `.scd` man page whenever user-visible commands, config
options, IPC replies/events, or CLI behavior change.

## Architecture and code layout

- `sway/main.c` — entry point. Parses CLI options (`-c`, `-C`, `-d`, `-D`,
  `-V`, `-v`, `-u`/`--unsupported-gpu`, `--get-socketpath`), initializes
  logging, initializes `struct sway_server` (`server_init`), loads config,
  runs deferred commands/bindings, starts the event loop, and handles
  shutdown. Positional arguments make it run as an IPC client.
- `sway/server.c`, `include/sway/server.h` — wires up wlroots objects
  (backend/session, renderer/allocator, compositor, `wlr_scene`, output
  layout, protocol managers) and handles server lifecycle. Global state
  objects are `server`, `root` (`sway/tree/root.c`), and `config`.
- `sway/desktop/` — surface/shell integration: `xdg_shell.c`,
  `layer_shell.c`, `xwayland.c` (compiled only when wlroots has xwayland),
  `output.c`, `transaction.c`, `tearing.c`, `idle_inhibit_v1.c`,
  `launcher.c`. Layout changes are committed via **transactions**
  (`transaction.c`): dirty nodes are collected, instructions saved, and the
  transaction applies when views acknowledge configure events, or after
  `txn_timeout_ms`.
- `sway/tree/` — the container tree: `root -> output -> workspace ->
  container`, with views attached to containers. Node types are
  `N_ROOT`, `N_OUTPUT`, `N_WORKSPACE`, `N_CONTAINER` (`tree/node.h`);
  containers carry `current` and `pending` states and scene-tree pointers
  (`tree/container.h`). Layout/geometry is handled by `arrange.c`,
  `container.c`, `workspace.c`, `output.c`, `view.c`, `root.c`.
- `sway/input/` — seats (`seat.c`), input devices (`input-manager.c`,
  `keyboard.c`, `cursor.c`, `tablet.c`, `switch.c`, `text_input.c`,
  libinput config), and seat operations (`seatop_default.c`,
  `seatop_down.c`, `seatop_move_floating.c`, `seatop_move_tiling.c`,
  `seatop_resize_*.c`).
- `sway/commands.c`, `sway/commands/` — command parsing and handlers. Each
  command implements `sway_cmd cmd_<name>`; handlers are registered in
  alphabetized tables (`handlers`, `config_handlers`, `command_handlers`) in
  `sway/commands.c` and resolved with `bsearch()` via `find_handler()`.
  **Keep any handler table alphabetically sorted** (case-insensitive
  `strcasecmp` order). Runtime execution uses `execute_command()`; config
  loading uses `config_command()` and supports variables, `include`, block
  syntax, and deferred commands. Subcommand handlers live under
  `commands/bar/`, `commands/input/`, `commands/output/`, `commands/seat/`.
- `sway/config.c`, `sway/config/` — config loading/validation and structures.
  Config search order: `~/.sway/config`, `$XDG_CONFIG_HOME/sway/config`
  (falling back to `~/.config/sway/config`), `~/.i3/config`,
  `$XDG_CONFIG_HOME/i3/config`, `$SYSCONFDIR/sway/config`, then
  `$SYSCONFDIR/i3/config`. `config/` parses bar/input/output/seat blocks.
- `sway/criteria.c` — PCRE2-based criteria matching (`for_window`, commands,
  binds) against view/container properties.
- `sway/ipc-server.c`, `sway/ipc-json.c`, `include/ipc.h` — Unix-socket IPC
  server, JSON serialization using json-c, and i3-compatible command types
  plus sway-specific extensions/events.
- `swaybar/` — standalone Wayland client: layer-shell bar, i3bar JSON
  protocol input/output (`i3bar.c`, `status_line.c`), cairo/pango rendering,
  pointer/keyboard input, IPC subscription, and tray over sd-bus
  (`swaybar/tray/`, guarded by `HAVE_TRAY`). `client/pool-buffer.c` provides
  shared Wayland shm buffers used by swaybar/swaynag.
- `swaynag/` — standalone layer-shell notification/confirmation bar with
  configurable types and buttons.
- `common/` — shared `lib_sway_common`: `list.c` (`list_t` dynamic arrays),
  `stringop.c`, `log.c`, `loop.c`, `ipc-client.c`, `cairo.c`, `pango.c`,
  `gesture.c`, `util.c`.
- `include/` — public internal headers mirroring source paths; generated
  `config.h` (from Meson `conf_data`) defines `HAVE_GDK_PIXBUF`, `HAVE_TRAY`,
  `HAVE_LIBSYSTEMD`, `HAVE_LIBELOGIND`, `HAVE_BASU`, and libinput feature
  macros. XWayland code is guarded by `WLR_HAS_XWAYLAND`.
- `protocols/` — bundled Wayland protocol XMLs (wlr-layer-shell,
  wlr-output-power-management) plus selected wayland-protocols XMLs;
  `wayland-scanner` generates private-code and server/client headers for
  targets.
- `config.in` — default config installed to `$sysconfdir/sway/config` with
  `@datadir@`/prefix substitutions; `sway.desktop` is installed under
  `wayland-sessions`; `assets/` holds default wallpapers; `completions/`
  holds shell completions.
- `release.sh` — release helper (see below).

## Coding conventions

`CONTRIBUTING.md` defines the style; `.editorconfig` enforces tabs for C/H,
spaces for XML/YAML, LF, UTF-8.

- C11 + POSIX only; avoid GNU extensions. Keep warnings clean (`-Werror`).
- Indent with tabs (tab width 4). Keep lines under 80 columns where practical
  (up to 100 allowed for readability). Braces on the same line as
  functions/control statements, and always use braces for `if`/`while`/`for`,
  even single statements. Broken continuation lines get one extra tab (two
  tabs when breaking a new block header).
- Naming: global functions/types use `sway_submodule_` prefixes (e.g.
  `struct sway_output`, `sway_output_destroy`); static functions/types are
  file-local and static functions should not use a `sway_` prefix. Include
  guards are uppercase header paths relative to `include/` with invalid
  characters replaced by `_` (e.g. `_SWAY_SERVER_H`).
- Construction/destruction pairs: `init`/`finish` for pre-allocated memory,
  `create`/`destroy` for heap allocation; destroy functions must accept
  `NULL`/zeroed values cleanly. Functions with no return value should return
  `bool` (`stdbool.h`) to indicate success when appropriate.
- Keep macros to a minimum; `#undef` local macros after use.
- Logging: use `include/log.h` macros (`sway_log`, `sway_log_errno`,
  `sway_assert`, `sway_abort`) with `SWAY_ERROR`/`SWAY_INFO`/`SWAY_DEBUG`,
  not raw `printf` for diagnostics.
- Use `list_t` (`include/list.h`) for dynamic arrays and `wl_list` for
  intrusive Wayland lists; follow existing ownership/free conventions.
- Command handler tables must remain alphabetically sorted for `bsearch()`;
  add new commands in the appropriate table (`handlers`, `config_handlers`,
  `command_handlers`) and include the source file in `sway/meson.build`.
- Man pages live next to their component as `.scd` files; update them with
  behavioral/config/IPC changes.
- Commit messages: per `CONTRIBUTING.md`, keep the first line to ~50 chars
  and describe the change as a sentence; recent history commonly prefixes
  the area (e.g. `commands/move: ...`, `desktop/xdg_shell: ...`,
  `input/seat: ...`). Longer rationale and issue references go in the body.
  PRs should include and self-verify a test plan.

## Runtime and security considerations

- Sway runs as the user's Wayland session compositor; it loads system config
  (`$SYSCONFDIR/sway/config`, typically `/etc/sway/config`) and user config,
  and config/IPC commands such as `exec` run arbitrary programs with the
  user's privileges. Treat config and IPC command input as privileged local
  input.
- IPC socket: `ipc_init()` (`sway/ipc-server.c`) listens on
  `$XDG_RUNTIME_DIR/sway-ipc.<uid>.<pid>.sock` (falling back to `/tmp` when
  `XDG_RUNTIME_DIR` is unset), unless `SWAYSOCK` names a non-existent path,
  and exports `SWAYSOCK`/`I3SOCK`. The server does not check peer credentials
  (`SO_PEERCRED`); any process able to connect to the socket can issue IPC
  commands, including `exec`. Keep socket-file permissions/runtime-dir
  protections in mind when changing IPC handling.
- XWayland support depends on wlroots being built with xwayland; guard
  related code with `WLR_HAS_XWAYLAND`/Meson feature checks. Optional tray,
  gdk-pixbuf, and sd-bus code must remain compilable when disabled
  (`HAVE_TRAY`, `HAVE_GDK_PIXBUF`, provider macros).
- Unsupported proprietary GPU drivers trigger a swaynag warning unless
  `--unsupported-gpu` or `SWAY_UNSUPPORTED_GPU=true` is used; the flag exists
  to allow running on unsupported setups and suppress that warning.
- `sway` raises its `RLIMIT_NOFILE` soft limit on startup and restores it in
  forked children via `pthread_atfork`; signal handling ignores `SIGCHLD`
  and `SIGPIPE` and uses the Wayland event loop for `SIGTERM`/`SIGINT`.

## Release process

`release.sh` expects `meson.build` version to be non-`-dev`, different from
the previous git tag, and committed. It creates a signed git tag with
`git shortlog`, archives the tree, creates a detached GPG signature, pushes
tags, and creates a GitHub release with `gh`. Normal deployment is via
`ninja -C build/ install` (or distribution packages) plus the installed
`sway.desktop` session file and default config.
