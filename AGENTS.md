# AGENTS.md

Notes for anyone, human or AI agent, changing this code. `README.md` covers the game, its controls and downloads;
this file covers how the code is put together and what to watch when changing it.

## What this is

A rear-view space shooter in the style of the TailGunner arcade game, in C# on .NET 9 and Avalonia 11.3. Everything
is drawn in code as 3D wireframe vector graphics with a neon glow. Sound effects are synthesised into WAV files at
start-up and played through `NetCoreAudio`. One self-contained executable per platform.

## Commands

```bash
dotnet build AVAGunner.sln                        # needs the .NET 9 SDK (no global.json)
dotnet test AVAGunner.sln                         # tests/AVAGunner.Tests: the desktop entry and the icon
dotnet run                                        # play (from the repository root)
```

The tests cover only the packaging (desktop entry, icon, version), not the game. The only run arguments are
`--version` (`-v`), `install-desktop` and `uninstall-desktop`.

## Layout

The game is a single `AVAGunner.csproj` at the repository root (it leaves out `tests/**`); `tests/AVAGunner.Tests`
is a small test project.

- `Game/`: the game itself.
  - `GameEngine.cs` runs the loop, the phases (title, playing, paused, warping, game over), waves, spawning,
    collisions and the Capitol Ship encounters.
  - `GameState.cs` holds score, lives, wave and shields; `InputManager.cs` tracks keys and the mouse.
  - `SoundManager.cs` synthesises the effects into a temp folder and plays them on a pool of players.
- `Entities/`: `Enemy`, `CapitolShip`, `CapitolMissile`, `Projectile`, `Explosion` and `Reticle`.
- `Rendering/`: `GameRenderer` draws a frame; `Wireframe3D`, `VectorGraphics`, `PerspectiveGrid` and
  `Starfield` do the 3D projection and the glow.
- `Views/`: `GameControl.cs` is the custom control the game draws on (and saves screenshots from);
  `MainWindow.axaml` hosts it.
- `ViewModels/`: the template's MVVM scaffolding, set as the window's `DataContext`; the game logic
  lives in `Game/`.
- `runtimes/osx/native/libbass.dylib`: a committed native library; the project file does not reference it.
- `Images/`: screenshots used by the README.
- `Desktop/DesktopEntry.cs`: the Linux `install-desktop` entry. `Assets/`: the icon. `packaging/`: the macOS
  Info.plist and the release notes' install section. `tools/check_single_file.py`: CI's check of the published file.

## Rules that keep it working

- **Variable time step.** `GameEngine` ticks from a 60 Hz `DispatcherTimer` and passes the real elapsed time,
  capped at 0.1 s, to every `Update(deltaTime)`. Scale all movement and timers by `deltaTime`.
- **Randomness is not seeded.** Entities and the starfield each use their own `new Random()`; only the sound
  synthesis uses fixed seeds. Play is not reproducible.
- **Input.** `InputManager` gives a `dy` of -1 for up (Up or W). The mouse moves the reticle directly.
- **Sound needs a player program.** On Linux `NetCoreAudio` uses `aplay` (alsa-utils); without it the game is silent.
  Audio errors are swallowed on purpose so the game still runs.
- **Files.** Nothing is saved except screenshots (Ctrl+S), which go to `Documents/AVAGunner_Screenshots` under
  the user's home folder.
- **The icon** is drawn in `Assets/AppIcon.svg` (and `AppIcon-small.svg`, simpler shapes for 16 to 24 px).
  `Assets/make-icons.sh` renders them into `AppIcon.ico` (the .exe's `ApplicationIcon`, and the window's `Icon`),
  `AppIcon.png` and `AppIcon.icns`; commit what it writes. A new window needs `Icon="/Assets/AppIcon.ico"`. On macOS
  the build (`build.yml`, on a `macos-15` runner; the rest on Linux) puts the program in `AVAGunner.app` with
  `AppIcon.icns` and `packaging/macos/Info.plist`, then `codesign --force --sign -` seals the whole bundle ad hoc and
  `codesign --verify --deep --strict` checks it; the arm64 build must start there (`--version`). There's no developer
  ID or notarization, so users click **Open Anyway** in System Settings › Privacy & Security, with
  `xattr -dr com.apple.quarantine AVAGunner.app` as the fallback (README, `packaging/release-install.md`). On Linux,
  `install-desktop` (`Desktop/DesktopEntry.cs`, run by `Program` before any window) writes
  `~/.local/share/applications/avagunner.desktop` and the PNG; its `StartupWMClass` is the window's X11 class, the
  assembly name `AVAGunner`. The icon is original art: never the original game's logo, lettering or characters.
- **One self-extracting file.** Publish with both `IncludeNativeLibrariesForSelfExtract` and
  `IncludeAllContentForSelfExtract`. CI checks with `tools/check_single_file.py` that each download is one file
  with Skia inside.
- **The version** is `<Version>` in `AVAGunner.csproj`; `--version` (or `-v`) prints `AVAGunner <version>` and CI checks it, and
  the macOS build writes it into `Info.plist`.

## Making a change

- Build and play the change by hand: the tests don't cover the game.
- Update `README.md` (features, controls) to match.

## CI and releases

`.github/workflows/build.yml` builds and tests every push and pull request. It then publishes self-contained
single-file builds for win-x64/x86/arm64, linux-x64/arm64/arm and osx-x64/arm64 (the macOS ones on a `macos-15`
runner, as a sealed `.app`), checks each is one file and that it starts (`--version`), and keeps them as workflow
artifacts for a day. A tagged release's notes start with `packaging/release-install.md`.
Pushes to `main` replace the assets of the `latest` pre-release, and a `v*` tag makes a proper release.
