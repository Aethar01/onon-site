---
title: "Changelog"
description: "What changed in each release of onon, and of gopdf before it."
editUrl: false
tableOfContents:
  maxHeadingLevel: 2
---

## 0.15.2

Released 2026-12-24. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.15.2)

- Use mailbox present mode for the GPU renderer on Wayland

**Full changelog**: https://github.com/Aethar01/onon/compare/0.15.1...0.15.2

## 0.15.1

Released 2026-12-23. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.15.1)

A small follow-up to [0.15.0](https://github.com/Aethar01/onon/releases/tag/0.15.0), which has what is new: selecting text and annotating from the keyboard, notes, an updater and lower memory use.

- Keys that only do something in one mode are now bound for it alone. `w`, `b`, `e`, `^`, `$`, `{` and `}` are free in normal mode, and Tab, cut, paste and `Shift-Enter` are for insert mode.
- `onon.bind` without a mode binds a key for the mode its action works in, so `onon.bind("W", onon.next_word)` is for visual mode.
- `onon.unbind` without a mode frees the key in every mode. In 0.15.0 it left the key's visual and insert bindings.

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.15.0...0.15.1

## 0.15.0

Released 2026-12-23. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.15.0)

Select, highlight and write notes from the keyboard, with a lighter onon underneath and an updater built in.

**Keys that changed**

- `f` now follows links and `F` is fullscreen. They were the other way round.
- Page turns no longer go in the jump list, so `Ctrl-O` goes back to where you jumped from.

**Selecting text**

- `v` puts a cursor on the page. Move it with the usual keys and `w`, `b`, `e`, `0`, `$`, `{` and `}`; press `v` again to select, `V` for lines or `Ctrl-V` for a block, such as a column of a table.
- `v` also carries on from a selection made with the mouse, and `y` copies.
- `Ctrl-D` and `Ctrl-U` scroll half a page.

**Annotations and notes**

- `i` marks the selection: highlight, underline, strike out, or with a note. `H` highlights at once, and `gn` adds a note anywhere on the page.
- `ga` lists every annotation, `]` and `[` go between them, and `x` deletes one. They are saved in the PDF itself, so other readers show them.
- `Shift-Enter` gives a note more lines in a box of its own, and `Ctrl-G` opens it in your editor, which the new `editor` option sets.
- `onon.options.autosave = true` saves edits as you make them. Without it, `:w` saves.
- The `annotations` option lists the kinds on offer. `annotation_colors` still works.

**Updating**

- `gu` installs the latest release and restarts into it, for the macOS app and the Windows installer. With a package manager, it tells you what to run.
- onon looks for a new release at most once a day and says so. Set `onon.options.check_updates = false` to stop it.

**Lighter**

- Pages are kept in up to 256 MB rather than 512 MB, and memory is given back once you stop moving.
- Drawing a frame, scrolling and selecting no longer allocate memory, and what a theme draws is kept rather than run again for every frame.
- Searching is faster, using two threads and skipping pages that cannot match.

**For configurations, plugins and themes**

- Bindings can be for a mode, as in Vim: `onon.bind("<C-g>", onon.edit_in_editor, { mode = "i" })`. `:keybinds` shows and changes these too.
- Keys that were fixed in the code, such as those for marks, are now ordinary bindings.
- `onon.prompt` asks for text in onon's own prompt.
- Lua can read, add, change and delete annotations.
- Themes can draw the page's cursor, selected text and the mark of a note.
- In a plugin's field of more than one line, `Enter` now submits if the plugin has `on_submit`, and `Shift-Enter` starts a new line.

**Also**

- Saving keeps a symlink and a file's permissions.
- Every document named on the command line opens.
- Linux packages come for 64-bit ARM too.
- There is no Intel Mac build; 0.14.21 was the last with one.

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.22...0.15.0

## 0.14.22

Released 2026-12-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.22)

**Update if you edit PDFs with onon.** Saving a PDF more than once while it was open could lose what the earlier save had written. Every save now keeps it.

