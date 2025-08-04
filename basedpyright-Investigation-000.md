# Goal
Setup [basedpyright](https://docs.basedpyright.com/latest/) `lsp` config in `nvim`

Where are the config files from `lspconfig` on my local system? Don't I have a remap that helps me search for the plugin files?
- `<Space>fa` ≡ `[F]ind [A]ll plugins`
- the above will show a `telescope` searching over the directory `.local/share/nvim/lazy/nvim-lspconfig`

Adding `basedpyright` to my `nvim` setup, want to see what the defaults are

| [`nvim-lspconfig`](https://github.com/neovim/nvim-lspconfig/blob/master/doc/configs.md#basedpyright)  | [`basedpyright` docs default](https://docs.basedpyright.com/latest/configuration/config-files/#environment-options)  |
|---|---|
| `basedpyright.analysis.diagnosticMode = "openFilesOnly"`  | `"openFilesOnly"`  |
| `basedpyright.analysis.autoSearchPaths = true` |  `true` |
| `basedpyright.analysis. useLibraryCodeForTypes = true` |  `true` |


## Examples
Found some relevant hits when searching for examples:
* [Config files - Pyright Configuration](https://docs.basedpyright.com/latest/configuration/config-files/#sample-config-file)

* [Language Server Settings - settings](https://docs.basedpyright.com/latest/configuration/language-server-settings/)

* [basedpyright](https://github.com/detachhead/basedpyright?tab=readme-ov-file)

* [Nvim-lspconfig](https://github.com/neovim/nvim-lspconfig/blob/master/doc/configs.md#basedpyright)

* [How do I configure basedpyright? #3350](https://github.com/LazyVim/LazyVim/discussions/3350)

Google serach: github neovim lsp basedpyright

* [basedpyright/pyright being very unreliable and reporting wrong infomation](https://www.reddit.com/r/neovim/comments/1bli209/basedpyrightpyright_being_very_unreliable_and/)

Google search: "basedpyright" neovim config

* [nvim-lspconfig: Pyright configuration issues](https://www.reddit.com/r/neovim/comments/1fa4mt4/nvimlspconfig_pyright_configuration_issues/)

* [BASEDPYRIGHT AND NEOVIM](https://kushaldas.in/posts/basedpyright-and-neovim.html)
