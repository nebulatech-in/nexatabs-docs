# NexaTabs changelog

What changed in each public release of NexaTabs, written for users. NexaTabs supports Chrome and Edge, and both use the same build.

## 2.0.2

**Chrome Web Store:** live from 29 December 2026.
**Edge Add-ons:** in review; Edge updates NexaTabs automatically once Microsoft approves it.

No new permissions.

### New

- **Notes, organised like a notes app:** Menu (☰) → Notes shows every workspace note and site note in one list, newest edit first, with All, Workspaces and Sites filters and search. Click a note to edit it in one editor beside the list; notes save as you type. Workspaces with an empty note no longer fill the list, and **+ Note** starts a note for a workspace that has none. On narrow windows you see the list first, then the note.
- **Copy and Download .md for notes:** copy a note to your clipboard, or save it as a Markdown file with the same front matter as Knowledge folder files.
- **Your ask in Copy as AI brief:** an optional box at the top for what you want from the AI. Your ask goes first in the brief, under Task; your last few asks come back as one-click chips. Leave it empty for a plain brief.
- **Knowledge folder works with Obsidian:** each workspace file is tagged `nexatabs` in its front matter, and Settings → Data explains how to use a folder inside an Obsidian vault or with an AI desktop app that reads files. NexaTabs never sends the files anywhere.
- **12 interface languages:** Portuguese (Brazil), Italian, Dutch, Polish, Japanese, Korean, Chinese (Simplified) and Hindi join English, German, French and Spanish. NexaTabs follows your browser's language, or choose one in Settings → Appearance → Language.
- **Built-in dashboard colors:** six wallpaper colors (NexaTabs, Dusk, Ocean, Forest, Ember, Graphite) that need no images and no internet. Unsplash and your own image are still there.

### Changed

- **Import wizard:** redesigned to match the rest of NexaTabs, in light and dark, with a step indicator, and translated into all 12 languages, including the names it gives imported workspaces.
- **Settings and menu pages** share one layout and width; Help questions open with a chevron.
- **Popup:** follows the dashboard's Details switch, and the search box has a thinner focus ring.
- **Quick Note** follows your light or dark theme.
- **Smaller saves:** large page icons saved with workspaces are shrunk to 32 px, so NexaTabs uses less storage.

### Fixed

- The dashboard counts Accounts logins correctly: a workspace with three WhatsApp Web logins shows 3 accounts, not 0.

## 2.0.1

**Chrome Web Store:** live from 25 December 2026.
**Edge Add-ons:** in review; Edge updates NexaTabs automatically once Microsoft approves it.

The first release of NexaTabs 2: your browser work, your knowledge, your AI.

### Permissions

- **New: unlimitedStorage.** Lifts the browser's default 10 MB limit on NexaTabs' local storage, so notes and saved text can grow. Browsers show no install warning for it, and nothing leaves your device.
- **Bookmarks is now optional.** NexaTabs asks for it only when you choose to import bookmarks. It only reads your bookmarks; it never creates, edits or deletes them.
- No new site access. A small script answers **Add selection to NexaTabs note** only when you use it, and reads nothing otherwise.

See [PRIVACY.md](PRIVACY.md) for details.

### New

