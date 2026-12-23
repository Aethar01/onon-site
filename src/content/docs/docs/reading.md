---
title: Reading
description: Moving through a document, searching it, following links, marking places, highlighting, writing notes and presenting.
---

## Moving around

<kbd>j</kbd> and <kbd>k</kbd> scroll, <kbd>J</kbd> and <kbd>K</kbd> turn pages, and <kbd>g</kbd><kbd>g</kbd> and <kbd>G</kbd> go to the first and last page. A number before a key repeats it, so <kbd>5</kbd><kbd>J</kbd> moves five pages. <kbd>Ctrl</kbd>-<kbd>g</kbd> asks for a page to go to, and `:page iv` goes to a page by its printed label.

Pages flow one after another by default. <kbd>m</kbd> switches to one page at a time and back. <kbd>d</kbd> shows spreads, with the first page standing alone as a cover. <kbd>c</kbd><kbd>o</kbd> toggles the cover, for books that start on a left-hand page.

Every jump is remembered: <kbd>Ctrl</kbd>-<kbd>o</kbd> goes back to where you were before it, and <kbd>Ctrl</kbd>-<kbd>i</kbd> goes forward again.

## Finding things

<kbd>/</kbd> searches forward and <kbd>?</kbd> backward. <kbd>n</kbd> and <kbd>N</kbd> move between matches, and <kbd>g</kbd><kbd>m</kbd> lists them all, each in its line with its page. Search ignores case. Modifiers, as in Vim, can go anywhere in the query:

```text
/\Cstone         match case
/\<moss\>        whole words only
/\vcolou?r       a Go regular expression from here on
/\%.pripple      this page only
```

<kbd>o</kbd> opens the outline, where you can type to filter it, and <kbd>h</kbd> and <kbd>l</kbd> fold and unfold its entries. <kbd>O</kbd> shows every page as a grid.

The outline and the list of matches show each entry in the document behind them as you move to it. <kbd>Enter</kbd> stays there, and <kbd>Esc</kbd> goes back to where you were.

## Links

<kbd>f</kbd> labels every link on screen with a short hint. Type the hint to follow the link. Clicking works too. Internal links are jumps, so <kbd>Ctrl</kbd>-<kbd>o</kbd> brings you back.

## Marks and history

<kbd>"</kbd> followed by a letter marks the current place, and <kbd>'</kbd> followed by the same letter returns to it. Both keys can be changed, by binding `onon.set_mark` and `onon.jump_mark`. Marks are kept per document, as is your place: closing a book and opening it next week puts you where you stopped. <kbd>g</kbd><kbd>r</kbd> lists recent files, each with the page you left it on.

## Selecting text

Drag to select text, or press <kbd>v</kbd> for a cursor on the page. The keys that scroll then move the cursor, with <kbd>w</kbd>, <kbd>b</kbd> and <kbd>e</kbd> going by word, and <kbd>v</kbd> again starts selecting from it. <kbd>V</kbd> selects whole lines, and <kbd>Ctrl</kbd>-<kbd>v</kbd> a rectangle, for a column of a table. <kbd>v</kbd> after dragging goes on from what you dragged over. <kbd>y</kbd> copies the selection. <kbd>Esc</kbd> stops selecting, and again takes the cursor away.

## Highlights and notes

With text selected, <kbd>i</kbd> lists the ways to annotate it: highlights in four colours, an underline, a strikeout and a note. Pick one by its number, or with <kbd>j</kbd>, <kbd>k</kbd> and <kbd>Enter</kbd>. The list opens on the one you picked last. <kbd>H</kbd> highlights straight away, in the last colour you used.

`:annotate` does the same by name, in any of six colours or one written as `#74c0fc`:

```text
:annotate green highlight
:annotate underline purple
:annotate note
```

The list is yours to change. Each entry has a name, which `:annotate` takes too:

```lua
onon.o.annotations = {
  { name = "Key term", style = "highlight", color = "green" },
  { name = "Doubt", style = "underline", color = "red", note = true },
}
```

<kbd>]</kbd> and <kbd>[</kbd> go to the next and previous annotation, and <kbd>g</kbd><kbd>a</kbd> lists them all with their notes. <kbd>i</kbd> changes the one the cursor or the pointer is on, or its note, and <kbd>x</kbd> deletes it; both work in the list too. A small mark shows where there is a note. Rest the pointer on it, or go to it with <kbd>]</kbd> or <kbd>[</kbd>, to read it.

<kbd>g</kbd><kbd>n</kbd> adds a note: to the selected text, or with nothing selected, beside the cursor's line or wherever the pointer is, such as on a figure.

You write a note in the status bar. <kbd>Enter</kbd> keeps it and <kbd>Esc</kbd> drops what you typed. <kbd>Shift</kbd>-<kbd>Enter</kbd> starts a new line, which moves the note into a box of its own. <kbd>Ctrl</kbd>-<kbd>g</kbd> opens it in your [text editor](/docs/configuration/#your-text-editor); each time you save there, the text comes back to onon, where <kbd>Enter</kbd> keeps it as before.

<kbd>u</kbd> and <kbd>U</kbd> undo and redo. While there are unsaved edits the status bar can show `[+]`. <kbd>Ctrl</kbd>-<kbd>s</kbd> (Cmd-S on macOS) or `:w` saves them into the PDF, so other viewers see them, and `:w copy.pdf` saves a copy instead. With `onon.o.autosave = true` in your configuration, edits are saved as you make them.

Annotations can be made in PDFs only.

## Presenting

<kbd>F5</kbd> starts presentation mode: one page at a time, filling the screen on a dark background.

## Help

<kbd>F1</kbd>, <kbd>g</kbd><kbd>?</kbd> or `:help` lists every command, action with its keys, search modifier and option. Choosing a row runs it, or puts it in the prompt for you to finish. Edit key bindings…, at the head of its keys, opens the [key editor](/docs/configuration/#key-and-mouse-bindings).
