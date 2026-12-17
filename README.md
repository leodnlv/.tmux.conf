# tmux config

This repo uses the XDG config location. Clone it into `~/.config/tmux`, **not** into your home directory root.

## Install

```sh
git clone https://github.com/leodnlv/.tmux.conf ~/.config/tmux
```

tmux (3.1+) picks up `~/.config/tmux/tmux.conf` automatically.

## Notes

- Don't clone into `~` and don't symlink to `~/.tmux.conf`. The file is named `tmux.conf` (no leading dot), so it only works from `~/.config/tmux/`.
- If an old `~/.tmux.conf` exists, remove or rename it so it doesn't conflict with this config.
- Reload after changes:

  ```sh
  tmux source-file ~/.config/tmux/tmux.conf
  ```
