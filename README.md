# 🧰 Terminal Configs

This is my personal terminal setup, powered by:

- [Oh My Zsh](https://ohmyz.sh/)
- [Powerlevel10k](https://github.com/romkatv/powerlevel10k)
- [iTerm2](https://iterm2.com/)
- [Fastfetch](https://github.com/fastfetch-cli/fastfetch)

All config files are organized and backed up here for portability and ease of use across machines.

> *There will be more updates to be commited, stay tuned!*

---

## ✨ Theme Screenshot

<img width="845" height="545" alt="Screenshot 2025-09-10 at 11 05 41 AM" src="https://github.com/user-attachments/assets/2a013742-550a-4138-91e6-440e35f3c875" />

---

## 📁 Project Structure

```text
terminal-configs/
├── .zshrc                # Zsh shell config
├── .p10k.zsh             # Powerlevel10k prompt config
├── fastfetch/            # Fastfetch system info configs
│   └── config.jsonc
├── iterm2-profile/       # iTerm2 profile(s) or color schemes
│   └── sky-blue.json
├── oh-my-zsh-custom/     # Custom oh-my-zsh plugins & themes
│   ├── plugins/
│   └── themes/
├── README.md             # Documentation for your setup
└── .gitignore            # Git ignore rules
```

---

## 🔧 Setup Instructions

### 1. Clone the Repository

<pre>git clone https://github.com/YOUR_USERNAME/terminal-configs.git <br>cd terminal-configs</pre>

### 2. Symlink the Config Files

<pre>ln -sf $(pwd)/.zshrc ~/.zshrc <br>ln -sf $(pwd)/.p10k.zsh ~/.p10k.zsh <br>ln -sf $(pwd)/fastfetch ~/.config/fastfetch</pre>

> *Replace $(pwd) with the full path if you're not already inside the folder.*

### 3. Configure iTerm2 (Optional)

#### 1. Open iTerm2 > Settings > Profiles > Other Actions > Import JSON Profiles...
#### 2. Import the JSON profile in the commit (sky-blue.json)
#### 3. Restart iTerm2

---

## 🙋‍♂️ Why I Made This

I switch between machines often and wanted a clean, version-controlled way to sync my terminal setup — including themes, plugins, and profiles.

This repo helps me:

- Keep things consistent across macOS installs
- Quickly bootstrap a new development environment
- Share a terminal setup I actually enjoy using

---

## ☕ Support & Contributions

This is a personal setup, but feel free to fork, clone, or adapt it to your own needs.

If you spot something useful or want to suggest improvements, I'm always open to ideas.

---

## 🧠 Final Thoughts

Thanks for checking out my terminal setup!

If you're someone who spends a lot of time in the shell, making it beautiful and productive is totally worth it.
  
