# 🧰 Tmux Config – Tokyo Night Theme + OS Icon

A sleek, icon-enhanced `tmux` configuration featuring the **Tokyo Night** theme, terminal and OS glyphs, and plugin support through TPM (Tmux Plugin Manager).

This repository provides a customized tmux environment alongside a practical reference guide for everyday usage.

---

## ✨ Features

- 🌙 Tokyo Night theme integration
- 🐧 OS icon in the status bar (Linux by default, easily customizable)
-  Terminal and pane/window icons
- ⏰ Clean time and date display
- 🔌 Plugin management through TPM
- 🧠 Nerd Font icon support

---

# 🧱 1. Installation and Setup

## 1.1 Install Tmux

Choose the installation command for your operating system.

### Fedora

```bash
sudo dnf install tmux
```

### Debian / Ubuntu

```bash
sudo apt update && sudo apt install tmux
```

### Arch Linux

```bash
sudo pacman -S tmux
```

### macOS (Homebrew)

```bash
brew install tmux
```

Verify the installation:

```bash
tmux -V
```

## 1.2 Install TPM (Tmux Plugin Manager)

TPM allows you to install, update and manage tmux plugins.

Clone TPM into your local tmux plugins directory:

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

## 1.3 Install a Nerd Font

A Nerd Font is required to properly display the icons used in this configuration.

Download one from:

https://www.nerdfonts.com/font-downloads

Recommended fonts:

- JetBrainsMono Nerd Font
- FiraCode Nerd Font
- Hack Nerd Font

After installation, configure your terminal emulator to use the installed Nerd Font.

Test icon rendering:

```bash
echo "  "
```

## 1.4 Clone This Repository

Clone the repository using either HTTPS or SSH.

### Option A: HTTPS

```bash
git clone https://github.com/AustinMusuya/my-tmux-config.git
```

### Option B: SSH (Recommended)

```bash
git clone git@github.com:AustinMusuya/my-tmux-config.git
```

SSH cloning requires an SSH key configured with your Git hosting provider.

To verify GitHub SSH authentication:

```bash
ssh -T git@github.com
```

Navigate into the cloned repository:

```bash
cd my-tmux-config
```

## 1.5 Install the Configuration

Copy the repository's `.tmux.conf` file into your home directory:

```bash
cp .tmux.conf ~/.tmux.conf
```

Your configuration file should now be available at:

```bash
~/.tmux.conf
```

## 1.6 Reload Tmux Configuration

From an active tmux session, run:

```bash
tmux source-file ~/.tmux.conf
```

Alternatively, use the tmux command prompt:

1. Press `Ctrl + B`
2. Press `:`
3. Enter `source-file ~/.tmux.conf`
4. Press Enter

## 1.7 Install Plugins via TPM

Inside an active tmux session, press:

`Prefix (Ctrl + B)`, followed by `Shift + I` (capital I).

TPM will install the plugins declared in `.tmux.conf`.

Useful TPM shortcuts:

| Shortcut           | Action                    |
| ------------------ | ------------------------- |
| `Prefix + I`       | Install plugins           |
| `Prefix + U`       | Update plugins            |
| `Prefix + Alt + U` | Uninstall removed plugins |

---

# 🚀 2. Getting Started with Tmux

## 2.1 What Is Tmux?

Tmux is a terminal multiplexer.

It allows you to manage multiple terminal sessions, windows and panes within a single terminal environment.

For example, you can:

- Run a Django development server in one pane.
- Run tests in another pane.
- Monitor application logs in another window.
- Detach from a session and reconnect later without stopping your running processes.

## 2.2 Understanding Tmux Structure

Tmux has three important concepts:

**1. Sessions**

A session represents an independent working environment. You can create multiple sessions for different projects.

**2. Windows**

A window is similar to a tab inside a session. Each window can contain multiple panes.

**3. Panes**

Panes divide a window into multiple terminal sections.

The structure looks something like this:

```text
Tmux Server
│
├── Session: django-project
│   ├── Window 1: Development
│   │   ├── Pane 1: Django server
│   │   └── Pane 2: Terminal
│   │
│   └── Window 2: Database
│       └── Pane 1: PostgreSQL
│
└── Session: personal
    └── Window 1: General terminal
```

## 2.3 Start a Tmux Session

Start a new session:

```bash
tmux
```

Create a named session:

```bash
tmux new -s django-project
```

Naming sessions is useful when working on multiple projects.

## 2.4 Detach from a Session

To leave tmux without terminating your running processes:

`Ctrl + B`, followed by `D`.

This detaches your terminal from the session while keeping the session running in the background.

## 2.5 List and Reattach to Sessions

List available sessions:

```bash
tmux ls
```

Attach to a specific session:

```bash
tmux attach -t django-project
```

Attach to the most recently used session:

```bash
tmux attach
```

## 2.6 Rename and Terminate Sessions

Rename a session:

```bash
tmux rename-session -t old-name new-name
```

Alternatively, from inside the session:

`Prefix + $`

Terminate a specific session:

```bash
tmux kill-session -t django-project
```

Terminate all tmux sessions and stop the tmux server:

```bash
tmux kill-server
```

