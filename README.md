# 🐺 Husky Hacker Kali Rice

```
    __  ____  _______ __ ____  __
   / / / / / / / ___// //_/\ \ \/ /
  / /_/ / / / /\__ \/ ,<    \  /
 / __  / /_/ /___/ / /| |   / /
/_/ /_/\____//____/_/ |_|  /_/
    __  _____   ________ __ __________
   / / / /   | / ____/ //_// ____/ __ \
  / /_/ / /| |/ /   / ,<  / __/ / /_/ /
 / __  / ___ / /___/ /| |/ /___/ _, _/
/_/ /_/_/  |_\____/_/ |_/_____/_/ |_|

    Fueled by Monster. Driven by shells.
```

A dark, terminal-heavy desktop rice for Kali Linux (XFCE) themed around **The Husky Hacker** brand. Electric blue and red accents on a deep navy/black base, built for pentest workflows.

## Screenshots

<!-- Add your screenshots here -->
<img width="1917" height="1005" alt="image" src="https://github.com/user-attachments/assets/95ffe685-0749-4911-94a9-a7acc13da777" />


## What's Included

| Component | Description |
|-----------|-------------|
| **Wallpaper** | Husky Hacker command center — husky2shell themed |
| **ZSH Theme** | Custom prompt with VPN IP, target tracking, git branch |
| **Fastfetch** | HUSKY/HACKER ASCII banner (blue/red) on terminal launch |
| **Terminal Colors** | Dark navy background, electric blue cursor, 90% opacity |
| **Panel** | Translucent dark top bar with blue accents |
| **GTK Overrides** | Blue hover/active states, themed tooltips |
| **Font** | JetBrains Mono |
| **Icons** | Papirus Dark |

## Install

```bash
git clone https://github.com/TheHuskyHacker/Husky-Rice.git
cd husky-rice
chmod +x setup.sh
./setup.sh
```

Log out and back in (or reboot) for full effect.

> **Note:** Run as your normal user, not root. The script uses `sudo` where needed.

After logging back in, set the terminal color scheme manually:
**Right-click terminal → Preferences → Colors → Presets → HuskyHacker**

## Color Palette

| Color | Hex | Usage |
|-------|-----|-------|
| Background | `#0a0e14` | Terminal, panel base |
| Foreground | `#d8dee9` | Default text |
| Electric Blue | `#00a8ff` | Accents, cursor, highlights |
| Cyan | `#00e5ff` | Hover states, secondary accent |
| Red | `#ff003c` | Alerts, errors, root indicator |
| Green | `#00ff9f` | Success, VPN connected |
| White | `#ffffff` | Bold text, emphasis |

## Pentest Aliases

The theme installs these aliases into your `.zshrc`:

```bash
target <ip>       # Set target IP (displays in prompt)
cleartarget       # Clear target
myip              # Show tun0 VPN IP
quickscan <ip>    # Full nmap -sCV -p- scan, saves to /tmp
www               # Python HTTP server on port 80
smb-serve         # Impacket SMB share from current directory
rshell            # Print a bash reverse shell one-liner using your tun0 IP
```

## ZSH Prompt

```
[husky] kali@kali ~/htb/box git:(main) [VPN:10.10.14.5] [10.10.10.100]
$
```

- **[husky]** — brand tag
- **VPN IP** — auto-detected from tun0, hidden when disconnected
- **Target** — set with `target <ip>`, stays visible during the engagement
- **Git branch** — shown when inside a repo
- **Exit code** — non-zero codes appear in red on the right
- **Root indicator** — prompt changes from `$` (blue) to `#` (red)

## Fastfetch

On terminal launch, fastfetch displays the HUSKY HACKER ASCII banner with blue/red coloring via fastfetch's logo color system. No system info fields — just the banner. To re-enable system info, add modules back to `~/.config/fastfetch/config.jsonc`.

## File Structure

```
husky-rice/
├── setup.sh                        # Main installer
├── wallpaper.png                   # Desktop wallpaper
├── README.md                       # This file
├── fastfetch/
│   ├── config.jsonc                # Fastfetch config (banner only, no sysinfo)
│   └── husky.txt                   # HUSKY/HACKER ASCII art logo
├── xfce/
│   ├── gtk3-husky.css              # GTK3 panel/tooltip overrides
│   ├── terminal-colors.theme       # XFCE terminal color scheme
│   └── xfce4-panel.xml            # Panel layout config
└── zsh/
    └── husky-hacker.zsh-theme      # Oh-My-Zsh theme
```

## Requirements

- Kali Linux with XFCE (stock Kali VM works)
- Internet connection (installs packages + oh-my-zsh on first run)

## Customization

