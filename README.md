# Bastet Studio Homebrew Tap

Official Homebrew tap for [Bastet Studio](https://bastet.studio), the screen recorder and video editor.

```bash
brew install --cask bastetstudio/tap/bastet-studio
```

Installing by the full name taps `bastetstudio/tap` and trusts the cask. Homebrew 7 refuses to load casks from a tap you have not trusted, so after `brew tap bastetstudio/tap` alone, run `brew trust bastetstudio/tap` before `brew install --cask bastet-studio`.

In a `Brewfile`:

```ruby
cask "bastetstudio/tap/bastet-studio"
```

## What it installs

| Cask | Platforms | Installs |
| --- | --- | --- |
| `bastet-studio` | macOS 14+ (Apple silicon), Linux x86_64 | `ScreenForge.app` on macOS, `screenforge` on Linux, and the command line tool (also the MCP server agents use) as `bs` from 0.1.76, and as `screenforge-cli` |

The cask installs the signed and notarized builds published at [dl.screenforge.studio](https://dl.screenforge.studio), the same files attached to each [GitHub release](https://github.com/bastetstudio/bastet-studio/releases).

On Linux, Bastet Studio needs glibc 2.39 or newer (Ubuntu 24.04, Debian 13, Fedora 40) and the desktop's GTK 3, ALSA, PipeWire and X11 libraries. If any are missing, the install stops and prints the `apt` or `dnf` command that adds them.

## Moving from `screenforge`

ScreenForge is now Bastet Studio, and this cask was called `screenforge`. `cask_renames.json` points the old name here, so `brew update && brew upgrade` carries an existing install over, and `brew install bastetstudio/tap/screenforge` still works. To move by hand:

```bash
brew uninstall --cask screenforge
brew install --cask bastetstudio/tap/bastet-studio
```

Your recordings and settings stay where they are.

## How updates land

- The [release workflow](https://github.com/bastetstudio/bastet-studio/blob/main/.github/workflows/release.yml) in `bastetstudio/bastet-studio` pushes the new version and its checksums here right after it publishes a build.
- `.github/workflows/autobump.yml` runs `brew bump` daily as a fallback. It reads the latest GitHub release through the cask's `livecheck` block and opens a pull request when the cask is behind.
- `.github/workflows/tests.yml` runs `brew test-bot` on every push and pull request: `brew style`, `brew audit`, and a real install and uninstall on macOS and on Ubuntu 24.04.

## Documentation

`brew help`, `man brew` or [Homebrew's documentation](https://docs.brew.sh).