**Important:** Detaching is not the same as terminating. Detaching preserves your session; terminating destroys it.

---

# ⌨️ 3. Essential Tmux Keyboard Shortcuts

Tmux uses a prefix key to distinguish its commands from normal terminal input.

The default prefix is:

`Ctrl + B`

Unless your configuration changes it, press the prefix first, release it, and then press the next key.

For example:

`Ctrl + B`, followed by `C`.

## 3.1 Session Management

| Shortcut     | Action                           |
| ------------ | -------------------------------- |
| `Prefix + D` | Detach from current session      |
| `Prefix + S` | List and switch between sessions |
| `Prefix + $` | Rename current session           |
| `Prefix + (` | Switch to previous session       |
| `Prefix + )` | Switch to next session           |

## 3.2 Window Management

Windows work like tabs in your terminal.

| Shortcut       | Action                     |
| -------------- | -------------------------- |
| `Prefix + C`   | Create a new window        |
| `Prefix + N`   | Move to next window        |
| `Prefix + P`   | Move to previous window    |
| `Prefix + W`   | List and select windows    |
| `Prefix + ,`   | Rename current window      |
| `Prefix + &`   | Close current window       |
| `Prefix + 0-9` | Switch to window by number |

## 3.3 Pane Management

Panes allow you to split your terminal window into multiple sections.

| Shortcut              | Action                              |
| --------------------- | ----------------------------------- |
| `Prefix + %`          | Split vertically (side by side)     |
| `Prefix + "`          | Split horizontally (top and bottom) |
| `Prefix + Arrow Keys` | Navigate between panes              |
| `Prefix + X`          | Close current pane                  |
| `Prefix + Z`          | Zoom/unzoom current pane            |
| `Prefix + Q`          | Display pane numbers                |

Resize panes:

`Prefix + Ctrl + Arrow Keys`

## 3.4 Copy Mode and Scrolling

Tmux has its own copy mode, allowing you to scroll through terminal history.

| Shortcut              | Action                   |
| --------------------- | ------------------------ |
| `Prefix + [`          | Enter copy mode          |
| `Q`                   | Exit copy mode           |
| `Up / Down`           | Navigate through history |
| `Page Up / Page Down` | Scroll through history   |

Depending on your configuration, mouse scrolling may also be enabled.

---

# 🛠️ 4. Useful Tmux Commands

These commands can be executed directly from your normal terminal.

| Command                          | Description                           |
| -------------------------------- | ------------------------------------- |
| `tmux`                           | Start a new session                   |
| `tmux new -s name`               | Create a named session                |
| `tmux ls`                        | List active sessions                  |
| `tmux attach -t name`            | Attach to a session                   |
| `tmux detach`                    | Detach from a session                 |
| `tmux rename-session -t old new` | Rename a session                      |
| `tmux kill-session -t name`      | Terminate a session                   |
| `tmux kill-server`               | Stop all tmux sessions                |
| `tmux source-file ~/.tmux.conf`  | Reload configuration                  |
| `tmux show-options -g`           | Display global options                |
| `tmux list-keys`                 | Display keyboard bindings             |
| `tmux info`                      | Display terminal and tmux information |

---

# 🔄 5. Managing Your Configuration and Plugins

Your main tmux configuration file is:

```bash
~/.tmux.conf
```

### Edit Configuration

Using Nano:

```bash
nano ~/.tmux.conf
```

Or VS Code:

```bash
code ~/.tmux.conf
```

### Reload Configuration

```bash
tmux source-file ~/.tmux.conf
```

### Check Installed Plugins

```bash
ls ~/.tmux/plugins/
```

### Update Plugins

Inside tmux:

`Prefix + U`

### Check Available Key Bindings

```bash
tmux list-keys
```

This displays the keyboard shortcuts currently configured in tmux.

---

# 💻 6. Practical Developer Workflow

Here is an example of how to organize a development environment.

### Step 1: Create a Project Session

```bash
tmux new -s django-api
```

### Step 2: Create a Development Window

Press:

`Prefix + C`

### Step 3: Split the Window

Press:

`Prefix + %`

You now have two panes.

Example:

| Pane   | Responsibility                 |
| ------ | ------------------------------ |
| Pane 1 | Django development server      |
| Pane 2 | Tests, migrations and commands |

### Step 4: Create Another Window

Press:

`Prefix + C`

Use this window for PostgreSQL, Redis or database administration.

### Step 5: Detach When Finished

Press:

`Prefix + D`

### Step 6: Reconnect Later

```bash
tmux attach -t django-api
```

Your session, windows and panes will still be there.

---

# 📚 7. Additional Resources

- [Tmux Official Wiki](https://github.com/tmux/tmux/wiki)
- [Tmux Manual](https://man7.org/linux/man-pages/man1/tmux.1.html)
- [TPM - Tmux Plugin Manager](https://github.com/tmux-plugins/tpm)
- [Nerd Fonts](https://www.nerdfonts.com/)
- [Tokyo Night Tmux](https://github.com/janoamaral/tokyo-night-tmux)

For the complete list of available commands and options:

```bash
man tmux
```

To inspect your current keyboard bindings:

```bash
tmux list-keys
```

---

**Happy Tmuxing!** 🚀
