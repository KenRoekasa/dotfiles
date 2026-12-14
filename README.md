# Dotfiles

## Packages

| Package | Description |
|---------|-------------|
| `nvim`  | Neovim config (NvChad, LSP, DAP, Copilot, etc.) |
| `tmux`  | Tmux config with TPM and Dracula theme |
| `bin`   | `~/.local/bin` helpers: tmux→X clipboard bridge, Claude session restore for tmux-resurrect |
| `wezterm` | WezTerm terminal config |
| `bash`  | Bash config |
| `vim`   | Vim config |

## Dependencies

Install these before running the install script (the script handles this automatically):

```bash
sudo dnf install -y epel-release
sudo dnf remove -y nodejs npm   # remove old Node 10 if present
sudo dnf install -y stow git curl ripgrep neovim tmux nodejs npm
sudo npm install -g tree-sitter-cli
```

## Installation

### 1. Run the install script

From `~/dotfiles`:

```bash
cd ~/dotfiles && ./install.sh
```

This will stow all packages and bootstrap lazy.nvim and TPM automatically.

Alternatively, stow manually:

```bash
cd ~/dotfiles && stow tmux nvim wezterm bash bin
```

This creates the following symlinks:

- `~/.tmux.conf` → `dotfiles/tmux/.tmux.conf`
- `~/.config/nvim/` → `dotfiles/nvim/.config/nvim/`
- `~/.stylua.toml` → `dotfiles/nvim/.stylua.toml`
- `~/.config/wezterm/` → `dotfiles/wezterm/.config/wezterm/`

### 2. WezTerm

Install via RPM (Rocky Linux 8):

```bash
curl -LO "https://github.com/wezterm/wezterm/releases/download/20240203-110809-5046fc22/wezterm-20240203_110809_5046fc22-1.centos8.x86_64.rpm"
sudo dnf install ./wezterm-20240203_110809_5046fc22-1.centos8.x86_64.rpm
```

Or build from source:

```bash
# Dependencies
sudo dnf install epel-release && sudo dnf update -y
sudo dnf groupinstall "Development Tools"
sudo dnf install cmake freetype-devel fontconfig-devel libxcb-devel \
  libX11-devel libXcursor-devel libXrandr-devel libXi-devel \
  mesa-libGL-devel mesa-libEGL-devel harfbuzz-devel openssl-devel \
  dbus-devel xcb-util-devel xcb-util-wm-devel xcb-util-keysyms-devel \
  xcb-util-image-devel git curl

# Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

# Build
git clone --recursive https://github.com/wez/wezterm.git
cd wezterm && cargo build --release
sudo cp target/release/wezterm target/release/wezterm-gui target/release/wezterm-mux-server /usr/local/bin/
```

**WezTerm keybinds** (leader: `Ctrl+a`):

| Key | Action |
|-----|--------|
| `Ctrl+a %` | Split pane vertically |
| `Ctrl+a "` | Split pane horizontally |
| `Ctrl+a c` | New tab |
| `Ctrl+a n/p` | Next/prev tab |
| `Ctrl+a 1-9` | Go to tab |
| `Ctrl+a h/j/k/l` | Navigate panes |
| `Ctrl+a Ctrl+←↑↓→` | Resize panes |
| `Ctrl+a z` | Zoom/unzoom pane |
| `Ctrl+a Space` | Rotate panes |
| `Ctrl+a [` | Copy mode |
| `Ctrl+a ,` | Rename tab |

### 3. Tmux

Install TPM (Tmux Plugin Manager):

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

Source the config and install plugins:

```bash
tmux source-file ~/.tmux.conf
~/.tmux/plugins/tpm/bin/install_plugins
```

Or from inside tmux, press `prefix + I` to install plugins.

### 4. Neovim

Plugins are handled automatically by lazy.nvim on first launch.

Run `:Copilot auth` on first launch to authenticate GitHub Copilot.

**Key nvim bindings:**

| Key | Action |
|-----|--------|
| `Ctrl+b` | Go to definition (CLion-style) |
| `Alt+Enter` | Code action / quick fix |
| `F4` | Go to source file (in diffview) |
| `F10` | Switch header/source |
| `Shift+F10` | Run nearest test |
| `Ctrl+Shift+F10` | Run file tests |
| `<leader>ac` | Toggle Claude Code |
| `<leader>gg` | Neogit status |
| `<leader>gh` | File history (diffview) |

### 5. Vim

Install [vim-plug](https://github.com/junegunn/vim-plug):

```bash
curl -fLo ~/.vim/autoload/plug.vim --create-dirs \
  https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim
```

Then open vim and run `:PlugInstall` to install plugins.
