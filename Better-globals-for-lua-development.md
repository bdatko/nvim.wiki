# How not quiet neovim to reload

From [Neovim Workflow and Fuzzy Searching Code w/ Thorsten Ball](https://youtu.be/u6EKq6z0CRU?si=r4ayzYaqdyuPr_6D) by [TJ DeVries](https://www.youtube.com/@teej_dv). It's a little older, upload on Mar 5, 2021, but still helpful.

The relevant code snippet:

```lua
P = function (v)
  print(vim.inspect (v))
  return vJ
end

if pcall (require, 'plenary') then
  RELOAD = require( 'plenary.reload').reload_module
  R = function (name)
    RELOAD(name)
  return require(name)
  end
end
```

# would you like to know more?

Using Googles Ask & learn _Learn by asking questions, practicing and getting guidance_

> can you find timestamps where the speakers discuss executing lua and better workflows to interactively code in lua while in neovim?
The speakers discuss executing Lua code and interactive workflows in Neovim at several points:
* [16:36](https://youtu.be/u6EKq6z0CRU?si=r4ayzYaqdyuPr_6D) Thorsten asks how to iterate quickly on Lua files with keybindings without restarting Vim.
* [17:00](https://youtu.be/u6EKq6z0CRU?si=HG6Zr87KSFrynvfm&t=1020) TJ introduces a global function P for inspecting variables.
* [17:45](https://youtu.be/u6EKq6z0CRU?si=FDcsBYjWyFnoMCIO&t=1065) TJ shows his reload function, which sets package.loaded to nil and then re-requires a Lua module for quick iteration.
* [22:58](https://youtu.be/u6EKq6z0CRU?si=r2G5byLN6tTf_SnM&t=1378) TJ demonstrates his leader x mapping to execute a single line of Lua or Vimscript, and leader leader x to execute the entire file.
* [26:15](https://youtu.be/u6EKq6z0CRU?si=G7SCEorg_KAKO3Se&t=1575) TJ explains how Lua's vim global provides a standard library with utilities, including vim.api and vim.fn, and table utilities like vim.table.keys.
* [1:25:51](https://youtu.be/u6EKq6z0CRU?si=Rj2M42Dmryfx754P&t=5151) TJ shows how to direct the output of a command or Lua function into a separate buffer and set its filetype for inspection.
* [1:27:30](https://youtu.be/u6EKq6z0CRU?si=ofa6duj89pF85qFO&t=5250) TJ discusses how this approach is like a "delayed REPL" for iterative coding.
* [1:27:54](https://youtu.be/u6EKq6z0CRU?si=g4eRSRXe2RSEIf8q&t=5274) TJ highlights global completion for Lua tables, allowing easier exploration of Neovim's API.