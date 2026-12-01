# Oh My Posh profile

`FlexFlap.omp.json` is my [Oh My Posh](https://ohmyposh.dev/docs) prompt for PowerShell (and WSL).

## What the prompt shows

**Line 1, left:** current path (up to 3 levels), git status, language versions when relevant (Node, .NET, Go, Python + venv, Azure Functions), AWS profile, admin warning, duration of the last command and its exit status (✓, or ✗ with the exit code).

**Line 1, right:** shell, `user@host` (only over SSH), battery and time.

**Line 2:** a `❯` that turns red when the last command failed. Previous prompts collapse to just `❯` to keep the scrollback clean.

The GitHub / Azure DevOps icon in front of the branch name is a link: <kbd>Ctrl</kbd>+click it to open the repository.

## Setup (Windows / PowerShell)

1. Install Oh My Posh:

   ```powershell
   winget install JanDeDobbeleer.OhMyPosh
   ```

2. Install a Nerd Font (v3 is required; older v2 fonts show boxes instead of some icons):

   ```powershell
   oh-my-posh font install meslo
   ```

3. Set the font in Windows Terminal: open the settings JSON (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>,</kbd>) and add the font under `profiles.defaults`:

   ```json
   {
     "profiles": {
       "defaults": {
         "font": {
           "face": "MesloLGM Nerd Font"
         }
       }
     }
   }
   ```

4. Load the profile in every new PowerShell session by adding this line to your PowerShell profile (`notepad $PROFILE`):

   ```powershell
   oh-my-posh init pwsh --config "C:\dev\Kelderro\FlexFlap\oh-my-posh\FlexFlap.omp.json" | Invoke-Expression
   ```

   Running `oh-my-posh init` on its own only prints a script; it does not change or save anything.

5. Reload the profile (or open a new tab):

   ```powershell
   . $PROFILE
   ```

`posh-git` is not needed: the git information comes from Oh My Posh itself.

## Setup (WSL / bash)

```bash
curl -s https://ohmyposh.dev/install.sh | bash -s
echo 'eval "$(oh-my-posh init bash --config /mnt/c/dev/Kelderro/Flexflap/oh-my-posh/Flexflap.omp.json)"' >> ~/.bashrc
exec bash
```

The font is set in Windows Terminal, so step 3 above also covers WSL tabs.

## Sources

- [Installation on Windows](https://ohmyposh.dev/docs/installation/windows)
- [Installation on Linux](https://ohmyposh.dev/docs/installation/linux)
- [Fonts](https://ohmyposh.dev/docs/installation/fonts)
- [Configuration](https://ohmyposh.dev/docs/configuration/general)
