# 🎉 YAXO — Yet Another XDG Opener

A modern, deterministic, fully configurable replacement for `xdg-open`.

---

## ✨ Features

- 🔧 **Config-based rules**
- 🖥 **Full .desktop file support**
  - Exec parsing
  - `%f`, `%u`, `%F`, `%U`
  - `Terminal=true`
  - MIMEType matching (including wildcards)
  - URL handlers (`x-scheme-handler`)
  - WebBrowser fallback
- 🧠 **Smart app selection**
  - Chooses MOST SPECIFIC app (fewest MIME types)
- 💻 **Terminal support**
- 🚀 **Launcher fallback**
- 🔚 **System fallback** (`xdg-open`, `gio`)
- 🧼 **Safe eval-free token substitution**
- 🧩 **Works on all WMs/DEs**

---

# 📦 Installation

### Install to `~/.local/bin` (recommended)

```bash
git clone https://github.com/yogeshdofficial/yaxo.git
cd yaxo
mkdir -p ~/.local/bin
cp yaxo ~/.local/bin/
chmod +x ~/.local/bin/yaxo
```

Add to PATH:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

---

# 🛠 Configuration

YAXO reads:

```
~/.config/yaxo.rc
```

A rule looks like:

```
key:value = command
```

Or:

```
key = command
```

---

## 🔑 Supported keys

| Key              | Meaning                                 |
| ---------------- | --------------------------------------- |
| `mime:<full>`    | Exact MIME                              |
| `major:<major>`  | MIME major group                        |
| `minor:<minor>`  | MIME minor group                        |
| `ext:<ext>`      | Extension                               |
| `type:<type>`    | file / directory / executable / symlink |
| `url:<pattern>`  | Wildcard URL rule                       |
| `default=<cmd>`  | Default fallback                        |
| `launcher=<cmd>` | Menu launcher (`rofi`/`fuzzel`)         |
| `terminal=<cmd>` | Terminal for Terminal=true              |

---

## 🧩 Token Substitution

| Token      | Meaning                     |
| ---------- | --------------------------- |
| `{target}` | Safely substituted path/URL |
| `%s`       | Alias for `{target}`        |

---

# 📄 Example `~/.config/yaxo.rc`

### MIME rules

```ini
mime:text/javascript = code {target}
major:text           = nvim {target}
minor:javascript     = code {target}
```

### Extension rules

```ini
ext:js  = code {target}
ext:pdf = zathura {target}
ext:png = imv {target}
```

### File type rules

```ini
type:directory  = thunar {target}
type:executable = alacritty -e {target}
```

### URL rules

```ini
url:*github.com*   = firefox {target}
url:https://youtu* = mpv {target}
```

### Terminal backend

```ini
terminal = alacritty -e
```

### Default fallback

```ini
default = nvim {target}
```

### Launcher fallback

```ini
launcher = rofi -show drun
```

---

# ▶️ Usage

### Open a file

```bash
yaxo file.pdf
```

### Open a directory

```bash
yaxo ~/Downloads
```

### Open a URL

```bash
yaxo https://google.com
```

---

# 🔍 How YAXO makes decisions

YAXO follows this strict chain:

```
1. Config rules
2. Desktop MIME handlers
3. Desktop URL handlers
4. default=
5. launcher=
6. xdg-open (URLs only)
7. gio open (URLs only)
```

If nothing matches:

```
[ERROR] No handler found for '<target>'
```

---

# 🧩 Desktop File Compatibility

Supports:

- Exec parsing
- `%f, %u, %F, %U`
- Terminal=true
- MIME wildcards:
  ```
  text/*
  image/*
  ```
- URL scheme handlers:
  ```
  x-scheme-handler/http
  ```
- WebBrowser fallback

YAXO chooses the **most specific** app  
→ the one with the FEWEST MIME types.

---

# 🖥 Terminal Handling

If a `.desktop` has:

```
Terminal=true
```

YAXO wraps with:

1. `terminal=` (from config)
2. `$TERMINAL`
3. `xterm -e`

---

# 🪜 Fallback Logic

If desktop selection fails:

1. Use `default=`
2. Then `launcher=`
3. Then `xdg-open` (URLs only)
4. Then `gio open` (URLs only)

---

# ❤️ Contributing

PRs welcome!

Ideas:

- Desktop file caching
- OnlyShowIn support
- TOML-based config backend

---

# 📜 License

MIT License.
