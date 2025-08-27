# Default kep mappings for formatting?

I see in the lsp-defaults there some defaults for formatting
* `gq` - text formatting
* `gw` - text formatting with no cursor movement

Why do I need to have a separate keymap?
* currently using `vim.lsp.buf.format` ... so does `gq` or `gw` use `vim.lsp.buf.format`

What are the implementation for `gq` or `gw`?

Were the implementations changed when they added `grn`, `gra`, `grr`, into NeoVim?

# Format Code The Vim Way
* From YouTube https://www.youtube.com/watch?v=tM_uIwSucPU
* Published 2021-03-23

If you want to handle just indentation then use `=` key then apply motion

The equal key uses a bunch of different options first check
1. `equalprg` --> external program to handle the indentation
2. if not set (?) vim will fall back to internal formatting builtin
3. indentexpr

See [indent.txt](https://neovim.io/doc/user/indent.html)

`=` just for indentation while `gq` if for full text formatting

[`gq{motion}`](https://neovim.io/doc/user/change.html#gq) will determine what to use
1. Check to see if formatexpr "a function for formatting your text"
2. If (1.) isn't set it will use `formatprg`
3. just use `textwidth` and `formatoptions`

The author of the video demos using a Python file using the black formatting tool. He first clears the `"formatexpr"` using `:set formatexpr=`

Then he sets `formatprg` by `:set formatprg=black\ -q\ -`
* spaces need to be escaped
* the hyphen is `stdin`

*Answering the question:*
* Do I need to have a separate keymap for selective formatting?
* Does `gq` or `gw` use `vim.lsp.buf.format`?

Using `:echo &formatexpr` I can see in NeoVim is using
* `formatexpr=v:lua.lsp.formatexpr()`
* `v:` I think this is a vim script calling lua from the vim script namespace

Learned we could of called this option only using lua through `:lua print(vim.o.formatexpr)`

Also learned the command `:echo &formatexpr` <-- all of this is vim script and the ampersand is id-ing the next word in an option not a variable

["Options as variables" - Learn Vimscript the Hard Way](https://learnvimscriptthehardway.stevelosh.com/chapters/19.html)
* Using an ampersand in front of of a name tells Vim that you're referring to the option, not a variable that happens to have the same name

# ["Format a `text-object/motion` using LSP" from NeoVim discourse](https://neovim.discourse.group/t/format-a-text-object-motion-using-lsp/3255)
* someone notes: `formatexpr` is already mapped to `vim.lsp.formatexpr()` which leverages the `vim.lsp.buf.format(opts)`
* not sure where this is documented but this sounds reasonable

# Some useful `gq` commands / pattern
* from [`usr_10.txt`](https://neovim.io/doc/user/usr_10.html)
* `gggqG` - [see section 10.7](https://neovim.io/doc/user/usr_10.html#10.7) - `gg` takes you to the first line, `gq` is the format operator and `G` the motion that jumps to the last line
* `gqq` - Format the current line. If you add a count format that many lines