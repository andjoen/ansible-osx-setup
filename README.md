# macOS Setup with Ansible

An Ansible playbook for setting up an Apple Silicon Mac from scratch. I also use it to record new software as I install it, so the playbook stays a list of what's on my Mac.

## Getting started

`bin/bootstrap` does the first-time setup:

1. Installs the Xcode command line tools and accepts the Xcode license
2. Installs Rosetta
3. Installs pip and Ansible
4. Fetches the required Ansible collections and roles (`requirements.yml`)
5. Runs the main playbook, `ansible_osx.yml`

After that, run `bin/apply` to apply the playbook again without the setup steps. Both scripts ask for your password, because some tasks need `sudo`.

The playbook isn't very robust about environment variables and shell setup. On a fresh machine you may need to run it, open a new terminal and run it again, a few times, until everything succeeds.

## What's installed

`ansible_osx.yml` is the full list. In short:

- **Homebrew**, with `/opt/homebrew/bin` added to the system path
- **Apps (Homebrew casks):** browsers (Brave, Chrome, Edge, Zen), Docker Desktop, Lens, Postman, Bruno, Sequel Ace, Cyberduck, ngrok, Visual Studio Code, Ghostty, Warp, Claude, Ollama, Raycast, Alfred, Notion, Obsidian, Microsoft Office and Teams, Zoom, Discord, Signal, Figma, GIMP, OBS, HandBrake, VLC, Spotify, and more
- **Command line tools (Homebrew formulae):** Azure CLI, Helm, kubectx, cloudflared, Trivy, nmap, Go, OpenJDK 17, mise, pnpm, Yarn, Neovim, tmux, fzf, ripgrep, direnv, ImageMagick, ffmpeg, VPN tools (OpenVPN, openconnect, WireGuard), dnsmasq, and build dependencies (autoconf, automake, libtool, openssl, readline, zlib and so on)
- **Mac App Store apps, via `mas`:** Xcode, Magnet, Toggl Track, Microsoft Remote Desktop, WireGuard, Keynote, Numbers, Pages
- **Zsh** from Homebrew as the default shell, with Oh My Zsh and a `.zshrc` from `templates/.zshrc.j2`
- **Visual Studio Code** settings from `templates/vscode-settings.json.j2`, plus a set of extensions
- **Node.js 24** via mise, set as the global default, plus the npm packages `pa11y` and `pa11y-ci` installed globally through mise

## Optional: dnsmasq for local domains

`roles/dnsmasq` configures dnsmasq and adds a resolver in `/etc/resolver/` so local development domains resolve to your machine. The main playbook doesn't run this role. To use it, add it to `ansible_osx.yml` and then start dnsmasq with `sudo brew services start dnsmasq`.

## Customising

Change what gets installed by editing the lists in `ansible_osx.yml`. Shell and editor configuration lives in `templates/`.

`.zshrc` sources `~/.zshrc.personal.before` and `~/.zshrc.personal.after` if they exist. Put machine-specific settings there so the template can be overwritten safely.
