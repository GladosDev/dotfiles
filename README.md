# Dotfiles

Managed by [chezmoi](https://www.chezmoi.io/).

## Usage

```bash
# Apply dotfiles
chezmoi apply

# Edit a file
chezmoi edit ~/.bashrc

# Add a new file
chezmoi add ~/.config/some-tool/config.toml

# Update from upstream
chezmoi update
```

## Files

| Chezmoi source | Target |
|---|---|
| `dot_bashrc` | `~/.bashrc` |
| `dot_profile` | `~/.profile` |
| `dot_shell_env` | `~/.shell_env` |
| `dot_gitconfig` | `~/.gitconfig` |
| `dot_config/gh/config.yml` | `~/.config/gh/config.yml` |
| `dot_ssh/config` | `~/.ssh/config` |