- There is no Intel Mac build any more, as Homebrew no longer builds the libraries onon needs for Intel. 0.14.21 is the last release with one.
- The Mac app now states the macOS it needs, which is macOS 26.

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.21...0.14.22

## 0.14.21

Released 2026-12-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.21)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.20...0.14.21

## 0.14.20

Released 2026-11-24. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.20)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.19...0.14.20

## 0.14.19

Released 2026-11-24. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.19)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.18...0.14.19

## 0.14.18

Released 2026-11-23. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.18)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.17...0.14.18

## 0.14.17

Released 2026-11-16. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.17)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.16...0.14.17

## 0.14.16

Released 2026-11-16. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.16)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.15...0.14.16

## 0.14.15

Released 2026-11-12. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.15)

### What's Changed
* Make movement feel consistent, and give glass liquid motion by @Aethar01 in [#76](https://github.com/Aethar01/onon/pull/76)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.14...0.14.15

## 0.14.14

Released 2026-11-12. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.14)

### What's Changed
* Let glass see what its zoom layer holds as it moves in by @Aethar01 in [#75](https://github.com/Aethar01/onon/pull/75)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.13...0.14.14

## 0.14.13

Released 2026-11-12. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.13)

### What's Changed
* Make theme shaders cheap to draw by @Aethar01 in [#74](https://github.com/Aethar01/onon/pull/74)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.12...0.14.13

## 0.14.12

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.12)

### What's Changed
* Let a theme see onon.options.shaders when onon starts with it by @Aethar01 in [#73](https://github.com/Aethar01/onon/pull/73)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.11...0.14.12

## 0.14.11

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.11)

### What's Changed
* Cut a shader to its element's path shape by @Aethar01 in [#72](https://github.com/Aethar01/onon/pull/72)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.10...0.14.11

## 0.14.10

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.10)

### What's Changed
* Let themes draw elements with GLSL shaders, behind an experimental option by @Aethar01 in [#71](https://github.com/Aethar01/onon/pull/71)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.9...0.14.10

## 0.14.9

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.9)

### What's Changed
* Carry the jump list across documents and runs, as Vim does by @Aethar01 in [#70](https://github.com/Aethar01/onon/pull/70)
* Give macOS key events the modifiers of their key press by @Aethar01 in [#37](https://github.com/Aethar01/onon/pull/37)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.8...0.14.9

## 0.14.8

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.8)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.7...0.14.8

## 0.14.7

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.7)

### What's Changed
* Handle the wheel in one place, so invert_scroll applies everywhere by @Aethar01 in [#69](https://github.com/Aethar01/onon/pull/69)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.6...0.14.7

## 0.14.6

Released 2026-11-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.6)

### What's Changed
* Resize a view in place, and render a background page ahead of drawing it by @Aethar01 in [#67](https://github.com/Aethar01/onon/pull/67)
* Keep a page's shadow off the other pages by @Aethar01 in [#68](https://github.com/Aethar01/onon/pull/68)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.5...0.14.6

## 0.14.4

Released 2026-11-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.4)

### What's Changed
* Give views a header detail, and draw every title as given by @Aethar01 in [#57](https://github.com/Aethar01/onon/pull/57)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.3...0.14.4

## 0.14.3

Released 2026-11-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.3)

### What's Changed
* Slide the status bar in and out with a prompt it is hidden for by @Aethar01 in [#56](https://github.com/Aethar01/onon/pull/56)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.2...0.14.3

## 0.14.2

Released 2026-11-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.2)

