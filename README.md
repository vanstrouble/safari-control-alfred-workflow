<div align="center">
	<img src="docs/images/icon.png"
		title="Safari" alt="Safari Icon"
        width="120"/>
	<h1>Safari Control | Alfred Workflow</h1>
	<p>
		Manage Safari windows, tabs, history, and profiles.
	</p>
</div>



## Download

- Available on the Alfred Gallery. [Get it here](https://alfred.app/workflows/vanstrouble/safari-control/).
- Download it directly [from GitHub here](https://github.com/vanstrouble/new-safari-window-alfred-workflow/releases/latest).

## Usage

### New window (sw)

<img src="docs/images/sw.png" alt="Alfred new Safari window" width="570"/>

Opens a new Safari window in the current space.

- **Keyword:** `sw`
  - `⌘` `↩` Open a new private window

#### Examples:

| Command         | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `sw`            | Opens a new Safari window in the current space.                            |
| `sw x3`         | Opens 3 new Safari windows in the current space.                           |
| `sw URL`        | Opens a new Safari window with the specified URL.                          |
| `sw + Command (⌘)`  | Opens a new tab in the current Safari window instead of creating a window. |

### Copy current tab URL (swc)

<img src="docs/images/swc.png" alt="Alfred Safari copy URL" width="570"/>

Copies the URL of the currently focused Safari tab directly to your clipboard, allowing for quick sharing or referencing.

- **Keyword:** `swc`
  - `⇧` `⌘` `↩` Copy the URL using Markdown format.

### Open current tab in private mode (stp)

<img src="docs/images/stp.png" alt="Alfred Safari private tab" width="570"/>

Extracts the current tab (the one you are currently viewing) and opens it in a new private browsing window.

- **Keyword:** `stp`
  - `⌘` `↩` Close the tab in the normal browsing windows.

### List Safari tabs (swt)

<img src="docs/images/swt.png" alt="Alfred Safari tabs" width="570"/>

Browse all open Safari tabs and search by title or URL to instantly bring the one you need into focus.

- **Keyword:** `swt`
  - `↩` Switch to the selected tab in Safari
  - `⇧` `⌘` `↩` Copy the URL using Markdown format.
  - `⌘` `↩` Copy the URL of the tab
  - `⌥` `↩` Modify the URL
  - `⌃` `↩` Close the tab


### List Safari history (shi)

<img src="docs/images/shi.png" alt="Alfred Safari history" width="570"/>

Browse your recent Safari browsing history and search by title or URL.

- **Keyword:** `shi`
  - `↩` Open the selected history item in Safari
  - `⇧` `⌘` `↩` Copy the URL using Markdown format.
  - `⌘` `↩` Copy the URL to the clipboard
  - `⌥` `↩` Modify the URL

### Open Safari window profiles (swp)

<img src="docs/images/swp.png" alt="Alfred Safari profiles" width="570"/>

List and open Safari windows using up to 9 profiles (e.g., work, personal, school).

- **Keyword:** `swp`

Use `sw p[number]` to instantly open a new Safari window with the selected profile.

#### Examples:

| Command         | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `swp`           | Lists available profiles (Profile 1, …, Profile 9).                |
| `sw p1`        | Opens a new Safari window using Profile 1.                                 |
| `sw p2`        | Opens a new Safari window using Profile 2.                                 |
| `sw p3`        | Opens a new Safari window using Profile 3.                                 |

## Customization

Keywords, hotkeys, and Safari profile names can be customized. All configuration is handled directly in Alfred.

## Acknowledgments

- This workflow is inspired in [Caio Gondim's one](https://github.com/caiogondim/alfred-chrome-window-workflow?tab=readme-ov-file)
