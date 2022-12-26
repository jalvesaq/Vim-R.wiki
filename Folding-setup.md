Vim has several methods of folding text. To enable the syntax method of
folding for R files, put in your `vimrc`:

```vim
let r_syntax_folding = 1
```

With the above option, Vim will load R files with all folds closed. If you
prefer to start editing files with all folds open, put in your `vimrc`:

```vim
set nofoldenable
```

Notes:

  1. Enabling folding may slow down Vim.
  2. Folding is not a file-type
plugin option. It is a feature defined in `syntax/r.vim`.