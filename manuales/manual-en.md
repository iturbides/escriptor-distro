# Escriptor — User manual

Manual version: 1 · December 2026 · Language: English

Escriptor is a minimalist Markdown text editor for writing without distractions. It runs on Linux and macOS. This manual describes everything the application does.

On a Mac, the **⌘** symbol is the Command key.

---

## Contents

1. [What Escriptor is](#1-what-escriptor-is)
2. [Getting started](#2-getting-started)
3. [The window](#3-the-window)
4. [Documents and tabs](#4-documents-and-tabs)
5. [Saving and keeping your texts safe](#5-saving-and-keeping-your-texts-safe)
6. [Writing in Markdown](#6-writing-in-markdown)
7. [The sidebar](#7-the-sidebar)
8. [Collections](#8-collections)
9. [Tags](#9-tags)
10. [iTags: smart tags](#10-itags-smart-tags)
11. [Searching your documents](#11-searching-your-documents)
12. [Renaming files](#12-renaming-files)
13. [Spell checker](#13-spell-checker)
14. [Review mode](#14-review-mode)
15. [Reading mode](#15-reading-mode)
16. [Appearance: themes, zoom and full screen](#16-appearance-themes-zoom-and-full-screen)
17. [Keyboard shortcuts](#17-keyboard-shortcuts)
18. [Limits and things worth knowing](#18-limits-and-things-worth-knowing)
19. [Troubleshooting](#19-troubleshooting)

---

## 1. What Escriptor is

Escriptor saves your texts as ordinary Markdown files (`.md`) on your disk. There is no database and no proprietary format: you can open them with any other editor, copy them, sync them with your cloud or keep them under version control.

What sets it apart:

- **Collections**: they group folders and files without moving or copying them. The same file can be in several collections.
- **Tags inside the text**: you type `#novel` and that's it. There is no separate panel to maintain.
- **iTags**: tags with superpowers. They mark priorities and keep a word count, with goals and a progress bar.
- **Review mode**: shows you one sentence at a time so you can proofread calmly.
- **Reading mode**: the same document rendered, for comfortable reading.
- **Reliable saving**: autosave with protection against conflicts and recovery after an unexpected shutdown.

## 2. Getting started

### Install and open (Linux, AppImage)

1. Download the `Escriptor-….AppImage` file.
2. Give it permission to run: right-click › Properties › Permissions › "Allow executing", or in a terminal `chmod +x Escriptor-*.AppImage`.
3. Double-click to open it.

If it does not open, see the [Troubleshooting](#19-troubleshooting) section.

### Install and open (macOS)

1. Download the file for your Mac: `…-mac-arm64.dmg` (Apple chip, M1 or later) or `…-mac-x64.dmg` (Intel).
2. Double-click the `.dmg` and drag **Escriptor** onto the **Applications** folder. Then eject the "Escriptor" disk and open the application from Applications.
3. The first time, macOS blocks it because it is not notarized by Apple: open it, close the warning and in **System Settings › Privacy & Security** press **Open Anyway**.

### The manual inside the application

The first time you open Escriptor, this manual opens in a tab, in the interface language. It is an **unsaved copy**: you can type in it to experiment and it is not saved anywhere. It appears under "No collection", like any document opened without a collection; when you close the tab it disappears and does not open by itself again.

To open it again, use **Help › User manual** (**F1**). It always opens the original version. **Help › Markdown guide** has a short guide to Markdown syntax, **Help › License agreement** has the text of the terms of use, and **Help › Third-party licenses** has the notices for the free software and dictionaries that Escriptor includes (in English).

### License and free trial

Escriptor is paid for once. For the **first 14 days** it works exactly as it does with a license: there are no notices, marks or limits. After that, without a license you can still **open, read and search** your documents, but you cannot write, paste or create new documents, and the status bar shows "Read only". Your files are never touched.

To activate your license: **Help › Enter license…**, paste the key we sent you (it starts with `ESCR1-`) and press **Activate**. No internet connection is needed, neither now nor later. **Help › About Escriptor** shows your name, the version and the date until which updates are included.

The license includes **12 months of updates** from the purchase date. Any version released in that time, and the one you already have installed, will work **forever**; later versions need the license to be renewed. If you install a version that your license does not cover, Escriptor tells you and stays read-only until you renew or use an earlier version.

### Your first document

1. When you open the application with no documents you will see "No document open". Press **New** (Ctrl/⌘+N).
2. Type. The document is called "Untitled" and shows the "Unsaved" mark.
3. Save it with **Ctrl/⌘+S**: the dialog opens so you can choose a folder and a name (it suggests "Untitled.md").
4. From then on the document saves itself as you type.

## 3. The window

From top to bottom:

- **Menu bar**: File, Edit, View, Help.
- **Tabs**: one per open document.
- **Sidebar** (left): search box, "No collection", "Collections" and "Tags". At its foot, always in view: the **gear** for the [settings](#settings) and the three **theme** icons (system, light, dark).
- **Editor** (centre): your text, in a comfortable reading column.
- **Status bar** (bottom), from left to right:
  - **Sidebar icon**: hides or shows the sidebar (hover it to see which of the two it does).
  - **Saved / Unsaved**: the document's state.
  - **Eye**: turns on Review mode.
  - **Switch with a book**: turns on [Reading mode](#15-reading-mode).
  - **Curtain icon**: [lowers the curtain](#lowering-the-curtain).
  - **Progress bar** (only if the document has a `@words` goal): see [iTags](#10-itags-smart-tags).
  - **Count**: words, characters and minutes of reading; **Ln/Col**: the cursor position.
  - **Spell checker language** (click to change it).

## 4. Documents and tabs

### Create, open and close

| Action | How |
|---|---|
| New document | File › New, or **Ctrl/⌘+N** |
| Open files | File › Open…, or **Ctrl/⌘+O**. You can choose several at once |
| Save | **Ctrl/⌘+S** |
| Save as… | **Ctrl/⌘+Shift+S** |
| Close the tab | **Ctrl/⌘+W**, the "×" on the tab, or a middle-click |
| Next / previous tab | **Ctrl+Page Down (Mac: Ctrl+Fn+↓)** / **Ctrl+Page Up (Mac: Ctrl+Fn+↑)** |

You can open files with the extensions `.md`, `.markdown`, `.mdown` and `.txt`.

When you close a tab:

- If it is a file that is already saved, pending changes are **saved automatically** and the tab closes.
- If it is a **new, unsaved** document (or there is a conflict, a save error, or the file is no longer there or is read-only), Escriptor asks whether you want to **save**, **not save** or cancel.

The same happens for each document when you close the application. If you choose "Don't save", the draft is discarded too.

Escriptor opens **a single window**: if you open a file from your file manager (or with `Escriptor file.md` in a terminal) while it is already running, the file is added to the existing window.

### The tabs

- A tab with a **dot** instead of the "×" has unsaved changes.
- Hover over a tab to see the file's full path.
- When you reopen Escriptor, **your tabs come back**, with the one that was active. Files that no longer exist are skipped without a warning.
- When the sidebar is closed, the tabs **fade away as you type** (after about eight letters) and the text takes up the whole page. **They come back when you move the mouse near the top** (the top fifth) or open the sidebar, and they show for a moment when you switch documents with the keyboard. If there is a notice above the text, they stay. You can turn this off in the [settings](#settings).

## 5. Saving and keeping your texts safe

### Autosave

- A document that is already saved to a file is **autosaved 2 seconds after you stop typing** (and at most every 10 seconds if you type without pausing). It is also saved when you switch tabs and when you leave the window.
- A new document with no file **is not autosaved**: until you save it with Ctrl/⌘+S it is kept only as a draft.
- Writes are **atomic**: a temporary file is written and swapped in at the end, so a power cut does not leave a half-written file.

### Drafts and recovery

While you write, Escriptor keeps safety drafts of the open documents. If the application closes unexpectedly (a crash, a power cut…), when you open it again it recovers the documents and tells you: "N documents from the previous session were recovered".

### If the file changes outside Escriptor

Every time you come back to the window, Escriptor checks whether the open files have changed on disk. If you have no unsaved changes, **they reload by themselves** with the new version.

If you did have unsaved changes — or the file changes just while you are typing — a notice appears above the text:

> This file changed on disk while you were editing it. Autosave is paused.

You have two buttons:

- **Reload from disk**: discards your unsaved changes and loads the version on disk (it asks you to confirm).
- **Keep my changes**: keeps what you have written and, when you save, asks whether you want to overwrite what changed outside.

A change made outside is never overwritten without your confirmation.

### If the file disappears while you have it open

If you delete, move or rename an open file from **outside Escriptor** (or unplug the disk it is on), a notice appears when you come back to the window:

> This file is no longer there (deleted, moved or renamed). The text is still here.

Autosave stops: Escriptor **does not create the file again on its own**. Your text is still in the tab and in a draft. You decide:

- **Create it again** (or Ctrl/⌘+S): saves it back where it was. Useful if it was deleted by mistake.
- **Save as…**: saves it wherever you choose.
- **If you moved it and have not typed anything since**: close the tab, choose "Don't save" and open the file from its new folder.
- **If you moved it and have typed something since**: use "Save as…", choose the file in its new folder and agree to replace it.

If the file comes back, the notice goes away by itself. Escriptor does not know where a file has been moved to and does not try to guess; if you rename it **from Escriptor**, the tab follows it.

### Read-only files

Escriptor **never modifies a read-only file**. You can open and read it like any other; if you type in it, a notice appears and your changes are kept in a draft. With **Save as…** (or Ctrl/⌘+S) you save them to another file. If you give it write permission, it is saved as usual when you come back to Escriptor.

### If it cannot be saved

If saving fails (disk full, permissions…), a notice appears with the reason and a **Retry** button. Your changes stay on screen and in the draft.

### How files are saved

- When you save a new document or use **Save as…**, `.md` is added if you do not type the extension, even if the name has a dot in it (`Chapter 1. The sea` is saved as `Chapter 1. The sea.md`).
- If with **Save as…** you choose a file that is **open in another tab**, that tab closes and only the one you saved remains. If it had unsaved changes, nothing is saved and Escriptor tells you, so you can first decide what to do with them.
- Always in **UTF-8**. If you open a file that is not in UTF-8, Escriptor refuses to open it (so as not to damage it) and tells you so.
- The **file's format is respected**: if it had a BOM mark or Windows line breaks (CRLF), they are kept when saving.
- Size limit: **20 MB** per file.

## 6. Writing in Markdown

Escriptor highlights the syntax as you write, without hiding it. The symbols (`#`, `*`, `>`, `-`, the brackets of links…) are shown in a very muted tone, so the text stands out:

| You type | Result |
|---|---|
| `# Title`, `## Subtitle`, … | Headings of decreasing size |
| `**bold**` | Bold |
| `*italic*` or `_italic_` | Italic |
| `~~strikethrough~~` | Struck-through text |
| `` `code` `` | Inline code |
| ```` ``` ```` on its own line | Code block (with colours according to the language) |
| `> quote` | Quote |
| `- item` or `1. item` | Lists |
| `[text](address)` | Link |
| `---` | Dividing line |

### Formatting without knowing the syntax

Escriptor **inserts** the markup into the text (it never hides it), in two ways:

- **Shortcuts**: **Ctrl/⌘+B** bold, **Ctrl/⌘+I** italic, **Ctrl/⌘+K** link. With no text selected they put in the pair of marks with the cursor between them. With the link, the destination is left selected so you can type it.
- **Formatting bar**: appears over the selected text.
  - With the **keyboard**: select with **Shift+arrows**; the bar appears after a short pause.
  - With the **mouse**: select while holding down **Ctrl/⌘**. A normal mouse selection does not show it; that way it does not get in the way when copying or deleting. (Shift+click works to extend the selection.)
  - Buttons: **H1 H2 H3**, **bold**, *italic*, link, quote, list and numbered list. The "…" button adds headings 4 to 6, strikethrough, code and task list.
  - Each button **toggles**: if the format is already applied, it removes it. With a selection of several lines, lists, quotes and headings are applied to all of them (blank lines are skipped).
  - The bar stays while you chain formats; it goes away when you type, click outside, press **Escape** or scroll the text. It does not appear in Review mode. In the dark theme it is dark.

- The **Tab** key indents; **Shift+Tab** removes the indent.
- Long lines wrap visually to the window width; no line breaks are inserted.
- **Undo**: Ctrl/⌘+Z · **Redo**: Ctrl+Y or Ctrl+Shift+Z (Mac: ⌘+Shift+Z). Each document has its own history, which is kept when you switch tabs.

## 7. The sidebar

It has four areas:

1. **Search box** (top): see [Searching your documents](#11-searching-your-documents).
2. **No collection**: the open documents that do not belong to any collection, including new unsaved ones (in italics and coloured) and those saved outside the collections. It is always visible.
3. **Collections**: your collections, with their folders and files.
4. **Tags**: the tags from all your documents.

Each area folds and unfolds when you press its title.

- **Show or hide the sidebar**: **Ctrl/⌘+\\** or **Ctrl/⌘+Shift+B** (or the sidebar icon at the bottom left of the status bar). Ctrl/⌘+Shift+B works the same on any keyboard layout.
- **Tab handle**: when the sidebar is hidden, a small handle with dots stays on the left edge, vertically centred. One click opens the sidebar and the handle disappears.
- **Narrow windows**: if the window gets so small that less than about 560 px would be left for the text (with the default width, about 820 px of window), the sidebar **hides by itself** to leave room for writing and **comes back by itself** when you widen the window. If you closed it by hand, it stays closed: open it with the handle, the status bar icon or the shortcut.
- In a narrow window the sidebar opens **over the text**, with a shadow, without moving it. It closes when you open another document, click on the text or press **Escape** (it does not close while you use the search box, a rename field or a menu). If you widen the window while it is open, it stays as a normal sidebar.
- **Changing its width**: drag the right edge (between 200 and 480 pixels). With the edge focused, you can also use the left and right arrows. The width is remembered.
- In the sidebar, files that are already open in a tab are shown in **bold**.

## 8. Collections

A **collection** is a list of folders and files on your disk. It **does not move or copy anything**: it is only a way of grouping them. The same file can be in several collections. Collections are stored on your computer (they are not synced between machines).

### Create a collection

Press the **"+"** next to "Collections", type the name and press Enter.

### Add content

Right-click on the collection:

- **Add files…**: choose one or more files.
- **Add folder…**: adds a whole folder. Its subfolders are shown as a tree, with all the text files they contain. If new files later appear in the folder, they show up in the collection.
- **Add the current document**: adds the file of the active tab (only if it is saved).
- **Rename**: changes the collection's name (only the collection, not any folder).
- **Delete collection**: deletes **only the list**; your files and folders are not touched. It asks for confirmation.

### Working with the files of a collection

- **Click** on a file: opens it (or activates it if it was already open).
- **Right-click** on a file: **Open**, **Rename** and **Remove from collection** (for a file that arrives through a folder, the option is **Remove folder "X" from collection**).
- If a file or folder in the collection no longer exists on disk, it is shown with the **"not found"** mark; you can remove it from the collection.
- With folders collapsed, a **folder's icon turns a soft green** if it has a document open in a tab; an even fainter green if that document is in a collapsed subfolder. This way you can tell where each document is even with the folders closed.
- A collection shows at most the **first 2000 files**; if there are more, it says so.

## 9. Tags

A **tag** is a word preceded by `#` inside your text: `#novel`, `#ideas`, `#Café`. They are shown in violet and appear in the **Tags** panel of the sidebar. You do not have to create them anywhere.

### What counts as a tag

- It starts with `#` at the beginning of a line or after a space, and is followed by a **letter**: `#novel` yes; `# Title` (a heading), `#123` and `a#b` no.
- It can contain letters (with accents and ñ), digits, `_`, `-` and the Catalan middle dot (`#novel·la`); it cannot end in `-` or `·`.
- **Case is ignored**: `#Novel` and `#novel` are the same.
- Tags inside code blocks, inline code or the metadata block at the start of the file (between `---` lines) **do not count**.
- A tag can carry a suffix with `@` (see [iTags](#10-itags-smart-tags)): `#novel@1` is the tag "novel".

### The tags panel

- Each tag shows next to it the **number of documents** that use it. They appear in grey so as not to distract; hovering highlights them in violet. Tags with a priority are framed in its colour.
- Order: first those with a priority (1, 2, 3); then the most used; if tied, alphabetical.
- **Click** on a tag: lists below it the documents that carry it (open ones and those in collections). Click on one to open it. Click the tag again to close the list.
- By default tags are **global**: you see all of them, whatever collection you are in. A line under the panel title says what is being shown. With the **switch** in the “Tags” header (to the right of the title) you can toggle between seeing all tags and seeing only those of active collections and priorities; the state is remembered between sessions. When off, only the tags of the **active collections** (those with a document open) and those with a priority (`@1` to `@3`), which always show, are shown. The numbers still count all documents, and clicking a tag **always** lists all the documents that carry it, from any collection.
- The tags of an open document update half a second after you stop typing, without needing to save.

## 10. iTags: smart tags

An **iTag** is a tag with a suffix: `#tag@function`. The `@` goes right next to the tag, with no spaces. The file is still plain text: in another editor it looks like normal text. General rule: **one suffix per occurrence** of the tag. The suffix is not case-sensitive.

### 10.1 Priorities: `@1`, `@2`, `@3`

They mark a document's importance within a tag: **1** high, **2** medium, **3** low.

```
Urgent chapter #novel@1
Chapter for later #novel@3
```

- The priority belongs **to the document** (to that occurrence). One chapter can be `#novel@1` and another `#novel`.
- In the tags panel a **round badge with the number** appears, in coral (1), amber (2) or blue-grey (3). The number means it does not depend on colour alone.
- Tags with a priority are placed **first**. A tag's priority is the best of its occurrences.
- When you open a tag, its documents are sorted by priority (1, 2, 3) and those that do not declare one go last.
- If a tag appears several times in a document with different priorities, the highest one applies.

### 10.2 Word goals: `@words`

It is used to set how many words a document should have and to see your progress in a **progress bar** in the status bar.

| You type | It means | Considered met |
|---|---|---|
| `#article@words/600` | **Target**: reach 600 words | From 600 to 630 (a 5 % margin above) |
| `#article@words/2000+` | **Minimum**: at least 2000, no ceiling | From 2000 |
| `#summary@words/300-` | **Cap**: at most 300 | From the start up to 300 |
| `#note@words/550-650` | **Range**: between 550 and 650 | From 550 to 650 |

The number is free (100, 600, 5000…). Write it without thousands separators.

**The progress bar**

- It appears in the status bar, **right where the sidebar ends**, with the tag's name at its left end and the **percentage completed** inside.
- **Grey** until you reach the goal (even at 99 %); **green** once you meet it.
- If you go over, the green bar stays at 100 % and the **excess** grows to its right, in grey, with the text "**N words over**".
- With a **cap** (`/300-`), the bar is green from the start (being under the limit is correct) and only the excess is grey.
- Hover over it to see the detail (tag, words, goal). **Click** on the bar to open that tag in the side panel.
- If the window is narrow, the bar shrinks and the reading time and the characters are hidden first.
- The active document is counted instantly, without saving.

**Rules**

- In each document **only the first** `@words` iTag counts, reading from top to bottom. The others are ignored and shown **in muted grey** in the editor; hovering over one shows a notice explaining it.
- A goal that is not understood (`@words/0`, `@words/abc`, `@words/650-550`…) gives no bar and produces no error.
- Words are counted the same way as in the status bar.

### 10.3 Adding up several files: the tag's total

If you write a novel in chapters, you can set **a single goal for all of them**. The rule is **opting in**: only files that carry `@words` with the tag are added up.

Example (the three files are in the same collection):

- Chapter 1: `#novel@words/80000` — declares the goal and adds up.
- Chapter 2: `#novel@words` — joins the sum and uses chapter 1's goal.
- Chapter 3: `#novel` — does **not** add up, because it has no `@words`.

Result: in chapters 1 and 2, the bar shows the percentage of **the sum of both** against 80,000 words. Chapter 3 does not count, however much you write.

Rules for the total:

- Files from **the same collection** are added up. A document that does not belong to any collection counts only for itself.
- If a file is in several collections, the first one containing it is used.
- If two files declare different figures for the same tag, the one from the document you have open wins; if that one has no figure, the one from the first by file-name order.
- A file takes part only in the tag of its first `@words`.

**The breakdown in the tags panel.** When you press a tag, the documents that add up show **their words** on the right, and the **Total** appears below (or **Total in "collection"**, if the tag adds up in several collections, with one line per collection). Documents of the tag that carry no `@words` appear in the list without a figure and do not enter the total.

## 11. Searching your documents

Press **Ctrl/⌘+Shift+F** (or Edit › Search documents) to take the cursor to the search box in the sidebar. If the sidebar was hidden, it is shown.

- While there is text in the box, the **results replace** the sidebar's areas; when you clear it or press **Escape** they come back.
- Two groups: **By name** and **In the text**, each with its number of results. Each result shows the file name, the collection it belongs to and, if the text matches, a fragment with the match highlighted.
- Below the box it says how many files match.
- **Enter** opens the selected result; **↑ ↓** move the selection; you can also click. When you open a text result, the editor **jumps to the first match and highlights it** until you move the cursor or edit.
- It **ignores accents and capitals** (`capitulo` finds "Capítulo"), but **ñ and ç are different letters** (`ano` does not find "año").
- It needs **at least 2 letters**.
- A search of several words is taken as a **literal phrase** (the words must appear one after another).
- It searches the files in the collections and the **open documents with their current text**, even if they are not saved (these appear as "No collection").
- At most **300 results** are shown.

### Find and replace in the document

Press **Ctrl/⌘+F** (Edit › Find in Document…) to show a floating panel at the top right of the text; press **Ctrl+H (Mac: Option+⌘+F)** (Edit › Replace in Document…) to show it with the replace field. If you had text selected, it is already typed in the field.

- All matches are highlighted and the counter shows “2 of 3”. **Enter** goes to the next one and **Shift+Enter** to the previous one; **Esc** closes the panel and leaves the cursor in the text.
- Three switches: **Aa** matches case (off by default), **ab** whole word and **.\*** regular expression. Accents always count: “solo” does not find “sólo”.
- **Replace** changes the selected match and moves to the next; **All** changes them all at once, and a single **Ctrl/⌘+Z** undoes it. When done, the panel says how many were replaced ("3 matches replaced"). With a regular expression you can use `$1`, `$2`… in the replacement text.
- It only acts on the open document. To search all your documents use the sidebar search (**Ctrl/⌘+Shift+F**); there is no bulk replace across files.

## 12. Renaming files

You can rename a saved file in several ways:

- **Double-click** on its tab.
- **F2** or File › Rename… (on the active document).
- Right-click › **Rename** on a file in a collection or in "No collection".

When renaming:

- Only the **name** is edited; the **extension** is kept.
- It **never overwrites** another file: if one with that name already exists, it warns you.
- A name cannot be empty, contain `/ \ : * ? " < > |`, or end in a dot; reserved Windows names (`CON`, `NUL`…) and names longer than 255 bytes are not valid either.
- If you have pending changes, they are saved before renaming. If there is a conflict with the file on disk (see section 5), it asks you to resolve it first.
- **Collections, the session and drafts** update themselves so they keep pointing to the file.
- An **unsaved** document cannot be renamed: it is named when you save it.
- **Escape** cancels.

## 13. Spell checker

- It underlines misspelled words as you write.
- Available languages: **Spanish**, **English**, **Catalan** and **French**. By default, the checker uses the interface language. It is chosen in the status bar (click on the language name), per document, and Escriptor remembers it for each file. "No spell check" turns it off.
- **Other languages (German, Italian, Portuguese…): install a dictionary.** In the checker's language selector, choose **Install dictionary…** and select a `.dic` file (the `.aff` with the same name must be in the same folder; you can also choose both at once). Escriptor validates it, copies it to its data folder and makes it available in the selector under the language's name. To remove it, choose **Remove "…"** in the same menu (the original file is not touched).
  - **Hunspell** dictionaries from LibreOffice and similar projects work (for example, those in the `wooorm/dictionaries` repository or in LibreOffice extensions, unpacking the `.oxt`). The `.aff` must declare `SET UTF-8`.
  - Each dictionary has its own **license**, which is the responsibility of whoever installs it; Escriptor includes none apart from those for Spanish, English, Catalan and French.
  - For now, `.zip` and `.oxt` files have to be unpacked by hand and you choose the `.dic` and the `.aff`.
- **Right-click** on an underlined word: correction suggestions, **Add to dictionary** (so it is no longer flagged) and **Ignore**.

## 14. Review mode

Designed for **proofreading** a text, not for writing it. It dims everything except **the sentence** where the cursor is, and the cursor turns **red** to remind you that you are reviewing. The text does not change.

**Turning it on**: the **eye** icon in the status bar, **Ctrl/⌘+Shift+E** or View › Review mode. It is not remembered when you reopen the application.

- All the text is dimmed except the sentence the cursor touches; if the cursor is not in any, everything is dimmed. **Selected** text is not dimmed.
- The spell checker stays active.

**What a sentence is** (for Review mode)

- A **real line break** (Enter) always ends a sentence; the visual line wrapping does not count.
- A **full stop** ends the sentence, unless what follows is a character that is not a space (as in `3.5`).
- A **comma never** ends the sentence: that way, a comma put by mistake instead of a full stop stands out.
- After `…`, `...`, `?`, `!` and a full stop inside quotation marks, what follows is looked at (skipping spaces and opening marks such as `¿ ¡ « " “ ( —`): if it is a **lowercase** letter, the sentence continues; if it is a **capital**, a number or the end of the text, it ends.
- The most common **abbreviations** in Spanish, Catalan and English (`Sr.`, `Sra.`, `Dr.`, `Dra.`, `Prof.`, `Mr.`, `Mrs.`, `Ms.`, `Ph.D.`, `e.g.`, `i.e.`, `p. ej.`, `pág.`, `núm.`, `Fig.`…) do not end the sentence when what follows starts with a capital (`Mr. Smith`). With a lowercase letter after it, the full stop does end it.
- `etc.`, `a. m.`, `Inc.`, `Ltd.`, `no.` and `est.` are not treated as abbreviations, because they often close a sentence or are normal words. Loose initials (`J. R. R. Tolkien`) are not recognised yet either.

## 15. Reading mode

For **reading** a document (the manual, a finished chapter, your notes) with the Markdown already rendered: headings, bold, lists, tables, quotes and links as they will look, without the `#`, `**`, etc.

**Turning it on and off**: the **switch with the book** in the status bar (right after the eye), **Ctrl/⌘+Shift+L** or View › Reading mode. It is the same window: the text transforms with a soft fade and, when you press it again, you go back to the editor. **Escape** also exits.

- It works in full screen with the shortcut (if the status bar is not visible there is no switch, but **Ctrl/⌘+Shift+L** still works).
- **Each document keeps its state** while it is open. When you close the application or the document it is not remembered: they always start in edit mode.
- When you go in, reading takes you to where your cursor was; when you go out, the editor returns to where you were reading (without moving the cursor).
- The **eye** (Review mode) is dimmed and has no effect while you read; when you go back to editing, everything is as it was.
- A text search that jumps to a match takes you out of reading mode for that document, to bring you to the text.

**What you see**
- Headings, emphasis, strikethrough, lists, task checkboxes (`- [ ]`, `- [x]`, read-only), quotes, tables, horizontal rules and code (in grey, with no syntax colours).
- **Tags** (`#novel`, `#novel@words/600`) are shown in violet, as in the editor. The metadata block at the start (`---` … `---`) is not shown.
- **Data header or scene break?** If the file starts with `---`, whatever comes before the next `---` is treated as metadata only if **every** line looks like it (`title: The house`, lists, comments or indented lines), as in Obsidian, Hugo, Jekyll or Astro headers. If there is a single line of ordinary text, it is a scene break and everything is shown. If a scene is ever taken for data (for example, a play in which every line is `John: Hello`), leave a blank line after the first `---`. The editor always shows everything, and your file never changes.
- `http`, `https` and `mailto` **links** open in your browser or mail program; links to a heading (`#section`, like the contents of this manual) scroll you to it. Any other link is ignored.
- **Images are not loaded**: the alternative text appears in their place.
- **Line breaks** come out as you wrote them: one Enter is a line break and extra blank lines are kept (the distance you leave is the distance you see). With the «Keep line breaks» setting off, standard Markdown applies: a single Enter joins the lines and only one blank line separates paragraphs.
- HTML written inside the text is not interpreted: it is shown as text.
- Reading uses the same typeface and the same column width as the editor.

### Highlighting text

Like underlining on paper: select a sentence, right-click and choose **Highlight ›**; five coloured circles appear (yellow, green, blue, pink and violet). It is a way to keep in sight whatever you are leaving pending while you work.

- To **remove** a highlight or change its colour, right-click the highlighted text: **Remove highlight** appears, and **Highlight ›** lets you pick another colour. You can also select a stretch of text and highlight it or remove its highlight.
- Highlights are **visual only**: they are not written to your file, they do not count as a change, and they do not appear when printing, exporting or in reading mode. Any program opens your `.md` exactly as before.
- They are stored inside Escriptor, **on this computer**, tied to the document. They are still there when you close and reopen (also in a new unsaved document, and if you save or rename it from Escriptor). With **Save as…**, the copy gets the same highlights and the original keeps its own. They **do not travel with the file**: if you copy the `.md` to another computer, they will not be there.
- They move with the text as you write. If you type inside a highlight it grows; if you type right at its start or end it does not. If you delete all the highlighted text, the highlight goes with it. With Ctrl/⌘+Z you can undo a highlight or get it back.
- If you edit the file with **another program**, when you open it a highlight is only shown if its sentence is still exactly the same; if it changed, that highlight is discarded.
- Removing a highlight deletes it completely: no history is kept. If you need it again, just add it again.

### Exporting and printing

With **File › Export › As PDF…**, **As HTML…** or **As Word (.docx)…** (and **File › Print…**, Ctrl/⌘+P) you can take your text out of Escriptor to send it, print it or publish it. It works the same from the editor or from reading mode, with saved or new documents, and it never changes your file.

- The result is built from the text, not from what is on screen: it is always **light, on white**, with reading typography, comfortable margins and A4 size in the PDF. The HTML is a single file that opens in any browser.
- The suggested name is the document's (`Report.pdf`) and the folder is the document's (or Documents, if it is not saved yet). You do not need to type the extension: it is added for you. If a file with that name already exists, you are asked before it is replaced.
- The metadata block at the top (`---` … `---`) is not included.
- **Word (.docx)** uses real Word styles (Heading 1…6, Normal, Quote, Code), proper bullet and numbered lists, tables and the images included, so you can keep editing it and change its look from Word or LibreOffice. It is A4, in Calibri. Images Word does not accept (SVG, WebP) appear as their alternative text.
- **Images** stored on your computer (`![Lighthouse](img/lighthouse.png)`, path relative to the document's folder) are included inside the file. Images from the internet are not downloaded: their alternative text appears instead.
- **Tags**: lines made only of tags (`#novel #ideas`) are left out, and the `@…` part of iTags is removed (`#novel@words/600` comes out as `#novel`). A tag written inside a sentence stays as normal text, and code (inline or in blocks) is never touched.
- **Line breaks** are handled as in reading mode (see the «Keep line breaks» setting). In Word, each Enter is a paragraph and each extra blank line is an empty paragraph.

## 16. Appearance: themes, zoom and full screen

- **Theme**: light, dark or the **system** one (the default). It is chosen with the three icons at the foot of the sidebar, next to the gear (or View › Change theme, which also works while the sidebar is hidden). It is remembered.
- **Zoom**: View › Zoom in / Zoom out / Actual size (Ctrl/⌘++, Ctrl/⌘+−, Ctrl/⌘+0). Zooming in works with the "+" key as your keyboard produces it: on a Spanish keyboard Ctrl/⌘++ is enough (no Shift); on an American one, Ctrl/⌘+= or Ctrl/⌘+Shift+=. The "+" on the numeric keypad works too.
- **Full screen**: **F11** or View › Full screen (Mac: **Ctrl+⌘+F** or View › Full screen).
- **Interface language**: Spanish, English, Catalan or French. By default it follows the operating system's; it is changed in **View › Interface language** and applies the next time you open Escriptor (it does not reload immediately so as not to risk what you are writing).

### Settings

Open the settings with the **gear** at the bottom of the sidebar (only visible while the sidebar is open), with **View › Settings…**, or with **Ctrl/⌘+,**. Close them with **Esc** or the ✕. Changes apply instantly; there is no save button.

- **Autosave**: on by default. If you turn it off, documents are saved only when you say so (Ctrl/⌘+S); closing a tab with changes makes Escriptor ask. Drafts still protect your text after an unexpected shutdown. Turning it back on saves any pending changes.
- **Restore tabs on startup**: on by default. When off, Escriptor starts with no tabs (recovery after an unexpected shutdown always works).
- **Auto-hide sidebars**: off by default. When on, the sidebar and this settings panel hide by themselves so they never take up writing space. The sidebar floats **over** the text when you open it (without moving it). Everything open hides: when you **type** or **click** in the text (even if you opened it on purpose), or after 3, 5 or 10 seconds (your choice) with the pointer outside the bars. While the pointer is over a bar it stays open; it also does not hide while you use search, a name field or a menu. The sidebar opens by moving the pointer to the **left edge**, with the tab, the icon or Ctrl/⌘+Shift+B (the panel, with the gear or Ctrl/⌘+,). If you close the sidebar by hand, the edge will not reopen it until you open it again.
- **Hide the tabs while typing**: on by default. When the sidebar is closed, the tabs fade away while you write ([more details](#the-tabs)). When off, they are always in view.
- **Line spacing**: four options, the normal one and three with +0.25, +0.5 and +0.75 extra spacing.
- **Typeface**: “Roboto Mono” (the default) or “Source Sans 3”. Both are built into the application, so everyone sees exactly the same on any computer. It changes only the editor and reading-mode letters; exports do not change.
- **Letter weight**: “Normal” (the default) or “Light”. With “Light” the text looks lighter; headings and bold stay marked. It changes only the editor and reading mode; exports do not change.
- **Text size**: A− and A+ change only the editor and reading letter size; the middle icon returns to the original size.
- **Typewriter scrolling**: on by default. While you type (or move down with the down arrow), once the line reaches about 60 % of the editor height counting from the top, the text starts to scroll up so the line stays there instead of sinking to the edge. If you move the cursor up, it reaches the top as usual; the mouse wheel, clicking, search and reading mode are not affected. Turn it off if you prefer the text to move only when the cursor reaches the edge.
- **Keep line breaks**: on by default. In reading mode and when exporting (PDF, HTML, Word and printing), every Enter is a line break and extra blank lines are kept (up to 10 in a row): one blank line is the normal separation between paragraphs, and each additional blank line adds an empty line. It does not change your file. Off, standard Markdown applies: a single Enter joins the lines and consecutive blank lines count as one. Code, lists, quotes and headings do not change.
- **Text width** (editor column): **Narrow** (620 px), **Normal** (780 px, default), **Wide** (960 px) or **Full** (90% of the space beside the sidebar, centered). The sidebar hides itself on narrow windows according to the chosen width.
- **Restore default settings**: puts every setting back to factory values.

**Zoom and text size are not the same thing**: zoom (Ctrl/⌘++, Ctrl/⌘+−) scales the whole application, like moving closer to the screen; text size changes only the editor font.

### Lowering the curtain

For when you step away for a moment (to get a coffee, to the counter of a café) and you do not want anyone to glance at your text. **Lowering the curtain** covers the whole window, sidebar, tabs and status bar included, and leaves only the Escriptor logo.

- **Lower it**: View › Lower the curtain, **Ctrl/⌘+Shift+T** or the curtain icon in the status bar. The first time, it asks you to choose **four numbers**, which you type twice to avoid mistakes.
- **Raise it**: click the logo and type the four numbers. If you get them wrong, the circles shake and empty; after three failures in a row there is a pause of a few seconds. **Esc** goes back to the previous screen.
- **Change the numbers**: Settings › Curtain › Change… (you do not need to remember the old ones, so it also works if you have forgotten them).
- **Your text is safe**: lowering the curtain does not close anything or stop saving. Saved documents keep autosaving and drafts keep being protected. When you raise it, everything is as you left it, with the cursor in place. While it is down, the window title does not show the document name either.
- **If you forget the numbers**: close Escriptor and open it again. The curtain does not survive a restart, so it starts without it and your text is intact. Then, in Settings › Curtain › Change…, you can choose new ones without needing the old ones.
- **What it is and what it is not**: a curtain is a veil against prying eyes (the next table, whoever walks behind you, the kids at home). The numbers are there so that an accidental touch does not raise it. **It is not a lock and it does not encrypt your files**: anyone with access to your computer can open your texts with another program or close and reopen Escriptor. To protect yourself from that, use a password-protected account and the screen lock of your operating system, or encrypt your disk.

## 17. Keyboard shortcuts

| Shortcut | Action |
|---|---|
| Ctrl/⌘+N | New document |
| Ctrl/⌘+O | Open files |
| Ctrl/⌘+S | Save |
| Ctrl/⌘+Shift+S | Save as… |
| F2 | Rename the file |
| Ctrl/⌘+W | Close the tab |
| Ctrl+Page Down / Ctrl+Page Up (Mac: Ctrl+Fn+↓ / Ctrl+Fn+↑) | Next / previous tab |
| Ctrl/⌘+Shift+F | Search documents |
| Ctrl/⌘+F | Find in the document |
| Ctrl+H (Mac: Option+⌘+F) | Find and replace in the document |
| Ctrl/⌘+\\ or Ctrl/⌘+Shift+B | Show or hide the sidebar |
| Ctrl/⌘+, | Open the settings |
| Ctrl/⌘+B / Ctrl/⌘+I / Ctrl/⌘+K | Bold / italic / link |
| Ctrl/⌘+Shift+E | Review mode |
| Ctrl/⌘+Shift+L | Reading mode |
| Ctrl/⌘+Shift+T | Lower the curtain |
| Ctrl/⌘+P | Print |
| F1 | Open the user manual |
| F11 (Mac: Ctrl+⌘+F) | Full screen |
| Ctrl/⌘++ / Ctrl/⌘+− / Ctrl/⌘+0 | Zoom in / zoom out / actual size |
| Ctrl/⌘+Z | Undo |
| Ctrl+Y or Ctrl+Shift+Z (Mac: ⌘+Shift+Z) | Redo |
| Tab / Shift+Tab | Indent / remove indent |
| Escape | Cancel a text box, clear the search, close a menu |

## 18. Limits and things worth knowing

| Topic | Limit |
|---|---|
| Size of a file | 20 MB |
| Encoding | UTF-8 only |
| Files shown per collection | 2000 |
| Search results | 300 |
| Minimum to search | 2 letters |
| Sidebar width | 200–480 px |
| Tags | Up to 64 characters |
| Extensions that open | `.md`, `.markdown`, `.mdown`, `.txt` |

Where Escriptor keeps your user data (collections, session, drafts, preferences):

- **Linux**: `~/.config/Escriptor/`
- **macOS**: `~/Library/Application Support/Escriptor/`

Your texts are **never** saved there: they are wherever you save them.

## 19. Troubleshooting

**The AppImage does not open.** Check that it has permission to run. If the system asks for "FUSE": install `fuse-libs` (Fedora) or `libfuse2` (Debian/Ubuntu); or run it with `./Escriptor-….AppImage --appimage-extract-and-run`.

**macOS says the application is damaged.** If you downloaded it from the official site, run `xattr -cr /Applications/Escriptor.app` in Terminal and open it again.

**"It is not encoded in UTF-8, so it is not opened so as not to damage it."** The file uses another encoding (for example, Latin-1). Convert it to UTF-8 with another program and open it again.

**"This file changed on disk while you were editing it."** Another application has modified it. Choose between **Reload from disk** or **Keep my changes** (section 5).

**A file in the collection cannot be found ("not found").** It was moved or deleted. Remove it from the collection or restore it to its place.

**I cannot see the progress bar.** Check that: the document has `#tag@words/N` with a valid figure (or `@words` with no figure, and another file in the collection declares the figure); it is the **first** `@words` in the document; and the tag is not inside a code block.

**A file does not add up in a tag's total.** It must carry `#tag@words`, belong to the same collection and be saved (unsaved documents count only for themselves).

**The search does not find something I know is there.** Remember: minimum 2 letters, `ñ` and `ç` are different letters, and several words are searched as a phrase in sequence. It searches the collections and the open documents, not folders that are in no collection.

## Beta version

The beta version is free and complete, with no key. Each version works for **six months** from its release; during the last two weeks the status bar says so. Once it expires you can open and read your documents, but not write: download the latest version. To report a problem or an idea use **Help › Send feedback…**, which prepares a message in your email program.