- **Wallpaper** — replace `wallpaper.png` with any image before running setup
- **Colors** — edit hex values in `terminal-colors.theme` and `gtk3-husky.css`
- **Prompt** — modify `husky-hacker.zsh-theme` to change layout or add segments
- **Fastfetch** — add modules back to `config.jsonc` to show system info alongside the banner
- **Aliases** — add your own to the `ALIASES` block in `setup.sh` before running, or directly to `~/.zshrc` after
- **Monster quote** — edit the last line of `fastfetch/husky.txt` to change the tagline

## Terminal Color Customization

### XFCE Terminal — Husky Blue Palette

```bash
mkdir -p ~/.config/xfce4/terminal

cat > ~/.config/xfce4/terminal/terminalrc << 'EOF'
[Configuration]
ColorForeground=#d8dee9
ColorBackground=#0a0e14
ColorCursor=#4fc3f7
ColorPalette=#1a1a2e;#ff5555;#50fa7b;#f1fa8c;#4fc3f7;#bd93f9;#8be9fd;#d8dee9;#44475a;#ff6e6e;#69ff94;#ffffa5;#82d8ff;#d6acff;#a4ffff;#ffffff
ColorUseTheme=FALSE
EOF
```

### ZSH Syntax Highlighting — Commands in Blue

```bash
sudo apt install -y zsh-syntax-highlighting
echo 'source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh' >> ~/.zshrc
echo 'ZSH_HIGHLIGHT_STYLES[command]="fg=blue,bold"' >> ~/.zshrc
echo 'ZSH_HIGHLIGHT_STYLES[alias]="fg=blue,bold"' >> ~/.zshrc
echo 'ZSH_HIGHLIGHT_STYLES[builtin]="fg=cyan,bold"' >> ~/.zshrc
echo 'ZSH_HIGHLIGHT_STYLES[function]="fg=blue"' >> ~/.zshrc
echo 'ZSH_HIGHLIGHT_STYLES[path]="fg=white,underline"' >> ~/.zshrc
source ~/.zshrc
```

### Colored Output Wrappers

Add to `~/.zshrc` to wrap specific tool output in Husky blue:

```bash
husky_wrap() {
    "$@" 2>&1 | while IFS= read -r line; do
        printf '\033[1;34m%s\033[0m\n' "$line"
    done
}

# Recon
alias rustscan='husky_wrap /usr/bin/rustscan'
alias autorecon='husky_wrap autorecon'
alias whatweb='husky_wrap whatweb'
alias wpscan='husky_wrap wpscan'
alias gobuster='husky_wrap gobuster'
alias feroxbuster='husky_wrap feroxbuster'
alias enum4linux-ng='husky_wrap enum4linux-ng'

# Exploitation
alias searchsploit='husky_wrap searchsploit'
alias sqlmap='husky_wrap sqlmap'
alias hydra='husky_wrap hydra'
alias crackmapexec='husky_wrap crackmapexec'
alias netexec='husky_wrap netexec'
alias kerbrute='husky_wrap kerbrute'

# AD Tools
alias bloodhound-cli-go='husky_wrap /opt/tools/bloodhound-cli-go/bloodhound-cli'
alias impacket-psexec='husky_wrap impacket-psexec'
alias impacket-wmiexec='husky_wrap impacket-wmiexec'
alias impacket-GetUserSPNs='husky_wrap impacket-GetUserSPNs'
alias impacket-GetNPUsers='husky_wrap impacket-GetNPUsers'
alias impacket-secretsdump='husky_wrap impacket-secretsdump'
alias impacket-ntlmrelayx='husky_wrap impacket-ntlmrelayx'
alias evil-winrm='husky_wrap evil-winrm'

# Privesc Enum
alias linpeas='husky_wrap linpeas'
alias winpeas='husky_wrap winpeas'

# Pivoting
alias chisel='husky_wrap chisel'
alias ligolo-proxy='husky_wrap ligolo-proxy'
alias sshuttle='husky_wrap sshuttle'

# Husky Custom Tools
alias husky-privesc='husky_wrap /opt/tools/husky-privesc/husky-privesc.sh'
alias husky-ad='husky_wrap /opt/tools/HuskyAD/husky-ad.sh'
alias adchain='husky_wrap /opt/tools/ADchain/adchain.py'
alias rev-shell-gen='husky_wrap /opt/tools/rev-shell-generator/rev-shell-generator.sh'
```


## Author

**Aaron Gaddis** — [@TheHuskyHacker](https://github.com/TheHuskyHacker)

- [thehuskyhacker.com](https://thehuskyhacker.com)
- [husky-hacker-read.com](https://husky-hacker-read.com)
- [oscpguide.com](https://oscpguide.com)

## License

MIT
