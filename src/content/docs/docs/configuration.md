---
title: Configuration
description: Where config.lua lives, how to set options and key bindings, and what the status bar can show.
---

onon needs no configuration. When you want different defaults or keys, write them in Lua, in a `config.lua` holding only what you change. `:config` (Settings… or Cmd-, on macOS) opens the file in your text editor, creating it if there is none. `:reload-config` applies your edits without restarting.

```lua
onon.options.dual_page = true
onon.options.fit_mode = "width"
onon.theme.font = { family = "Iosevka", size = 15 }

onon.bind("<C-j>", onon.next_tab)
onon.bind("<C-k>", onon.prev_tab)
```

The [example configuration](https://github.com/Aethar01/onon/blob/main/config.example.lua) lists every option and default binding, generated from the same registry the app uses.

## Where it lives

onon loads the first of these that exists:

| Platform | Location |
|---|---|
| Any | The path given with `--config` |
| Linux | `~/.config/onon/config.lua` |
| Linux | `$XDG_CONFIG_HOME/onon/config.lua` |
| Linux | Each `$XDG_CONFIG_DIRS/onon/config.lua` |
| Linux | `/etc/xdg/onon/config.lua` |
| macOS | `~/Library/Application Support/onon/config.lua` |
| macOS | `~/.config/onon/config.lua` |
| Windows | `%APPDATA%\onon\config.lua` |

`--no-config` starts from the built-in defaults, ignoring every file.

## Options

Options are fields of `onon.options`, or `onon.o` for short:

```lua
onon.o.scroll_off = 8
onon.o.smooth_scroll_dampening = 0.3
```

At runtime, `:set` inspects and changes them: `:set scroll_step?` shows a value, `:set dual_page!` toggles a boolean, and `:set scroll_step=80` sets one. `:set` on its own lists every option with its value: <kbd>Enter</kbd> on a boolean switches it, and on any other puts `:set name=value` in the prompt to change. The [reference](/docs/reference/#configuration-options) lists every option with its type and default.

## Your text editor

`:config`, and <kbd>Ctrl</kbd>-<kbd>g</kbd> while you type a note, open your system's text editor. `onon.o.editor` names another, with `{file}` where the file goes:

```lua
onon.o.editor = "code --wait {file}"
```

An editor that runs in a terminal needs the terminal's command too:

```lua
-- Linux
onon.o.editor = "ghostty -e nvim {file}"
-- macOS
onon.o.editor =
  "open -na Ghostty --args -e /opt/homebrew/bin/nvim {file}"
```

## Menus and prompts

`onon.o.menus` places onon's own menus, by name. Each takes an `anchor`, such as `left`, `top_right` or `center`, and a `width` and `height`, the most of the window it may take, in logical pixels or a percentage:

```lua
onon.o.menus = {
  outline = { anchor = "left", width = "40%" },
  recent = { anchor = "top", height = 300 },
}
```

Prompts sit in the status bar unless `onon.o.prompts` gives one a box of its own, centred and half the window wide unless an `anchor` or `width` says otherwise:

```lua
onon.o.prompts = {
  command = { anchor = "top", width = "60%" },
  search = { anchor = "top" },
  go_to = "bar", -- in the status bar, as by default
}
```

The [reference](/docs/reference/#configuration-options) names every menu and prompt. The theme's `prompt_box` element styles a prompt in its own box.

## Key and mouse bindings

`onon.bind` takes a key or sequence and an action, or a Lua function:

```lua
onon.bind("H", onon.prev_page)
onon.bind("gg", onon.first_page)
onon.bind("<C-o>", onon.jump_backward)
onon.bind("r", function() onon.rotation(onon.rotation() + 90) end)

onon.bind_mouse("middle_down", onon.pan)
onon.bind_mouse("<C-wheel-up>", onon.zoom_in)
```

Keys in angle brackets use the names in the [reference](/docs/reference/#key-and-mouse-names): `<CR>`, `<Esc>`, `<Space>`, `<PgDn>`, `<F1>`, `<C-a>` for Control, `<A-x>` for Alt, `<D-s>` for Cmd on macOS and `<S-Tab>` for Shift. `onon.unbind` and `onon.unbind_mouse` remove a binding. A sequence can't start with a digit from 1 to 9, which starts a count.

### Modes

As in Vim, a binding can be for one mode, and the same key can do something else in the others:

```lua
onon.bind("Y", function()
  onon.command("annotate underline")
end, { mode = "v" })
onon.bind("<C-e>", onon.edit_in_editor, { mode = "i" })
onon.unbind("o", { mode = "v" })
```

| Mode | | While |
|---|---|---|
| Normal | `n` | You are reading, or in a menu |
| Visual | `v` | The cursor is on the page, selecting or not |
| Insert | `i` | You are typing, in a prompt, a search or a field |

`mode` can be a list too, such as `{ "n", "v" }`. Without it, a binding is for every mode, unless its action only works in one: `onon.bind("W", onon.next_word)` is for visual mode, and leaves `W` free elsewhere. `onon.unbind` without a mode removes the key from all of them. In insert mode, only a key that types nothing can be bound, such as `<C-e>` or `<F2>`.

### Changing keys inside onon

`:keybinds` edits bindings inside onon. It lists every action with its keys. <kbd>Enter</kbd> on an action lists its keys: <kbd>Enter</kbd> on a key captures a new one in its place, <kbd>Delete</kbd> unbinds it, and Add a key… binds another. A key for one mode has the mode after it, as in `o (visual)`. Bindings changed there are kept in the session database and applied before `config.lua`, so where the two disagree, `config.lua` wins.

## Commands

<kbd>:</kbd> opens the command prompt. <kbd>Tab</kbd> completes commands, options and paths:

```text
:page iv           go to the page labelled iv
:search \Cmoss     search, matching case
:fit width
:open chapter2.pdf
:theme birch
:w                 save annotations
```

## Status bar

The status bar is two templates, left and right:

```lua
onon.o.status_bar_left = "{message}"
onon.o.status_bar_right = "{document}  {label}/{total}  {zoom}"
onon.o.status_bar_visible = false -- hide it
```

The placeholders include `{page}`, `{label}`, `{total}`, `{zoom}`, `{search}` and `{modified}`. The [reference](/docs/reference/#status-bar) has the full list. How the bar looks comes from the [theme](/docs/themes/).

## Session data

Each document's place, marks and zoom, recent files, prompt history, the chosen theme and keybindings changed in onon are kept in `session.sqlite`:

| Platform | Directory |
|---|---|
| Linux | `$XDG_DATA_HOME/onon` or `~/.local/share/onon` |
| macOS | `~/Library/Application Support/onon` |
| Windows | `%APPDATA%\onon` |

Set `onon.o.session_database = false` to keep nothing.
