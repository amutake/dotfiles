amutake's dotfiles
==================

dotfiles are managed by [chezmoi](https://chezmoi.io/).

Supported OS
------------

- Apple Silicon macOS
- Intel macOS
- x86_64 GNU/Linux

Prerequisites
-------------

- [curl](https://curl.se/)
- macOS: [Homebrew](https://brew.sh/)
- GNU/Linux: nothing (mise and the system packages are installed by `chezmoi apply`).
  The system packages (zsh, tmux, git) cannot come from mise, so they are installed via apt.

Installation
------------

```sh
$ curl -fsSL https://raw.githubusercontent.com/amutake/dotfiles/master/setup/Brewfile | brew bundle --file=- # macOS only
$ ssh-keygen -t ed25519 -C "amutake.s@gmail.com"
# Add the public key to GitHub as both Authentication and Signing Key:
# https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account
$ chezmoi init --apply amutake
$ echo "$(which zsh)" | sudo tee -a /etc/shells
$ chsh -s $(which zsh)
```


On GNU/Linux, `chezmoi init` asks for a profile:

- `minimal` (default): headless servers. mise + system packages only.
- `full`: desktop machines. Extra mise tools (bat, dust, ripgrep, jq) and the alacritty config.

For more details, see [chezmoi quick start page](https://chezmoi.io/quick-start/).

Troubleshoot
------------

### How to edit files?

See https://www.chezmoi.io/user-guide/frequently-asked-questions/usage/

If you edited the file in your home directory, use `chezmoi re-add $FILE` (if the file is not templated) or `chezmoi merge $FILE`.

### Tmux is not started by `client loop enter` after `brew upgrade`

Terminate tmux by `pkill -9 tmux`. https://stackoverflow.com/a/61650205
