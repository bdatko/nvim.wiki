Notes from [LSP in Neovim (with like 3 lines of code)](https://youtu.be/bTWWFQZqzyI?si=NJ22T_HcUq1jZKCs)

* editor is your `'client'` --> (LSP) --> `'sever'` (linters, `pyright`, `gopls`, etc.)

External servers
* where in `PATH`
* where to start
* additional config (`nvim-lsp config`)

Native LSP setup
* need an external server
* tell `neovim` to use server

w/o `masion` you only need `lsp config`

* `:h lspconfig-all`
* `:echo executable('lua-language-server') should return `1` then `nvim` can find it
* `:help ins-completion` --> `omni` completion `<C-x C-o>`

Should also lookup `<C-]>`