- **A calmer dashboard, led by Zen:** the Zen layout is now the dashboard itself, so there is no mode to switch on or off. The top bar holds the menu (☰), search (Ctrl+K), **Notes**, a **Details** switch and **New**. Click anywhere on a card to open its workspace. **Details** adds page icons and the first page titles to every card, and NexaTabs remembers your choice. The menu holds Home, Notes, Archive, Recently deleted, Organize open tabs, Local backups, Settings and Help.
- **Archive:** a workspace's ⋯ menu → Archive hides it from the dashboard, the popup and the right-click menus without deleting anything. An open workspace is saved and closed first. Search still finds archived workspaces, marked Archived, and Menu → Archive lists them with Restore and Open. Workspaces you have not opened for 30 days are suggested there (never pinned or open ones, or your Quick target); **Keep** stops suggesting one.
- **Recently deleted:** deleted workspaces stay for 30 days, with Restore, Delete now and Empty Recently deleted.
- **When you switch to another workspace** (Settings → General): collapse the previous workspace's tabs (as before), unload them to free memory while they stay in the tab bar, or save and close them.
- **Add selection to NexaTabs note:** select text on a page, right-click and choose a workspace or **Note for this site**. The text is saved as a quote with the page title, link and date.
- **Site notes:** a note for a whole site or one page. The popup shows it when you are on that site, and the NexaTabs icon shows a small dot.
- **Notes page:** workspace notes and site notes in one searchable list on the dashboard.
- **Copy as AI brief:** a workspace's ⋯ menu copies a clean Markdown brief of its page titles and links, and optionally its saved links and notes, to paste into the AI tool you choose. Tracking parameters and sign-in pages are left out, and Accounts session details are never included. NexaTabs does not read your pages or run any AI.
- **Export as Markdown:** save one workspace as a readable `.md` file.
- **Knowledge folder** (Settings → Data): NexaTabs keeps one Markdown file per workspace, plus a `README.md` index, in a folder you choose on your computer. It writes while the dashboard is open, or when you press **Write now**. It never overwrites a file you edited or a file it did not create.
- **Where was I?:** a workspace's ⋯ menu shows when you last opened it, the pages you used most recently in it, and the latest part of its notes. NexaTabs records only the page link and time when a page in the workspace becomes active (at most 100 pages per workspace, on your device). It never reads the pages.
- **Bookmarks import as saved links:** the import wizard adds bookmarks as a workspace's saved links instead of opening them as tabs. Folders are no longer split at 100 links.
- **Move to tabs:** open one saved link, or all of them, as tabs in the workspace.
- **Accounts on the dashboard:** turn Accounts (same site · multiple logins, experimental) on or off from a workspace's ⋯ menu on the dashboard, not only in the popup.
- **Alt+Shift+N** opens the popup with search ready. Type a name and press Enter to open the first match.

### Changed

- **Popup:** rows show only Save and Close (when the workspace is open), details and ⋯. Everything else is in ⋯, grouped the same way as on the dashboard. Organize moved to the header (✦), and Comfortable/Compact moved to Settings.
- **One word for links:** "workspace bookmarks" are now called **saved links**.
- **Backups** now include site notes, saved text and Recently deleted, from the popup and the dashboard alike. Website icons are no longer stored in the file, which makes backups much smaller. Backups made with earlier versions still import.
- Notifications for saved text say where it went, and clicking one opens the dashboard's Notes page.

### Removed

- The "workspaces need attention" banner and its settings. Archive suggestions replace it.
- The Switch, Organize and Stash tiles on the dashboard, the list/cards layout toggle, Exit Zen Mode, and the Smart suggestions setting, which had no visible effect.

### Fixed

- Popup Export backup now includes site notes, saved text and Recently deleted, and popup Import backup restores them.
- A card's ⋯ menu no longer opens underneath that card's open Notes panel.
- Workspace names with "&" show correctly in the right-click menu.

## 1.0.3

**Chrome Web Store:** live from 8 November 2026.
**Edge Add-ons:** live from 11 November 2026.

No new permissions.

### New

- **Glass cards in Zen Mode:** Over a wallpaper, workspace cards are frosted glass in a 4-column grid that drops to 3, 2 or 1 column in narrower windows, including with Chrome's vertical tabs. Each card shows the name, then the action buttons, then the tab count and tags.
- **Cards that match your photo:** Over a dark photo the cards turn smoky grey with light text; over a bright photo they stay light with dark text. NexaTabs checks the photo's brightness once, on your device. To choose for yourself, go to Settings, then Dashboard, then **Card style**, and pick Auto, Light or Dark.
- **Click a Zen card to open it:** Click anywhere on a card to open that workspace, or to jump to it if it is already open. With the keyboard, Tab to the workspace name and press Enter.
- **Add current tab from a dashboard card:** Cards have a plus button that adds your most recent tab to that workspace. Its tooltip names the tab and its site.
- **A one-time request for a review:** After a few days of use, the popup asks once whether you would like to rate NexaTabs. Rate NexaTabs opens the store page; Not now ends it. If you ignore it, it stops after three popups and does not come back. Nothing is sent anywhere.

### Improved

- **Workspace order:** In the dashboard and the popup, the workspace you are in comes first, then other open workspaces, then pinned ones, then the rest by most recently used.
- **Wallpaper visibility** is now a slider from "More photo" to "Easier to read", with a live preview. Your earlier setting carries over.
- **Default background:** A new quiet blue and violet gradient, with light and dark versions.
- **Saved workspaces** show a neutral grey ring instead of a coloured one, so a red workspace no longer looks like an error. Open workspaces keep the green dot.
- **Create tile:** The "Create a new workspace" tile is a clear dashed button with readable text.
- **Right-click menu:** The item is now called **Save page to NexaTabs workspace**. The page stays open.
- **Bookmark import (beta):** Folders with more than 100 links are split into several workspaces, such as Folder (1) and Folder (2). Links already in NexaTabs are skipped.
- **Appearance settings:** Long image names are shortened, and Choose image and Remove image are clear buttons.

