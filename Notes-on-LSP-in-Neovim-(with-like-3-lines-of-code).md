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

Google search: neovim C-]
* [CTRL-] is the default telnet escape key.](https://neovim.io/doc/user/tagsrch.html#CTRL-%5D)

Google AI search result
> In Neovim, C-] (Control + Right Square Bracket) is a standard Vim/Neovim keybinding used to jump to the definition of a tag.
This command is particularly useful in programming contexts, especially when working with C, C++, or other languages where you might define functions, variables, or data structures in one location and use them in many others.