# 🚀 Oh My ZSH + Spaceship Prompt Setup

Guia de instalação e configuração do **Oh My ZSH**, seus plugins e o tema **Spaceship** para personalizar o terminal.

---

## 📦 Instalação do ZSH e Oh My ZSH

```bash
sudo apt install zsh
```

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
# ou
sh -c "$(wget https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh -O -)"
```

---

## 🔌 Plugins do Oh My ZSH

### 1. ZSH Syntax Highlighting
```bash
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

### 2. ZSH Auto Suggestions
```bash
git clone https://github.com/zsh-users/zsh-autosuggestions $ZSH_CUSTOM/plugins/zsh-autosuggestions
```

### 3. Configuração do `~/.zshrc`
Edite o arquivo:
```bash
sudo nano ~/.zshrc
```

Adicione os plugins e tema:
```zsh
plugins=(git zsh-syntax-highlighting zsh-autosuggestions)
ZSH_THEME="spaceship"
```

---

## ✨ Tema Spaceship

### Instale a fonte FiraCode
```bash
sudo apt install fonts-firacode
```

### Instale o tema
```bash
git clone https://github.com/spaceship-prompt/spaceship-prompt.git "$ZSH_CUSTOM/themes/spaceship-prompt" --depth=1

ln -s "$ZSH_CUSTOM/themes/spaceship-prompt/spaceship.zsh-theme" "$ZSH_CUSTOM/themes/spaceship.zsh-theme"
```

---

## ⚙️ Configuração do Spaceship

Crie o arquivo de configuração:
```bash
touch ~/.spaceshiprc.zsh
# ou
mkdir -p ~/.config
touch ~/.config/spaceship.zsh
```

Exemplo de configuração:
```zsh
# Mostrar horário
SPACESHIP_TIME_SHOW=true

# Mostrar usuário sempre
SPACESHIP_USER_SHOW=always

# Não truncar caminho em repositórios
SPACESHIP_DIR_TRUNC_REPO=false

# Adicionar seção Ember
spaceship add ember

# Adicionar seção vi-mode antes do caractere
spaceship add --before char vi_mode
```

---

## 🎨 Variáveis de Personalização

### Python
```zsh
SPACESHIP_PYTHON_SHOW=true
SPACESHIP_PYTHON_ASYNC=true
SPACESHIP_PYTHON_SYMBOL="🐍·"
SPACESHIP_PYTHON_COLOR=yellow
```

### User
```zsh
SPACESHIP_USER_SHOW=always
SPACESHIP_USER_COLOR=yellow
SPACESHIP_USER_COLOR_ROOT=red
```

### Virtual Env
```zsh
SPACESHIP_VENV_SHOW=true
SPACESHIP_VENV_COLOR=blue
SPACESHIP_VENV_SYMBOL="·"
```

### Sudo
```zsh
SPACESHIP_SUDO_SHOW=true
SPACESHIP_SUDO_PREFIX="-"
SPACESHIP_SUDO_SYMBOL="↯"
SPACESHIP_SUDO_COLOR=yellow
```

---

## 📂 Exportando configuração
```zsh
export SPACESHIP_CONFIG="$HOME/.dotfiles/path/to/spaceship.zsh"
```

---

✨ Agora seu terminal estará configurado com o **Oh My ZSH + Spaceship Prompt** para uma experiência muito mais produtiva e estilosa!
