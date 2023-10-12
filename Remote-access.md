The easiest way to run R in a remote machine is to log into the remote
machine through ssh, start Neovim, and, then, start R. You will only
need both Vim (or Neovim) and R configured as usual in
the remote machine.

However, if you need to start either Neovim or Vim on the local
machine and run R in the remote machine, then, you will have to
use [vimcmdline](https://github.com/jalvesaq/vimcmdline) or a similar plugin.
Of course, none of NvimR's features that depend on information on R's
workspace will be available.

Below is an example for `init.lua` of how to configure _vimcmdline_ for
accessing R remotely:

```lua
vim.g.cmdline_app = {
    r = 'ssh -t user@remote-machine R --no-save',
}
```

Most of Nvim-R's key bindings call functions that send code to R, and, because they
will not be used, it is better to disable them:

```lua
vim.g.R_user_maps_only = 1
```

Finally, you may want to enable custom actions in _vimcmdline_ (seek `cmdline_actions`
at [doc/vimcmdline.txt](https://github.com/jalvesaq/vimcmdline/blob/master/doc/vimcmdline.txt)).