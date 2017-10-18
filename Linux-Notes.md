# Linux-related notes

## Misc

Storing `aliases` in `~/.bash_aliases`

Use `chmod +x` to make `.sh` files actually executable

The `export` command in `.sh` files exports the variable to the sub-shell of the `.sh` file, have to use `source` instead of `export` to have the variables get exported to the current shell

## VNCServer

Sticking to a block of `vncserver` displays, can pick display number with `vncserver :#`

To see the current ports: `lsof -i -P | grep -i "listen"`

To see currently running processes `ps -ef | grep vnc` (easier to `grep $username` as multiple `vnc` instances are running on the server usually)