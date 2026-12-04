# macOS Setup with Ansible

An Ansible playbook for setting up an Apple Silicon Mac from scratch. I also use it to record new software as I install it, so the playbook stays a list of what's on my Mac.

## Before you start

- **Sign in to the App Store app.** `mas` can only install apps when you're signed in, and only apps your Apple ID has already downloaded or bought.
- **Expect it to take a while.** Xcode alone is several gigabytes.

## Getting started

Clone this repository, then run `bin/bootstrap`. It does the first-time setup:

1. Installs Rosetta, which Intel-only apps such as Battle.net still need
2. Installs Homebrew, which also installs the Xcode Command Line Tools
3. Installs Ansible with Homebrew
4. Installs the required Ansible collections (`requirements.yml`)
5. Runs the playbook, `ansible_osx.yml`, through `bin/apply`

After that, run `bin/apply` to apply the playbook again. Both scripts work from any folder. The playbook asks for your macOS password once and uses it for every step that needs `sudo`, including apps whose installer is a `.pkg`.

Any arguments to `bin/apply` are passed on to `ansible-playbook`. For example, to pick up where a run stopped:

```sh
bin/apply --start-at-task "Install VS Code extensions"
```

If an app or App Store install fails, the run carries on and lists what failed at the end.

## What's installed

`ansible_osx.yml` has the full lists in its `vars` section. In short:

- **Homebrew**, with `/opt/homebrew/bin` added to the system path
- **Apps (Homebrew casks):** browsers (Brave, Chrome, Edge, Zen), Docker Desktop, Lens, Postman, Bruno, Sequel Ace, Cyberduck, ngrok, Azure CLI, Visual Studio Code, Ghostty, Warp, Rex, Claude, Ollama, Raycast, Notion, Obsidian, Microsoft Office and Teams, Zoom, Discord, Signal, Figma, GIMP, OBS, HandBrake, VLC, Spotify, Logi Options+, and more
- **Command line tools (Homebrew formulae):** Helm, kubectx, cloudflared, Trivy, nmap, Go, OpenJDK 17, mise, pnpm, Yarn, Neovim, tmux, fzf, ripgrep, direnv, ImageMagick, ffmpeg, VPN tools (OpenVPN, openconnect, WireGuard), dnsmasq, and more
- **Mac App Store apps, via `mas`:** Xcode (with its license accepted), Magnet, Toggl Track, Windows App (formerly Microsoft Remote Desktop), WireGuard
- **Zsh** from Homebrew as the default shell, with Oh My Zsh and a `.zshrc` from `templates/.zshrc.j2`
- **Visual Studio Code** settings from `templates/vscode-settings.json.j2`, plus a set of extensions
- **Node.js 24 and Ruby 3.4** via mise, set as the global defaults, plus `pa11y`, `pa11y-ci` (npm) and CocoaPods (gem) installed globally through mise

## Optional: dnsmasq for local domains

`roles/dnsmasq` configures dnsmasq and adds a resolver in `/etc/resolver/` so local development domains resolve to your machine. The main playbook doesn't run this role. To use it, add it to `ansible_osx.yml` and then start dnsmasq with `sudo brew services start dnsmasq`.

## Customising

Change what gets installed by editing the lists in the `vars` section of `ansible_osx.yml`. Shell and editor configuration lives in `templates/`.

- `.zshrc` is overwritten on every run. It loads `~/.zshrc.personal.before` (before Oh My Zsh) and `~/.zshrc.personal.after` (last, so it can override anything) if they exist, so put your own settings there. Keep machine- or customer-specific things, like aliases for customer servers, in those files: this repository is public.
- Keep shell startup fast: install runtimes with mise rather than nvm, pyenv or RVM, which each add around half a second to every new terminal tab.
- The VS Code settings are only written when `settings.json` doesn't exist yet, so changes you make in VS Code are kept. To bring the template up to date, copy your `settings.json` over `templates/vscode-settings.json.j2`.