### What's Changed
* Give config.lua a plugin module of its own: onon.config by @Aethar01 in [#55](https://github.com/Aethar01/onon/pull/55)
* Organise the reference by task, with navigable headings by @Aethar01 in [#54](https://github.com/Aethar01/onon/pull/54)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.1...0.14.2

## 0.14.1

Released 2026-11-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.1)

### What's Changed
* Fix menus opening off to the right while they zoom in (glass theme) by @Aethar01 in [#52](https://github.com/Aethar01/onon/pull/52)
* Fix blank zooming menus on the gpu renderer by @Aethar01 in [#53](https://github.com/Aethar01/onon/pull/53)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.14.0...0.14.1

## 0.14.0

Released 2026-11-10. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.14.0)

### What's Changed
* Expressive motion: tracks for every target and moment, reduced motion table by @Aethar01 in [#51](https://github.com/Aethar01/onon/pull/51)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.13.4...0.14.0

## 0.13.4

Released 2026-11-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.13.4)

### What's Changed
* Faster CI: cache Go builds, avoid recompiling, drop wasted release caching by @Aethar01 in [#50](https://github.com/Aethar01/onon/pull/50)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.13.3...0.13.4

## 0.13.3

Released 2026-11-04. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.13.3)

### What's Changed
* Slide bars in and out, and leave the page where it is when they toggle by @Aethar01 in [#48](https://github.com/Aethar01/onon/pull/48)
* Keep an end of the document in view as the window is resized by @Aethar01 in [#49](https://github.com/Aethar01/onon/pull/49)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.13.2...0.13.3

## 0.13.2

Released 2026-11-04. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.13.2)

### What's Changed
* Stop a held Cmd shortcut freezing until it is let go by @Aethar01 in [#47](https://github.com/Aethar01/onon/pull/47)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.13.1...0.13.2

## 0.13.1

Released 2026-11-04. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.13.1)

### What's Changed
* Repeat held tab, undo, jump and rotate keys by @Aethar01 in [#46](https://github.com/Aethar01/onon/pull/46)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.13.0...0.13.1

## 0.13.0

Released 2026-11-04. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.13.0)

### What's Changed
* Add tabs by @Aethar01 in [#45](https://github.com/Aethar01/onon/pull/45)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.12.0...0.13.0

## 0.12.0

Released 2026-11-03. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.12.0)

### What's Changed
* Open submenus beside their row, dropdowns under their field, and context menus at the pointer by @Aethar01 in [#42](https://github.com/Aethar01/onon/pull/42)
* Type list values in their own row, keep buttons bold when selected, and say how to remove a keybind by @Aethar01 in [#43](https://github.com/Aethar01/onon/pull/43)
* Add :options to open the options menu by @Aethar01 in [#44](https://github.com/Aethar01/onon/pull/44)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.11.4...0.12.0

## 0.11.4

Released 2026-11-02. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.11.4)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.11.3...0.11.4

## 0.11.3

Released 2026-11-01. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.11.3)

### What's Changed
* Check git builds for newer commits on main by @Aethar01 in [#41](https://github.com/Aethar01/onon/pull/41)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.11.2...0.11.3

## 0.11.2

Released 2026-11-01. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.11.2)

### What's Changed
* Add onon.check_updates, sharing :check-updates's check by @Aethar01 in [#40](https://github.com/Aethar01/onon/pull/40)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.11.1...0.11.2

## 0.11.1

Released 2026-11-01. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.11.1)

### What's Changed
* Give appimagetool the PNG icon it now needs for .DirIcon by @Aethar01 in [#39](https://github.com/Aethar01/onon/pull/39)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.11.0...0.11.1

## 0.10.2

Released 2026-10-30. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.10.2)

### What's Changed
* Scroll a list in step with its selected row's box by @Aethar01 in [#34](https://github.com/Aethar01/onon/pull/34)
* Give every Lua table in the reference a table of its fields and types by @Aethar01 in [#35](https://github.com/Aethar01/onon/pull/35)
* Keep the page at 0 with no document, so the overview opens without crashing by @Aethar01 in [#36](https://github.com/Aethar01/onon/pull/36)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.10.1...0.10.2

## 0.10.1

Released 2026-10-29. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.10.1)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.10.0...0.10.1

## 0.10.0

Released 2026-10-28. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.10.0)

### What's Changed
* One view system for every menu and panel, and a full UI toolkit for plugins by @Aethar01 in [#31](https://github.com/Aethar01/onon/pull/31)
* Redesign onon's own menus: fitted, previewing and placeable by @Aethar01 in [#32](https://github.com/Aethar01/onon/pull/32)
* Place each prompt in the status bar or a box of its own by @Aethar01 in [#33](https://github.com/Aethar01/onon/pull/33)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.7...0.10.0

## 0.9.7

Released 2026-10-27. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.7)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.6...0.9.7

## 0.9.6

Released 2026-10-27. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.6)

### What's Changed
* Open documents from http(s) and SSH URIs by @Aethar01 in [#30](https://github.com/Aethar01/onon/pull/30)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.5...0.9.6

## 0.9.5

Released 2026-10-27. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.5)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.4...0.9.5

## 0.9.4

Released 2026-10-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.4)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.3...0.9.4

## 0.9.3

Released 2026-10-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.3)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.2...0.9.3

## 0.9.2

Released 2026-10-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.2)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.1...0.9.2

