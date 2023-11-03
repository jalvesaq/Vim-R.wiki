If frequently you want to start R and the Object Browser immediately, but occasionally you only want to look at the code, you could add different aliases to your shell configuration for each task. Example for `~/.config/fish/config.fish`:

```
alias v "nvim"
alias r "nvim --cmd 'let R_auto_start = 1 | let R_objbr_auto_start = 1'"
```