### Fixed

- **Duplicate workspace names** are now blocked when you create or rename a workspace. Two workspaces with the same name could make Switch or Save and Close act on the wrong one.
- **Esc in Zen Mode** closes the innermost open item first, such as a card menu, rename or a text field, and exits Zen only when nothing is open.
- In Zen Mode, a card's menu no longer opens underneath the next row of cards, and the ⋯ button no longer spills past the card edge at mid widths.
- Zen Mode fills narrow windows instead of shrinking to one column.
- Dashboard search no longer shows duplicate cards while you type quickly.
- Bookmark import no longer drops links after the first 100 in a folder.
- Right-click menu titles and notifications are now translated.

## 1.0.2

**Chrome Web Store:** live from 22 October 2026.
**Edge Add-ons:** live from 29 October 2026.

### New

- **Add current tab to this workspace:** In the popup, use the icon on a workspace row, or choose "Add current tab to this workspace" in the workspace's menu. It works like right-clicking a page and choosing Add to NexaTabs workspace. If that workspace is open in any window, the tab moves into its tab group. Bookmarking stays separate as "Save current tab as bookmark".
- **Duplicate workspace:** The copy keeps the tabs, notes and bookmarks and gets a clear name, such as "Research (copy)" and then "Research (copy 2)". The copy starts closed and unpinned. If the original uses Accounts (same site · multiple logins), the copy keeps the Accounts setting but not the signed-in sessions, so sign in again where a site asks.
- **Export workspace:** Save one workspace as its own JSON file, with its name, colour, tabs, notes, bookmarks and Accounts setting. The file does not contain passwords, cookies or page content.
- **Import workspace:** In Settings, import a single workspace file. It is always added as a new workspace and never overwrites or merges into an existing one. NexaTabs skips invalid URLs, keeps at most 500 tabs, and tells you what it skipped.
- **Load website icons from the internet:** A new setting, on by default. See [PRIVACY.md](PRIVACY.md) for what it does.

### Improved

- **Stash:** Stash now saves only loose tabs (not in a tab group and not pinned) into the selected workspace. It asks before closing them and closes only the tabs it saved. A short message tells you how many were saved and skipped. If the selected workspace is already open, Stash works as Save and Close for it.
- **Switch:** Switch labels now match the selected workspace, and the default selection prefers a workspace that is not already open.
- **Quick switch (Alt+Q):** Alt+Q saves your current workspace and switches to your Quick target. If no Quick target is set, NexaTabs shows a short hint asking you to set one, or to create a workspace if you have none. Alt+Q follows the in-app language, and the dashboard ignores Alt+Q while you type in a text field.
- **Dashboard:** Action tooltips update when you select a card, and an unused bookmark control on cards was removed.
- **Translations:** German, French and Spanish (Latin America) now match the English wording.

### Permissions

- **New permission, favicon:** NexaTabs now reads website icons from the browser's local icon cache first. The permission is read-only. When NexaTabs updates, your browser may ask you to approve it.

### Good to know

- The icon on a workspace row in the popup now adds the current tab to that workspace's tabs, not to its bookmarks.
- Single-workspace export and import are separate from the full backup. Import backup still replaces all NexaTabs data after you confirm.

## 1.0.1

**Chrome Web Store:** live from 21 September 2026.
**Edge Add-ons:** live from 25 September 2026.

- **One workspace per context:** Client work, research, personal browsing and AI tools each get their own named set of tabs, with optional notes and bookmarks that stay with that workspace.
- **Switch from the popup:** Pin the workspaces you use every day, set a Quick target, and stash-and-switch with Alt+Q without hunting through a crowded tab strip.
- **Accounts (same site · multiple logins):** Each login gets its own cookie jar inside its workspace, so you can use more than one account on the same site in one browser. Site support varies.
- **A calmer first run:** Start from Work, Social, AI and Personal templates.

## 1.0.0

First public release, March 2026.

---

NexaTabs is developed and maintained by Nebula Personalization Tech Solutions Pvt. Ltd.
