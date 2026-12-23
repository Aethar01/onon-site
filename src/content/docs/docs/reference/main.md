---
title: "Development version"
description: "Reference for onon's main branch, which may change before the next release."
editUrl: false
---



This page is generated from the same registries used by the application.

## Configuration options

Assign options with `onon.options.<name> = <value>` in Lua or `:set <name>=<value>` at runtime. Colors use `{ r, g, b }` in Lua and `r,g,b` or `#RRGGBB` with `:set`.

| Option | Type | Default | Description |
|---|---|---|---|
| <code>alt_colors</code> | boolean | <code>false</code> | Start with alternate colors: true, false, or "system" to follow the OS's dark mode as it changes. |
| <code>alt_colors_keep_images</code> | boolean | <code>true</code> | Keep raster images in their own colors in alternate-color mode. |
| <code>anchor_position</code> | string | <code>&#34;center&#34;</code> | Where the page stays when the window is resized or the zoom fits it again: center, top, or bottom. An end of the document in view stays in view as the window is resized. Bars and docked views shown or hidden leave the page where it is instead, moving it only to keep an end of the document in view. |
| <code>animation_frame_ms</code> | integer | <code>0</code> | Animation timestep in milliseconds; 0 follows the display's refresh rate. |
| <code>annotation_colors</code> | table | <code>{&#34;yellow&#34;, &#34;green&#34;, &#34;blue&#34;, &#34;red&#34;}</code> | Deprecated; use annotations. The colours of its highlights, each of which becomes one. |
| <code>annotations</code> | table | <code>{{ name = &#34;Yellow highlight&#34;, style = &#34;highlight&#34;, color = &#34;yellow&#34; }, { name = &#34;Green highlight&#34;, style = &#34;highlight&#34;, color = &#34;green&#34; }, { name = &#34;Blue highlight&#34;, style = &#34;highlight&#34;, color = &#34;blue&#34; }, { name = &#34;Red highlight&#34;, style = &#34;highlight&#34;, color = &#34;red&#34; }, { name = &#34;Underline&#34;, style = &#34;underline&#34;, color = &#34;blue&#34; }, { name = &#34;Strike out&#34;, style = &#34;strikeout&#34;, color = &#34;red&#34; }, { name = &#34;Note&#34;, style = &#34;highlight&#34;, color = &#34;yellow&#34;, note = true }}</code> | What annotate offers, in order: each has a name, which :annotate takes too, a style (highlight, underline or strikeout; highlight unless given), a color (#RRGGBB or yellow, green, blue, red, orange, purple) and note, true to open a note on what it marks. |
| <code>anti_aliasing</code> | integer | <code>8</code> | MuPDF antialiasing level from 0 through 8. |
| <code>auto_reload</code> | boolean | <code>true</code> | Reload the document when its file changes on disk. |
| <code>auto_reload_delay_ms</code> | integer | <code>200</code> | Milliseconds a changed file must stay unwritten before it reloads, so a file being written reloads once. |
| <code>autosave</code> | boolean | <code>false</code> | Save annotations and form values into the PDF as they are made, rather than on :write. A remote document is still saved only by :write. |
| <code>autoscroll_max_speed</code> | number | <code>20000</code> | Fastest autoscroll speed in pixels per second, however far the pointer is from the anchor; 0 or less removes the limit. |
| <code>autoscroll_speed_factor</code> | number | <code>1</code> | Multiplier for autoscroll speed at every pointer distance from the anchor, up to autoscroll_max_speed; clamped to at least 0.01. |
| <code>check_updates</code> | boolean | <code>true</code> | Check GitHub for a newer release as onon starts, at most once a day, and say so if there is one. With this off, onon only checks when asked to, as by :check-updates and :install-update. |
| <code>completion_max_items</code> | integer | <code>10</code> | Maximum command-completion rows. |
| <code>copy_on_select</code> | boolean | <code>true</code> | Copy selected text to the clipboard when the mouse selection is released. |
| <code>dual_page</code> | boolean | <code>false</code> | Start in dual-page mode. |
| <code>editor</code> | string | <code>&#34;&#34;</code> | Command that edit_in_editor opens the text being typed with, and open_config the config, such as `code --wait {file}`, {file} being the file to edit, at the end if not given. An editor that runs in a terminal needs the terminal's own command, such as `ghostty -e nvim {file}`, or on macOS `open -na Ghostty --args -e /opt/homebrew/bin/nvim {file}`. Empty for the system's text editor. |
| <code>first_page_offset</code> | boolean | <code>true</code> | Treat the first page as a standalone cover in dual-page mode. |
| <code>fit_mode</code> | string | <code>&#34;page&#34;</code> | Initial fit mode: page, width, height, or manual. |
| <code>hint_chars</code> | string | <code>&#34;asdfghjkl&#34;</code> | Characters used for link hint labels, in order of preference. |
| <code>http_headers</code> | table | <code>{}</code> | Headers sent when fetching remote documents, by host, host:port or *.domain, such as an API token; :set shows only their names. |
| <code>invert_scroll</code> | table | <code>{ mouse = false, trackpad = false }</code> | Invert horizontal and vertical wheel scrolling for selected inputs; true or false sets both, and a table updates only the mouse and trackpad fields it names. |
| <code>jump_list_max</code> | integer | <code>100</code> | Maximum places a jump list keeps, the oldest dropped first; 0 keeps them all. |
| <code>link_preview</code> | boolean | <code>true</code> | Preview the destination of an internal link after hovering it briefly. |
| <code>link_preview_delay_ms</code> | integer | <code>400</code> | Milliseconds to hover an internal link, or an annotation with a note, before its preview appears. |
| <code>link_schemes</code> | table | <code>{&#34;http&#34;, &#34;https&#34;, &#34;mailto&#34;}</code> | URI schemes that document links may open externally; other links only show their target. |
| <code>loading_indicator</code> | boolean | <code>true</code> | Animate a loading indicator on pages still rendering for the first time. |
| <code>max_zoom</code> | number | <code>8</code> | Maximum manual zoom scale. |
| <code>menus</code> | table | <code>{}</code> | Where onon's own menus sit, by name, such as { outline = { anchor = "left", width = "40%" } }: each takes width and height, the most of the window it takes, in logical pixels or a percentage, and anchor, as views do, or beside, for a menu opened over another, beside the row it was opened from, as keybind_keys and printers are unless set. Menus: annotation, annotations, choice, colors, help, jumps, keybind_keys, keybinds, matches, options, outline, print, printers, recent, tabs, themes. |
| <code>min_zoom</code> | number | <code>0.5</code> | Minimum manual zoom scale. |
| <code>mouse_text_select</code> | boolean | <code>true</code> | Enable text selection with the left mouse button. |
| <code>mupdf_store_mb</code> | integer | <code>256</code> | MuPDF cache for fonts and decoded images in MiB, cut to a quarter once the view has been still for ten seconds; applies to newly opened documents. |
| <code>native_tabs</code> | boolean | <code>false</code> | On macOS, use the system's window tabs, as other Mac apps do, with Merge All Windows and the tab bar's +, whatever the tab_bar options say; by default onon draws its own tab bar, as on other systems. Restart onon for a change to take effect. |
| <code>note_preview</code> | boolean | <code>true</code> | Show an annotation's note after hovering it briefly, and on going to it. |
| <code>open_documents</code> | string | <code>&#34;tab&#34;</code> | Where a document the system sends a running onon, such as from Finder or `open`, or one dropped on the window, opens: tab, in a new tab; window, in a new window; or replace, in place of the document shown. A window with no document takes it whichever is set. Of several documents named on the command line, the first is shown and the rest open in tabs beside it, or with window in windows of their own. |
| <code>open_in_new_window</code> | boolean | <code>false</code> | Deprecated; use open_documents, true being "window" and false "replace". |
| <code>outline_height_percent</code> | integer | <code>80</code> | Outline overlay height as a percentage of the window. |
| <code>outline_initial_depth</code> | integer | <code>1</code> | Outline levels expanded when the outline opens. |
| <code>outline_width_percent</code> | integer | <code>70</code> | Most of the window the outline overlay takes, as a percentage of its width; the outline is narrower when its entries are. |
| <code>overview_gap</code> | integer | <code>16</code> | Gap in pixels between the page overview's cells. |
| <code>overview_max_columns</code> | integer | <code>12</code> | Most columns the page overview shows, whether fitted to the window or set with zoom_out. |
| <code>overview_thumb_width</code> | integer | <code>220</code> | Width in pixels the page overview aims to show each page at, which sets how many columns fit. |
| <code>page_cache_memory_mb</code> | integer | <code>256</code> | Maximum memory in MiB for cached page renders, cut to a quarter once the view has been still for ten seconds; 0 disables the limit. |
| <code>page_cache_size</code> | integer | <code>0</code> | Deprecated and ignored; the cache is bounded by page_cache_memory_mb. |
| <code>page_gap</code> | integer | <code>0</code> | Vertical gap between pages; aliases page_gap_vertical. |
| <code>page_gap_horizontal</code> | integer | <code>0</code> | Horizontal gap between pages in a spread. |
| <code>page_gap_vertical</code> | integer | <code>0</code> | Vertical gap between page rows. |
| <code>pinch_sensitivity</code> | number | <code>1</code> | Trackpad pinch zoom sensitivity; 1 preserves the gesture scale. |
| <code>prompt_history_max</code> | integer | <code>100</code> | Maximum entries kept in each of the command and search prompt histories; 0 keeps none. |
| <code>prompts</code> | table | <code>{}</code> | Where prompts sit, by name, such as { command = { anchor = "center", width = "50%" } }: each is "bar", in the status bar as by default, or a box of its own with an anchor, as views take, centred if not given, and a width in logical pixels or a percentage, half the window if not given. note and field, a form's, sit where prompt does unless given, and in a box they take more than one line. Prompts: command, field, go_to, note, password, prompt, search. |
| <code>recent_files_max</code> | integer | <code>20</code> | Maximum recent files retained and displayed. |
| <code>render_mode</code> | string | <code>&#34;continuous&#34;</code> | Initial render mode: continuous or single. |
| <code>render_oversample</code> | number | <code>1</code> | Render scale multiplier; values above 1 supersample. |
| <code>render_threads</code> | integer | <code>0</code> | Page rendering threads; 0 picks one per core up to 4, leaving a core free. Applies to newly opened documents. |
| <code>renderer</code> | string | <code>&#34;auto&#34;</code> | Renderer SDL draws with, read when onon starts: "auto" for SDL's own choice, or with shaders on its GPU renderer where that can start, "gpu" for the GPU renderer (Vulkan, Metal or Direct3D 12), or one of SDL's drivers, such as "vulkan", "opengl", "metal", "direct3d11" or "software". One that cannot start falls back to "auto"; SDL_RENDER_DRIVER in the environment overrides it. |
| <code>restore_tabs</code> | boolean | <code>true</code> | Open the tabs the window had when onon last closed with several, when it starts with no document named, each loaded when first shown. |
| <code>scroll_off</code> | integer | <code>1</code> | Minimum number of rows kept visible above and below the selected item in UI menus, like Vim's scrolloff. |
| <code>scroll_step</code> | integer | <code>64</code> | Keyboard and mouse scroll distance in pixels. |
| <code>select_text_start</code> | string | <code>&#34;top&#34;</code> | Where select_text and the like put the cursor on the page: top, at the first line on screen; middle, at the line nearest the middle of the view; or pointer, at the text nearest the mouse pointer, or as top with the pointer off the page. The current search match, if it is on screen, comes before any of them. |
| <code>sequence_timeout_ms</code> | integer | <code>700</code> | Maximum delay between keys in a binding sequence. |
| <code>session_database</code> | boolean | <code>true</code> | Persist per-document view state, marks, and recent files. |
| <code>shader_fps</code> | integer | <code>30</code> | Most frames a second a theme's shader that reads iTime animates at while the window has focus; each frame draws the whole window again, so fewer cost less. 0 holds shaders still. A hidden, minimised or covered window animates none. |
| <code>shader_fps_unfocused</code> | integer | <code>0</code> | Most frames a second shaders animate at while the window does not have focus; 0 holds them still until it does. |
| <code>shaders</code> | boolean | <code>false</code> | Experimental: run themes' GLSL shaders. They run only on SDL's GPU renderer, which renderer "auto" then uses where it can start, so it is read when onon starts; with it off, elements are drawn without their shaders. |
| <code>smooth_scroll</code> | table | <code>{ mouse = true, trackpad = true, keyboard = true }</code> | Animate scrolling for selected inputs; assignments update only specified mouse, trackpad, and keyboard fields. |
| <code>smooth_scroll_dampening</code> | number | <code>0.8</code> | Catch-up factor for smooth scrolling per animation frame; higher values are more responsive and less damped; clamped to 0.01 through 1. |
| <code>smooth_zoom</code> | table | <code>{ mouse = true, trackpad = true, keyboard = true }</code> | Animate zooming for selected inputs; assignments update only specified mouse, trackpad, and keyboard fields. |
| <code>smooth_zoom_dampening</code> | number | <code>0.8</code> | Catch-up factor for smooth zooming per animation frame; higher values are more responsive and less damped; clamped to 0.01 through 1. |
| <code>spread_gap</code> | integer | <code>0</code> | Horizontal spread gap; aliases page_gap_horizontal. |
| <code>status_bar_left</code> | string | <code>&#34;{modified}{message}&#34;</code> | Left status bar template. |
| <code>status_bar_order</code> | integer | <code>10</code> | Where the status bar sits among the bars and docked views along the window's edges, as tab_bar_order says; lower is nearer the edge. |
| <code>status_bar_right</code> | string | <code>&#34;{document}  {label}/{total}  {zoom}&#34;</code> | Right status bar template. |
| <code>status_bar_visible</code> | boolean | <code>true</code> | Show the status bar. |
| <code>tab_bar_drag_space</code> | number | <code>48</code> | Logical pixels kept clear at the end of a tab bar in the title row, however many tabs there are, to drag the window by; 0 for none. |
| <code>tab_bar_order</code> | integer | <code>20</code> | Where the tab bar sits among the bars and docked views along the window's edges: each takes its side of what those of lower order leave. The status bar is 10 and docked views 30 unless they say, so by default a tab bar at the bottom sits above the status bar, and one at the left stops at it. |
| <code>tab_bar_position</code> | string | <code>&#34;title&#34;</code> | Where onon draws its tab bar: title, along the top in the row of the window's buttons (on Linux, where the system draws the title bar, as top); top, in a row of its own below them; bottom; left; or right. native_tabs = true on macOS sets it aside for the system's tabs. |
| <code>tab_bar_resizable</code> | boolean | <code>true</code> | Let the pointer drag the inner edge of a tab bar at the left or right to resize it. |
| <code>tab_bar_visible</code> | string | <code>&#34;auto&#34;</code> | When onon's tab bar shows: auto, while the window has more than one tab; always; or never, which turns tabs off: what would open in a new tab opens in a new window instead, a file dropped on the window replaces its document, and no tabs are restored, as before onon had tabs. true is always and false never. toggle_tab_bar and :tabbar only show or hide the bar of a window, its tabs kept. |
| <code>tab_drag</code> | boolean | <code>true</code> | Let the pointer drag tabs in onon's tab bar to reorder them. |
| <code>tab_width</code> | string|number | <code>&#34;fit&#34;</code> | How wide tabs are: fit, each as wide as its name; fill, sharing the bar's width equally; or a width in logical pixels or as a percentage of the window's, such as 160 or "20%". Tabs keep between the tab element's min_width and max_width, but for fill, which keeps only min_width. A bar at the left or right is as wide as its tabs: the width given, or with fit and fill, max_width; dragging its inner edge resizes it. |
| <code>trim_margins</code> | boolean | <code>false</code> | Lay pages out by their content, trimming blank margins. |
| <code>trim_padding</code> | integer | <code>8</code> | Margin in points kept around a page's content when trimming margins. |
| <code>zoom_step</code> | number | <code>1.15</code> | Factor zoom_in multiplies the zoom by, and zoom_out divides it by; above 1. |

## Theme

The theme is everything about how the viewer looks: its colours, UI font and the shape of its panels. Assign it as one table, so a theme can be shared as a single table:

```lua
onon.theme = {
  base = "birch",  -- start from a built-in theme; the default is moss
  accent = "#335533",
  alt = { accent = "#88aa88" },
  font = { family = "Iosevka", size = 14 },
}
```

`require` searches the configuration file's directory first, so a theme can live in a file of its own beside `config.lua`. Have it return its table, as `themes/forest.lua` holding `return { accent = "#2f5d3a" }`, and apply it with `onon.theme = require("themes.forest")`; dots in the name are directories, and `require("forest")` would load `forest.lua`.

`:theme` lists the built-in themes and the theme files, each named for its file: those in `themes/` beside `config.lua`, then those in each directory plugins are searched for with `themes` in place of `plugins`, as `/usr/lib/onon/themes` and `~/.config/onon/themes` on Linux. Directories under each of them are searched too, so a theme can be kept in a directory of its own with the shaders and images it draws with, as `themes/liquid/liquid.lua` beside `liquid.glsl`. Where two directories have a file of the same name, the first wins, and within one the file nearest it. `:theme` shows each one as it is selected: Enter keeps it, Esc puts back the theme before, and `:theme <name>` switches straight to one. A file named for a built-in theme is left out. The theme chosen is remembered and applied before `config.lua` runs, so what `config.lua` changes field by field, as `onon.theme.accent = "#335533"` does, changes the chosen theme too; assigning `onon.theme` whole replaces it, and `:theme` then says that a theme it picks lasts only until onon restarts.

Fields left out keep the base theme's values. Assign a preset by name with `onon.theme = "birch"`, or a single field with `onon.theme.accent = "#335533"`; at runtime use `:set theme=birch` or `:set theme.accent=#335533`. Built-in themes: `birch`, `classic`, and `moss`. `onon.themes.<name>` gives a copy of one to change. Fields and element properties this version does not know are skipped with a warning, so a theme written for a newer version still loads; `:set` refuses them.

Colours are `"#RRGGBB"` or `{ r, g, b }`. The `alt` table holds the colours used in alternate-color mode, toggled with `:colors`, and has the same colour fields as the theme. The `font` table picks the UI font; with neither `family` nor `path` set it is the system's interface font.

| Field | Type | Default | Description |
|---|---|---|---|
| <code>background</code> | color | <code>&#34;#e6e4dd&#34;</code> | Canvas behind the pages. |
| <code>page</code> | color | <code>&#34;#ffffff&#34;</code> | Paper of pages still rendering. |
| <code>foreground</code> | color | <code>&#34;#2a2e29&#34;</code> | UI text. |
| <code>muted</code> | color | <code>&#34;#737a70&#34;</code> | Secondary UI text, such as menu details and the right of the status bar. |
| <code>accent</code> | color | <code>&#34;#4d7044&#34;</code> | Prompts, link hints, headings, the selected menu row's ribbon and the overview's selected page. |
| <code>panel</code> | color | <code>&#34;#fbfaf7&#34;</code> | Background of menus, completion and other panels. |
| <code>border</code> | color | <code>&#34;#d5d2c9&#34;</code> | Hairlines around panels and above the status bar. |
| <code>status_bar</code> | color | <code>&#34;#f1f0eb&#34;</code> | Status bar background. |
| <code>selection</code> | color | <code>&#34;#bfd9a9&#34;</code> | Highlight of selected text. |
| <code>search</code> | color | <code>&#34;#f2dc8c&#34;</code> | Highlight of search matches. |
| <code>search_current</code> | color | <code>&#34;#eaa660&#34;</code> | Highlight of the current search match. |
| <code>hint_foreground</code> | color | <code>&#34;#fbfaf7&#34;</code> | Text of link hints, set on the accent. |
| <code>presentation</code> | color | <code>&#34;#0f110f&#34;</code> | Background around the page in presentation mode. |
| <code>alt.background</code> | color | <code>&#34;#121412&#34;</code> | Canvas behind the pages in alternate-color mode. |
| <code>alt.page</code> | color | <code>&#34;#1f2420&#34;</code> | Paper of pages still rendering, and of pages recoloured in alternate-color mode. |
| <code>alt.foreground</code> | color | <code>&#34;#d9dfd4&#34;</code> | UI text, and the ink of pages recoloured in alternate-color mode. |
| <code>alt.muted</code> | color | <code>&#34;#8b9487&#34;</code> | Secondary UI text, such as menu details and the right of the status bar in alternate-color mode. |
| <code>alt.accent</code> | color | <code>&#34;#9dc48b&#34;</code> | Prompts, link hints, headings, the selected menu row's ribbon and the overview's selected page in alternate-color mode. |
| <code>alt.panel</code> | color | <code>&#34;#232823&#34;</code> | Background of menus, completion and other panels in alternate-color mode. |
| <code>alt.border</code> | color | <code>&#34;#363c35&#34;</code> | Hairlines around panels and above the status bar in alternate-color mode. |
| <code>alt.status_bar</code> | color | <code>&#34;#1c1f1c&#34;</code> | Status bar background in alternate-color mode. |
| <code>alt.selection</code> | color | <code>&#34;#4f6b45&#34;</code> | Highlight of selected text in alternate-color mode. |
| <code>alt.search</code> | color | <code>&#34;#7a6a32&#34;</code> | Highlight of search matches in alternate-color mode. |
| <code>alt.search_current</code> | color | <code>&#34;#9a6430&#34;</code> | Highlight of the current search match in alternate-color mode. |
| <code>alt.hint_foreground</code> | color | <code>&#34;#1c1f1c&#34;</code> | Text of link hints, set on the accent in alternate-color mode. |
| <code>alt.presentation</code> | color | <code>&#34;#0f110f&#34;</code> | Background around the page in presentation mode in alternate-color mode. |
| <code>font.family</code> | string | <code>&#34;&#34;</code> | Installed UI font family; empty uses the system interface font, such as SF on macOS or Segoe UI on Windows. |
| <code>font.path</code> | string | <code>&#34;&#34;</code> | UI font file; overrides font.family, font.style and font.weight. |
| <code>font.size</code> | integer | <code>13</code> | UI font size in logical pixels, scaled up on high-density displays. |
| <code>font.weight</code> | font-weight | <code>400</code> | UI font weight as CSS number 100-900 or alias such as normal, medium, semibold, bold, or black. |
| <code>font.style</code> | string | <code>&#34;normal&#34;</code> | UI font style: normal, italic, or oblique. |
| <code>radius</code> | integer | <code>3</code> | Corner radius of panels, menu rows and the status pill in logical pixels; 0 gives square corners. |
| <code>padding</code> | integer | <code>8</code> | Space around UI text in menu rows, panels and the status bar, in logical pixels. |
| <code>shadow</code> | boolean | <code>true</code> | Draw a soft shadow under floating panels. |
| <code>status_bar_style</code> | string | <code>&#34;bar&#34;</code> | Status bar layout: bar along the bottom of the window, or pill, floating over the page. |
| <code>status_bar_padding</code> | integer | <code>10</code> | Horizontal status bar padding in logical pixels. |
| <code>tab_bar_style</code> | string | <code>&#34;bar&#34;</code> | Tab bar layout: bar, along the window's edge, or pill, tabs floating over the page as pills. |
| <code>motion.scale</code> | number | <code>1</code> | Speed of every animation: 1 as given, 2 twice as slow, 0 for no motion at all. |
| <code>motion.force_reduced</code> | boolean | <code>false</code> | Use reduced motion whether or not the OS asks for less motion. |
| <code>motion.panel</code> | motion | <code>&#34;fade 120ms ease-out&#34;</code> | Menus, panels, completion and a prompt's box opening and closing. A slide comes in from the side the view is anchored to. A view given another size glides to it in the time it takes to open. |
| <code>motion.rows</code> | motion | <code>&#34;none&#34;</code> | A list's rows as its view opens and closes, one after another with stagger. |
| <code>motion.selection</code> | motion | <code>&#34;glide 80ms ease-out&#34;</code> | The selected row's highlight moving to another row: glide moves it there, other tracks bring the new one in and take the old one out. keys, set by name, is its move when the pointer did not make it, as change unless set; press, its tracks as Enter or the pointer holds it down, and the row is then chosen as they are let go. |
| <code>motion.overview_selection</code> | motion | <code>&#34;glide 80ms ease-out&#34;</code> | The outline round the overview's selected page moving to another, as selection does, keys too. |
| <code>motion.prompt</code> | motion | <code>&#34;glide 100ms ease-out&#34;</code> | The sides of the status bar growing and shrinking with their text, as a pill does when a prompt opens or a message comes; only its timing, glide and stretch count, a stretch thinning a side as it grows fast and swelling it as a spring brings it back. |
| <code>motion.message</code> | motion | <code>&#34;fade 150ms ease-out&#34;</code> | Status messages coming in, and going once cleared. |
| <code>motion.cursor</code> | motion | <code>&#34;glide 50ms ease-out&#34;</code> | The text cursor moving, as selection does. |
| <code>motion.edges</code> | motion | <code>&#34;slide 160ms ease-out&#34;</code> | The status bar, tab bar and docked views coming in along the window's edges as they are shown and going as they are hidden, the page moving with them only where it must. The timing moves the page; the tracks follow it, a slide by default. A stretch stretches them a little the way they go, thinning them across, and swells them as a spring brings them back. |
| <code>motion.title_bar</code> | motion | <code>&#34;fade 160ms linear&#34;</code> | The window's buttons over the page appearing as the pointer reaches the top of the window. |
| <code>motion.tab_selection</code> | motion | <code>&#34;glide 120ms ease-out&#34;</code> | The shown tab's highlight moving to the tab shown next, as selection does: glide moves it there, each tab's own box clearing as it passes over, and other tracks bring the new one in and take the old one out. press, set by name, is a tab held down by the pointer, shown as it is let go. |
| <code>motion.hover</code> | motion | <code>&#34;fade 100ms ease-out&#34;</code> | A tab taking its hovered look as the pointer comes onto it, and losing it as the pointer goes; only its timing counts. |
| <code>motion.document</code> | motion | <code>&#34;fade 120ms ease-out&#34;</code> | The document going as another tab's is shown, the new one coming in under it: its tracks move the one before out, towards the start of the bar when the tab shown next is after it, and the new one in from the other side; fades only the one before. |
| <code>motion.reduced</code> | string | <code>&#34;fade&#34;</code> | The motion while motion is reduced: fade, the motion with only its fades; none; full, the motion as it is; or a motion table, over base. |
| <code>motion.reduced.base</code> | string | <code>&#34;fade&#34;</code> | What reduced motion starts from: fade, the motion with only its fades; none; or full, the motion as it is. |
| <code>motion.reduced.scale</code> | number | <code>nil</code> | Speed of every animation while motion is reduced; the motion's scale unless set. |

### Motion

The `motion` table sets how the UI moves. Each thing that moves is a target, with an animation for each moment it moves at: `enter` as it comes, `exit` as it goes, or `change` as it moves to another place, as the selection does. By default everything moves, briefly: the selection, the cursor and the sides of the status bar glide to where they go, menus and messages fade in and out, and the bars and docked views slide in and out along the edges.

```lua
onon.theme.motion = {
  panel = { enter = "fade rise zoom 160ms ease-out", exit = "fade 90ms" },
  rows = { enter = "fade x:-6px 120ms ease-out stagger:15ms" },
  selection = "crossfade 80ms",
  message = "fade slide from:left 200ms spring(220, 22)",
  edges = "240ms cubic-bezier(0.22, 1, 0.36, 1)",
}
```

An animation written as text is a list of words in any order: effects and tracks, a duration and then a delay, an easing, and `delay:`, `stagger:`, `stretch:` and `from:`. `"none"` turns it off. Written with no effects or tracks, as `"140ms ease-out"`, it changes only the timing and keeps the effects it had; a duration without an easing eases as CSS does by default, with `ease`. Set for a target, it is that target's animation at each of its moments; a table of `enter`, `exit` or `change` sets them one at a time.

| Word | Meaning |
|---|---|
| `fade`, `crossfade` | Opacity from 0. |
| `rise`, `drop` | Up from 12px below, or down from 12px above. |
| `zoom`, `pop` | Scale from 0.95, or from 0.8. |
| `slide` | In from out of the window, on its side: the side a view is anchored to (from below for one in the middle), the edge a bar lines, or the left for rows. |
| `wipe` | Uncovered from its side. |
| `glide` | For a change: moves the thing itself to where it goes. Without it, the new one comes in with the tracks and the old one goes. |
| `opacity:v`, `x:v`, `y:v`, `scale:v`, `slide:v`, `clip:v` | A track: the value while hidden, from which it comes in and to which it goes out. `x`, `y` and `slide` are lengths, in px or in % of the thing's own size; `slide:auto` goes out of the window, and `slide:left` goes towards a side. `clip` is how much is cut away, from 0 to 1. `from>to`, as `opacity:0.5>1`, moves from one to the other either way. |
| `from:side` | The side `slide` and `wipe` go to: `top`, `bottom`, `left` or `right`. |
| `140ms`, `0.14s` | The duration; a second one is the delay. |
| `delay:40ms`, `stagger:15ms` | Wait before starting; for rows, each waits that much longer than the one before. |
| `stretch:40ms` | For a glide: the trailing edge sets off that much after the leading one, so the thing stretches as it goes, narrowing across as a drop of liquid does, and with a springy easing wobbles as it settles. The status bar's sides and what slides along the edges stretch and swell by it too, and something growing or shrinking, as with zoom, does so across first and down that much later, as a bubble does. |
| easings | `linear`, `ease`, `ease-in`, `ease-out`, `ease-in-out`, `cubic-bezier(x1, y1, x2, y2)`, `steps(n)`, or `spring(stiffness, damping)`, a spring that settles over the duration and overshoots when damping is low. |

As a table, an animation has `duration`, `delay`, `stagger` and `stretch` (milliseconds, or text such as `"140ms"`), `easing` (text, or a Lua function from the time through the change, 0 to 1, to how far it is), `glide`, `effect` (text, as above), `from`, and its tracks, each a value as written after its name, `{ from, to }`, or a table with its own `duration`, `delay`, `easing` and `side`:

```lua
onon.theme.motion.panel = {
  enter = {
    opacity = 0,
    y = "16px",
    scale = { 0.9, 1, duration = 320, easing = "spring(170, 18)" },
    duration = 160,
    easing = function(t) return 1 - (1 - t) ^ 3 end,
  },
  exit = "fade 90ms",
}
```

Targets: `panel` (enter, exit), `rows` (enter, exit), `selection` (change), `overview_selection` (change), `prompt` (change), `message` (enter, exit), `cursor` (change), `edges` (enter, exit), `title_bar` (enter, exit), `tab_selection` (change), `hover` (enter, exit), `document` (change). What each moves is in the table above.

`reduced` is the motion used instead when the OS asks for less motion, as macOS's Reduce motion or GNOME's animations switch do, or `force_reduced` is true. It is `"fade"` by default: the motion with only its fades, so nothing glides, slides or grows and the bars and the page do not move. `"none"` is no motion and `"full"` the motion as it is. A table is a whole motion table of its own, over its `base`, `fade` unless it says; what it leaves out comes from the base:

```lua
onon.theme.motion.reduced = {
  base = "none",
  panel = "fade 80ms",
  selection = "crossfade 60ms",
  scale = 1,
}
```

A view can move its own way: `onon.ui.create` takes `motion`, as a target's animation for its panel, or a table of `enter` and `exit` for the panel and `panel`, `rows`, `selection` and `cursor` for what moves in it. A draw function can move its own values with `canvas:animate(key, target [, animation])`, which returns where the value named `key` is on its way to `target`, gliding as the animation's timing says, `"200ms ease-out"` unless given.

### Elements

Each piece of the UI is an element with a style of its own, which the theme's `elements` table changes. The fields above still shape every element: an element's style starts from the theme's `radius`, `padding`, `shadow` and `status_bar_style`, and from the element it inherits from, and the properties set here go over that.

```lua
onon.theme = {
  elements = {
    panel = { radius = 12, shadow = "0 8 24 shadow" },
    row_selected = { fill = "accent", text = "panel" },
    status_left = { shape = "pill" },
  },
}
```

Set one property with `onon.theme.elements.panel.radius = 12`, or at runtime with `:set theme.elements.panel.radius=12`. Reading a property gives the value in effect, and assigning `nil` returns it to its default. The `status_bar_style` field picks the defaults of `status`, `status_left` and `status_right`: `bar` lays a bar along the bottom of the window, and `pill` floats a pill for each side over the page.

Colours name a palette colour, which follows the color mode, or are `"#RRGGBB"`, `"#RRGGBBAA"` or `"none"`; any can be followed by an opacity percentage, as `"accent/16"`. The name `shadow` is black at the strength shadows need over the background. Lengths are logical pixels, scaled on high-density displays.

| Property | Type | Description |
|---|---|---|
| <code>shape</code> | shape | "rect", with corners rounded by radius; "pill", with round ends; SVG-like path data; or a function(path, w, h) drawing the path. See [Shapes](#shapes). |
| <code>radius</code> | corners | Corner radius of a rect in logical pixels: one number, or { top_left, top_right, bottom_right, bottom_left }. |
| <code>fill</code> | color | Colour of the box; "none" for no box. |
| <code>border.width</code> | number | Width of the border inside the box's edge in logical pixels; 0 for none. |
| <code>border.color</code> | color | Colour of the border. |
| <code>border.sides</code> | sides | Sides the border is drawn on: "all", or some of "top", "right", "bottom" and "left". |
| <code>shadow</code> | shadow | Shadows under the box: false; true for the default; { x, y, blur, spread, color }, or a list of them; or CSS box-shadow text such as "0 3 8 shadow, 0 1 2 shadow/50". |
| <code>opacity</code> | number | Opacity of the whole element, from 0 to 1. |
| <code>text</code> | color | Colour of the text. |
| <code>secondary</code> | color | Colour of secondary text, such as a row's detail. |
| <code>bold</code> | boolean | Draw the text in the heavier heading weight. |
| <code>padding</code> | insets | Space between the box's edges and its contents in logical pixels: one number, { vertical, horizontal }, or { top, right, bottom, left }. |
| <code>margin</code> | insets | Space around the box in logical pixels, written as padding is. |
| <code>width</code> | number | Width in logical pixels. |
| <code>min_width</code> | number | The narrowest the element may be, in logical pixels. |
| <code>max_width</code> | number | The widest the element may be, in logical pixels; 0 for no limit. |
| <code>gap</code> | number | Space between the element's parts in logical pixels. |
| <code>floating</code> | boolean | Float over the page rather than take space from it. |
| <code>shader</code> | string | File of a GLSL shader drawn in the box, under its fill, with what is behind the box to draw from; beside the theme's file unless absolute, and "" for none. See [Shaders](#shaders). |
| <code>draw</code> | function | A function(canvas, box, state) that draws the box in place of the default drawing. See [Drawing](#drawing). |

Every element starts from `shape = "rect", radius = 0, fill = "none", border = { width = 0, color = "border", sides = "all" }, shadow = "none", opacity = 1, text = "foreground", secondary = "muted", bold = false, padding = 0, margin = 0, width = 1, min_width = 0, max_width = 0, gap = 0, floating = false, shader = "", draw = nil`. The elements, with what their styles change from that in the default theme:

| Element | Description | Properties | Default style |
|---|---|---|---|
| <code>panel</code> | Menus and other floating panels. Its padding surrounds a menu's header and rows. | shape, radius, fill, border, shadow, opacity, shader, draw, padding | <code>radius = 3, fill = &#34;panel&#34;, border = { width = 1 }, shadow = &#34;0 2 1 0 shadow&#34;, padding = { 0, 0, 8, 0 }</code> |
| <code>completion</code> | The completion panel above the prompt. Its padding surrounds its rows. Starts from <code>panel</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, padding | <code>radius = 3, fill = &#34;panel&#34;, border = { width = 1 }, shadow = &#34;0 2 1 0 shadow&#34;, padding = { 4, 0 }</code> |
| <code>header</code> | A menu's title, a line of text with its padding around it. Its secondary colour is for the count or query after the title, set off by gap. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding, gap | <code>radius = { 3, 3, 0, 0 }, border = { width = 1, sides = &#34;bottom&#34; }, bold = true, padding = { 4, 14 }, gap = 8</code> |
| <code>row</code> | A row of a menu or of completion. Its secondary colour is for key bindings and the detail on the right. Its padding above and below sets the height of rows. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>padding = { 4, 14 }</code> |
| <code>row_selected</code> | The selected row. Starts from <code>row</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>fill = &#34;accent/10&#34;, border = { width = 3, color = &#34;accent&#34;, sides = &#34;left&#34; }, padding = { 4, 14 }</code> |
| <code>row_disabled</code> | A row that cannot be chosen. Starts from <code>row</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>text = &#34;muted&#34;, padding = { 4, 14 }</code> |
| <code>heading</code> | A section title among a menu's rows. Starts from <code>row</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>text = &#34;accent&#34;, bold = true, padding = { 4, 14 }</code> |
| <code>button</code> | A button in a menu, such as the keybind menu's Add a key…. Starts from <code>row</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>radius = 3, text = &#34;accent&#34;, bold = true, padding = { 4, 14 }</code> |
| <code>scrollbar</code> | The thumb of a menu's scrollbar; margin.right sets it off the panel's edge. | shape, radius, fill, border, shadow, opacity, shader, draw, width, margin | <code>shape = &#34;pill&#34;, fill = &#34;muted/56&#34;, margin = { 0, 5, 0, 0 }, width = 4</code> |
| <code>swatch</code> | A colour sample before a row's text, gap before the text. | shape, radius, fill, border, shadow, opacity, shader, draw, gap | <code>radius = 1.5, border = { width = 1 }, gap = 8</code> |
| <code>status</code> | The status bar as a whole: margin sets it off the window's edges, gap between its sides, and floating draws it over the page instead of below it. | shape, radius, fill, border, shadow, opacity, shader, draw, margin, gap, floating | <code>fill = &#34;status_bar&#34;, border = { width = 1, sides = &#34;top&#34; }</code> |
| <code>status_left</code> | The left of the status bar, holding messages and prompts. Its padding above and below sets the bar's height. | shape, radius, fill, border, shadow, opacity, shader, draw, text, padding | <code>padding = { 4, 10 }</code> |
| <code>status_right</code> | The right of the status bar; the sides of its padding set its text in. Starts from <code>status_left</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, padding | <code>text = &#34;muted&#34;, padding = { 4, 10 }</code> |
| <code>prompt</code> | A prompt's prefix, such as : or /. | text | <code>text = &#34;accent&#34;</code> |
| <code>prompt_box</code> | A prompt in a box of its own, where the prompts option places it away from the status bar. Its padding surrounds its line of text. Starts from <code>panel</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, padding | <code>radius = 3, fill = &#34;panel&#34;, border = { width = 1 }, shadow = &#34;0 2 1 0 shadow&#34;, padding = { 6, 14 }</code> |
| <code>cursor</code> | The text cursor in a prompt. | shape, radius, fill, border, shadow, opacity, shader, draw, width | <code>fill = &#34;accent&#34;</code> |
| <code>input_selection</code> | Selected text in a prompt. | shape, radius, fill, border, shadow, opacity, shader, draw | <code>fill = &#34;accent/30&#34;</code> |
| <code>input</code> | A text field a plugin's view draws. Its secondary colour is for the placeholder. Starts from <code>row</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>radius = 1.5, fill = &#34;background&#34;, border = { width = 1 }, padding = { 4, 6 }</code> |
| <code>input_focused</code> | The text field typing goes to. Starts from <code>input</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>radius = 1.5, fill = &#34;background&#34;, border = { width = 1, color = &#34;accent&#34; }, padding = { 4, 6 }</code> |
| <code>button_focused</code> | A button a plugin's view draws, under the pointer or with the keys, which Space or Enter clicks. Starts from <code>button</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>radius = 3, fill = &#34;accent/10&#34;, text = &#34;accent&#34;, bold = true, padding = { 4, 14 }</code> |
| <code>check</code> | The mark in a checked check box, drawn in the box; a check box's box is an input. | shape, radius, fill, border, shadow, opacity, shader, draw | <code>radius = 0.75, fill = &#34;accent&#34;</code> |
| <code>hint</code> | A link hint label. Its secondary colour is for the letters already typed. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>radius = 1.5, fill = &#34;accent&#34;, text = &#34;hint_foreground&#34;, secondary = &#34;hint_foreground/55&#34;, bold = true, padding = { 2, 5 }</code> |
| <code>overview_selection</code> | The outline around the overview's selected page; padding is its distance from the page. | shape, radius, fill, border, shadow, opacity, shader, draw, padding | <code>radius = 3, border = { width = 2.5, color = &#34;accent&#34; }, padding = 3</code> |
| <code>link_preview</code> | The popup previewing a link's target, a rect with corners rounded by its radius. Its fill and shader show while the page renders, and around the page where padding insets it. | radius, fill, border, shadow, opacity, padding, shader, draw | <code>radius = 3, fill = &#34;page&#34;, border = { width = 1 }, shadow = &#34;0 2 1 0 shadow&#34;</code> |
| <code>title_bar</code> | Behind the window buttons onon draws where the system draws no title bar, as on Windows. Its text colour draws the buttons' symbols. | shape, radius, fill, border, shadow, opacity, shader, draw, text | <code>fill = &#34;status_bar&#34;</code> |
| <code>title_button</code> | A window button under the pointer, drawn a little fainter while pressed. | shape, radius, fill, border, shadow, opacity, shader, draw, text | <code>fill = &#34;foreground/15&#34;</code> |
| <code>title_close</code> | The close button under the pointer. Starts from <code>title_button</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text | <code>fill = &#34;#c42b1c&#34;, text = &#34;#ffffff&#34;</code> |
| <code>tab_bar</code> | onon's tab bar, where tab_bar_position puts it and tab_bar_visible shows it, wherever the system draws no tabs of its own. Its padding surrounds the tabs, margin sets it off the window's edges, gap is the space between tabs, and floating draws it over the page instead of beside it, as the status bar's does; a theme with tab_bar_style = "pill" floats its tabs as pills. In the title row, floating tabs sit their top margin below the window's top, or centred on the window's buttons if that is lower. Border sides and margins are given as for a bar at the top, and turn with the bar: its bottom is the side facing the document. | shape, radius, fill, border, shadow, opacity, shader, draw, padding, margin, gap, floating | <code>fill = &#34;status_bar&#34;, border = { width = 1, sides = &#34;bottom&#34; }</code> |
| <code>tab</code> | A tab in the tab bar, named for its document. Its secondary colour marks a tab with unsaved edits, and its padding sets the bar's height. min_width and max_width bound its width in a bar at the top or bottom; tab_width = "fill" ignores max_width. Its sides turn with the bar, as tab_bar's do. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding, min_width, max_width | <code>text = &#34;muted&#34;, secondary = &#34;accent&#34;, padding = { 4, 14 }, min_width = 90, max_width = 220</code> |
| <code>tab_selected</code> | The tab shown. Its box is drawn over the tabs, gliding from tab to tab as motion's tab_selection says, each tab's own box clearing where it covers it. Starts from <code>tab</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding, min_width, max_width | <code>fill = &#34;background&#34;, border = { width = 2, color = &#34;accent&#34;, sides = &#34;bottom&#34; }, secondary = &#34;accent&#34;, padding = { 4, 14 }, min_width = 90, max_width = 220</code> |
| <code>tab_hover</code> | A tab under the pointer, other than the tab shown, fading in and out as motion's hover says. Starts from <code>tab</code>. | shape, radius, fill, border, shadow, opacity, shader, draw, text, secondary, bold, padding | <code>fill = &#34;foreground/6&#34;, secondary = &#34;accent&#34;, padding = { 4, 14 }</code> |
| <code>loader</code> | The drops bouncing on a page still rendering; its box is the page. | fill, opacity, draw | <code>fill = &#34;muted&#34;</code> |
| <code>autoscroll_marker</code> | The marker where autoscroll started: its fill, its outline as its border, and its width. | fill, border, opacity, width, draw | <code>fill = &#34;#fafafad7&#34;, border = { width = 1.2, color = &#34;#282828e6&#34; }, width = 32</code> |
| <code>note_mark</code> | The mark where a page has a note, and, smaller, at the end of text marked with one. Its width, which is its height too, is in points of the page, so it grows with the page. | shape, radius, fill, border, shadow, opacity, shader, draw, width | <code>shape = &#34;M10%,0 H64% L90%,26% V100% H10% Z M27%,42% V52% H73% V42% Z M27%,64% V74% H60% V64% Z&#34;, fill = &#34;accent&#34;, width = 10</code> |
| <code>page_cursor</code> | The cursor on the page, over the character it is on, which shows through it. | shape, radius, fill, border, shadow, opacity, shader, draw | <code>fill = &#34;accent/63&#34;</code> |
| <code>page_selection</code> | Selected text on the page, its lines joined into one shape. Its fill is multiplied into light pages and added to dark ones, so the text stays sharp. Its corners share one radius, its border goes all round, and its left and top padding set both sides of it off the text. Text at a slant takes the fill alone. | radius, fill, border, opacity, shader, padding | <code>fill = &#34;selection&#34;</code> |
| <code>page</code> | Each page of the document, its fill showing until the page renders. Pages turned other than by quarter turns are drawn plain. | shape, radius, fill, border, shadow | <code>fill = &#34;page&#34;, shadow = &#34;0 2 1 0 shadow&#34;</code> |

#### Shapes

A `rect` has its corners rounded by `radius`, and a `pill` has round ends whatever its size. Any other shape is a path, given as SVG path data or drawn by a Lua function. The border is drawn inside the shape's edge, and shadows follow the shape.

Path data takes the commands `M`, `L`, `H`, `V`, `Q`, `C` and `Z`, lowercase for relative coordinates. A coordinate is in logical pixels from the box's top left, or a percentage of the box's width or height, offset by pixels written straight after it. This arrow points right whatever the row's width:

```lua
onon.theme.elements.row_selected.shape = "M0,0 H100%-8 L100%,50% L100%-8,100% H0 Z"
```

A function is called as `shape(path, w, h)` with the box's size in logical pixels, whenever an element is drawn at a size not drawn before. Its `path` has the methods `move_to(x, y)`, `line_to(x, y)`, `quad_to(cx, cy, x, y)`, `cubic_to(c1x, c1y, c2x, c2y, x, y)`, `close()`, `rect(x, y, w, h [, radius])` and `ellipse(cx, cy, rx [, ry])`, each returning `path`. If a shape fails, its element is drawn as a plain rect and the error is reported once.

```lua
onon.theme.elements.status_left.shape = function(path, w, h)
  path:move_to(h / 2, 0):line_to(w, 0):line_to(w - h / 2, h):line_to(0, h):close()
end
```

#### Shaders

Shaders are experimental: turn them on with `onon.options.shaders = true` and restart onon.

An element's `shader` is the file of a GLSL fragment shader, beside the theme's file unless its path is absolute. It is drawn in the element's box, cut to its shape, under its fill and border, so a translucent fill tints it. It is written as a [Shadertoy](https://www.shadertoy.com) shader is, a `mainImage` giving the colour of each pixel:

```glsl
// frost.glsl: what is behind the box, softened.
void mainImage(out vec4 fragColor, in vec2 fragCoord) {
  vec3 sum = vec3(0.0);
  for (int i = 0; i < 16; i++) {
    float a = float(i) * 2.39996, r = sqrt(float(i) / 16.0) * 6.0 * iScale;
    sum += texture(iChannel0, (fragCoord + r * vec2(cos(a), sin(a))) / iResolution.xy).rgb;
  }
  fragColor = vec4(sum / 16.0, 1.0);
}
```

```lua
onon.theme.elements.panel = { shader = "frost.glsl", fill = "panel/40" }
```

`fragCoord` is in pixels from the bottom left of the box. The shader is given:

| Name | Type | Holds |
|---|---|---|
| <code>iChannel0</code> | sampler2D | What is drawn behind the box, the box's size: `texture(iChannel0, fragCoord / iResolution.xy)` is the pixel behind this one. |
| <code>iBackdrop(coord)</code> | vec4 | What is drawn behind coord, in pixels from the box's bottom left, which may lie up to 32 logical pixels outside the box, as far as the window goes, for a rim that bends in what is beyond its edge. A shader that calls it is given what lies round its box as well, and then reads iChannel0 only through it. |
| <code>iResolution</code> | vec3 | The box's width and height in pixels. |
| <code>iTime</code> | float | Seconds since onon started, less any time shaders were held still. A shader that reads it animates, at up to `shader_fps` frames a second. |
| <code>iScale</code> | float | Pixels to the logical pixel, for sizes that keep to the display's density. |
| <code>iRadius</code> | vec4 | The box's corner radii in pixels, clockwise from the top left. |
| <code>iAlt</code> | float | 1 when alternate colours are on, otherwise 0. |
| <code>iShape(coord)</code> | float | How far coord is from the edge of the element's shape in pixels, negative inside it, for a rect or pill. For page_selection it is from the edge of the joined lines, up to 24 logical pixels in. |

The alpha the shader gives is how much of it shows, and the element's `opacity` applies to it. Shaders are experimental, and run only with `onon.options.shaders = true`, read when onon starts; until then, choosing a theme with shaders with `:theme` says they are off. They run on SDL's GPU renderer, which `renderer = "auto"` uses where it can start once shaders are on; other renderers draw the element without its shader, so give it a `fill` that stands on its own. A theme can read `onon.options.shaders` to style itself for either, as a translucent fill over its shader with them on and a solid one without:

```lua
local shaders = onon.options.shaders
return { elements = { panel = { shader = "frost.glsl", fill = shaders and "panel/40" or "panel" } } }
```

If a shader fails to compile, the error is reported once, with the line it is on, and the element is drawn without it until the configuration changes.

A theme's shaders compile in the background as soon as the theme is loaded, so an element may be drawn without its shader for a moment the first time. Compiled shaders are cached in onon's cache directory and kept until unused for 30 days, so the next start does not compile them again.

What a shader costs depends on what it reads. One that samples `iChannel0` needs what is behind its box copied for it, and one that calls `iBackdrop` what lies round its box too, and while one is in view the whole window is drawn into a texture first. One that does not is drawn like any other box. One that reads `iTime` animates, and each frame of it draws the whole window again: `shader_fps`, 30 by default, sets the most frames a second, and `shader_fps_unfocused`, 0 by default, the most while the window does not have focus, 0 holding shaders still. A hidden, minimised or covered window animates none.

#### Drawing

An element's `draw` function draws its box in place of the default drawing, as `draw(canvas, box, state)`, each time the element is drawn; its text is drawn over it as usual. `box` holds the box's `x`, `y`, `w` and `h` in logical pixels from the window's top left, and `state` the `element` being drawn, whether `alt` colours are on, and the `time` in seconds since onon started, for drawing that moves, so a function set on `row` can tell `row_selected` apart. Both tables are reused from call to call, so copy what you keep. Like other properties, a draw function carries to the elements that start from its element; assigning `false` or `nil` removes it.

The canvas's coordinates are logical pixels from the box's top left, and may reach outside it. Its methods are:

| Method | Draws |
|---|---|
| <code>canvas:default()</code> | The element as it would be drawn without the function: its box, or the loader's drops and the autoscroll marker. |
| <code>canvas:fill(path, color)</code> | The inside of a path: path data as a shape takes, or a path from `canvas:path()`. |
| <code>canvas:stroke(path, color [, width])</code> | A line along a path, 1 logical pixel wide unless given, with round joins. |
| <code>canvas:rect(x, y, w, h, color [, radius])</code> | A rect, its corners rounded by radius. |
| <code>canvas:text(x, y, text, color [, bold])</code> | Text with the top of its line at y, in the UI font; returns its width. |
| <code>canvas:measure(text [, bold])</code> | Nothing; returns the width and line height of text. |
| <code>canvas:path()</code> | Nothing; returns an empty path, with the methods a shape function's path has. |
| <code>canvas:animate(key, target [, animation])</code> | Nothing; returns where the value named key is on its way to target, gliding as the animation's timing says (see Motion). |

Colours are written as in the elements table, and the element's `opacity` applies to them. Panels and the link preview draw their border over their contents, which they do only when the function called `canvas:default()`. If the function fails, the element is drawn as it would be without it, the error is reported once, and the function is not called again until the configuration changes.

onon keeps what the function drew and draws that again, rather than run it on every frame, while the box, the element and `alt` are the same and no other Lua has run. So it can build paths and colours freely, and costs nothing while nothing changes. One that reads `state.time`, calls a function of `onon`, `os` or `io` or `math.random`, or draws a page, an image or a value moving with `canvas:animate` runs on every frame, so for drawing that stays still, read options such as `onon.options.shaders` outside the function.

```lua
onon.theme.elements.row_selected.draw = function(canvas, box, state)
  canvas:default()
  canvas:rect(0, 5, 3, box.h - 10, "accent", 1.5) -- a bar at the left
end
```

## Key bindings

<a id="key-and-mouse-names"></a>

`onon.bind` and `onon.unbind` take a key sequence; `onon.bind_mouse` and `onon.unbind_mouse` take a mouse event. An unknown name is an error. To find the name of a key, bind it in `:keybinds`, which records the keys you press.

### Bindable actions

Every action is available as `onon.<action>`, can be passed to `onon.bind`, and can be called from a runtime Lua callback.

Keys in a system's own column are bound there as well as the default keys.

| Action | Default keys | macOS | Windows | Linux | Countable |
|---|---|---|---|---|---|
| <code>next_page</code> | <code>J</code>, <code>&lt;PgDn&gt;</code> |  |  |  | true |
| <code>prev_page</code> | <code>K</code>, <code>&lt;PgUp&gt;</code> |  |  |  | true |
| <code>scroll_down</code> | <code>j</code>, <code>&lt;Down&gt;</code> |  |  |  | true |
| <code>scroll_up</code> | <code>k</code>, <code>&lt;Up&gt;</code> |  |  |  | true |
| <code>half_page_down</code> | <code>&lt;C-d&gt;</code> |  |  |  | true |
| <code>half_page_up</code> | <code>&lt;C-u&gt;</code> |  |  |  | true |
| <code>scroll_left</code> | <code>h</code>, <code>&lt;Left&gt;</code> |  |  |  | true |
| <code>scroll_right</code> | <code>l</code>, <code>&lt;Right&gt;</code> |  |  |  | true |
| <code>next_spread</code> |  |  |  |  | true |
| <code>prev_spread</code> |  |  |  |  | true |
| <code>first_page</code> | <code>gg</code> | <code>&lt;D-Up&gt;</code> | <code>&lt;C-Home&gt;</code> | <code>&lt;C-Home&gt;</code> | false |
| <code>last_page</code> | <code>G</code> | <code>&lt;D-Down&gt;</code> | <code>&lt;C-End&gt;</code> | <code>&lt;C-End&gt;</code> | false |
| <code>command_mode</code> | <code>:</code> |  |  |  | false |
| <code>search_prompt</code> | <code>/</code> | <code>&lt;D-f&gt;</code> | <code>&lt;C-f&gt;</code> | <code>&lt;C-f&gt;</code> | false |
| <code>search_prompt_backward</code> | <code>?</code> |  |  |  | false |
| <code>search_next</code> | <code>n</code> | <code>&lt;D-g&gt;</code> | <code>&lt;F3&gt;</code> | <code>&lt;F3&gt;</code> | true |
| <code>search_prev</code> | <code>N</code> | <code>&lt;D-S-g&gt;</code> | <code>&lt;S-F3&gt;</code> | <code>&lt;S-F3&gt;</code> | true |
| <code>toggle_dual_page</code> | <code>d</code> |  |  |  | false |
| <code>toggle_render_mode</code> | <code>m</code> |  |  |  | false |
| <code>toggle_alt_colors</code> | <code>&lt;C-r&gt;</code> |  |  |  | false |
| <code>toggle_first_page_offset</code> | <code>co</code> |  |  |  | false |
| <code>toggle_trim_margins</code> | <code>ct</code> |  |  |  | false |
| <code>toggle_status_bar</code> | <code>&lt;C-n&gt;</code> |  |  |  | false |
| <code>toggle_fullscreen</code> | <code>F</code> | <code>&lt;C-D-f&gt;</code> | <code>&lt;F11&gt;</code> | <code>&lt;F11&gt;</code> | false |
| <code>presentation</code> | <code>&lt;F5&gt;</code> |  |  |  | false |
| <code>follow_link</code> | <code>f</code> |  |  |  | false |
| <code>outline</code> | <code>o</code> |  |  |  | false |
| <code>overview</code> | <code>O</code> |  |  |  | false |
| <code>confirm</code> | <code>&lt;CR&gt;</code> |  |  |  | false |
| <code>new_line</code> | <code>&lt;S-CR&gt;</code> (insert) |  |  |  | false |
| <code>expand_prompt</code> |  |  |  |  | false |
| <code>edit_in_editor</code> | <code>&lt;C-g&gt;</code> (insert) |  |  |  | false |
| <code>zoom_in</code> | <code>+</code>, <code>=</code> | <code>&lt;D-=&gt;</code>, <code>&lt;D-S-=&gt;</code> | <code>&lt;C-=&gt;</code>, <code>&lt;C-S-=&gt;</code>, <code>&lt;C-kPlus&gt;</code> | <code>&lt;C-=&gt;</code>, <code>&lt;C-S-=&gt;</code>, <code>&lt;C-kPlus&gt;</code> | true |
| <code>zoom_out</code> | <code>-</code> | <code>&lt;D--&gt;</code> | <code>&lt;C--&gt;</code>, <code>&lt;C-kMinus&gt;</code> | <code>&lt;C--&gt;</code>, <code>&lt;C-kMinus&gt;</code> | true |
| <code>reset_zoom</code> | <code>0</code> | <code>&lt;D-0&gt;</code> | <code>&lt;C-0&gt;</code> | <code>&lt;C-0&gt;</code> | false |
| <code>fit_width</code> | <code>a</code> |  |  |  | false |
| <code>fit_page</code> | <code>s</code> |  |  |  | false |
| <code>fit_height</code> | <code>S</code> |  |  |  | false |
| <code>reload_config</code> | <code>&lt;C-S-r&gt;</code> | <code>&lt;D-S-r&gt;</code> |  |  | false |
| <code>open_config</code> |  | <code>&lt;D-,&gt;</code> |  |  | false |
| <code>install_update</code> | <code>gu</code> |  |  |  | false |
| <code>rotate_cw</code> | <code>r</code> |  |  |  | true |
| <code>rotate_ccw</code> | <code>R</code> |  |  |  | true |
| <code>goto_page</code> | <code>g</code> |  |  |  | false |
| <code>goto_page_prompt</code> | <code>&lt;C-g&gt;</code> |  |  |  | false |
| <code>clear_search</code> |  |  |  |  | false |
| <code>select_text</code> | <code>v</code> |  |  |  | false |
| <code>select_lines</code> | <code>V</code> |  |  |  | false |
| <code>select_block</code> | <code>&lt;C-v&gt;</code> (visual) |  |  |  | false |
| <code>next_word</code> | <code>w</code> (visual) |  |  |  | true |
| <code>prev_word</code> | <code>b</code> (visual) |  |  |  | true |
| <code>word_end</code> | <code>e</code> (visual) |  |  |  | true |
| <code>line_start</code> | <code>^</code>, <code>0</code> (visual) |  |  |  | false |
| <code>line_end</code> | <code>$</code> (visual) |  |  |  | false |
| <code>next_paragraph</code> | <code>}</code> (visual) |  |  |  | true |
| <code>prev_paragraph</code> | <code>{</code> (visual) |  |  |  | true |
| <code>swap_ends</code> | <code>o</code> (visual) |  |  |  | false |
| <code>highlight_selection</code> | <code>H</code> |  |  |  | false |
| <code>annotate</code> | <code>i</code> |  |  |  | false |
| <code>add_note</code> | <code>gn</code> |  |  |  | false |
| <code>annotations</code> | <code>ga</code> |  |  |  | false |
| <code>next_annotation</code> | <code>]</code> |  |  |  | true |
| <code>prev_annotation</code> | <code>[</code> |  |  |  | true |
| <code>undo</code> | <code>u</code> | <code>&lt;D-z&gt;</code> | <code>&lt;C-z&gt;</code> | <code>&lt;C-z&gt;</code> | true |
| <code>redo</code> | <code>U</code> | <code>&lt;D-S-z&gt;</code> | <code>&lt;C-y&gt;</code>, <code>&lt;C-S-z&gt;</code> | <code>&lt;C-y&gt;</code>, <code>&lt;C-S-z&gt;</code> | true |
| <code>delete_annotation</code> | <code>x</code> |  |  |  | false |
| <code>search_matches</code> | <code>gm</code> |  |  |  | false |
| <code>show_completion</code> | <code>&lt;Tab&gt;</code> (insert) |  |  |  | false |
| <code>next_completion</code> |  |  |  |  | false |
| <code>prev_completion</code> | <code>&lt;S-Tab&gt;</code> (insert) |  |  |  | false |
| <code>copy</code> | <code>y</code>, <code>&lt;C-c&gt;</code> | <code>&lt;D-c&gt;</code> |  |  | false |
| <code>cut</code> | <code>&lt;C-x&gt;</code> (insert) | <code>&lt;D-x&gt;</code> (insert) |  |  | false |
| <code>paste</code> | <code>&lt;C-v&gt;</code> (insert) | <code>&lt;D-v&gt;</code> (insert) |  |  | false |
| <code>close</code> | <code>&lt;Esc&gt;</code> |  |  |  | false |
| <code>jump_forward</code> | <code>&lt;C-i&gt;</code> | <code>&lt;D-]&gt;</code>, <code>&lt;A-Right&gt;</code> | <code>&lt;A-Right&gt;</code> | <code>&lt;A-Right&gt;</code> | true |
| <code>jump_backward</code> | <code>&lt;C-o&gt;</code> | <code>&lt;D-[&gt;</code>, <code>&lt;A-Left&gt;</code> | <code>&lt;A-Left&gt;</code> | <code>&lt;A-Left&gt;</code> | true |
| <code>set_mark</code> | <code>&#34;</code> |  |  |  | false |
| <code>jump_mark</code> | <code>&#39;</code> |  |  |  | false |
| <code>open_file_picker</code> | <code>&lt;C-S-o&gt;</code> | <code>&lt;D-o&gt;</code> |  |  | false |
| <code>show_recent_files</code> | <code>gr</code> |  |  |  | false |
| <code>save</code> | <code>&lt;C-s&gt;</code> | <code>&lt;D-s&gt;</code> |  |  | false |
| <code>print</code> | <code>&lt;C-p&gt;</code> | <code>&lt;D-p&gt;</code> |  |  | false |
| <code>help</code> | <code>&lt;F1&gt;</code>, <code>g?</code> |  |  |  | false |
| <code>keybinds</code> |  |  |  |  | false |
| <code>options_menu</code> |  |  |  |  | false |
| <code>pan</code> | <code>&lt;Space&gt;</code> |  |  |  | false |
| <code>autoscroll</code> |  |  |  |  | false |
| <code>next_tab</code> | <code>gt</code>, <code>&lt;C-Tab&gt;</code>, <code>&lt;C-PgDn&gt;</code> | <code>&lt;D-S-]&gt;</code> |  |  | true |
| <code>prev_tab</code> | <code>gT</code>, <code>&lt;C-S-Tab&gt;</code>, <code>&lt;C-PgUp&gt;</code> | <code>&lt;D-S-[&gt;</code> |  |  | true |
| <code>new_tab</code> |  | <code>&lt;D-t&gt;</code> | <code>&lt;C-t&gt;</code> | <code>&lt;C-t&gt;</code> | true |
| <code>close_tab</code> |  | <code>&lt;D-w&gt;</code> | <code>&lt;C-w&gt;</code> | <code>&lt;C-w&gt;</code> | true |
| <code>tabs_menu</code> |  |  |  |  | false |
| <code>toggle_tab_bar</code> |  |  |  |  | false |
| <code>quit</code> | <code>q</code> | <code>&lt;D-q&gt;</code> | <code>&lt;C-q&gt;</code> | <code>&lt;C-q&gt;</code> | false |

### Keys

A sequence is one or more keys written one after another, such as `gg`, `g?` or `<C-w>j`. Each key must follow the one before within `sequence_timeout_ms`. Digits 1 to 9 start a count, as in `5j`, so binding a sequence that begins with one is an error. `goto_page` goes to the page counted, as in `12g`, and does nothing without a count. `set_mark` and `jump_mark` take the next key as the mark's letter; after `jump_mark`, `'` or its own key again goes to the place before the last jump.

`select_text` puts a cursor on the page, at the current search match or where `select_text_start` says, and once it is there starts selecting from it, or stops; after selecting with the mouse, it goes on from that selection instead, with the cursor at the end the mouse was let go at; `select_lines` selects whole lines, and `select_block` the text in the rectangle between the two ends, on one page, which copies as a line for each row with a tab between columns. While the cursor is there, the scrolling, page, search, `copy`, `highlight_selection`, `annotate` and `close` actions move it or act on what it selected (marking the text goes back to the cursor, and `close` stops selecting, then takes the cursor away), whatever keys they are bound to, and it has actions of its own, which do nothing without it: `next_word`, `prev_word` and `word_end`, `line_start` and `line_end`, `next_paragraph` and `prev_paragraph`, and `swap_ends`, which takes it to the other end of the selection. Their keys are [bound for visual mode](#modes), so `0`, `o` and `<C-v>` do something else without the cursor. `annotate` lists the entries of the `annotations` option to mark the selection as one, `add_note` marks it with a note, as `:annotate note` does, and `highlight_selection` highlights it at once in the last colour used, as `:annotate highlight` does; bind a Lua callback that runs `onon.command("annotate underline")` or the like for a key of its own. With nothing selected, `annotate`, `highlight_selection` and `delete_annotation` change or delete the annotation the cursor is on, and `add_note` opens its note, or puts a new one beside the line where there is none, or without the cursor at the pointer; `next_annotation` and `prev_annotation` take the cursor to the next and previous, showing its note; without the cursor they act on the one under the pointer, and scroll to it.

Printable keys are written as the character they type with the current keyboard layout, so on a US keyboard Shift+1 is `!`. Letters are case-sensitive: `J` is Shift+j, or j with Caps Lock on. On layouts without Latin letters, letter keys are read as their QWERTY letters. Write `<` as `<lt>`.

Other keys are written by name in angle brackets. Names are case-insensitive.

| Name | Key |
|---|---|
| `<CR>` | Enter, Return or keypad Enter; also `<Enter>` and `<Return>`. |
| `<Esc>` | Escape; also `<Escape>`. |
| `<Tab>` | Tab. |
| `<BS>` | Backspace; also `<Backspace>`. |
| `<Del>` | Delete; also `<Delete>`. |
| `<Ins>` | Insert; also `<Insert>`. |
| `<Space>` | Space. |
| `<Up>`, `<Down>`, `<Left>`, `<Right>` | Arrow keys. |
| `<PgUp>` | Page Up; also `<PageUp>`. |
| `<PgDn>` | Page Down; also `<PageDown>`. |
| `<Home>` | Home. |
| `<End>` | End. |
| `<F1>` to `<F24>` | Function keys. |
| `<k0>` to `<k9>` | Keypad digits. |
| `<kPlus>`, `<kMinus>`, `<kMultiply>`, `<kDivide>`, `<kPoint>` | Keypad operators. |

### Modes

As in Vim, a binding can be for a mode: `onon.bind("o", onon.swap_ends, { mode = "v" })` has `o` go to the other end of the selection in visual mode, and leaves it for the outline elsewhere. `mode` is a mode's name or its first letter, or a list of them, as `{ "n", "v" }`. A binding for the mode the keys are in is used in place of one for every mode. Without `mode`, a binding is for every mode, unless its action does nothing outside one, as `next_word` does outside visual mode: then it is for that one, as [the default keys](#bindable-actions) of such actions are, which leaves the key free in the others. `onon.unbind("o", { mode = "v" })` takes only that binding away, and `onon.unbind("o")` all the key's. `:keybinds` shows the mode after the key, as `o (visual)`, and `onon.mode()` gives the current one.

| Mode | Letter | While |
|---|---|---|
| `visual` | `v` | `select_text`'s cursor is on the page, selecting or not, and no prompt or menu is over it. |
| `insert` | `i` | Text is typed: in any prompt, the command line and search included, a field of a view, or the search of a list. A binding for it takes one key that types nothing, such as `<C-g>` or `<F2>`. |
| `normal` | `n` | Neither of the others, menus included. |

### Modifiers

Modifiers go inside the brackets before the key name, as in `<C-p>`, `<C-S-Tab>`, `<A-Left>` or `<D-c>`.

| Prefix | Modifier |
|---|---|
| `C-` | Ctrl. |
| `A-` | Alt; Option on macOS. `M-` is the same. |
| `D-` | Cmd on macOS; the Super or Windows key elsewhere. |
| `S-` | Shift. |

Ctrl, Alt and Cmd combine with any key: letters, digits, symbols and the names above, as in `<C-a>`, `<C-=>`, `<A-Space>` or `<D-Up>`. With them, a key is named by its unshifted character and Shift is written out: `<C-S-r>` is Ctrl+Shift+r, `<C-S-1>` is Ctrl+Shift+1, `<A-j>` is Alt+j, whatever character Option+j types on macOS, and `<C-R>` is Ctrl+r. Write `>` as `<gt>` after a modifier, as in `<C-gt>`. Without Ctrl, Alt or Cmd, Shift applies to named keys, as in `<S-Tab>` or `<S-F5>`, and `<S-j>` means `J`; for other printable keys, write the shifted character. While a prompt is open, a character pressed with Alt alone is typed rather than running its binding, since Option on macOS and AltGr elsewhere type characters of their own.

Modifiers may be written in any order, so `<C-S-Tab>`, `<s-c-tab>` and `<S-C-TAB>` are the same key. Bindings are stored and shown in the first form, with modifiers in C, A, D, S order.

### Mouse events

| Event | Fires on |
|---|---|
| `left_down`, `left_up` | Pressing or releasing the left button. |
| `middle_down`, `middle_up` | The middle button. |
| `right_down`, `right_up` | The right button. |
| `x1_down`, `x1_up`, `x2_down`, `x2_up` | The side buttons, usually back and forward. |
| `wheel_up`, `wheel_down` | Each step of the vertical wheel. |
| `wheel_left`, `wheel_right` | Each step of the horizontal wheel or a sideways tilt. |
| `<C-wheel_up>`, `<C-wheel_down>` | The vertical wheel with Ctrl held. |

Button events take no modifiers, and the horizontal wheel does nothing while Ctrl is held. Event names are case-insensitive and may be written in angle brackets like keys: `<middle_down>` is `middle_down`. `-` may be written for `_`, and `ctrl_wheel_up` is the same as `<C-wheel_up>`.

A bound button event replaces that button's built-in behaviour, such as text selection and following links on the left button. Wheel directions scroll smoothly only while they are bound to their default scroll actions.

### Editing a prompt

While a prompt is open, these keys edit its text before any binding of theirs runs, but one for [insert mode](#modes). On every system, Left and Right move a character and with Ctrl a word, Home and End go to the ends of the line and with Ctrl of the text, Shift with any of them selects, Backspace and Delete delete a character and with Ctrl a word, `<C-w>` deletes the word before the cursor, and `<C-v>` pastes. Up and Down step through the prompt's history, or in a prompt of more than one line move by line. `<C-a>` on Windows and Linux, and `<D-a>` on macOS, selects all of it.

Other keys run their bindings. `confirm` (`<CR>`) finishes the text and `close` (`<Esc>`) drops it. In a note, or a form's field that takes more than one line, `new_line` (`<S-CR>`) starts a new one, which takes the prompt out of the status bar into a box; `expand_prompt` does that on its own, and puts it back. `edit_in_editor` opens the text in the editor the `editor` option names, and takes back what is saved there each time it is saved; its key, `<C-g>`, is [bound for insert mode](#modes), and such bindings come before the editing keys above too. `new_line` and `edit_in_editor` work in the fields of plugins' views too, and `onon.prompt` asks a question of its own in a prompt.

On macOS, prompts also edit as Mac text fields do: Option with Left, Right, Backspace or Delete works by word, Cmd with Left or Right goes to the ends of the line, and with Up or Down of the text, Cmd-Backspace deletes to the start of the line, and `<C-a>`, `<C-e>`, `<C-b>`, `<C-f>`, `<C-h>`, `<C-d>` and `<C-k>` work as in Emacs.


## Commands

| Command | Description |
|---|---|
| <code>:jumps</code> | List the places of the jump list, to go to one |
| <code>:annotate [NAME&#124;highlight&#124;underline&#124;strikeout&#124;note] [COLOR]</code> | Mark the selection, or change the annotation there, as one of the annotations option's or in a style and colour; alone, list them |
| <code>:back</code> | Jump back to the previous position, in this document or the one before it |
| <code>:check-updates</code> | Check GitHub for a newer release, and offer to update to it or say how to |
| <code>:install-update</code> | Install the latest release and restart into it, where onon was downloaded for macOS or installed by its Windows installer |
| <code>:colors normal&#124;alt</code> | Set color mode |
| <code>:config</code> | Open the config file in a text editor, creating it if there is none |
| <code>:copy</code> | Copy the selection |
| <code>:cover [on&#124;off]</code> | Show the first page alone in dual-page mode |
| <code>:dual [on&#124;off]</code> | Toggle or set dual-page mode |
| <code>:fit width&#124;height&#124;page&#124;manual</code> | Set fit mode |
| <code>:forward</code> | Jump forward again after :back |
| <code>:fullscreen [on&#124;off]</code> | Toggle or set fullscreen |
| <code>:help</code> | Show commands, key bindings, search modifiers and options |
| <code>:highlight [COLOR]</code> | Highlight the selection, in the last colour used unless given; the same as :annotate highlight |
| <code>:hints</code> | Label links on screen to follow one by typing its hint |
| <code>:keybinds</code> | Toggle the keybinds menu |
| <code>:options</code> | Toggle the options menu |
| <code>:lua &lt;code&gt;</code> | Execute Lua code inline |
| <code>:matches</code> | List every match of the current search |
| <code>:mode continuous&#124;single</code> | Set render mode |
| <code>:next</code> | Go to the next search match |
| <code>:noh</code> | Clear the search highlights |
| <code>:open &lt;filename&gt;</code> | Open another document relative to the current one, or a URL or ssh host:path |
| <code>:open_file_picker</code> | Open the PDF file picker |
| <code>:outline</code> | Open the document outline |
| <code>:overview</code> | Toggle the page overview grid |
| <code>:page PAGE, :p PAGE, :N</code> | Jump to a page number or label |
| <code>:present</code> | Toggle presentation mode |
| <code>:prev</code> | Go to the previous search match |
| <code>:print [lp options]</code> | Print the saved document from a dialog, or directly with lp options such as -d office -P 1-3 |
| <code>:quit, :q</code> | Close the tab, and the window with its last tab; :q! discards its unsaved edits |
| <code>:quitall, :qa</code> | Exit, closing every tab; :qa! discards unsaved edits |
| <code>:recent</code> | Open the recent-files menu |
| <code>:redo</code> | Reapply the last undone edit |
| <code>:reload-config</code> | Reload the config file |
| <code>:rotate [cw&#124;ccw&#124;DEGREES]</code> | Rotate by a quarter turn, or to 0, 90, 180 or 270 |
| <code>:search &lt;text&gt;</code> | Search document text |
| <code>:set [option[?]&#124;option!&#124;option=value]</code> | Inspect or change options |
| <code>:statusbar [on&#124;off]</code> | Show or hide the status bar |
| <code>:tabbar [on&#124;off]</code> | Show or hide the tab bar |
| <code>:tabclose [N], :tabc</code> | Close the tab, or tab N; :tabclose! discards its unsaved edits |
| <code>:tabdo &lt;command&gt;</code> | Run a command in every tab, such as :tabdo write |
| <code>:tabfirst</code> | Go to the first tab |
| <code>:tablast</code> | Go to the last tab |
| <code>:tabmove [N&#124;+N&#124;-N], :tabm</code> | Move the tab to the end, after tab N (0 for first), or N places |
| <code>:tabnew [filename], :tabe</code> | Open a document in a new tab, or a blank tab |
| <code>:tabnext [N&#124;+N&#124;-N], :tabn</code> | Go to the next tab, to tab N, or N tabs on |
| <code>:tabonly, :tabo</code> | Close every other tab; :tabonly! discards their unsaved edits |
| <code>:tabprevious [N], :tabp</code> | Go to the previous tab, or N tabs back |
| <code>:tabs</code> | List the tabs, to choose one to show |
| <code>:theme [name]</code> | Pick a theme, seeing each as it is selected, or switch to one |
| <code>:trim [on&#124;off]</code> | Lay pages out by their content, trimming margins |
| <code>:undo</code> | Undo the last edit |
| <code>:version</code> | Show the onon version |
| <code>:write [path], :w</code> | Save edits, or a copy to path; :wq saves and closes the tab; :w! saves over a remote file that changed |
| <code>:writeall, :wa</code> | Save the edits in every tab |
| <code>:wqall, :wqa</code> | Save the edits in every tab and exit |
| <code>:zoom in&#124;out&#124;reset&#124;PERCENT</code> | Zoom a step, reset, or set e.g. :zoom 150 |

Search modifiers, which work as in Vim and may appear anywhere in the query: `\v` regular expression from here on, `\V` literal text from here on (the default), `\c` ignore case (the default), `\C` match case, `\<` start of a word, `\>` end of a word, `\%.p` current page only, `\%3p` page 3 only, `\%<3p` pages before page 3, `\%>3p` pages after page 3. Regular expressions use [Go syntax](https://pkg.go.dev/regexp/syntax), and `\\` searches for a backslash in literal text.

## Lua API

<a id="lua-functions"></a>

Every function is listed below, then described under the group it belongs to. Lua errors are raised as protected-call errors; use `pcall` when a script should handle them without aborting the current dispatch.

### All functions

| Function | Summary |
|---|---|
| [<code>onon.bind(key, action[, opts])</code>](#ononbind) | binds a key sequence to an action or Lua callback. |
| [<code>onon.bind_mouse(event, action)</code>](#ononbind_mouse) | binds a mouse event to an action or Lua callback. |
| [<code>onon.cache.clear()</code>](#ononcacheclear) | drops all rendered tiles and thumbnails. |
| [<code>onon.cache.entries()</code>](#ononcacheentries) | returns the number of cached page tiles and thumbnails. |
| [<code>onon.cache.limit([mib])</code>](#ononcachelimit) | reads or changes the render cache memory limit in MiB. |
| [<code>onon.cache.pending()</code>](#ononcachepending) | returns the number of queued tile renders. |
| [<code>onon.check_updates(callback)</code>](#ononcheck_updates) | asks GitHub, in the background, whether a newer onon release exists, as :check-updates does, and calls a callback with what it found. |
| [<code>onon.clear_pending_keys()</code>](#ononclear_pending_keys) | clears pending key, mark, and numeric-count input. |
| [<code>onon.clipboard.get_text()</code>](#ononclipboardget_text) | returns the current clipboard contents as UTF-8 text. |
| [<code>onon.clipboard.set_text(text)</code>](#ononclipboardset_text) | replaces the clipboard with UTF-8 text. |
| [<code>onon.command(command)</code>](#ononcommand) | executes a viewer command. |
| [<code>onon.current_count()</code>](#ononcurrent_count) | returns the pending numeric action count. |
| [<code>onon.fit_mode([mode])</code>](#ononfit_mode) | reads or changes the fit mode. Valid modes are manual, page, width, and height. |
| [<code>onon.formats.extensions()</code>](#ononformatsextensions) | returns extensions supported by the linked document engine. |
| [<code>onon.formats.supports(path)</code>](#ononformatssupports) | checks whether a path extension names a supported format. |
| [<code>onon.fullscreen([enabled])</code>](#ononfullscreen) | reads or changes fullscreen state. |
| [<code>onon.goto_document_point(spec)</code>](#onongoto_document_point) | moves to a page coordinate in document space. |
| [<code>onon.load_document(path[, callback])</code>](#ononload_document) | loads a local document in the background, without a tab, to read it or draw its pages. |
| [<code>onon.log(level, message)</code>](#ononlog) | writes a diagnostic without changing the user-facing message. |
| [<code>onon.message([text])</code>](#ononmessage) | reads or replaces the viewer's status message. |
| [<code>onon.mode()</code>](#ononmode) | returns the current viewer input mode. |
| [<code>onon.open(path)</code>](#ononopen) | opens another document. |
| [<code>onon.open_external(uri_or_path)</code>](#ononopen_external) | asks the operating system to open a URI or path. |
| [<code>onon.page([page])</code>](#ononpage) | reads or changes the current physical page. |
| [<code>onon.page_count()</code>](#ononpage_count) | returns the current document's page count. |
| [<code>onon.pending_keys()</code>](#ononpending_keys) | returns pending key-sequence tokens. |
| [<code>onon.pick_directory(callback)</code>](#ononpick_directory) | opens the native directory picker and invokes a callback with its result. |
| [<code>onon.pick_file(callback)</code>](#ononpick_file) | opens the native document picker, filtered to the formats this build can open, and invokes a callback with its result. |
| [<code>onon.plugin.register(id[, spec])</code>](#ononpluginregister) | registers and returns a lazily loaded plugin module. |
| [<code>onon.prompt(spec, callback)</code>](#ononprompt) | asks a question in onon's prompt, as notes and form fields are typed in: the status bar, or a box where the `prompts` option places `prompt`. |
| [<code>onon.recent_files([limit])</code>](#ononrecent_files) | returns recent document paths. |
| [<code>onon.register_scheme(name, resolve)</code>](#ononregister_scheme) | makes name: a scheme that :open, onon.open and the command line accept, resolved by a function to the URL or path to open. |
| [<code>onon.render_mode([mode])</code>](#ononrender_mode) | reads or changes the render mode. Valid modes are continuous and single. |
| [<code>onon.rotation([degrees])</code>](#ononrotation) | reads or changes clockwise rotation in degrees. |
| [<code>onon.schedule(callback)</code>](#ononschedule) | queues a callback on the main Lua thread after the current dispatch. |
| [<code>onon.search(query[, backward])</code>](#ononsearch) | starts an asynchronous document search. |
| [<code>onon.search_match_count()</code>](#ononsearch_match_count) | returns the number of discovered search matches. |
| [<code>onon.search_match_index()</code>](#ononsearch_match_index) | returns the current search match index. |
| [<code>onon.search_query()</code>](#ononsearch_query) | returns the active search query. |
| [<code>onon.tabs.close([index[, force]])</code>](#onontabsclose) | closes a tab, and the window with its last. |
| [<code>onon.tabs.current()</code>](#onontabscurrent) | returns the index of the tab shown. |
| [<code>onon.tabs.list()</code>](#onontabslist) | returns the window's tabs in order. |
| [<code>onon.tabs.open([path])</code>](#onontabsopen) | opens a document in a new tab after the one shown, or shows the tab that already has it open. |
| [<code>onon.tabs.select(index)</code>](#onontabsselect) | shows the tab at index. |
| [<code>onon.ui.create(spec)</code>](#ononuicreate) | creates a view: a menu or panel of rows, or a body a plugin draws, with text fields, buttons and check boxes, placed in the window, pinned to a point or page, or docked. |
| [<code>onon.unbind(key[, opts])</code>](#ononunbind) | removes a key binding. |
| [<code>onon.unbind_mouse(event)</code>](#ononunbind_mouse) | removes a mouse binding. |
| [<code>onon.version()</code>](#ononversion) | returns onon's version. |
| [<code>onon.zoom([scale])</code>](#ononzoom) | reads or changes the zoom and clamps values to the configured range. |

### Opening documents

#### <code>onon.open</code>

<code>onon.open(path)</code> opens another document.

**Parameters**

  - path: A document path. Relative paths resolve from the current document directory.

**Returns**

Nothing. Opening is applied by the viewer after the current Lua dispatch.

**Errors**

Raises an error when the document cannot be opened.

**Example**

	onon.open("appendix.pdf")


#### <code>onon.load_document</code>

<code>onon.load_document(path[, callback])</code> loads a local document in the background, without a tab,
to read it or draw its pages.

**Parameters**

  - path: A local document path; ~ is not expanded.
  - callback: Optional; called with a [Background document result](#background-document-result) once the document opened or failed.

**Returns**

A [Background document](#background-document), opening.

**Errors**

Raises an error for a remote URI.

**Example**

	local doc
	doc = onon.load_document("paper.pdf", function(result)
	  if result.success then onon.message(doc:metadata().title) end
	end)


#### <code>onon.open_external</code>

<code>onon.open_external(uri_or_path)</code> asks the operating system to open a URI or path.

**Parameters**

  - uri_or_path: A URI or filesystem path for the operating system's default application.

**Returns**

Nothing.

**Errors**

Raises an error when the operating-system opener cannot be started.

**Example**

	onon.open_external("https://example.com")


#### <code>onon.recent_files</code>

<code>onon.recent_files([limit])</code> returns recent document paths.

**Parameters**

  - limit: Optional maximum number of paths. Defaults to recent_files_max.

**Returns**

An array of document paths, or an empty array when session storage is disabled.


#### <code>onon.pick_file</code>

<code>onon.pick_file(callback)</code> opens the native document picker, filtered to the formats this
build can open, and invokes a callback with its result.

**Parameters**

  - callback: Receives { success, path, cancelled, error } after the native picker closes.

**Returns**

Nothing. The picker and callback complete before this function returns.

**Errors**

Raises an error when the callback fails.

**Example**

	onon.pick_file(function(result)
	  if result.success then onon.open(result.path) end
	end)


#### <code>onon.pick_directory</code>

<code>onon.pick_directory(callback)</code> opens the native directory picker and invokes a callback with its result.

**Parameters**

  - callback: Receives { success, path, cancelled, error } after the native picker closes.

**Returns**

Nothing. The callback completes before this function returns.

**Example**

	onon.pick_directory(function(result)
	  if result.success then onon.message(result.path) end
	end)


#### <code>onon.register_scheme</code>

<code>onon.register_scheme(name, resolve)</code> makes name: a scheme that :open, onon.open and the
command line accept, resolved by a function to the URL or path to open.

**Parameters**

  - name: The scheme, two or more letters, digits, +, - or ., starting with a letter, as in "arxiv". Built-in schemes such as https and sftp cannot be taken.
  - resolve: A function given the text after name: (and any //) and the whole argument, returning the URL or path to open. It may return another registered scheme.

**Returns**

Nothing. A later registration of the same name replaces it.

**Errors**

Raises an error when name is not a valid scheme or is built in. When resolve raises an error or returns nothing, opening fails with that error.

**Example**

	onon.register_scheme("arxiv", function(id)
	  return "https://arxiv.org/pdf/" .. id
	end)


#### <code>onon.formats.extensions</code>

<code>onon.formats.extensions()</code> returns extensions supported by the linked document engine.

**Returns**

An alphabetically sorted array of lower-case extensions without leading dots.

**Example**

	for _, extension in ipairs(onon.formats.extensions()) do
	  onon.log("debug", extension)
	end


#### <code>onon.formats.supports</code>

<code>onon.formats.supports(path)</code> checks whether a path extension names a supported format.

**Parameters**

  - path: A path whose extension should be checked.

**Returns**

True when the extension names a format supported by the linked engine.

**Behavior**

This is an extension hint. Opening also sniffs content, so a missing or misleading extension may still open.

**Example**

	if onon.formats.supports("book.epub") then onon.open("book.epub") end


### Pages and view

#### <code>onon.page</code>

<code>onon.page([page])</code> reads or changes the current physical page.

**Parameters**

  - page: Optional 1-based physical page number to navigate to.

**Returns**

The current 1-based page number, or nil when no document is open.

**Example**

	local page = onon.page()
	onon.page(page + 1)


#### <code>onon.page_count</code>

<code>onon.page_count()</code> returns the current document's page count.

**Returns**

The number of pages, or nil when no document is open.

**Example**

	if (onon.page_count() or 0) > 100 then onon.message("long document") end


#### <code>onon.goto_document_point</code>

<code>onon.goto_document_point(spec)</code> moves to a page coordinate in document space.

**Parameters**

  - spec: A table containing 1-based integer page and numeric x and y coordinates.

**Returns**

Nothing. Coordinates are measured from the page's top-left corner in document points.

**Example**

	onon.goto_document_point({ page = 3, x = 72, y = 144 })


#### <code>onon.zoom</code>

<code>onon.zoom([scale])</code> reads or changes the zoom and clamps values to the configured range.

**Parameters**

  - scale: Optional manual zoom scale. Omit it to read the current scale.

**Returns**

The current zoom scale, or nil without a viewer host.

**Errors**

Raises an error when the scale is invalid or cannot be set.

**Example**

	onon.zoom(1.5)


#### <code>onon.fit_mode</code>

<code>onon.fit_mode([mode])</code> reads or changes the fit mode. Valid modes are manual, page, width,
and height.

**Parameters**

  - mode: Optional manual, page, width, or height value. Omit it to read the current mode.

**Returns**

The active fit mode.

**Errors**

Raises an error for an invalid mode or when setting it without a viewer host.

**Example**

	onon.fit_mode("width")


#### <code>onon.rotation</code>

<code>onon.rotation([degrees])</code> reads or changes clockwise rotation in degrees.

**Parameters**

  - degrees: Optional clockwise rotation. Omit it to read the current rotation.

**Returns**

The normalized clockwise rotation, or nil without a viewer host.

**Example**

	onon.rotation(90)


#### <code>onon.render_mode</code>

<code>onon.render_mode([mode])</code> reads or changes the render mode. Valid modes are continuous and single.

**Parameters**

  - mode: Optional continuous or single value. Omit it to read the current mode.

**Returns**

The active render mode.

**Errors**

Raises an error for an invalid mode or when setting it without a viewer host.

**Example**

	onon.render_mode("single")


#### <code>onon.fullscreen</code>

<code>onon.fullscreen([enabled])</code> reads or changes fullscreen state.

**Parameters**

  - enabled: Optional boolean. Omit it to read the current state.

**Returns**

The current fullscreen state.

**Example**

	onon.fullscreen(true)


### Search

#### <code>onon.search</code>

<code>onon.search(query[, backward])</code> starts an asynchronous document search.

**Parameters**

  - query: Search text, which may contain search modifiers such as `\v` or `\<`.
  - backward: Optional boolean selecting backward search.

**Returns**

Nothing. Matching runs asynchronously.

**Example**

	onon.search("-iw introduction")


#### <code>onon.search_query</code>

<code>onon.search_query()</code> returns the active search query.

**Returns**

The active query as typed, modifiers included, or an empty string when search is inactive.

**Example**

	local query = onon.search_query()


#### <code>onon.search_match_count</code>

<code>onon.search_match_count()</code> returns the number of discovered search matches.

**Returns**

The number of matches discovered so far. Search may still be running.

**Example**

	onon.message(onon.search_match_count() .. " matches")


#### <code>onon.search_match_index</code>

<code>onon.search_match_index()</code> returns the current search match index.

**Returns**

The current 1-based match index, or nil when no match is focused.

**Example**

	local index = onon.search_match_index()


### Tabs

#### <code>onon.tabs.list</code>

<code>onon.tabs.list()</code> returns the window's tabs in order.

**Returns**

A list of [Tab](#tab) tables, one for each tab, from the first. Tabs
that onon.tabs calls made earlier in the same Lua dispatch open, show or
close are not in it yet, as those calls take effect once it returns.

**Example**

	for _, tab in ipairs(onon.tabs.list()) do
	  onon.log("info", tab.index .. ": " .. tab.name)
	end


#### <code>onon.tabs.current</code>

<code>onon.tabs.current()</code> returns the index of the tab shown.

**Returns**

The 1-based index of the tab shown.

**Example**

	onon.message("tab " .. onon.tabs.current() .. " of " .. #onon.tabs.list())


#### <code>onon.tabs.open</code>

<code>onon.tabs.open([path])</code> opens a document in a new tab after the one shown, or shows
the tab that already has it open.

**Parameters**

  - path: A document path, URL or ssh host:path, as onon.open takes. Without one, a blank tab opens.

**Returns**

Nothing. The tab opens after the current Lua dispatch.

**Errors**

Raises an error when the document cannot be opened.

**Example**

	onon.tabs.open("appendix.pdf")


#### <code>onon.tabs.select</code>

<code>onon.tabs.select(index)</code> shows the tab at index.

**Parameters**

  - index: The 1-based index of the tab to show.

**Returns**

Nothing. The tab is shown after the current Lua dispatch, once the calls
made before it have taken effect, so index counts the tabs they leave.

**Errors**

Raises an error when there is no tab at index.

**Example**

	onon.tabs.select(1)


#### <code>onon.tabs.close</code>

<code>onon.tabs.close([index[, force]])</code> closes a tab, and the window with its last.

**Parameters**

  - index: The 1-based index of the tab to close; the tab shown when omitted.
  - force: Close it even with unsaved edits, discarding them. Without it, a tab with unsaved edits stays open the first time, with a warning.

**Returns**

Nothing. The tab closes after the current Lua dispatch, once the calls
made before it have taken effect, so index counts the tabs they leave.

**Errors**

Raises an error when there is no tab at index.

**Example**

	onon.tabs.close(2)


### Bindings and input

#### <code>onon.bind</code>

<code>onon.bind(key, action[, opts])</code> binds a key sequence to an action or Lua callback.

**Parameters**

  - key: A printable key, special key name, modified key, or multi-key
    sequence, such as `j`, `<PgDn>`, `<C-p>`, or `gg`. See
    [Key and mouse names](#key-and-mouse-names).
  - action: A bindable action such as onon.next_page, or a Lua callback.
  - opts: Optional table. `mode` is the mode the binding is for, `"n"`, `"v"`
    or `"i"` as in Vim, or a list of them; see [Modes](#modes). Left out, it
    is for every mode, or the one its action does anything in.

**Returns**

Nothing. A later binding replaces an earlier binding for the same key and
mode.

**Errors**

Raises an error when the key, action or mode is invalid.

**Example**

	onon.bind("<C-p>", function()
	  onon.page(1)
	end)
	onon.bind("<C-e>", onon.edit_in_editor, { mode = "i" })


#### <code>onon.unbind</code>

<code>onon.unbind(key[, opts])</code> removes a key binding.

**Parameters**

  - key: The key or key sequence to remove.
  - opts: Optional table. `mode` is the mode of the binding to remove, or a
    list, as in `onon.bind`; without it, all the key's are.

**Returns**

Nothing. Removing an unbound key is harmless.

**Errors**

Raises an error when the key or mode is invalid.

**Example**

	onon.unbind("<C-p>")
	onon.unbind("<C-g>", { mode = "i" })


#### <code>onon.bind_mouse</code>

<code>onon.bind_mouse(event, action)</code> binds a mouse event to an action or Lua callback.

**Parameters**

  - event: A mouse event such as `wheel_down`, `left_down`, or
    `<C-wheel_up>`. See [Key and mouse names](#key-and-mouse-names).
  - action: A bindable action or a Lua callback.

**Returns**

Nothing.

**Errors**

Raises an error when the event or action is invalid.

**Example**

	onon.bind_mouse("<C-wheel_up>", onon.zoom_in)


#### <code>onon.unbind_mouse</code>

<code>onon.unbind_mouse(event)</code> removes a mouse binding.

**Parameters**

  - event: The mouse event to remove.

**Returns**

Nothing. Removing an unbound event is harmless.

**Errors**

Raises an error when the event is invalid.

**Example**

	onon.unbind_mouse("middle_down")


#### <code>onon.command</code>

<code>onon.command(command)</code> executes a viewer command.

**Parameters**

  - command: A viewer command, with or without the leading colon.

**Returns**

Nothing.

**Errors**

Raises an error when the command is invalid or cannot be executed.

**Example**

	onon.command(":fit width")


#### <code>onon.mode</code>

<code>onon.mode()</code> returns the current viewer input mode.

**Returns**

The current input mode: normal; visual, with `select_text`'s cursor on the
page; command, goto or search, in those prompts; or insert, where any other
text is typed. nil without a viewer host.

**Example**

	if onon.mode() == "normal" then onon.message("ready") end


#### <code>onon.pending_keys</code>

<code>onon.pending_keys()</code> returns pending key-sequence tokens.

**Returns**

An array of pending key-sequence tokens.

**Example**

	for _, key in ipairs(onon.pending_keys()) do onon.log("debug", key) end


#### <code>onon.current_count</code>

<code>onon.current_count()</code> returns the pending numeric action count.

**Returns**

The pending numeric prefix as a string, or an empty string when no count is pending.

**Example**

	onon.message("count: " .. onon.current_count())


#### <code>onon.clear_pending_keys</code>

<code>onon.clear_pending_keys()</code> clears pending key, mark, and numeric-count input.

**Returns**

Nothing.

**Example**

	onon.clear_pending_keys()


### Messages and interface

#### <code>onon.message</code>

<code>onon.message([text])</code> reads or replaces the viewer's status message.

**Parameters**

  - text: Optional replacement status message.

**Returns**

The current message as a string.

**Example**

	onon.message("ready")
	local current = onon.message()


#### <code>onon.prompt</code>

<code>onon.prompt(spec, callback)</code> asks a question in onon's prompt, as notes and form fields are
typed in: the status bar, or a box where the `prompts` option places
`prompt`.

**Parameters**

  - spec: A table of `label`, what is asked for, which is required; `text`,
    what is there to start with; `lines`, true to take more than one line,
    with `new_line` or an editor, as in a note; and `secret`, true to hide
    what is typed.
  - callback: Receives the text typed, exactly as typed, once `confirm`
    (Enter) is pressed, or nil if the prompt is closed instead.

**Returns**

Nothing. A prompt already open is closed for it, but menus stay open under
it, and it may be asked from either callback to ask one thing after another.

**Errors**

Raises an error without a label or a callback, or before the viewer has
started.

**Example**

	onon.bind("gp", function()
	  onon.prompt({ label = "Page" }, function(text)
	    if text then onon.page(tonumber(text)) end
	  end)
	end)


#### <code>onon.log</code>

<code>onon.log(level, message)</code> writes a diagnostic without changing the user-facing message.

**Parameters**

  - level: debug, info, warn, or error.
  - message: Diagnostic text written to the application log, tagged with
    the plugin responsible, or config outside plugin code.

**Returns**

Nothing. The viewer's user-facing message is unchanged.

**Example**

	onon.log("info", "plugin loaded")


#### <code>onon.ui.create</code>

<code>onon.ui.create(spec)</code> creates a view: a menu or panel of rows, or a body a plugin
draws, with text fields, buttons and check boxes, placed in the window,
pinned to a point or page, or docked.

The spec may contain id, title, detail, rows, selected, scroll, query, searchable,
filter, empty, columns, prompt, modal, stack, width, height, anchor, at,
dock, resizable, draw, and the callbacks on_select, on_selection_changed,
on_query_changed, on_input, on_submit, on_click, on_key, on_action,
on_mouse, and on_close. Rows may be strings or row tables with text,
value, id, secondary, hint, depth, disabled, key, marker, heading, swatch,
checked, button, edit, and cells fields. See UI views below.

**Returns**

A view object with show, close, visible, redraw, size, focus, row, query and field setters, and state accessors.

**Example**

	local view = onon.ui.create({
	  title = "Recent files",
	  rows = onon.recent_files(10),
	  on_select = function(_, path) onon.open(path) end,
	})
	view:show()


#### <code>onon.clipboard.get_text</code>

<code>onon.clipboard.get_text()</code> returns the current clipboard contents as UTF-8 text.

**Returns**

The current clipboard contents as UTF-8 text.

**Errors**

Raises an error when clipboard access is unavailable.


#### <code>onon.clipboard.set_text</code>

<code>onon.clipboard.set_text(text)</code> replaces the clipboard with UTF-8 text.

**Parameters**

  - text: UTF-8 text to place on the clipboard.

**Returns**

Nothing.


### Scheduling and plugins

#### <code>onon.schedule</code>

<code>onon.schedule(callback)</code> queues a callback on the main Lua thread after the current dispatch.

**Parameters**

  - callback: A zero-argument callback to run on the main Lua thread after the current dispatch.

**Returns**

An operation handle with numeric id, cancel(), and active() members.

**Example**

	local handle = onon.schedule(function() onon.message("later") end)


#### <code>onon.plugin.register</code>

<code>onon.plugin.register(id[, spec])</code> registers and returns a lazily loaded plugin module.

**Parameters**

  - id: The plugin ID currently being loaded by require.
  - spec: Optional plugin option declarations.

**Returns**

The plugin module table.

**Errors**

Raises an error when the ID is invalid, undiscovered, disabled, or does not
match the plugin currently being loaded.

**Example**

	local plugin = onon.plugin.register("my-plugin")


### Render cache

#### <code>onon.cache.limit</code>

<code>onon.cache.limit([mib])</code> reads or changes the render cache memory limit in MiB.

An omitted limit reads the current limit; supplying an integer changes it and
returns the resulting limit. 0 removes the limit.


#### <code>onon.cache.entries</code>

<code>onon.cache.entries()</code> returns the number of cached page tiles and thumbnails.

**Returns**

The number of rendered textures currently held in the render cache.

**Example**

	onon.log("debug", tostring(onon.cache.entries()))


#### <code>onon.cache.pending</code>

<code>onon.cache.pending()</code> returns the number of queued tile renders.

**Returns**

The number of tile renders waiting to be processed.

**Example**

	if onon.cache.pending() > 0 then onon.message("rendering") end


#### <code>onon.cache.clear</code>

<code>onon.cache.clear()</code> drops all rendered tiles and thumbnails.

**Returns**

Nothing.

**Example**

	onon.cache.clear()


### Application

#### <code>onon.version</code>

<code>onon.version()</code> returns onon's version.

**Returns**

The release tag onon was built from, such as v0.7.0, or dev for a build not
made from a tag.

**Example**

	onon.log("info", "running onon " .. onon.version())


#### <code>onon.check_updates</code>

<code>onon.check_updates(callback)</code> asks GitHub, in the background, whether a newer onon
release exists, as :check-updates does, and calls a callback with what it
found.

**Parameters**

  - callback: Receives an [Update info](#update-info) table once the check
    finishes. A git build, whose version names its commit, is checked for
    newer commits on main instead. Other builds that are not a release,
    such as dev builds, are not checked: success is false and error says
    why.

**Returns**

An operation handle with numeric id, cancel(), and active() members.

**Example**

	onon.check_updates(function(info)
	  if info.available then
	    onon.message("onon " .. info.latest .. " is available")
	  end
	end)


### Platform, path and JSON

<a id="portable-api"></a>

The `onon` tables below are available to configuration and plugin Lua code.

| Module | Returns / fields | Description |
|---|---|---|
| <code>onon.platform</code> | [Platform](#platform) | Also available from `require("onon.platform")`. The system onon runs on and its directories. |
| <code>onon.path</code> | table | Also available from `require("onon.path")`. Fields: `separator`, `list_separator`; functions: `join(...)`, `clean(path)`, `basename(path)`, `dirname(path)`, `extension(path)`, `is_absolute(path)`, `absolute(path)`, `relative(base, target)`, and `expand_home(path)`. Operations use native platform path rules; `expand_home` expands only `~`, `~/...`, and `~\...`. |
| <code>onon.json</code> | table | Also available from `require("onon.json")`. `encode(value)` returns compact JSON and `decode(text)` returns a Lua value. `null` is the stable module-local JSON null sentinel. Arrays require contiguous positive integer keys; objects require string keys. Cycles, sparse or mixed tables, non-finite numbers, unsupported Lua values, and trailing input are errors. Decoded empty arrays and objects retain their shape when re-encoded. |

### Document inspection

These read the open document. The [Document](#document) table's fields are refreshed when the document changes. The functions below raise an error when no document is open. Rectangles are `x0`, `y0`, `x1`, `y1` in unrotated PDF points. [Lua tables](#lua-tables) lists the fields of each table they return.

| Function | Returns / fields | Description |
|---|---|---|
| <code>onon.document.metadata()</code> | [Document metadata](#document-metadata) | Return the document's metadata. Absent fields are empty strings. |
| <code>onon.document.outline()</code> | [Outline entry](#outline-entry)[] | Return the outline as a tree, each entry holding the entries under it in `children`. |
| <code>onon.document.page_info(page)</code> | [Page info](#page-info) | Return a 1-based page's label and size. Sizes are unrotated PDF points; an out-of-range page raises an error. |
| <code>onon.document.selection()</code> | [Selection](#selection) | Return the current selection: its text and where it is on each page. `pages` is empty when nothing is selected. |
| <code>onon.document.annotations([page])</code> | [Annotation](#annotation)[] | Return a 1-based page's annotations, or without one every page's, in the order they come down each page. Links and form fields are not included, and a document that is not a PDF has none. The text they mark is read the first time it is asked for, so in a long document with many of them the first call takes a moment. |
| <code>onon.document.add_annotation(spec)</code> | integer | Add an annotation from an [Annotation spec](#annotation-spec) and return its ID. This, `edit_annotation` and `delete_annotation` each make one edit, which `undo` undoes and `:write` saves. They raise an error when the document is not a PDF. |
| <code>onon.document.edit_annotation(page, id, changes)</code> | none | Change the annotation with an ID on a 1-based page: `changes` is a table of those of `type`, `color` and `note` to change, as in an [Annotation spec](#annotation-spec). An empty `note` takes it off, and only one that marks text can be given a `type`, `highlight`, `underline` or `strikeout`. |
| <code>onon.document.delete_annotation(page, id)</code> | none | Delete the annotation with an ID on a 1-based page. |
| <code>plugin.document:page_text(page, callback)</code> | [Handle](#handle) | Extract a page's text asynchronously, calling `callback` with a [Page text result](#page-text-result). |
| <code>plugin.document:page_links(page, callback)</code> | [Handle](#handle) | Read a page's links asynchronously, calling `callback` with a [Page links result](#page-links-result). |

## Lua tables

Every table onon gives Lua code or takes from it, with its fields. A type such as `string[]` is a list, and `{ [string]: string }` a table keyed by strings. The fields of a table onon takes may be left out unless they say they are required.

- `onon.document`: see [Document](#document).
- `onon.platform`: see [Platform](#platform).
- `onon.config`: the configuration's own [Plugin module](#plugin-module); see [Plugins in config.lua](#plugins-in-configlua).
- `onon.options` (alias `onon.o`): all entries from the configuration-options table.
- `onon.theme`: the theme; see [Theme](#theme). Read or assign whole, or one field at a time.
- `onon.themes`: each built-in theme as a fresh table, such as `onon.themes.birch`.
- `onon.ui.create`'s spec and rows: see [UI views](#ui-views).
- `onon.cache`, `onon.tabs`, `onon.ui`, and `onon.plugin`: their functions are in [Lua API](#lua-api).

### Document and platform

`onon.platform`, `onon.document` and its functions, `onon.tabs`, and a plugin's `document`, give these. Coordinates are in unrotated PDF points from the page's top left.

#### Platform

**Source:** `onon.platform`

`onon.platform`, also `require("onon.platform")`. Directories are absolute when the system gives one, and empty when it does not.

| Field | Type | Description |
|---|---|---|
| <code>os</code> | string | `linux`, `macos` or `windows`. |
| <code>arch</code> | string | The processor architecture, as Go names it: `amd64`, `arm64` and so on. |
| <code>hostname</code> | string | The machine's name, up to its first dot; empty when the system gives none. |
| <code>home_dir</code> | string | The user's home directory. |
| <code>config_dir</code> | string | The directory onon reads `config.lua` from. |
| <code>data_dir</code> | string | onon's data directory. |
| <code>cache_dir</code> | string | onon's cache directory. |
| <code>temp_dir</code> | string | The system's temporary directory. |

#### Document

**Source:** `onon.document`

`onon.document`, refreshed when the document changes. Its functions raise an error when no document is open.

| Field | Type | Description |
|---|---|---|
| <code>path</code> | string | The document's path or URL; empty when none is open. |
| <code>name</code> | string | Its file name. |
| <code>extension</code> | string | Its extension, lower case, without the dot. |
| <code>exists</code> | boolean | Whether the file exists. |
| <code>size_bytes</code> | integer | The file's size; only set when it exists. |
| <code>page_count</code> | integer | Its number of pages; only set once the document is open. |
| <code>metadata()</code> | function | Returns its [Document metadata](#document-metadata). |
| <code>outline()</code> | function | Returns its outline: a list of [Outline entry](#outline-entry) tables, empty when it has none. |
| <code>page_info(page)</code> | function | Returns [Page info](#page-info) for a 1-based page; an out-of-range page raises an error. |
| <code>selection()</code> | function | Returns the current [Selection](#selection). |

#### Tab

**Source:** `onon.tabs.list()`

One of the window's tabs, as `onon.tabs.list()` gives them.

| Field | Type | Description |
|---|---|---|
| <code>index</code> | integer | Its 1-based position, as `onon.tabs.select` and `onon.tabs.close` take. |
| <code>path</code> | string | The path or URL of its document; empty for an empty tab. |
| <code>name</code> | string | The name it shows. |
| <code>page</code> | integer | The 1-based page it shows; 0 before its document opens. |
| <code>page_count</code> | integer | Its document's number of pages; 0 before it opens. |
| <code>modified</code> | boolean | Whether it has unsaved edits. |
| <code>active</code> | boolean | Whether it is the tab shown. |

#### Rectangle

**Source:** page bounds and selection geometry

An area of a page.

| Field | Type | Description |
|---|---|---|
| <code>x0</code> | number | Left edge. |
| <code>y0</code> | number | Top edge. |
| <code>x1</code> | number | Right edge. |
| <code>y1</code> | number | Bottom edge. |

#### Document metadata

**Source:** `onon.document.metadata()`

Every field is a string, empty when the document does not give it.

| Field | Type | Description |
|---|---|---|
| <code>format</code> | string | The document's format, as MuPDF names it. |
| <code>encryption</code> | string | How it is encrypted, as MuPDF describes it. |
| <code>title</code> | string | The document's title. |
| <code>author</code> | string | Its author. |
| <code>subject</code> | string | Its subject. |
| <code>keywords</code> | string | Its keywords, as one string. |
| <code>creator</code> | string | The application that made the original. |
| <code>producer</code> | string | The application that wrote the file. |
| <code>creation_date</code> | string | When it was made, as the document writes it. |
| <code>modification_date</code> | string | When it last changed, as the document writes it. |

#### Outline entry

**Source:** `onon.document.outline()`

| Field | Type | Description |
|---|---|---|
| <code>title</code> | string | The entry's text. |
| <code>uri</code> | string | Its link target, or empty. |
| <code>external</code> | boolean | Whether `uri` leads out of the document. |
| <code>page</code> | integer | The 1-based page it goes to, or 0 when it goes to none. |
| <code>x</code> | number or nil | Where on the page it goes, when it says. |
| <code>y</code> | number or nil | Where on the page it goes, when it says. |
| <code>children</code> | [Outline entry](#outline-entry)[] | The entries under it; empty when it has none. |

#### Page info

**Source:** `onon.document.page_info(page)`

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page. |
| <code>label</code> | string | Its page label, such as `iv`, or empty when it has none. |
| <code>width</code> | number | Its width. |
| <code>height</code> | number | Its height. |
| <code>bounds</code> | [Rectangle](#rectangle) | Its box. |

#### Selection

**Source:** `onon.document.selection()`

| Field | Type | Description |
|---|---|---|
| <code>active</code> | boolean | Whether text is selected. |
| <code>text</code> | string | The selected text. |
| <code>pages</code> | [Selection page](#selection-page)[] | Each page the selection covers, in page order; empty when nothing is selected. |

#### Selection page

**Source:** `onon.document.selection()` → `pages`

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page. |
| <code>quads</code> | [Rectangle](#rectangle)[] | The bounding rectangle of each piece of the selection on it. |

#### Annotation

**Source:** `onon.document.annotations()`

| Field | Type | Description |
|---|---|---|
| <code>id</code> | integer | Its ID, for `edit_annotation` and `delete_annotation`. It stays the same as other annotations change, except for the few PDFs that write annotations into the page itself, where it is negative. |
| <code>page</code> | integer | The 1-based page it is on. |
| <code>type</code> | string | `highlight`, `underline`, `strikeout` or `note`, or for one onon does not add its PDF type in lower case, such as `ink`. |
| <code>text</code> | string | The text it marks, on one line; empty when it marks none. |
| <code>note</code> | string | Its note, or empty. |
| <code>author</code> | string | Who made it, when it says; else empty. |
| <code>color</code> | string or nil | Its colour as `#rrggbb`, when it has one. |
| <code>bounds</code> | [Rectangle](#rectangle) | Its area on the page. |
| <code>quads</code> | [Rectangle](#rectangle)[] | The bounding rectangle of each piece of text it marks. |
| <code>modified</code> | integer or nil | When it last changed, in Unix seconds, when it says. |

#### Annotation spec

**Source:** `onon.document.add_annotation()`

The text selected can be marked with the `page` and `quads` of each of `onon.document.selection().pages`.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page to add it to. |
| <code>quads</code> | [Rectangle](#rectangle)[] | The areas to mark. A `note` is put at the first. |
| <code>type</code> | string | `highlight`, `underline`, `strikeout` or `note`, an icon that marks no text; `highlight` unless given. |
| <code>color</code> | string | Its colour, as `#rrggbb` or by name, as the `annotations` option has it; the last one used for its type unless given. |
| <code>note</code> | string | Its note, which may have several lines. |

#### Page link

**Source:** `plugin.document:page_links()` → `links`

Each of a [Page links result](#page-links-result)'s `links`.

| Field | Type | Description |
|---|---|---|
| <code>bounds</code> | [Rectangle](#rectangle) | The link's area on the page. |
| <code>uri</code> | string | Its target, or empty. |
| <code>external</code> | boolean | Whether `uri` leads out of the document. |
| <code>page</code> | integer | The 1-based page it goes to, or 0 when it goes to none. |
| <code>x</code> | number or nil | Where on the page it goes, when it says. |
| <code>y</code> | number or nil | Where on the page it goes, when it says. |

### Plugin tables

A plugin describes itself with these, and its module has the functions that take the rest.

#### Plugin manifest

**Source:** `onon-plugin.json`

`onon-plugin.json` in the plugin's directory, which may be left out. Unrecognised fields are ignored.

| Field | Type | Description |
|---|---|---|
| <code>id</code> | string | The plugin's ID, which `require` loads it by; the directory's name unless given. |
| <code>version</code> | string | Its version, shown as the module's `version`. |
| <code>module</code> | string | The module to load: `lua/<module>.lua` or `lua/<module>/init.lua`; the ID unless given. |
| <code>dependencies</code> | string[] | IDs of plugins it may `require`, loaded before it. |

#### Plugin spec

**Source:** `onon.plugin.register(id[, spec])`

The second argument of `onon.plugin.register(id[, spec])`.

| Field | Type | Description |
|---|---|---|
| <code>options</code> | table | The plugin's options, by name: each an [Option declaration](#option-declaration). They are set as `plugin-id.name`, with `onon.options` or `:set`, and read and assigned on the module as `plugin.name`. |

#### Option declaration

**Source:** plugin spec `options`

| Field | Type | Description |
|---|---|---|
| <code>type</code> | string | `boolean`, `integer`, `number`, `string`, `path`, `command` or `list`; assigned values must be of it. Unless given, `boolean`, `number` or `list` for a default of that type, else `string`. |
| <code>default</code> | any | Its value until set; `false`, `0`, `""` or `{}`, by its type, unless given. |
| <code>description</code> | string | What it does. |

#### Plugin module

**Source:** `onon.plugin.register()` / `require()` result, and `onon.config`

What `onon.plugin.register` and `require("plugin-id")` return; `onon.config` is the configuration's own. Its functions are methods, called with `:` as `plugin:on("page_changed", callback)`; the `register_*` functions and `on` work only while the plugin is loading. Fields assigned on it are kept as the plugin's own.

| Field | Type | Description |
|---|---|---|
| <code>id</code> | string | The plugin's ID. |
| <code>version</code> | string | The manifest's version, or empty. |
| <code>actions</code> | table | The plugin's actions by name, as `register_action` returned them. |
| <code>fs</code> | table | `read_dir` and `stat`; see [Plugins](#plugins). |
| <code>timer</code> | table | `after` and `every`. |
| <code>storage</code> | table | `get`, `set`, `delete` and `keys`. |
| <code>http</code> | table | `request`. |
| <code>document</code> | table | `page_text` and `page_links`. |
| <code>register_action(name[, spec], callback)</code> | function | Adds the action `plugin-id.name`, run by `callback()`, with an [Action spec](#action-spec). Returns the action, to pass to `onon.bind`. |
| <code>register_command(name[, spec], callback)</code> | function | Adds the command `:plugin-id-name`; `name` cannot contain `-`. `callback` is given a [Command context](#command-context). Takes a [Command spec](#command-spec), and returns the command's full name. |
| <code>on(event, callback)</code> | function | Calls `callback(payload)` for each event; see [Events](#events). Returns the subscription's ID, an integer. |
| <code>off(id)</code> | function | Removes the subscription `on` returned `id` for. |
| <code>job(spec, callback)</code> | function | Starts a [Job spec](#job-spec)'s process, calling `callback` with its [Job result](#job-result). Returns a [Handle](#handle). |

#### Action spec

**Source:** `plugin:register_action()`

| Field | Type | Description |
|---|---|---|
| <code>description</code> | string | What it does; its full name unless given. |
| <code>countable</code> | boolean | Whether a count can be typed before its keys; false unless set. |

#### Command spec

**Source:** `plugin:register_command()`

| Field | Type | Description |
|---|---|---|
| <code>description</code> | string | Shown in the help menu; `:plugin-id-name` unless given. |
| <code>arg_completions</code> | string[] | Arguments offered as the command is typed. |

#### Command context

**Source:** plugin command callback

What a command's callback is given.

| Field | Type | Description |
|---|---|---|
| <code>name</code> | string | The command's full name, as `plugin-id-name`. |
| <code>raw</code> | string | Everything typed after the command. |
| <code>args</code> | string[] | `raw` split at whitespace. |

#### Filesystem options

**Source:** `plugin.fs:read_dir()` / `stat()`

The optional `options` of `plugin.fs:read_dir` and `plugin.fs:stat`.

| Field | Type | Description |
|---|---|---|
| <code>follow_symlinks</code> | boolean | Follow a symlink given as `path` instead of describing the link itself; false unless set. |

#### HTTP request

**Source:** `plugin.http:request()`

The `spec` of `plugin.http:request`.

| Field | Type | Description |
|---|---|---|
| <code>url</code> | string | Required; `http://` or `https://`. |
| <code>method</code> | string | `GET` unless given. |
| <code>headers</code> | { [string]: string } | Request headers by name. |
| <code>body</code> | string | The request body. |
| <code>timeout_ms</code> | integer | Milliseconds before the request is given up; no limit unless greater than 0. |

#### Job spec

**Source:** `plugin:job()`

The `spec` of `plugin:job`. The command runs without a shell.

| Field | Type | Description |
|---|---|---|
| <code>command</code> | string | Required; the program, a path or a name found on `PATH`. |
| <code>args</code> | string[] | Its arguments. |
| <code>cwd</code> | string | The directory it runs in; onon's own unless given. |
| <code>env</code> | { [string]: string } | Environment variables added to onon's. |
| <code>stdin</code> | string | Written to its standard input. |
| <code>timeout_ms</code> | integer | Milliseconds before it is killed; no limit unless greater than 0. |

### Results

Callbacks are given these. The results of a plugin's filesystem, HTTP, document and job calls, and of `onon.check_updates`, have the [Operation result](#operation-result)'s fields as well as their own; timers and `onon.schedule` call their callbacks with nothing.

#### Handle

**Source:** `onon.schedule()` and async plugin calls

Returned by `onon.schedule` and every asynchronous plugin call.

| Field | Type | Description |
|---|---|---|
| <code>id</code> | integer | The operation's ID, which its result carries too. |
| <code>cancel()</code> | function | Stops the operation without calling its callback. Calling it again does nothing. |
| <code>active()</code> | function | Returns true until the operation completes or is cancelled; a repeating timer stays active until cancelled. |

#### Operation result

**Source:** async operation callback

| Field | Type | Description |
|---|---|---|
| <code>id</code> | integer | The [Handle](#handle)'s ID. |
| <code>success</code> | boolean | Whether the operation did what it was asked. |
| <code>error</code> | string | Why it failed, or empty. |
| <code>timed_out</code> | boolean | Whether its `timeout_ms` ran out. |
| <code>cancelled</code> | boolean | Always false: a cancelled operation calls nothing. |

#### Picker result

**Source:** `onon.pick_file()` / `onon.pick_directory()` callback

What `onon.pick_file` and `onon.pick_directory` give their callbacks.

| Field | Type | Description |
|---|---|---|
| <code>success</code> | boolean | Whether a path was picked. |
| <code>path</code> | string | The path picked, or empty. |
| <code>cancelled</code> | boolean | Whether the picker was closed without picking, which is not an error. |
| <code>error</code> | string | Why the picker failed, or empty. |

#### Update info

**Source:** `onon.check_updates()` callback

What `onon.check_updates` gives its callback, with the [Operation result](#operation-result)'s fields. `:check-updates` reports the same check.

| Field | Type | Description |
|---|---|---|
| <code>current</code> | string | The running version. |
| <code>latest</code> | string | The latest release's version, or for a git build main's latest commit; empty if the check failed. |
| <code>available</code> | boolean | Whether `latest` is newer than `current`. |
| <code>behind</code> | integer | For a git build, how many commits main has that it does not; else 0. |
| <code>method</code> | string | The package manager onon was installed with, or empty for a download. |
| <code>url</code> | string | The releases page, or for a git build main's commits. |

#### File info

**Source:** `plugin.fs:stat()` result / `read_dir()` entries

A `plugin.fs:stat` result, and each of a `read_dir` result's `entries`.

| Field | Type | Description |
|---|---|---|
| <code>name</code> | string | The file's name. |
| <code>path</code> | string | Its path. |
| <code>type</code> | string | `file`, `directory`, `symlink` or `other`. |
| <code>size_bytes</code> | integer | Its size. |
| <code>modified_unix</code> | integer | When it last changed, in whole seconds since the Unix epoch. |
| <code>error</code> | string | In `entries`: why the entry could not be read, its `size_bytes` and `modified_unix` then 0; else empty. |

#### Directory result

**Source:** `plugin.fs:read_dir()` result

A `plugin.fs:read_dir` result.

| Field | Type | Description |
|---|---|---|
| <code>entries</code> | [File info](#file-info)[] | The directory's entries. |

#### HTTP response

**Source:** `plugin.http:request()` callback

A `plugin.http:request` result. An HTTP error status is still a response, and `success` is true.

| Field | Type | Description |
|---|---|---|
| <code>status</code> | integer | The HTTP status code, or 0 when no response came. |
| <code>headers</code> | { [string]: string[] } | Response headers by name, each a list of its values. |
| <code>body</code> | string | The response body. |

#### Job result

**Source:** `plugin:job()` callback

A `plugin:job` result. `success` needs the process to exit with 0, in time.

| Field | Type | Description |
|---|---|---|
| <code>code</code> | integer | The exit code, or -1 when there is none. |
| <code>stdout</code> | string | Its standard output. |
| <code>stderr</code> | string | Its standard error. |

#### Background document

**Source:** `onon.load_document()`

A document `onon.load_document` loaded without a tab, to read or draw a file other than the one shown. It is not in the tabs, the recent files or the session. At most 8 are open at once: opening another closes the one used least recently. They close when the configuration reloads. `metadata`, `outline`, `page_info` and `annotations` raise an error unless it is open.

| Field | Type | Description |
|---|---|---|
| <code>path</code> | string | The document's absolute path. |
| <code>state()</code> | function | Returns `opening`, `open`, `failed` or `closed`. |
| <code>page_count()</code> | function | Returns its number of pages; 0 unless it is open. |
| <code>error()</code> | function | Returns why it failed to open, such as `password required`; else empty. |
| <code>metadata()</code> | function | Returns its [Document metadata](#document-metadata), as `onon.document.metadata()` does the shown document's. |
| <code>outline()</code> | function | Returns its outline, a list of [Outline entry](#outline-entry) tables. |
| <code>page_info(page)</code> | function | Returns [Page info](#page-info) for a 1-based page. |
| <code>annotations([page])</code> | function | Returns its annotations, a list of [Annotation](#annotation) tables, as `onon.document.annotations` does. |
| <code>page_text(page, callback)</code> | function | Reads a page's text asynchronously, as `plugin.document:page_text` does. Returns a [Handle](#handle). |
| <code>page_links(page, callback)</code> | function | Reads a page's links asynchronously, as `plugin.document:page_links` does. Returns a [Handle](#handle). |
| <code>prepare_page(page, width [, callback])</code> | function | Renders a 1-based page ahead of drawing it, as sharp as `canvas:document_page` draws it `width` logical pixels wide in this window, so that it is there the first time it is drawn rather than the page's colour. The callback, if given, is called with a [Page prepared result](#page-prepared-result) once it is rendered, straight away if it already is. With a callback, returns a [Handle](#handle). |
| <code>close()</code> | function | Closes it, with the pages drawn of it. |

#### Background document result

**Source:** `onon.load_document()` callback

What `onon.load_document`'s callback is given. `success` is whether it opened.

| Field | Type | Description |
|---|---|---|
| <code>page_count</code> | integer | Its number of pages; 0 if it failed. |

#### Page prepared result

**Source:** background document `prepare_page()` callback

What a background document's `prepare_page` callback is given. `success` is whether the page is rendered.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page. |

#### Page text result

**Source:** `plugin.document:page_text()` callback

A `plugin.document:page_text` result.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page. |
| <code>text</code> | string | Its text. |

#### Page links result

**Source:** `plugin.document:page_links()` callback

A `plugin.document:page_links` result.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page. |
| <code>links</code> | [Page link](#page-link)[] | Its links. |

## Events

What `plugin:on(event, callback)` and `onon.config:on(event, callback)` give their callbacks. `shutdown` gives an empty table.

### Document event

**Source:** document event callbacks

`app_ready`, `document_opened`, `document_reloaded`, `config_reloaded`, `document_close_pre` and `document_closed`.

| Field | Type | Description |
|---|---|---|
| <code>document</code> | table | `path`, `name`, and `page_count`, an integer, of the document concerned; `path` is empty when none is open. |
| <code>generation</code> | integer | A number that changes whenever a document is opened or reloaded. |

### Opening event

**Source:** `document_open_pre` callback

`document_open_pre`, before a document opens.

| Field | Type | Description |
|---|---|---|
| <code>document</code> | table | The `path` and `name` of the document opening. |

### Mouse button event

**Source:** `mouse_button_pre` / `mouse_button` callbacks

`mouse_button_pre`, before onon handles a press or release, and `mouse_button`, after. A `mouse_button_pre` callback returning true keeps onon from handling it.

| Field | Type | Description |
|---|---|---|
| <code>phase</code> | string | `down` or `up`. |
| <code>button</code> | string | `left`, `middle`, `right`, `x1` or `x2`. |
| <code>x</code> | number | Where the pointer is, from the window's left. |
| <code>y</code> | number | Where the pointer is, from the window's top. |
| <code>modifiers</code> | table | Booleans `ctrl`, `shift`, `alt` and `gui`, the last Cmd on macOS and the Super or Windows key elsewhere. |
| <code>inside_document</code> | boolean | Whether the pointer is over a page. |
| <code>page</code> | integer | Over a page: the 1-based page. |
| <code>page_x</code> | number | Over a page: where on it, in points from its left. |
| <code>page_y</code> | number | Over a page: where on it, in points from its top. |

### Selection event

**Source:** `selection_changed` callback

`selection_changed`.

| Field | Type | Description |
|---|---|---|
| <code>active</code> | boolean | Whether text is selected. |
| <code>text</code> | string | The selected text. |
| <code>pages</code> | integer[] | The 1-based pages the selection covers, in order. [`onon.document.selection()`](#selection) gives where on them. |

### Annotations event

**Source:** `annotations_changed` callback

`annotations_changed`, when an annotation is added, edited or deleted, or that is undone or redone.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page it was on. [`onon.document.annotations(page)`](#annotation) gives what is on it now. |

### Page event

**Source:** `page_changed` callback

`page_changed`.

| Field | Type | Description |
|---|---|---|
| <code>page</code> | integer | The 1-based page now current. |
| <code>label</code> | string | Its page label, or its number when it has none. |
| <code>previous_page</code> | integer | The 1-based page current before. |
| <code>page_count</code> | integer | The document's number of pages. |

### Zoom event

**Source:** `zoom_changed` callback

`zoom_changed`.

| Field | Type | Description |
|---|---|---|
| <code>scale</code> | number | The zoom now, 1 being 100%. |
| <code>previous_scale</code> | number | The zoom before. |
| <code>percent</code> | number | The zoom now as a percentage. |

### Tab event

**Source:** `tab_changed` callback

`tab_changed`, when the window shows another tab.

| Field | Type | Description |
|---|---|---|
| <code>document</code> | table | `path`, `name`, and `page_count` of the document the tab now shown has open; `path` is empty when it has none. |
| <code>generation</code> | integer | A number that changes whenever a document is opened or reloaded. |
| <code>index</code> | integer | The 1-based position of the tab now shown. |
| <code>previous</code> | integer | The 1-based position of the tab shown before, or 0 when that tab was closed. |

### Tab list event

**Source:** `tab_list_changed` callback

`tab_list_changed`, when a tab of the window opens, closes or moves, or gains or loses unsaved edits, so a plugin drawing its own tabs can redraw them from `onon.tabs.list()`.

| Field | Type | Description |
|---|---|---|
| <code>reason</code> | string | `opened`, `closed`, `moved` or `modified`. |
| <code>index</code> | integer | The 1-based position of the tab that changed: where it is now, or where it was for one closed. |
| <code>count</code> | integer | How many tabs the window has now. |

### Option event

**Source:** `option_changed` callback

`option_changed`, after Lua code changes options.

| Field | Type | Description |
|---|---|---|
| <code>source</code> | string | What ran the code that changed them: the event's name for an event callback, `ui_select`, `ui_click` and so on for a view's callback, or `action`, `command`, `set`, `theme` or `plugin operation`. |

## Status bar

Show or hide the status bar with `onon.options.status_bar_visible`. Its look comes from the theme: `status_bar_style` places it along the bottom or floating as pills, `status_bar_padding` sets its horizontal spacing and `font.size` its text size, and the `status`, `status_left` and `status_right` elements style it further. The `status_bar_left` and `status_bar_right` options are templates with these substitutions:

| Placeholder | Value |
|---|---|
| `{message}` | Status message or active input prompt. |
| `{page}` | Current physical page, or the page range for a dual-page spread. |
| `{label}` | PDF page label, or the label range for a dual-page spread. |
| `{total}` | Total physical page count. |
| `{mode}` / `{fit}` | Current render mode and fit mode. |
| `{rot}` / `{zoom}` | Clockwise rotation in degrees and zoom as a percentage. |
| `{dual}` / `{cover}` | `dual` or `single`, and `cover` or `flat`. |
| `{search}` | Current match counter, such as `[2/5]`, or empty when there is no current match. |
| `{document}` | Document filename. |
| `{modified}` | `[+] ` while the document has unsaved edits, else empty. |
| `{input}` / `{prompt}` | Active input text and search prompt (`/` or `?`). |
| `$$` | A literal dollar sign. |

## UI views

Create views with `local view = onon.ui.create(spec)`, then call `view:show()`. A view is a menu or a panel: a list of rows, or a body its `draw` function draws, with text fields, buttons and check boxes. onon's own menus are views made the same way, so they and plugins' look and behave alike, and the theme styles both.

### Placing a view

| Field | Meaning |
|---|---|
| `id`, `title` | The view's name and the title in its header, drawn as given. A view with a `draw` function and no title has no header. |
| `detail` | Text drawn muted on the right of the header, as a count or a mode is, before the search and its count while the rows are searched; in a header with a `prompt`, before the count. |
| `modal` | True unless set false. A modal view is a menu: it takes the keys, closes on a click outside it, and replaces any other menu. A view that is not modal is a panel: it stays open over the document, under any menu, until closed, and takes the pointer over it, and the keys when it has them (see [Typing](#typing)). |
| `stack` | For a menu: opens it over the menu open, which closing it returns to, instead of replacing it. |
| `width`, `height` | Its size: logical pixels, or a percentage of the window such as `"30%"`; `"70%"` unless set, and at most the document's part of the window. A list fits its height to its rows. |
| `anchor` | Where it sits in the document's part of the window: `center` (the default), `top`, `bottom`, `left`, `right`, `top_left`, `top_right`, `bottom_left` or `bottom_right`, a little in from the edges. With `at`, the part of the view that sits at that point instead, `top_left` unless given: `bottom_left` for a popup above a point, `center` for one centred on it. |
| `at` | A point the view is pinned to: `{ x = 10, y = 40 }` in the window, in logical pixels, kept in the window, or `{ page = 3, x = 72, y = 100 }` on a page, in its points from its top left as the document events give them, moving with the page and hidden while it is not shown. |
| `attach` | Attaches the view to something it moves with: `{ view = other }`, another view, beside its selected row with its first row level with it, as a submenu is; or a box, `{ x = 10, y = 40, w = 120, h = 20 }` in the window or with `page` on a page, as `at` takes a point, below it as a dropdown is. `side` (`right`, `left`, `below` or `above`) is the side tried first; without room there it takes the other, and is kept in the window. While what it is attached to is not shown, it sits at its `anchor`. |
| `dock` | `left`, `right`, `top` or `bottom`: a panel against that side of the window, its `width` or `height` taken from the document, which lays itself out beside it. Panels docked to the same side stack inwards in the order they open. |
| `order` | For a docked view: where it sits among the bars and docked views along the window's edges, each taking its side of what those of lower order leave. The status bar is 10 (`status_bar_order`), the tab bar 20 (`tab_bar_order`) and docked views 30 unless they say, so by default a view docked at the bottom sits above the status bar, and one docked at the left stops at it; with `order = 0` it takes its side of the whole window. |
| `motion` | How the view moves: an animation for it to come in and go with, or a table of `enter` and `exit` for it and `rows`, `selection` and `cursor` for what moves in it, over the theme's `motion`, as `motion = { enter = "slide 200ms", rows = "fade 80ms stagger:10ms" }`. |
| `resizable` | For a docked view: its inner edge can be dragged to resize it. `view:size()` gives a view's width and height, and `view:set_size(width, height)` gives any view another where it is, without closing it, gliding there as its panel's motion times its opening, each as `width` and `height` are written and kept if nil. |

### Lists

| Field | Meaning |
|---|---|
| `rows` | The rows, each a string or a table; see below. |
| `selected`, `scroll`, `query` | The selected row (1-based), the first row shown, and the search query to start with. |
| `searchable` | Whether / searches the rows; true unless set false. |
| `filter` | Whether the query filters the rows; true unless set false, as for a view that sets its own rows for each query in `on_query_changed`. |
| `empty` | What the list says when it has no rows. |
| `columns` | Lays out rows' `cells` as a table: a list of columns, each with a `title`, a `width` (logical pixels, a percentage of the row, or `"*"`, the default, for a share of what the others leave) and an `align` (`left`, `center` or `right`). Titles show above the rows. |

A row is a string, its text, or a table of these fields. Other fields are the plugin's own, and come back with the row.

| Field | Type | Meaning |
|---|---|---|
| `text` | string | The row's text; with `cells` and no text, the cells joined by spaces. |
| `value` | string | What `on_select` is given as the value: the text unless set, or with `cells` the first cell. |
| `id` | string | The row's own name, given to its callbacks. |
| `secondary` | string | Drawn on the right. |
| `hint` | string | Drawn on the right, muted, while the row is selected and has no `secondary`, such as what Enter on it does. |
| `depth` | integer | Sets the row in a step for each level. |
| `disabled` | boolean | Disables the row. |
| `key` | string | A key binding, drawn in a column before the text. |
| `marker` | string | Drawn before the text in the secondary colour, in a column as wide as the widest row's marker, so the text of rows with and without one lines up. |
| `heading` | boolean | Makes the row a section title, which cannot be chosen. |
| `swatch` | colour | A colour drawn before the text, written as in the elements table. |
| `checked` | boolean | A check box before the text, checked or not; no check box unless set. |
| `button` | boolean | Draws the row as a button, as the keybind menu's Add a key… is. |
| `edit` | boolean or table | Makes choosing the row type into it rather than run `on_select`: see [Typing](#typing). `true` starts from its `secondary` text; a table may give the `text` to start from, a `hint` at what to type and a `placeholder` shown while nothing is. |
| `cells` | string[] | Its text in the view's `columns`, searched as its text is. |

### Drawing a view

`draw = function(canvas, box, state)` draws the view's body, below its header, in place of its rows; `canvas:default()` draws the rows. The canvas has the methods element draw functions have (see [Drawing](#drawing)), and those below. `box` is the body, and `state.scroll` how far it is scrolled.

- What the function draws below the body scrolls into it, by the wheel, the keys that move a list, the scrollbar, and `view:set_scroll(pixels)`.
- A function that returns true is drawn again on the next frame, for drawing that moves. Otherwise the view is drawn again after its callbacks and as the pointer moves between its regions; call `view:redraw()` when what it draws changes otherwise, as from a timer.
- If it fails, the error is reported once and the rows are drawn instead.

| Method | Draws |
|---|---|
| <code>canvas:text(x, y, text [, color] [, options])</code> | Text in `color`, the foreground unless given, its options `true` for bold, or a table of `color`, `bold`, `mono` (a monospaced font), `size` (logical pixels), `width` (to truncate to, or with `wrap = true` wrap to) and `align` (`left`, `center` or `right`, within the width, or about x without one). Lines break at newlines. Returns its width and height. |
| <code>canvas:measure(text [, options])</code> | Nothing; returns the width and height text would take. |
| <code>canvas:clip(x, y, w, h)</code> | Nothing; limits what is drawn after to the rect, until `canvas:clip()`. |
| <code>canvas:image(path, x, y [, w [, h]])</code> | A PNG, JPEG, GIF, WebP or BMP file, a path not absolute being from the configuration's directory, at its size in logical pixels, or a width or height given, keeping its proportions if only one is. It reloads when the file changes. Returns its width and height. |
| <code>canvas:page(page, x, y, w [, h [, area]])</code> | The page, turned as the document's are: its thumbnail fitted to the width, or within the width and height, rendering as it is first drawn. With `area`, `{ x =, y = [, zoom =] }`, the part of the page from that point, in its points, at the box's top left, at `zoom` times the document's zoom (1 unless set), drawn sharp from the page's tiles; it needs a height. Returns its width and height. |
| <code>canvas:document_page(doc, page, x, y, w [, h])</code> | A page of a [Background document](#background-document), fitted to the width, or within the width and height, upright: the page's colour until it renders, which it does once first drawn or once the document's `prepare_page` asks, cut to the corners of a panel whose corners are round, and nothing for a page it does not have or a document that failed to open. Returns its width and height. |
| <code>canvas:animate(key, target [, animation])</code> | Nothing; returns where the value named `key` is on its way to `target`, gliding as the animation's timing says, `"200ms ease-out"` unless given; a value not asked for on the frame before is at its target. Return true from the draw function while it moves. |
| <code>canvas:region(id, x, y, w, h)</code> | Nothing; names the rect for the pointer events over it, which carry the id. Returns whether the pointer is over it, for drawing it hovered. |
| <code>canvas:input(id, x, y, w [, options])</code> | The text field `id`, `w` wide, with options `placeholder`, `secret` (bullets for a password) and `lines` (more than one wraps, and takes a new line with the `new_line` action, on Shift-Enter). Returns its width and height. See [Typing](#typing). |
| <code>canvas:button(id, x, y, w, label)</code> | A button, `w` wide, clicked with the pointer, or with Space or Enter when Tab reaches it; `on_click(id)` hears of it. Returns its width and height. |
| <code>canvas:column([options])</code> | Nothing; returns a column that lays out what it draws down the canvas: see [Columns](#columns). |
| <code>canvas:checkbox(id, x, y, label, checked)</code> | A check box with its label, clicked as a button is; the plugin keeps whether it is checked, as `on_click` tells it. Returns its width and height. |

The fields, buttons and check boxes take the theme's `input`, `input_focused`, `button`, `button_focused` and `check` elements. The cursor shows an I-beam over a field and a hand over a button or check box.

### Columns

`canvas:column({ x =, y =, width =, gap = })` lays out a form, or anything drawn down a body, without working out where each thing goes: each method draws at the column's left, below what it drew last, `gap` (8 unless given) apart, and returns its width and height. The column starts at `x`, `y` (0, 0 unless given), `width` wide, as far in from the right as from the left unless given.

| Method | Draws |
|---|---|
| <code>col:text(text [, color] [, options])</code> | Text, as `canvas:text` draws it, wrapped to the column unless `wrap = false`. |
| <code>col:input(id [, options])</code> | A text field the column's width. |
| <code>col:button(id, label [, width])</code> | A button, the column's width unless given. |
| <code>col:checkbox(id, label, checked)</code> | A check box. |
| <code>col:page(page [, height [, area]])</code> | A page, or part of one, the column's width. |
| <code>col:document_page(doc, page [, height])</code> | A page of a [Background document](#background-document), the column's width. |
| <code>col:image(path [, w [, h]])</code> | An image. |
| <code>col:space(height)</code> | Nothing; moves down. |
| <code>col:y()</code> | Nothing; returns where the next thing goes. |

Everything a canvas draws out of sight, below or above what shows of the body, is neither drawn nor, for a page, rendered, so a view can draw all it holds, as every page of a long document, and costs only what shows.

### Typing

- `prompt = "Open"` puts a text field in the header, labelled with it, whose text is the query: typing filters a list without /, and Enter chooses the selected row, or runs `on_submit` if the view has one.
- `canvas:input` draws a text field. The first drawn has the typing until Tab, Shift-Tab or a click moves it; Tab and Shift-Tab move through the prompt, fields, buttons and check boxes in the order they are drawn. `view:field(id)` and `view:set_field(id, text)` read and write a field's text, before the view opens too, and `view:fields()` gives them all, as an `on_submit` reading a form wants. In a field of more than one line, Enter is a new line too if the view has no `on_submit`.
- A row with `edit` is typed into in place: Enter or a click on it, or `view:edit_row(index)`, turns its secondary text into the text being typed, all of it selected, with the hint after the row's text while there is room. `on_input` and `on_submit` hear it by the row's `id`, or its value without one; the `confirm` action keeps the text, and `close` drops it, with no callback. While it is typed into, the keys edit it rather than move through the list. onon's print dialog and options menu type their values this way.
- Fields and prompts edit as onon's own prompt does, with the same keys, a press placing the cursor, a drag selecting, and copy, cut and paste with the clipboard actions. Text an input method is composing shows underlined at the cursor. In a field of more than one line, the arrows, Home and End move by line.
- A menu has the keys while it is open. A panel takes them when clicked, if it has fields, buttons, check boxes, a prompt or `on_key`, or from `view:focus()`, until the `close` action, a click elsewhere, or `view:blur()`; `view:focused()` says whether it has them.

### Callbacks

| Callback | Runs |
|---|---|
| `on_select(index, value, text, id, row)` | When a row is chosen. `index` and `id` are the row's in the rows as set, however filtered, and `row` is the row as given, string or table. |
| `on_selection_changed(index, value, text, id, row)` | When a key, the pointer or the query moves the selection, not when the view opens or `set_selected` moves it, as for a live preview. |
| `on_query_changed(query)` | When the user changes the search query or prompt, not when `set_query` does. |
| `on_input(text, id)` | When the user changes a field's text, or a row's being typed into. |
| `on_submit(text, id)` | On Enter in a field, a row being typed into, or the prompt, whose `id` is nil. |
| `on_click(id)` | When a button or check box is clicked. |
| `on_key(key)` | For each key pressed while the view has the keys and is not being typed in, named as `bind` names it, before the view's own keys; returning true takes the key. |
| `on_action(action)` | For the action bound to a key pressed while the view has the keys, before the view runs it; returning true takes the action. |
| `on_mouse(event)` | For the pointer over the view, and after a press on it until the release; returning true keeps the view from handling it. `event.type` is `press`, `release`, `move`, `leave` or `wheel`; `event.x` and `event.y` are logical pixels from the top left of what the body draws, scrolled; `event.region` is the id of the region there; a press or release has `button` (`left`, `middle`, `right`, `x1` or `x2`) and a press `clicks`; a wheel has `dx` and `dy`, positive to the right and down. A press on a text field, button or check box goes to it instead. |
| `on_close()` | When the view closes: by `view:close()` or, for a menu, the user, another menu replacing it, or the document closing. |

View methods are `show()`, `close()`, `visible()`, `redraw()`, `size()`, `set_size(width, height)`, `focus()`, `blur()`, `focused()`, `set_title(title)`, `set_detail(detail)`, `set_rows(rows)`, `set_selected(index)`, `set_scroll(scroll)`, `set_query(query)`, `field(id)`, `fields()`, `set_field(id, text)`, `edit_row(index)`, `selected()`, `scroll()`, and `query()`. Selection indices are 1-based, with 0 meaning no selection. A drawn body's scroll is in logical pixels, a list's in rows. Once a view closes, its methods read the state it closed with, as `on_close` does, until it is shown again from its spec.

```lua
-- A sidebar of page thumbnails, docked left and resizable; clicking one
-- goes to it.
local sidebar = onon.ui.create({
  dock = "left", width = 144, resizable = true,
  draw = function(canvas, box)
    local size, y = box.w - 24, 8
    for page = 1, onon.page_count() do
      local _, h = canvas:page(page, 12, y, size)
      if canvas:region(page, 12, y, size, h) or page == onon.page() then
        canvas:stroke(canvas:path():rect(11, y - 1, size + 2, h + 2), "accent", 2)
      end
      y = y + h + 12
    end
  end,
  on_mouse = function(ev)
    if ev.type == "press" and ev.region then onon.page(ev.region) return true end
  end,
})
sidebar:show()

-- A form over the document, laid out by a column.
local form
form = onon.ui.create({
  title = "New bookmark", width = 360, height = 260,
  draw = function(canvas, box)
    local col = canvas:column({ x = 12, y = 8 })
    col:text("Name", "muted")
    col:input("name", { placeholder = "Chapter 1" })
    col:input("note", { placeholder = "Note", lines = 3 })
    col:button("save", "Save")
  end,
  on_click = function(id)
    if id == "save" then
      local fields = form:fields()
      onon.message("saved " .. fields.name)
      form:close()
    end
  end,
})
form:show()
```

## Plugins

Plugins are discovered without being executed. Enable one explicitly with `local plugin = require("plugin-id")`; only the required plugin and its declared dependencies execute. The entrypoint must call `onon.plugin.register("plugin-id"[, spec])`; `require` returns the registered module. A plugin's own modules load as Lua's `require` finds them, from its `lua` directory: `require("plugin-id.util")` loads `lua/plugin-id/util.lua`, beside the entrypoint, and `require("util")` loads `lua/util.lua`. Each plugin's modules are its own.

A plugin may describe itself in a [Plugin manifest](#plugin-manifest), `onon-plugin.json`, and declares its options in a [Plugin spec](#plugin-spec). The [Plugin module](#plugin-module) `register` returns has the functions below, and those that register actions, commands and event callbacks. Registered actions use `plugin-id.action`; commands use `:plugin-id-command`, where the command name cannot contain `-`; options use `plugin-id.option`.

| Function | Returns / fields | Description |
|---|---|---|
| <code>plugin.fs:read_dir(path[, options], callback)</code> | [Handle](#handle) | Read one directory asynchronously, calling `callback` with a [Directory result](#directory-result). `options` are [Filesystem options](#filesystem-options). Without following, a symlink supplied as `path` is rejected; entries themselves are reported as symlinks. |
| <code>plugin.fs:stat(path[, options], callback)</code> | [Handle](#handle) | Stat a path asynchronously, calling `callback` with its [File info](#file-info). `options` are [Filesystem options](#filesystem-options). |
| <code>plugin.timer:after(ms, callback)</code> | [Handle](#handle) | Call `callback()` once after `ms` milliseconds. `ms` may be zero. |
| <code>plugin.timer:every(ms, callback)</code> | [Handle](#handle) | Call `callback()` repeatedly, waiting `ms` milliseconds between dispatches. `ms` must be greater than zero. |
| <code>plugin.storage:get(key)</code> | value or nil | Synchronously return the value stored for this plugin ID, or nil when absent or when no session database is available. |
| <code>plugin.storage:set(key, value)</code> | none | Synchronously persist a plugin-scoped value. Supports nil, booleans, finite numbers, strings, contiguous arrays, and string-keyed objects; tables cannot be cyclic or mix array and object keys. Raises an error when no session database is available; the value is not silently discarded. |
| <code>plugin.storage:delete(key)</code> | none | Synchronously delete a plugin-scoped value. |
| <code>plugin.storage:keys()</code> | string[] | Synchronously return this plugin's keys in lexical order. |
| <code>plugin.http:request(spec, callback)</code> | [Handle](#handle) | Make an asynchronous [HTTP request](#http-request), calling `callback` with its [HTTP response](#http-response). |
| <code>plugin:job(spec, callback)</code> | [Handle](#handle) | Start a subprocess from a [Job spec](#job-spec) without invoking a shell, calling `callback` with its [Job result](#job-result). |

### Plugins in config.lua

`config.lua` has a plugin module of its own, `onon.config`, with the ID `config`, so the configuration can do what a plugin does without being one: subscribe to events, start timers, jobs and HTTP requests, keep storage, and register actions and commands. Its actions are `config.<name>` and its commands `:config-<name>`. It registers while `config.lua` runs, though not while a plugin `config.lua` requires is loading, and hears each event after every plugin, so the configuration has the last word. No plugin may take the ID `config`.

```lua
local cfg = onon.config
local pinned, timer = false, nil

cfg:on("tab_changed", function()
  if pinned then return end
  if timer then timer:cancel() end
  onon.command("tabbar on")
  timer = cfg.timer:after(1000, function() onon.command("tabbar off") end)
end)

onon.bind("bt", cfg:register_action("pin_tabbar", function()
  if timer then timer:cancel() end
  pinned = not pinned
  onon.command(pinned and "tabbar on" or "tabbar off")
end))
```

### Handles and results

Every `schedule`, filesystem, timer, HTTP, document-extraction, and job call returns a handle with numeric `id`, `cancel()`, and `active()`. `active()` becomes false before a one-shot completion callback runs. Repeating timers remain active between callbacks until cancelled. `cancel()` is idempotent, removes the operation, and does not invoke its callback, so delivered result tables always have `cancelled=false`. Callbacks run serially on the main Lua thread, never on worker goroutines. [Results](#results) lists each result's fields.

### Limits

| Resource | Returns / fields | Description |
|---|---|---|
| <code>Storage value</code> | 65,536 bytes | Limit applies to the encoded JSON value for each key. |
| <code>HTTP response body</code> | 8 MiB | A larger response fails the operation; request bodies have no API-specific size limit. |
| <code>HTTP redirects</code> | 10 | Following a redirect after the tenth redirect fails the operation. |
| <code>Job stdout</code> | 4 MiB | Captured independently; additional output is discarded. |
| <code>Job stderr</code> | 4 MiB | Captured independently; additional output is discarded. |

### Lifecycle

Each plugin has an isolated local-module cache and search root. It may require another discovered plugin by ID only when that ID is declared in `dependencies`. Dependencies load first, and events are delivered in activation order, so dependencies receive an event before their dependents; `onon.config` receives each one last. Registration of actions, commands, and event subscriptions is allowed only while the plugin entrypoint is loading; `off(id)`, storage calls, timers, filesystem and HTTP operations, and jobs remain available afterward.

A successful `:reload-config` replaces the Lua state and cancels all handles and jobs from the old generation without invoking their callbacks. If reload fails, the previous state and its operations remain active. A failed plugin load rolls back that plugin and cancels work it started. Viewer shutdown emits `shutdown` before runtime close; close then cancels remaining operations and jobs. Storage is keyed by plugin ID in the session database and survives reloads and application restarts.

Supported events are `app_ready`, `document_open_pre`, `document_opened`, `document_close_pre`, `document_closed`, `document_reloaded`, `config_reloaded`, `mouse_button_pre`, `mouse_button`, `selection_changed`, `annotations_changed`, `page_changed`, `zoom_changed`, `option_changed`, `tab_changed`, `tab_list_changed`, and `shutdown`. Each callback is given a table, listed in [Events](#events). `page_changed` and `zoom_changed` are emitted once per frame with the settled value, so a continuous gesture reports where it came to rest. Event callbacks run in subscription order within each plugin; returning true marks an event consumed where the host supports consumption but does not stop later callbacks.

Plugins are found in every one of the platform plugin directories, and rescanned by `:reload-config`: on Linux `/usr/lib/onon/plugins`, `$XDG_DATA_HOME/onon/plugins` (or `~/.local/share/onon/plugins`), `$XDG_CONFIG_HOME/onon/plugins`, `~/.config/onon/plugins` and each `$XDG_CONFIG_DIRS/onon/plugins`; on macOS `~/Library/Application Support/onon/plugins` and `~/.config/onon/plugins`; on Windows `%LOCALAPPDATA%\onon\plugins` and `%APPDATA%\onon\plugins`. Where two have a plugin with the same id, the first wins. Disable plugin discovery with `--no-plugins`, or start from built-in defaults with `--no-config`, which also skips the generated settings file.

## Single instance

Instances are per document. Each tab listens on a socket named after the document it is showing, and the address follows the document when the tab opens another one. `--unique` hands the request to the tab already showing that document, which its window shows and brings forward, and exits; with no such window, this process opens it. `--tab` opens the document in a new tab of the window focused last, when that window's process was started with the same `--config`, `--no-config` and `--no-plugins`, even when another tab shows it; with `--unique` as well, a tab showing it is brought forward instead. With no document it opens an empty tab there. On macOS one process opens every window, so the system can gather them into tabs, and a document named on the command line goes to the running onon started with the same flags, as one Finder sends does: the tab showing it, or where `open_documents` says. `--goto PAGE` opens at a page and `--goto PAGE:X:Y` at a point on it, overriding any remembered session position, whether the work is done here or by an existing window. `--command TEXT` runs a viewer command there, as typed after `:`, including any command registered by a plugin. An unrecognised command exits non-zero. `X` and `Y` are points measured from the page's top-left corner, which is also SyncTeX's convention. Sockets live under `$XDG_RUNTIME_DIR/onon` on Linux, the per-user temporary directory on macOS, and `%LOCALAPPDATA%\onon` on Windows. They are mode 0600 and named by a hash of the document path, which keeps them within the platform socket length limit. A socket left by a crashed process is reclaimed on the next start.
