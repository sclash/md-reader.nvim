<p align="center">
  <img src="assets/mdr.svg" width="96" height="96" alt="mdr application icon">
</p>

# md-reader.nvim

**Neovim plugin for [`mdr`](https://github.com/sclash/md-reader) — live preview of Markdown buffers in the native GPU Markdown reader.**

The canonical source of this plugin lives in [`sclash/md-reader`](https://github.com/sclash/md-reader) at `editors/nvim/lua/mdr/init.lua`. This repository is the installable mirror for Neovim plugin managers and is synced manually from the canonical copy.

## Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
  - [lazy.nvim](#lazynvim)
  - [Native package manager (Neovim 0.12+)](#native-package-manager-neovim-012)
  - [Built-in packages (packpath)](#built-in-packages-packpath)
- [Setup](#setup)
- [Commands](#commands)
- [Recommended keymaps](#recommended-keymaps)
- [How it works](#how-it-works)
- [mdr itself](#mdr-itself)
- [License](#license)

## Features

- Streams the whole unsaved buffer (`BUFFER`) and cursor position (`CURSOR`) to `mdr` over the single-instance IPC socket.
- Follows Markdown buffers automatically (`auto = true`) and starts `mdr --daemon` if no instance is listening.
- Throttles updates leading + trailing so the newest text and cursor always arrive.
- Zero configuration beyond `require("mdr").setup({})`.

## Requirements

- [`mdr`](https://github.com/sclash/md-reader) installed and available on `PATH` (or set `cmd` in `setup()`). See the [original repository](https://github.com/sclash/md-reader) for build and installation instructions.
- Neovim **0.10+** (the plugin uses `vim.uv`).
- Neovim **0.12+** for the native package manager (`vim.pack`); tested with Neovim 0.12.7.
- Linux / Wayland (`mdr` itself requires Linux with Vulkan).

## Installation

### lazy.nvim

```lua
{
  "sclash/md-reader.nvim",
  main = "mdr",
  opts = { auto = true },
}
```

`opts` calls `require("mdr").setup(opts)`. Do not lazy-load on an event or command if you rely on `auto = true`; the plugin must run `setup()` before the first `BufEnter` to attach its autocommands.

### Native package manager (Neovim 0.12+)

```lua
vim.pack.add({ "https://github.com/sclash/md-reader.nvim" })
require("mdr").setup({ auto = true })
```

### Built-in packages (packpath)

```sh
git clone https://github.com/sclash/md-reader.nvim \
  ~/.local/share/nvim/site/pack/mdr/start/md-reader.nvim
```

Then call `require("mdr").setup(...)` in your `init.lua`.

## Setup

```lua
require("mdr").setup({
  auto = true,
  throttle_ms = 16,
  cmd = "mdr",
  filetypes = { markdown = true },
  write_queue_bytes_max = 8 * 1024 * 1024,
})
```

| Option | Default | Description |
|---|---|---|
| `auto` | `true` | Show and follow Markdown buffers on `BufEnter` without stealing focus from Neovim. |
| `throttle_ms` | `16` | Leading + trailing throttle for `BUFFER` and `CURSOR` frames. |
| `cmd` | `"mdr"` | Executable used to start `mdr --daemon` if no instance is listening. |
| `filetypes` | `{ markdown = true }` | Filetypes (`vim.bo.filetype` keys) the plugin follows. |
| `write_queue_bytes_max` | `8 * 1024 * 1024` | Skip `BUFFER` frames while unsent writes exceed this many bytes (latest text wins). |

## Commands

| Command | Action |
|---|---|
| `:MdrOpen` | Show and follow the current buffer, raising `mdr`'s window. |
| `:MdrClose` | Delete this buffer in `mdr` (`:bd`): stop following it and close its tab(s). |
| `:MdrQuit` | Quit `mdr` (`:qa`), including a daemon; never starts `mdr`. |
| `:MdrToggleSync` | Pause or resume buffer streaming. |

A buffer without a file on disk yet has no path to open; write it first.

## Recommended keymaps

The plugin defines no keymaps automatically. Example mappings:

```lua
vim.keymap.set("n", "<leader>mo", "<cmd>MdrOpen<cr>", { desc = "mdr: open buffer" })
vim.keymap.set("n", "<leader>mc", "<cmd>MdrClose<cr>", { desc = "mdr: delete buffer" })
vim.keymap.set("n", "<leader>mq", "<cmd>MdrQuit<cr>", { desc = "mdr: quit mdr" })
vim.keymap.set("n", "<leader>ms", "<cmd>MdrToggleSync<cr>", { desc = "mdr: toggle sync" })
```

## How it works

- Connects to `$XDG_RUNTIME_DIR/mdr.sock` (fallback `/tmp/mdr-$UID.sock`); frames use protocol v2 (strict: update the plugin and mdr together).
- `TextChanged`/`TextChangedI` send the whole buffer as `BUFFER`; `CursorMoved`/`CursorMovedI` send `CURSOR` (line and column), both throttled leading + trailing to one per 16 ms.
- While a buffer streams it wins over the on-disk file; `BufWritePost` sends a final `BUFFER` matching the written file. `:MdrClose` sends `BDELETE` (mdr deletes the buffer like `:bd`); `BufUnload`/`BufDelete`/disconnect send `CLOSE` (mdr goes back to the file).
- If no `mdr` instance answers, the plugin starts `mdr --daemon` once and retries for up to 2 s. Nothing queues while disconnected: on reconnect the current buffer is sent whole. `:MdrQuit` never starts `mdr`.
- An `OPEN` from the plugin routes the file to its existing tab or the active tab of the last focused window.

## mdr itself

[`mdr`](https://github.com/sclash/md-reader) is a native GPU Markdown reader for Linux: it parses with vendored `cmark-gfm`, lays out with its own engine and draws with SDL3 + SDL_GPU (Vulkan), with no browser engine. It renders GitHub-flavored Markdown, math, Mermaid diagrams and images; updates live on save and from this plugin; and is driven with Vim keys.

- Build/install `mdr` from the [original repository](https://github.com/sclash/md-reader#build).
- CLI: `mdr file.md`, `mdr --daemon`, `mdr --version`, `mdr --render-png out.png --width 900 file.md`.
- In-app commands (press `:`): `:e`, `:reload`, `:tabnew`, `:win`, `:b`, `:bd`, `:ls`, `:q`/`:qa`, `:set bg=dark|light|system`, `:set zoom=`, `:set wrap`, `:set remoteimages=on|off`.
- Default keybindings include `j`/`k`, `C-d`/`C-u`, `C-f`/`C-b`, `gg`/`G`, `/ ? n N`, `f`/`F`/`yf` (hints), `v`/`V` (caret/visual), `gO` (outline), `C-o`/`C-i`, `m`/`'`, `za`, `C-+`/`C--`/`C-0`, `r`, `q`, and `<leader>t` (theme cycle).
- Full reference: the [original repository](https://github.com/sclash/md-reader) (README sections for in-app commands and default keybindings, plus the `docs/wiki/` pages Keybindings, Configuration and Live Reload and Neovim).

## License

MIT — see [LICENSE](LICENSE). The canonical plugin source lives in `editors/nvim/lua/mdr/init.lua` in [`sclash/md-reader`](https://github.com/sclash/md-reader); this mirror is synced manually (no helper script).