## 0.9.1

Released 2026-10-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.1)

**Full Changelog**: https://github.com/Aethar01/onon/compare/0.9.0...0.9.1

## 0.9.0

Released 2026-10-22. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.9.0)

### What's Changed
* Credit Le Guin for the name; drop the tap notify job by @Aethar01 in [#28](https://github.com/Aethar01/onon/pull/28)
* Say how onon is pronounced by @Aethar01 in [#29](https://github.com/Aethar01/onon/pull/29)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.8.2...0.9.0

## 0.8.2

Released 2026-10-21. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.8.2)

### What's Changed
* Stop notifying the website, which now checks for itself by @Aethar01 in [#26](https://github.com/Aethar01/onon/pull/26)
* Set the window icon only on Linux by @Aethar01 in [#27](https://github.com/Aethar01/onon/pull/27)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.8.1...0.8.2

## 0.8.1

Released 2026-10-21. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.8.1)

### What's Changed
* Ship the adaptive macOS icon compiled, not built in CI by @Aethar01 in [#25](https://github.com/Aethar01/onon/pull/25)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.8.0...0.8.1

## 0.8.0

Released 2026-10-21. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.8.0)

### What's Changed
* Rename gopdf to onon by @Aethar01 in [#24](https://github.com/Aethar01/onon/pull/24)


**Full Changelog**: https://github.com/Aethar01/onon/compare/0.7.4...0.8.0

## 0.7.4

Released 2026-10-19. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.7.4)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.7.3...0.7.4

## 0.7.3

Released 2026-10-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.7.3)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.7.2...0.7.3

## 0.7.2

Released 2026-10-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.7.2)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.7.1...0.7.2

## 0.7.1

Released 2026-10-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.7.1)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.7.0...0.7.1

## 0.7.0

Released 2026-10-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.7.0)

### What's Changed
* Macos launch documents by @Aethar01 in [#20](https://github.com/Aethar01/onon/pull/20)
* Re-do the theming and UI by @Aethar01 in [#21](https://github.com/Aethar01/onon/pull/21)
* Keep keybindings changed in the viewer in the session database by @Aethar01 in [#22](https://github.com/Aethar01/onon/pull/22)
* Pick a theme with :theme, seeing each one as it is selected by @Aethar01 in [#23](https://github.com/Aethar01/onon/pull/23)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.6.3...0.7.0

## 0.6.3

Released 2026-09-29. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.6.3)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.6.2...0.6.3

## 0.6.1

Released 2026-09-29. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.6.1)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.6.0...0.6.1

## 0.6.0

Released 2026-09-29. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.6.0)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.5.1...0.6.0

## 0.5.1

Released 2026-09-17. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.5.1)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.5.0...0.5.1

## 0.5.0

Released 2026-09-01. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.5.0)

### What's Changed
* Plugins by @Aethar01 in [#19](https://github.com/Aethar01/onon/pull/19)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.4.0...0.5.0

## 0.4.0

Released 2026-08-26. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.4.0)

