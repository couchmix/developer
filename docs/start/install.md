# Install the development kit

> Install the Couchmix CLI on your development computer with the shell or PowerShell installer. Run couchmix --version before choosing a game format.

[Source](https://developer.couchmix.gg/docs/start/install/) · Updated 2026-12-15

Install the kit on the computer where you write your game. The installer downloads
the `couchmix` command from the [latest GitHub release](https://github.com/couchmix/couchmix/releases/latest)
and sets up tab completion for your shell.

### macOS and Linux

Run this in a terminal on Linux or a Mac with Apple silicon. Open a new terminal when it finishes.

```sh
curl -fsSL https://couchmix.gg/install.sh | sh
```

### Windows

In PowerShell, download the installer and run it.

```powershell
Invoke-WebRequest -UseBasicParsing https://couchmix.gg/install.ps1 -OutFile install.ps1
.\install.ps1
```

## Check the installation

```sh
couchmix --version
couchmix --help
```

The first command prints the version. The second lists the commands in
your copy of the kit. You can now [pair a console](https://developer.couchmix.gg/docs/start/pair/).

If your terminal can't find `couchmix`, open a new terminal and try again.
On macOS and Linux, check that `~/.local/bin` is on your `PATH`. On Windows,
look for `couchmix.cmd` in `%LOCALAPPDATA%\couchmix`.

## What else do I need?

- **To connect to the console**, install the OpenSSH client if your computer
  doesn't have it. You can check with `ssh -V`.
- **To edit the starter game**, install Docker or Podman and make sure it's
  running. On Linux, you can also use a [C compiler and SDL3](https://developer.couchmix.gg/docs/build/sdl3/).
  The first build with Docker or Podman downloads the Couchmix SDK image.
- **For an existing game**, export a [Linux build](https://developer.couchmix.gg/docs/build/existing/)
  or a [web game](https://developer.couchmix.gg/docs/build/web/). Web games need the kit and console
  software from the main branch.

If you're setting up the console itself, follow the
[guide for your device](https://couchmix.gg/devices/guides/).

## Check your kit version

These guides follow the source code on the main branch. The quickstart also
works with v0.2.0. That release uses a different game format. If you're on
v0.2.0, keep the `couchmix.json` that `new` or `init` creates and use the
[v0.2.0 game guide](https://github.com/couchmix/couchmix/blob/v0.2.0/docs/DEVELOPING.md).
It supports one native game per repository.

To check for the newer format, run `couchmix check --help` and look for
`--game`. Only use the `games` examples in the [manifest reference](https://developer.couchmix.gg/docs/reference/manifest/)
with a kit and console that support this format.

## Update or remove the kit

Run `couchmix upgrade` (or `couchmix update`) to get the latest release. Run `couchmix uninstall`
to remove the kit and its local data. Read the list of files before you
confirm.

To set up tab completion for a different shell, run
`couchmix completion --install zsh`. You can also use `bash`, `fish`, or
`powershell` in place of `zsh`.
