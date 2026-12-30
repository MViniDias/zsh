# Zsh

Minha configuração do Zsh:

editar zsh
```bash
nano ~/.zshrc

```
recarregar zsh
```bash
source ~/.zshrc

```
conteudo do zshrc do meu arch linux
```bash
# Prompt: usuário branco, host verde e diretório
PROMPT='[%F{white}%n%f@%F{green}%m%f %~] '

# Executa ls ao entrar em uma pasta
chpwd() {
  command ls --color=auto
}

# Zinit
ZINIT_HOME="${XDG_DATA_HOME:-$HOME/.local/share}/zinit/zinit.git"

if [[ ! -d "$ZINIT_HOME" ]]; then
  mkdir -p "${ZINIT_HOME:h}"
  git clone https://github.com/zdharma-continuum/zinit.git "$ZINIT_HOME"
fi

source "$ZINIT_HOME/zinit.zsh"

# Completions extras: carregue antes de compinit
zinit light zsh-users/zsh-completions

# Sistema de completamento do zsh
autoload -Uz compinit
compinit

# Busca difusa nas opções do Tab: depois de compinit
zinit light Aloxaf/fzf-tab

# Outros plugins
zinit light zsh-users/zsh-autosuggestions

# Snippets do Oh My Zsh
zinit snippet OMZL::git.zsh
zinit snippet OMZP::git
zinit snippet OMZP::sudo
zinit snippet OMZP::archlinux
zinit snippet OMZP::command-not-found

zinit cdreplay -q

# Estilo do completamento
zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}'
zstyle ':completion:*' menu no
zstyle ':completion:*:descriptions' format '[%d]'
zstyle ':completion:*' list-colors "${(s.:.)LS_COLORS}"

# Prévia dos diretórios no fzf-tab
zstyle ':fzf-tab:complete:cd:*' fzf-preview 'ls --color=auto $realpath'
zstyle ':fzf-tab:complete:__zoxide_z:*' fzf-preview 'ls --color=auto $realpath'

# Teclas
bindkey -e
bindkey '^p' history-search-backward
bindkey '^n' history-search-forward
bindkey '^[w' kill-region

# Histórico
HISTFILE="$HOME/.zsh_history"
HISTSIZE=5000
SAVEHIST=5000
HISTDUP=ERASE
setopt APPEND_HISTORY
setopt SHARE_HISTORY
setopt HIST_IGNORE_SPACE
setopt HIST_IGNORE_ALL_DUPS
setopt HIST_SAVE_NO_DUPS

# Aliases
alias ls='ls --color=auto'
alias la='ls -la'
alias ll='ls -l'
alias vim='nvim'
alias c='clear'

# Integrações
eval "$(fzf --zsh)"
eval "$(zoxide init --cmd cd zsh)"

# Destaque de sintaxe — carregue por último
zinit light zsh-users/zsh-syntax-highlighting