### What's Changed
* Fix repeated navigation keys and smooth wheel scrolling by @Aethar01 in [#8](https://github.com/Aethar01/onon/pull/8)
* Use a full-size native content view on macOS by @Aethar01 in [#9](https://github.com/Aethar01/onon/pull/9)
* Fix high-DPI pointer coordinates for text selection by @Aethar01 in [#10](https://github.com/Aethar01/onon/pull/10)
* Keep text selection within the current column by @Aethar01 in [#11](https://github.com/Aethar01/onon/pull/11)
* Add configurable copy-on-select behavior by @Aethar01 in [#13](https://github.com/Aethar01/onon/pull/13)
* Smooth trackpad scrolling in modal lists by @Aethar01 in [#14](https://github.com/Aethar01/onon/pull/14)
* Fix held-key repeat in UI menus by @Aethar01 in [#15](https://github.com/Aethar01/onon/pull/15)
* Restore transparent macOS titlebar after fullscreen by @Aethar01 in [#16](https://github.com/Aethar01/onon/pull/16)
* Add Vim-style scroll_off option for UI menus by @Aethar01 in [#17](https://github.com/Aethar01/onon/pull/17)
* Add gopdf.o Lua options alias by @Aethar01 in [#18](https://github.com/Aethar01/onon/pull/18)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.6...0.4.0

## 0.3.6

Released 2026-08-25. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.3.6)

### What's Changed
* Add system UI font selection by @Aethar01 in [#7](https://github.com/Aethar01/onon/pull/7)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.5...0.3.6

## 0.3.5

Released 2026-08-25. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.3.5)

### What's Changed
* Support large Super TTC UI fonts by @Aethar01 in [#6](https://github.com/Aethar01/onon/pull/6)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.4...0.3.5

## 0.3.4

Released 2026-08-25. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.3.4)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.3...0.3.4

## 0.3.3

Released 2026-08-25. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.3.3)

### What's Changed
* Fix bundled SDL3 install name on macOS by @Aethar01 in [#5](https://github.com/Aethar01/onon/pull/5)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.2...0.3.3

## 0.3.1

Released 2026-08-25. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.3.1)

### What's Changed
* Use ref context correctly in release workflow by @Aethar01 in [#3](https://github.com/Aethar01/onon/pull/3)


**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.3.0...0.3.1

## 0.2.9

Released 2026-08-23. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.9)

### What's Changed
* Cleanup by @Aethar01 in [#1](https://github.com/Aethar01/onon/pull/1)

### New Contributors
* @Aethar01 made their first contribution in [#1](https://github.com/Aethar01/onon/pull/1)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.8...0.2.9

## 0.2.8

Released 2026-08-14. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.8)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.7...0.2.8

## 0.2.7

Released 2026-08-07. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.7)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.6...0.2.7

## 0.2.6

Released 2026-08-07. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.6)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.5...0.2.6

## 0.2.5

Released 2026-07-18. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.5)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.4...0.2.5

## 0.2.4

Released 2026-06-23. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.4)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.3...0.2.4

## 0.2.3

Released 2026-06-11. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.3)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.2...0.2.3

## 0.2.2

Released 2026-06-06. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.2)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.1...0.2.2

## 0.2.1

Released 2026-06-05. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.1)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.2.0...0.2.1

## 0.2.0

Released 2026-05-17. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.2.0)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.25...0.2.0

## 0.1.25

Released 2026-05-16. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.25)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.24...0.1.25

## 0.1.24

Released 2026-05-16. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.24)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.23...0.1.24

## 0.1.23

Released 2026-05-16. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.23)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.22...0.1.23

## 0.1.22

Released 2026-05-15. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.22)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.21...0.1.22

## 0.1.21

Released 2026-05-15. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.21)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.20...0.1.21

## 0.1.20

Released 2026-05-14. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.20)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.19...0.1.20

## 0.1.19

Released 2026-05-14. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.19)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.18...0.1.19

## 0.1.18

Released 2026-05-14. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.18)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.17...0.1.18

## 0.1.17

Released 2026-05-14. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.17)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.16...0.1.17

## 0.1.16

Released 2026-05-13. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.16)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.15...0.1.16

## 0.1.15

Released 2026-05-13. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.15)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.14...0.1.15

## 0.1.14

Released 2026-05-13. [Downloads](https://github.com/Aethar01/onon/releases/tag/0.1.14)

**Full Changelog**: https://github.com/Aethar01/gopdf/compare/0.1.13...0.1.14
