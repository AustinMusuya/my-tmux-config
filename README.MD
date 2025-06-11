# 🧰 Tmux Config – Tokyo Night Theme + OS Icon

This repo contains a sleek, icon-enhanced `tmux` configuration with the **Tokyo Night** theme, terminal and OS glyphs, and plugin support using TPM. It’s perfect for developers who want a clean, modern terminal environment with sensible defaults.

---

## ✨ Features

- 🌙 **Tokyo Night** theme integration
- 🐧 OS icon in the status bar (Linux by default, easily customizable)
-  Terminal + pane/window icons
- ⏰ Clean time/date display
- 🔌 Plugin system via TPM
- 🧠 Nerd Font icon support

---

## 🧱 Setup Instructions

### 1. 🔧 Install Tmux

#### On Debian/Ubuntu:

```bash
sudo apt update && sudo apt install tmux
```

#### On macOS (with Homebrew):

```bash
brew install tmux
```

---

### 2. 📦 Install TPM (Tmux Plugin Manager)

Clone TPM into your local tmux plugins directory:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

---

### 3. 🎨 Install a Nerd Font

You'll need a Nerd Font to properly display the icons.

- Download one from [https://www.nerdfonts.com/font-downloads](https://www.nerdfonts.com/font-downloads)
- Recommended: **JetBrainsMono Nerd Font**, **FiraCode Nerd Font**, or **Hack Nerd Font**
- Set your terminal font to the Nerd Font you installed

> Tip: You can test icon rendering with:
>
> ```bash
> echo "  "
> ```

---

### 4. 📋 Use the Provided `.tmux.conf`

Copy the contents of this repo’s `.tmux.conf` file to your home directory:

```bash
cp .tmux.conf ~/.tmux.conf
```

---

### 5. 🔄 Reload Tmux Config

Open a tmux session and run:

```bash
tmux source-file ~/.tmux.conf
```

---

### 6. 📥 Install Plugins via TPM

Inside a tmux session, press:

```
Prefix (Ctrl + B), then I (capital i)
```

This will install the plugins listed in `.tmux.conf`.
