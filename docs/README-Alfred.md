# Safari Control

Manage Safari windows, tabs, history, and profiles.

## Usage

### New window

Opens a new Safari window in the current space.

![Open new window command](images/sw.png)

Keyword: `sw`

| Command | Result |
|---|---|
| `sw` | Open a new window |
| `sw x3` | Open 3 new windows |
| `sw [URL]` | Open a window with the given URL |

Hold <kbd>⌘</kbd> to open a private window instead.

### Copy tab URL

Copies the URL of the active tab to the clipboard.

![Copy URL tab command](images/swt.png)

Keyword: `swc`

Hold <kbd>⇧</kbd><kbd>⌘</kbd> to copy it in Markdown format.

### Open tab in private mode

Reopens the active tab in a new private browsing window.

![Open tab in private tab command](images/stp.png)

Keyword: `stp`

Hold <kbd>⌘</kbd> to also close the tab in the normal window.

### List open tabs

Browse and switch between all open tabs. Search by title or URL.

![List open tabs command](images/swt.png)

Keyword: `swt`

| Key | Action |
|---|---|
| <kbd>↩</kbd> | Switch to tab |
| <kbd>⌘</kbd><kbd>↩</kbd> | Copy URL |
| <kbd>⇧</kbd><kbd>⌘</kbd><kbd>↩</kbd> | Copy URL in Markdown format |
| <kbd>⌃</kbd><kbd>↩</kbd> | Close tab |
| <kbd>⌥</kbd><kbd>↩</kbd> | Modify URL |

### History

Browse and open recently visited pages. Search by title or URL.

![History command](images/shi.png)

Keyword: `shi`

| Key | Action |
|---|---|
| <kbd>↩</kbd> | Open page |
| <kbd>⌘</kbd><kbd>↩</kbd> | Copy URL |
| <kbd>⇧</kbd><kbd>⌘</kbd><kbd>↩</kbd> | Copy URL in Markdown format |
| <kbd>⌥</kbd><kbd>↩</kbd> | Modify URL |

### Profiles

Opens Safari windows using up to 9 profiles, such as work or personal.

![Profiles command](images/swp.png)

Keyword: `swp`

| Command | Result |
|---|---|
| `swp` | List available profiles |
| `sw p1` to `sw p9` | Open a window with that profile |

Profiles without an assigned name are not listed.

## Configuration

- **Keywords:** every command keyword can be changed.
- **History items limit:** how many history items are listed, in steps of 100.

---

Created by **Pedro Vázquez** (vanstrouble) • [Buy me a coffee](https://ko-fi.com/vanstrouble)
