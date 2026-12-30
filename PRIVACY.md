# NexaTabs permissions and privacy

This page explains, in plain words, what each NexaTabs permission is used for and how NexaTabs loads website icons. It applies to NexaTabs 2.0.1 and 2.0.2 on Chrome and Edge (2.0.2 added no permissions). For the full legal text, read the [NexaTabs Privacy Policy](https://www.nexatabs.com/privacy-policy).

## Where your data lives

- Your workspaces, saved tabs, notes, site notes, saved links, text you save with Add selection, and settings are stored locally in your browser's extension storage (`chrome.storage.local`). Since 2.0.1, NexaTabs may use more than the browser's default 10 MB for this (`unlimitedStorage`); it still stays on your device.
- **Where was I?** keeps, for each workspace, the link of a page and the time it became the active tab inside that workspace's tab group (at most 100 pages per workspace). NexaTabs never reads the pages themselves.
- **Recently deleted** keeps deleted workspaces for 30 days, then removes them. **Archive** only hides a workspace; nothing is deleted.
- **Knowledge folder** (optional) writes Markdown files to a folder on your computer that you choose. NexaTabs only changes files it created there and never overwrites a file you edited.
- **Copy as AI brief** copies text to your clipboard. NexaTabs does not send it anywhere and does not run any AI; you decide where to paste it.
- No NexaTabs account is needed for the core features, and there is no NexaTabs cloud sync.
- Backups are files you create yourself. Export backup saves all workspaces and settings as a JSON file, and Export workspace saves one workspace as its own JSON file. These files are plain JSON and are not encrypted, so anyone who has the file can read it. Check your notes before you share a file.
- Local storage is not disk encryption. Use your operating system's encryption if you need stronger protection at rest.
- Websites you open in your tabs still run their own scripts and make their own network requests, and follow their own privacy practices. NexaTabs does not change that.
- Uninstalling NexaTabs removes its local storage from your browser.

## Permissions

NexaTabs uses Manifest V3. These are the permissions in the 2.0.1 manifest and what each one is for. 2.0.1 adds `unlimitedStorage` and makes `bookmarks` optional (asked only when you import bookmarks).

| Permission | What NexaTabs uses it for |
|---|---|
| `tabs` | Read the open tabs (address and title) so NexaTabs can save them into a workspace, reopen them when you switch, and close them when you choose Save and Close or Stash. |
| `tabGroups` | Put each open workspace into a browser tab group, name and collapse it, and ungroup it when you ask. |
| `windows` | Find the right browser window when you switch, save or restore a workspace, so tabs open in a normal window and not in the NexaTabs dashboard window. |
| `storage` | Save your workspaces, notes, saved links and settings locally in your browser. |
| `unlimitedStorage` (added in 2.0.1) | Let notes, site notes and saved text grow beyond the browser's default 10 MB local limit. No extra install warning; the data stays on your device. |
| `bookmarks` (optional since 2.0.1) | Asked only when you choose to import bookmarks with the Import Wizard. NexaTabs reads your bookmark tree to create workspace links; it never creates, changes or deletes browser bookmarks. |
| `contextMenus` | Add the right-click menu items: save the current page to a workspace, save a link to a workspace, and add selected text to a NexaTabs note. |
| `notifications` | Show a short confirmation after a right-click action (for example, where your selected text was added). Clicking it can open your notes. |
| `declarativeNetRequest` | Accounts (same site · multiple logins): attach the right sign-in cookies to each Accounts tab so different logins on the same site stay apart. |
| `webRequest` | Accounts (same site · multiple logins): see the cookies a site sets in an Accounts tab so they can be kept with that login. |
| `favicon` (added in 1.0.2) | Read website icons from the browser's own local icon cache, so saved tabs show the right icon. This permission is read-only. |

### Site access (host permissions)

NexaTabs asks for access to `http` and `https` pages. This is needed because:

- Accounts (same site · multiple logins) has to work on the sites where you use it, and keeps each login's cookies and site storage separate.
- In Accounts workspaces, NexaTabs adds the workspace name to the tab title so similar account tabs are easy to tell apart.
- **Add selection to NexaTabs note** (2.0.1): a small script on pages returns the text you selected, only when you choose that right-click item. It does not read anything else on the page.
- With the icon setting on, NexaTabs may load a missing website icon from that website (see below).

## What the install prompt means

When you install or update NexaTabs, your browser lists what the extension can do. The wording comes from the browser, not from NexaTabs, and it is written for the widest possible use of each permission. The exact lines can differ between Chrome and Edge and between browser versions. This is what each line means for NexaTabs.

| What the browser shows | Manifest permission | Why NexaTabs needs it |
|---|---|---|
| Read your browsing history | `tabs` | NexaTabs reads the address and title of your open tabs so it can save them into a workspace and reopen them later. It does not use the browser's History API (`history` is not in the manifest), and it does not read your past browsing history. |
| Block content on any page | `declarativeNetRequest` | Used only for Accounts (same site · multiple logins). NexaTabs sets short-lived session rules that attach the right sign-in cookies to each Accounts tab. It is not used to block ads or page content. |
| Read and change your favorites (Edge) or bookmarks (Chrome) | `bookmarks` | Since 2.0.1 this is not shown at install. The browser asks only when you choose to import bookmarks, and NexaTabs then reads your bookmark tree for that import. Workspace links are a separate list stored inside NexaTabs, not in your browser bookmarks. |
| View and manage your tab groups | `tabGroups` | Each open workspace is shown as a named browser tab group, which NexaTabs creates, renames, collapses and ungroups for you. |
| Read the icons of the websites you visit (may be shown on Chrome) | `favicon` | Reads website icons from the browser's local icon cache. Read-only. |
| Display notifications | `notifications` | Short confirmations, such as when you add a tab to a workspace from the right-click menu. |
| On all sites, or Read and change all your data on all websites | host permissions for all http and https sites, used with `webRequest` | Accounts (same site · multiple logins) has to work on whichever site you use it on: NexaTabs reads the cookies a site sets in an Accounts tab and keeps each login's cookies and site storage separate. NexaTabs scripts on pages also add the workspace name to tab titles in Accounts workspaces, and return the text you selected when you use Add selection to NexaTabs note. With the icon setting on, a missing icon may be loaded from the website. |

`storage`, `contextMenus` and `windows` do not usually show a line in the install prompt. They are explained in the table above.

These explanations come from the NexaTabs developer, Nebula Personalization Tech Solutions Pvt. Ltd. They describe how the current version uses each permission. The browser cannot check that for you, so if you need more assurance, you can review the permissions on the extension's details page in your browser and remove any extension you do not trust.

## Website icons

NexaTabs shows website icons next to saved tabs so you can recognise them at a glance. It handles icons in this order:

1. It reads the icon from the browser's local icon cache first, or uses an icon it already saved.
2. If the icon is missing and **Load website icons from the internet** is on (the default), NexaTabs may load it from the website itself or from Google's favicon service. Google's favicon service receives the website's hostname. Icon requests are sent without your cookies. Your workspace data, notes and settings are not sent with these requests.
3. If you turn **Load website icons from the internet** off, NexaTabs makes no network requests for icons. It uses only the browser's local icon cache and icons it already saved, does not store new remote icons, and shows a simple fallback icon when none is available.

To change it, open Settings in the NexaTabs popup or dashboard and find **Load website icons from the internet**. Turning it off does not change your tabs, notes, bookmarks or settings; only how icons are shown. With the setting off, some tabs may show a generic icon when the browser has no cached icon for that site.

This setting covers icons inside NexaTabs only. It does not make the websites you visit private.

## Practical notes

- **Keep backups private.** Backup and workspace files are plain, unencrypted JSON. They can contain sensitive addresses, such as links to internal tools, documents or account pages, and anything in your notes. Store them somewhere private and share them only on purpose.
- **Export before you uninstall.** Uninstalling NexaTabs removes its local data from your browser. Export a backup first if you want to keep your workspaces.
- **Backups since 2.0.1** also contain your site notes, saved text and Recently deleted, and leave out website icons stored inside tabs (the browser shows them again).
- **Backups do not carry logins.** A backup or exported workspace does not include passwords, cookies or signed-in sessions. After you import, sign in again where a site asks, including in Accounts workspaces.

## Optional wallpapers

The dashboard can show an optional wallpaper. As the Privacy Policy explains, if you choose a remote wallpaper, the image is loaded from Unsplash. The default gradient wallpaper needs no download.

With a wallpaper on, NexaTabs works out the photo's average brightness so the workspace cards stay readable. This happens on your device, and the photo is not sent anywhere.

## Review request

Once, after a few days of use, the popup may ask whether you would like to rate NexaTabs. NexaTabs keeps a small local counter (how many times you switched or saved a workspace, and whether you answered) to decide when to ask. Nothing is sent anywhere. Only if you click Rate NexaTabs does it open the extension's page on the Chrome Web Store or Edge Add-ons.

## Questions

See the [NexaTabs Privacy Policy](https://www.nexatabs.com/privacy-policy), the [privacy Answers on nexatabs.com](https://www.nexatabs.com/answers/privacy-%26-security/is-nexatabs-private-data-security), or email support@nebulatech.in.

NexaTabs is developed and maintained by Nebula Personalization Tech Solutions Pvt. Ltd.
