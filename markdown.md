# Couchmix documentation in Markdown

[Source](https://developer.couchmix.gg/markdown/)

> Build, test and publish native Linux and web games for Couchmix. These guides follow the main branch. Check the installed kit version before using web or multi-game examples.

- [Complete manual](https://developer.couchmix.gg/llms-full.txt)
- [View or copy Markdown](https://developer.couchmix.gg/markdown/)
- [Couchmix agent skill](https://developer.couchmix.gg/skill.md)
- [Game manifest schema](https://developer.couchmix.gg/schemas/couchmix.schema.json)
- [Dev kit configuration schema](https://developer.couchmix.gg/schemas/couchmix-dev.schema.json)
- [Console setup and hardware](https://couchmix.gg/llms.txt)
- [Source code](https://github.com/couchmix/couchmix)

## Overview

- [Couchmix Developers — Make games for the couch](https://developer.couchmix.gg/index.md): Build 2D and 3D games for Couchmix. Install the dev kit, playtest on your TV and publish your game.

## Get started

- [Make games for Couchmix](https://developer.couchmix.gg/docs.md): Install the Couchmix kit and pair your computer with the console on your home network. Create a starter with couchmix new and play it on TV with couchmix dev.
- [Install the development kit](https://developer.couchmix.gg/docs/start/install.md): Install the Couchmix CLI on your development computer with the shell or PowerShell installer. Run couchmix --version before choosing a game format.
- [Pair your console](https://developer.couchmix.gg/docs/start/pair.md): Pair your computer and console on the same network. Use couchmix pair --development to playtest over SSH without granting full shell access.
- [Your first game](https://developer.couchmix.gg/docs/start/first-game.md): Run couchmix new outside an existing Git repository to create an SDL3 game. Play on TV with couchmix dev and keep a copy on the console with couchmix push.

## Build a game

- [Bring an existing game](https://developer.couchmix.gg/docs/build/existing.md): Run couchmix init in the game folder to detect the project and write a manifest. Package a Linux or web export and try the archive on a paired console.
- [Which game engines can I use with Couchmix?](https://developer.couchmix.gg/docs/build/engines.md): Match your engine’s export to a Linux ARM64, Linux x86-64 or web package. Check the renderer and runtime on a console before you release.
- [SDL3](https://developer.couchmix.gg/docs/build/sdl3.md): The Couchmix SDL3 starter gives each controller a character. Edit the C source and run couchmix dev to rebuild for the paired console.
- [Godot 4](https://developer.couchmix.gg/docs/build/godot.md): Create Linux export presets for arm64 and x86_64 in Godot 4. Save the presets before running couchmix init --template godot so the workflow uses their names.
- [Defold](https://developer.couchmix.gg/docs/build/defold.md): Export a Defold Linux bundle for the console’s CPU. Put the executable beside game.projectc and package the whole folder with couchmix pack.
- [Rust](https://developer.couchmix.gg/docs/build/rust.md): Use couchmix init --template rust to set up a Cargo project. Package the Linux binary with its assets and use 16 KiB alignment for ARM64 builds.
- [.NET](https://developer.couchmix.gg/docs/build/dotnet.md): Publish a self-contained .NET game for linux-arm64 or linux-x64. Include the runtime and content files and match the executable name in couchmix.json.
- [Other native builds](https://developer.couchmix.gg/docs/build/native.md): Build a 64-bit Linux game for arm64 or amd64 with CMake, Make, Go or Zig. You can also package a ready-made export with couchmix pack --dir dist --no-build.
- [Web games](https://developer.couchmix.gg/docs/build/web.md): One static HTML and JavaScript package runs on ARM consoles and PCs with web support. Use relative asset URLs and the Gamepad API for controller input.
- [Multiplayer with profiles](https://developer.couchmix.gg/docs/build/multi-profile.md): Let each controller choose a local profile or Guest. Save individual settings and keep a shared leaderboard in a native or web game.
- [Multiple games in one repository](https://developer.couchmix.gg/docs/build/multiple-games.md): Keep one couchmix.json at the repository root and give each game a slug and folder. Use --game to choose which game to test or release.

## Playtest

- [Playtest on your console](https://developer.couchmix.gg/docs/develop/playtest.md): Run couchmix dev to rebuild and restart the game on a paired console when you save. Use couchmix run for one session or couchmix push to keep a copy.
- [Playtest with an AI agent](https://developer.couchmix.gg/docs/develop/ai-playtest.md): Run Couchmix Playtest on Linux without a paired console. Give an agent a whole game or a specific task and review the screenshots and clips it saves.
- [Debug a game](https://developer.couchmix.gg/docs/develop/debug.md): Run couchmix logs and couchmix stats in a second terminal during playtests. Screenshots and virtual controller input require full console access.
- [Troubleshoot a Couchmix game or console](https://developer.couchmix.gg/docs/develop/troubleshooting.md): Find the cause of a missing game file, an ARM64 alignment error or a blank screen. Check the USB connection when the dev kit cannot find a board.

## Publish

- [Package a game](https://developer.couchmix.gg/docs/publish/package.md): Run couchmix pack to build and check a release archive in the build folder. Package a web game once or make a separate native archive for each processor.
- [Publish on GitHub](https://developer.couchmix.gg/docs/publish/release.md): Publish a game from a public repository with GitHub Releases. Couchmix prefers a matching native archive and falls back to a web build when available.
- [Publish on itch.io](https://developer.couchmix.gg/docs/publish/itch.md): The itch.io preview lets you publish a free game, paid game or demo while keeping the source private. Use Butler locally or a protected GitHub Actions workflow.
- [Play an itch.io game](https://developer.couchmix.gg/docs/publish/itch-play.md): On a preview console, search for a public itch.io game by address without signing in. Installs require a compatible package and a console with sign-in enabled.
- [Release workflows](https://developer.couchmix.gg/docs/publish/workflows.md): Customize the GitHub Actions workflow generated by couchmix new or init. GitHub builds the commit you tag and can publish separate versions for each game.
- [Get your game into Discover](https://developer.couchmix.gg/docs/publish/discovery.md): Players can find a game by its GitHub address or, on preview consoles, its itch.io address. Submit the game to the Couchmix catalog for review to appear in Discover.
- [Updates and pre-releases](https://developer.couchmix.gg/docs/publish/updates.md): A GitHub pre-release lets players opt into a public beta. Test the upgrade with existing saves before publishing a stable version.

## Reference

- [Couchmix CLI](https://developer.couchmix.gg/docs/reference/cli.md): Run couchmix --help for installed commands and add --help after a command for its options. Use the CLI to pair, test, publish and submit a game to Discover.
- [couchmix.json](https://developer.couchmix.gg/docs/reference/manifest.md): Put couchmix.json at the repository root. Give each game a stable slug and set exec for a native launch command or entry for an HTML page.
- [couchmix-dev.json](https://developer.couchmix.gg/docs/reference/config.md): Put optional couchmix-dev.json settings in your game folder. Set the build command, choose which edits restart the game and select a console.
- [Runtime and libraries](https://developer.couchmix.gg/docs/reference/runtime.md): Couchmix runs native Linux games on Wayland and serves web games through a local browser runtime. Check shared libraries, binary alignment and browser features.
- [Controllers and display](https://developer.couchmix.gg/docs/reference/controllers.md): Couchmix assigns up to four controllers in player order. Read input with SDL or the browser Gamepad API and handle disconnects, pauses and display scaling.
- [Saves, downloads and networking](https://developer.couchmix.gg/docs/reference/storage.md): Native games use /save for progress and /data for shared downloads. Multi-profile games also get personal saves and a shared area for family records.
- [Hardware and graphics](https://developer.couchmix.gg/docs/reference/hardware.md): Choose a Linux build for the console’s processor or a web build for both CPUs. Declare minimum memory and graphics APIs and test on the slowest device you support.
