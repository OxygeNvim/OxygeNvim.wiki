## Adding lsp's

### Method 1

- Install your language server globally to your system
- Then, add it to `lua/config.lua`

> Don't forget to specify `install = false` option, orelse mason verison will installed

### Method 2

- Add your language server to `lua/config.lua`
- Then, reopen neovim and type `:Mason`

## Where can I find language servers?

[From here](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)
