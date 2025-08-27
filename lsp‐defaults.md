# What are the lsp defaults?
* Originally found these mappings, [here](https://vi.stackexchange.com/questions/45268/why-am-i-missing-the-lsp-mappings-gra-grn-grr-and-ctrl-s-that-neovim-lsp-is-su)
* default mappings were added after release of v0.10.0, in [PR #28650: add LSP default mappings (again)](https://github.com/neovim/neovim/pull/28650)

_"key maps created unconditionally"_

Below are the global defaults from >v0.10.0

[from Lsp - Neovim docs](https://neovim.io/doc/user/lsp.html#_global-defaults)

* "grn" is mapped in Normal mode to [vim.lsp.buf.rename()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.rename())
* "gra" is mapped in Normal and Visual mode to [vim.lsp.buf.code_action()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.code_action())
* "grr" is mapped in Normal mode to [vim.lsp.buf.references()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.references())
* "gri" is mapped in Normal mode to [vim.lsp.buf.implementation()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.implementation())
* "grt" is mapped in Normal mode to [vim.lsp.buf.type_definition()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.type_definition())
* "gO" is mapped in Normal mode to [vim.lsp.buf.document_symbol()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.document_symbol())
* CTRL-S is mapped in Insert mode to [vim.lsp.buf.signature_help()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.signature_help())
* "an" and "in" are mapped in Visual mode to outer and inner incremental selections, respectively, using [vim.lsp.buf.selection_range()](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.selection_range())

| keymap  | LSP  | From kickstarter.nvim on "LspAttach"  |
|---|---|---|
| `grn`       | `textDocument/rename`  | Rename  |
| `gra`       | `textDocument/codeAction`  | Code Action  |
| `grr`       | `textDocument/references`  | Goto Reference `lsp_reference` - `vim.lsp.buf.reference`  |
| `gri`       | `textDocument/implementation`  | Goto Implementation - `lsp_implementation` - `buf.implemenation`  |
| `gO`        | `textDocument/documentSymbol`  | Document Symbols - `lsp_document_symbols`  |
| `<CTRL-S>`  | `textDocument/signatureHelp`  |   |

Trying to remap, some of this is older I originally did this on 2024-12-23

| Name  | `lsp-defaults`  | `kickstart.nvim` (old)  | `vim.lsp.buff.lsp-defaults` API  | `kickstart` API  |
|---|---|---|---|---|
| Rename  | `grn`  | [`rn`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L539)  | `.rename`  | `vim.lsp.buf`  |
| Code Action  | `gra`  | [`<leader>ca`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L543)  | `.code_action`  | `vim.lsp.buf`  |
| References  | `grr`  | [`gr`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L518)  | `.lsp_references` (quickfix)  | `require('telescope.builtin')`  |
| Implementation  | `gri`  | [`gI`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L522)  | `.lsp_implementations` (quickfix)  | `require('telescope.builtin')`  |
| Document Symbol  | `gO`  | [`<leader>ds`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L531)  | `.lsp_document_symbols` (quickfix)   | `require('telescope.builtin')`   |
| Signature Help  | `<CTRL-S>`  | signature_help  |   |   |
| Definition  | `grd`  | [`gd`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L515)  |`.lsp_definitions`  | `require('telescope.builtin')`  |
| Type Definition  | `grt`  | [`<leader>D`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L527)  | `.lsp_type_definitions`  |  `require('telescope.builtin')` |
| Workspace Symbol  | `gwO`  | [`<leader>ws`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L535)  | `.lsp_dynamic_workspace_symbols` (quickfix)  | `require('telescope.builtin')`  |
| Declaration  | `grD`  | [`gD`](https://github.com/nvim-lua/kickstart.nvim/blob/7ddaab3ffda3f79c8dc16242e609a20b222f7551/init.lua#L547)  | `.declaration`  | `vim.lsp.buf`  |
