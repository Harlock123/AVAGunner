# AVAGunner

A modern reimplementation of the classic TailGunner arcade game built with .NET 9 and Avalonia UI.

## Description

AVAGunner is a rear-view perspective space shooter featuring wireframe vector graphics with neon glow effects. Defend your ship from waves of approaching enemy fighters as they fly toward you from the distance.

## Screenshots

![Title Screen](Images/AVAGunner_20260203_001939.png)

![Gameplay - Wave Start](Images/AVAGunner_20260203_001959.png)

![Gameplay - Enemy Approach](Images/AVAGunner_20260203_002427.png)

![Gameplay - Explosion](Images/AVAGunner_20260203_002432.png)

![Gameplay - Multiple Enemies](Images/AVAGunner_20260203_002444.png)

![Gameplay - Combat](Images/AVAGunner_20260203_002446.png)

![Warp Transition](Images/AVAGunner_20260203_002449.png)

![Warp Effect](Images/AVAGunner_20260203_002451.png)

## Features

- Classic arcade-style gameplay
- 3D wireframe vector graphics with neon glow effects (cyan, magenta, yellow, green)
- 3D perspective rendering with enemies approaching from the distance
- Animated starfield background
- Multiple enemy types: Fighters, Bombers, Interceptors, Scouts, and Destroyers
- Curved enemy trajectories with 3D rotation and realistic flight patterns
- Defensive shield system (3 charges per wave) that bounces nearby enemies back with tumbling animation
- Explosion effects when enemies are destroyed
- Wave-based progression with increasing difficulty
- Capitol Ship mini-boss encounters between waves
- Cross-platform support (Windows, macOS, Linux)
- Mouse and keyboard input support
- Synthesized retro sound effects

## Capitol Ship Encounters

After every 3rd wave (following wave 3), a Capitol Ship mini-boss traverses the screen as an inter-wave challenge. The ship is a large dreadnought with sponson wings, a sensor mast, and a bridge superstructure rendered as a detailed 3D wireframe.

- **3 Turrets**: Each ship spawns with 3 randomly selected turrets from 5 possible hull positions, each with a distinct neon color (Cyan, Yellow, Green, Orange, Red)
- **Turret Missiles**: Turrets fire homing missiles at the player. The fire rate starts slow (1/4 normal speed) and increases with each subsequent encounter
- **Scoring**: Destroying a turret awards 500 points
- **Extra Life**: Destroying all 3 turrets awards the player a bonus life
- **Shield Defense**: The shield deflects incoming capitol missiles on contact
- **HUD**: A turret status display appears at the top center showing remaining turrets with colored indicators
- **No Regular Enemies**: Regular enemy spawning is paused during the encounter
- **Encounter Schedule**: Appears after waves 3, 6, 9, 12, and so on

## Controls

### Keyboard
- **Arrow Keys** or **WASD**: Move targeting reticle
- **Space**: Fire
- **Enter**: Start game / Resume from pause
- **V**: Activate shield
- **ESC**: Pause game (press twice while paused to exit)
- **Ctrl+S** or **Cmd+S**: Save screenshot to Documents folder

### Mouse
- **Move**: Aim targeting reticle
- **Left Click**: Fire
- **Right Click**: Activate shield

## Download and run

Ready-to-run builds for Windows, macOS and Linux, on both Intel/AMD and ARM, are on the
[Releases page](https://github.com/Harlock123/AVAGunner/releases). **Latest build** is rebuilt on
every push to `main`. Each download is one self-contained executable: no .NET install is
needed.

```bash
tar -xzf AVAGunner-linux-arm64.tar.gz      # or linux-x64, linux-arm
./AVAGunner
```

- **Windows**: unzip `AVAGunner-win-x64.zip` (or `-win-arm64`, `-win-x86`) and run `AVAGunner.exe`.
- **macOS**: untar `AVAGunner-osx-arm64.tar.gz` (Apple silicon) or `-osx-x64` (Intel) and open `AVAGunner.app`. It isn't
  signed with an Apple developer ID, so the first time macOS won't open it: choose **Done**, then open
  **System Settings › Privacy & Security**, scroll down to the note about AVAGunner and click **Open Anyway**. If macOS
  says instead that the app "is damaged and can't be opened", clear the download mark once in Terminal, in the
  folder the app is in, then open it:
  ```bash
  xattr -dr com.apple.quarantine AVAGunner.app
  ```
- **Linux**: untar and run `./AVAGunner`. To put it in the app launcher with its icon, run `./AVAGunner install-desktop` once
  (`uninstall-desktop` takes it out; after moving the game, install again).

`AVAGunner --version` prints the version and exits.

### Linux: sound and gamepads

- **Sound** needs `aplay`, from the `alsa-utils` package. Without it the game runs but is
  silent. Minimal installs (Arch, Omarchy, some Raspberry Pi images) don't include it:

  ```bash
  sudo apt install alsa-utils             # Debian / Ubuntu / Raspberry Pi OS
  sudo pacman -S --needed alsa-utils      # Arch / Omarchy
  ```

## Requirements

- .NET 9.0 SDK or later

## Building

```bash
dotnet build
```

## Running

```bash
dotnet run
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

Lonnie Watson
