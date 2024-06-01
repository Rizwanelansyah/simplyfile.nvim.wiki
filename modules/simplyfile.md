# simlyfile
List of avaible function or variable on
`simplyfile` module:

## `setup(opts)`
setup the plugin before used for parameter **opts** see
[configuration](https://github.com/Rizwanelansyah/simplyfile.nvim/wiki/config)

## `open(path)`
open file explorer if closed on **path** if **path** is nil
open file explorer with current buffer name as **path**

## `close()`
close file explorer if opened

## (v0.6+) `reconfig(opts)`
close override config with **opts** and
and call `reload_ui()`

## (v0,6+) `reload_ui()`
reload the simplyfile explorer if opened