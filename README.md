# ✨ Copy, Preview, and Download Tweet Media Without Leaving Your Feed 

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/luyc9kq3bjayzn41qyeo8d94u8ap" alt="Image">
</details>

**Adds two buttons to every tweet's action bar — one for media, one for the tweet link — each opening a compact menu with copy and download options.**

---

> 💡 **Overview**
> After installation, a 🎞️ **Media Button** and a 🔗 **Link Button** appear on every tweet. The media button lets you copy image and video URLs, preview them inline, or download them with structured filenames. A floating **Download History Panel** tracks every file you have saved, with group-based organisation, search, export, and a pin option that keeps it open as you navigate. A lightweight settings panel — accessible by hovering a configurable corner of the page — centralises all configuration without requiring the userscript manager menu.

---

## 🎛 Toolbar Controls

After installation, two buttons are appended to the right side of every tweet's action row, alongside the native reply, retweet, and like buttons. A history tracker and settings panel are accessible from a configurable corner of any page (top-right by default).

| Icon | Feature Name | Where It Appears |
|---|---|---|
| 🎞️ | Media Button | Tweet action bar — rightmost position |
| 🔗 | Link Button | Tweet action bar — second from right |
| 📋 | History Panel | Configured corner of the page (appears after first download) |
| ⚙️ | Settings Panel | Configured corner of the page (hover to reveal) |
| 👤 | Avatar Media Shortcut | Top-left corner of any user avatar in the timeline |
| 🧱 | Media Wall Tab | A new tab on any user's profile page, next to the native Posts/Replies/Media tabs |
| 🏷️ | Hist ON/OFF Badge | Title bar of the Download History Panel |

---

## 🚀 Core Features

### 🎞️ Media Button

Handles image and video URLs attached to any tweet.

**Default: Menu Mode** — Hover over the button for a brief moment (roughly half a second) and a compact menu appears automatically, no click needed (clicking the button also opens it right away). The menu offers the following options:

| Action | What it does |
|---|---|
| Copy URLs | Copies all media URLs to the clipboard as plain text, one per line |
| Copy with prefix | Copies media URLs with your configured prefix prepended in Markdown link format |
| Preview | Opens an inline preview — videos in a **floating player** with volume memory, playback speed control, keyboard navigation (← → ↑ ↓), and an Escape key shortcut to close; images in a **card-style lightbox** with a fan layout, dot pagination, and click-to-focus navigation between multiple photos (for tweets with 2 or more images, a mosaic overview button shows every thumbnail at once, with adjustable spacing, corner rounding, and optional numbering) |
| Download | Downloads all media files directly to your device; a **📦.zip** option next to it packs everything into a single ZIP file instead (falls back to Download All if the combined size is too large) |

Downloaded files are saved with the following default structured filename:

```
/* [twitter] DisplayName(@screenname)_YYYY.MM.DD_tweettext_tweetID_1.jpg
   Example: [twitter] Jane(@janedoe)_2026.04.09_Hello world_1234567890_1.jpg */
```

This filename format is fully customisable — the Settings Panel includes a template editor where you can rearrange, add, or remove available fields (display name, handle, date, tweet text, tweet ID, and more) to build your own naming pattern. (Custom filenames must be turned on in the Settings Panel first; the default structured filename above is used until then.)

If one or more files fail to download, the button displays a warning with a partial success count (e.g., `⚠️ 2/3`).

> 💡 **Right-click** the 🎞️ button at any time to download all media directly, without opening the menu first.

> 💡 An alternative interaction mode called **Classic** is also available, where each action is triggered by a different way of pressing the button instead of a menu. You can switch between **Menu** and **Classic** modes in the Settings Panel under the **🎞 Media** section; a separate toggle there lets you customise what each interaction does (off by default, using a fixed set of actions until enabled).

---

### 🔗 Link Button

Handles the tweet URL, with configurable domain output.

**Default: Menu Mode** — Hover over the button for a brief moment (roughly half a second) and a compact menu appears automatically, no click needed (clicking the button also opens it right away):

| Action | What it does |
|---|---|
| Copy link | Copies the tweet URL using your configured domain (default: `x.com`) |
| Copy with prefix | Copies the URL with your configured prefix prepended in Markdown link format |
| Save as Text Bookmark | Saves the tweet's text content to the History Panel — see **Text Bookmarks** below |

You can configure a custom domain (such as `fixupx.com` or `vxtwitter.com`) for the copy action via the settings panel. Clicking the same settings row again toggles back to `x.com`.

Available domains for both actions:

- `vxtwitter.com`
- `fixupx.com`
- `fxtwitter.com`
- `cunnyx.com`
- `fixvx.com`
- `twitter.com`
- `x.com`

> 💡 An alternative interaction mode called **Classic** is also available, where each action is triggered by a different way of pressing the button instead of a menu. You can switch between **Menu** and **Classic** modes in the Settings Panel under the **🔗 Link** section; a separate toggle there lets you customise what each interaction does (off by default, using a fixed set of actions until enabled).

---

### ⬇️ Download History Panel

Keeps a complete record of every file you’ve downloaded with no history limit. Text bookmarks (see below) also appear here, in their own dedicated tab.

* **Open** — Access it from the 📋 button in the configured corner or through the History section in the Settings Panel.
* **Pin** — Click the 📌 icon in the panel's title bar to keep it open as you navigate between pages. A pinned panel cannot be dismissed by clicking the toolbar button — only the close button inside the panel removes it.
* **Views** — Switch between a compact list view and a thumbnail grid. Clicking a thumbnail opens a full-size zoom overlay with multi-image navigation.
* **Search** — Instantly filter records by display name, screen name, or tweet text using the search bar.
* **Favorites** — Mark records with ♡ to protect them from bulk deletion. Favorited items are always preserved.
* **Undo** — Deleted something by mistake? A temporary undo option appears immediately after deletion.
* **Export / Import** — Export your entire history as CSV or JSON, or import a previously exported JSON file to merge records automatically without duplicates.
* **Badge** — After a tweet is downloaded, the ⭐️ button on that tweet gains a small green indicator so you can quickly identify tweets already saved in your history.

When a download finishes, a brief animation flies from the 🎞️ button to the 📋 button to confirm the record was successfully added to history.

---

### 🏷️ Hist ON/OFF Badge

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://files.catbox.moe/ia8nau.gif" alt="Hist ON/OFF badge toggle">
</details>

The **Hist** badge in the History Panel's title bar is more than a label — it is also a one-click switch for recording new downloads.

- **Toggling** — Click the badge to switch recording on or off. The text updates immediately to show **Hist ON** or **Hist OFF**, with a matching glow colour (blue when on, red when off).
- **What turning it off does** — While off, new downloads are no longer added to the History Panel, the green "already downloaded" indicator on tweets stops being recorded, and the Group-on-Download prompt is skipped. Your existing history, favourites, and text bookmarks are **not affected** — this only pauses new records going forward.
- **Three synchronised switches** — The same setting is also available as a toggle in the Settings Panel and from the userscript manager's menu. All three stay in sync automatically, so flipping it from any one of them updates the other two right away.

---

### ⭐ Groups

<details open>
  <summary><small style="color: #666;">Hide image</small></summary>
  <img src="https://greasyfork.s3.us-east-2.amazonaws.com/llgd5i0iizs5pp0bzp2rwuc7tvyd" alt="Image">
</details>

Organise downloaded media into named groups — useful for sorting by project, topic, or date range.

- **Enabling** — Turn on **Group on Download** in the Settings Panel (⭐ Groups section). After each download completes, a ⭐ button briefly appears near the 🎞️ button.
- **Assigning** — Click ⭐ to open a fan-style group picker. Select a group to tag the download record. If no groups exist yet, the picker prompts you to create one.
- **Filtering in History** — Groups appear as tabs at the top of the History Panel. Click a tab to show only records from that group, and drag a tab to reorder it. An **Ungrouped** tab shows all records not yet assigned to any group.
- **Managing** — Open the group manager from the Settings Panel. You can create, rename, choose an icon from a built-in library, set a glow colour, adjust label colour, reorder groups by dragging, and delete groups.

---

### 🧱 Media Wall Tab

<details open>
  <summary><small style="color: #666;">Hide video</small></summary>

  <video
    src="https://files.catbox.moe/r99xiq.mp4"
    controls
    width="800">
  </video>

</details>

Adds a **Media Wall** tab to any user's profile page, sitting alongside the native Posts / Replies / Media tabs. Unlike the native Media tab, it mixes images and videos together into a single full-screen mosaic grid, so you can browse everything a user has posted without switching between tabs.

- **Opening** — Click the **Media Wall** tab on a profile page to open it as a full-screen overlay. It can also be opened directly from the 👤 **Avatar Media Shortcut** (top-left corner of any avatar in the timeline) when the matching option is enabled in the Settings Panel — this skips the profile page entirely and jumps straight into the wall.
- **Browsing** — The grid loads more media automatically as you scroll (infinite scroll), combining both images and videos in posting order.
- **Previewing** — Click any cell to open it directly in the lightbox, with the same multi-image navigation used elsewhere in the script.
- **Pinning a floating preview** — Press and drag a grid cell to pull it out as an independent floating window. Multiple cells can be pinned at once, each window stays open across navigation and even after the Media Wall itself is closed, and is dismissed with a single click.
- **Enabling** — Toggle **Media Wall Tab** on or off from the Settings Panel's **🎞 Media** section; it is **on by default**. A related sub-toggle lets the Avatar Media Shortcut open the Media Wall overlay directly instead of navigating to the `/media` page — this option is only available while the Media Wall Tab itself is enabled.

> 💡 This tab is purely an additional browsing view built on top of Twitter / X's own public media data — it does not alter, hide, or replace the native Posts, Replies, or Media tabs in any way.

#### 📌 Pin from the Timeline and Photo Grids

Floating previews are not limited to the Media Wall. Press and drag media in the timeline or a photo grid to pin it as a floating card.

- **Supported media** — Photos, videos, and GIFs
- **Smooth movement** — Pinned cards glide as you move them
- **Persistent** — Pinned cards stay on screen while you keep browsing

<details open>
  <summary><small style="color: #666;">Hide video</small></summary>

  <video
    src="https://files.catbox.moe/a91n3j.mp4"
    controls
    width="800">
  </video>

</details>

---

### 📝 Text Bookmarks

Beyond media, you can also save the text content of a tweet on its own — useful for quotes, notes, or threads you want to revisit without keeping the media.

- **Saving** — Use the bookmark option next to the 🔗 button to save a tweet's text. Long tweets and quote-tweet content are preserved in full.
- **Viewing** — Text bookmarks appear in their own tab inside the History Panel, with two layouts: a **list view** grouped by author, and a **card view** showing one card per author.
- **Author Grouping** — In list view, bookmarks are grouped under the author who posted them, so you can browse everything you've saved from a particular account together.
- **Pinning** — In card view, pin a favourite author's card to keep it at the top of the list.
- **Assigning to Groups** — Text bookmarks can be sorted into the same named groups used for media downloads, via a dedicated side menu.

---

### 💡 Finding the Auto-Hide Toggle

There is a hidden "Auto-Hide" toggle.

- **Visibility** — This button is **invisible by default** to keep the interface clean. It only reveals itself when you **hover your mouse cursor** over the specific area.
- **Location** — Move your mouse to the **middle of the left or right vertical edge** of the panel.
- **Visual Cue** — Once hovered, a small icon consisting of **three vertical dots (⋮)** will appear. 
- **Function** — Click this icon to toggle the auto-hide behavior, allowing the panel to collapse when not in use.

---

## 🌐 Third-Party Services & Dependencies

This script generates URLs using the following domains when configured as the link target. The script itself does not contact these services — it only constructs URLs that you copy to your clipboard.

| Domain | Type | Notes |
|---|---|---|
| `vxtwitter.com` | Third-party embed converter | Enables richer Twitter embeds in other platforms |
| `fixupx.com` | Third-party embed converter | Alternative embed fixer |
| `fxtwitter.com` | Third-party embed converter | Alternative embed fixer |
| `cunnyx.com` | Third-party embed converter | Alternative embed fixer |
| `fixvx.com` | Third-party embed converter | Alternative embed fixer |
| `twitter.com` / `x.com` | Official | Native tweet URLs |

> ⚠️ The third-party domains listed above have no affiliation with this script. Review their terms and privacy policies before using them.

> 💡 **Media download** contacts Twitter's own content delivery network to fetch files you have already viewed on the timeline — no credentials are sent to any service outside of Twitter/X.

---

## ⚠️ Known Limitations

### Known Constraints

- **History capacity** — The History Panel has no fixed record limit. All download records are retained indefinitely, stored locally via the userscript manager's storage. Performance remains smooth for typical use; extremely large histories (thousands of records) may slightly increase load time when opening the panel.
- **Media download fallback** — When the primary download channel is blocked by the browser's security policy, the script automatically retries using an alternative method. Most downloads still complete; a partial-success warning (e.g. `⚠️ 2/3`) appears if any file fails under both methods.
- **Embedded "From ＠user" videos on the timeline** — Tweets that display another account's video under an attribution label cannot always be extracted when viewed in the feed. An API-based fallback resolves this in many cases, but it remains unreliable in the timeline view. Opening the individual tweet page resolves this consistently.

### Known Conflicts

| Situation | Impact | Recommended Action |
|---|---|---|
| Strict Content Security Policy on some pages | Media download may fall back to the secondary method | Navigate directly to `twitter.com` or `x.com` rather than embedded views |


---

## 🌍 Cross-Domain Compatibility

The script is designed primarily for `twitter.com` and `x.com`. However, the **Download History Panel** is available on any domain — making it possible to review and manage your download records without navigating back to Twitter.

All Twitter-specific features (media button injection, fetch interception, DOM scanning) are automatically disabled on other domains. Only the lightweight history panel loads, with negligible resource usage.

### Enabling on Other Domains

By default, userscript managers only run a script on the domains listed in its `@match` rules. To access the History Panel on other sites, add the domain you want (e.g. `https://discord.com/*`) in your userscript manager's own script settings — this is a built-in capability of the manager itself, found under a settings/edit screen for the script (labelled things like **User matches** or **Custom @match** depending on the manager).

| Userscript Manager | Notes |
|---|---|
| Tampermonkey | Widely used, available for most major browsers |
| Violentmonkey | Open-source alternative |
| Greasemonkey | Firefox's original userscript manager |
| Scriptcat | Tampermonkey-compatible, with additional scripting features |
| Others | Any manager that supports `@match` rules will work the same way |

> 💡 The script will never inject Twitter-specific UI (media buttons, star pip, fetch hooks) on non-Twitter domains — only the History Panel sidebar loads, keeping the impact on other sites minimal.

> ⚠️ Some sites with strict Content Security Policies (e.g. certain internal tools or hardened web apps) may block userscript injection entirely. In that case no part of this script will run, regardless of the match rules configured.

---

## ⚙️ Additional Features

### Settings Panel

Hover the **configured corner** of any twitter.com or x.com page (top-right by default) to reveal the ⚙️ button. Click it to open the panel. Changes take effect immediately without a page reload, except for language changes (which require a reload to apply).

**🔗 Link section**
- **Click mode** — Switch between **Menu** (hover or click opens a compact menu with copy and prefix options; default) and **Classic** (each action is triggered by a different way of pressing the button, fully customisable).
- **Single-click domain** — Set the domain used when copying via 🔗. Click the same row again to toggle back to `x.com`.
- **Prefix** — Set the text prepended to media and link URLs when using the "Copy with prefix" action. Defaults to `[text]`.

**🎞 Media section**
- **Click mode** — Switch between **Menu** (hover or click opens a compact menu; default) and **Classic** (each action is triggered by a different way of pressing the button, fully customisable).
- **Date format** — Toggle between Asian (`YYYY.MM.DD`) and Western (`DD.MM.YYYY`) formats used in downloaded filenames.
- **Feedback style** — Choose how the script signals completion: **Toast** (brief popup message), **Icon Only** (button icon changes briefly), or **Silent** (no visible notification).
- **Language** — Switch between nine built-in languages, or load a fully custom translation.
- **Media Wall Tab** — Master toggle for the Media Wall tab described above; on by default.
- **Open Media Wall instead** — Sub-toggle that redirects the Avatar Media Shortcut straight into the Media Wall overlay instead of the `/media` page; only available while Media Wall Tab is on.

**⭐ Groups section**
- **Group on Download** — Master toggle. When enabled, a ⭐ button appears after each download to let you assign it to a group.
- **Glow colour** — Set a highlight colour for the group fan menu using a colour picker or preset swatches. A **Multi** toggle uses each group's individual colour instead.
- **Glow size** — Adjust the radius of the glow effect behind group icons in the fan menu.
- **Label colour** — Set the text colour used for group labels in the fan menu.
- **Manage Groups** — Open the full group manager to create, rename, reorder, and delete groups.

**📌 Corner Position section**
- **Button corner** — Choose where the ⚙️ and 📋 buttons appear using a 3×3 position grid. Eight positions are available: four corners, plus top, bottom, left, and right edge centres. The default is top-right. Changing the position takes effect immediately and is remembered across sessions.

**🗂 History Panel section**
- **Open History** — Launch the History Panel directly from settings.
- **Dock style** — Choose the visual style of the docked edge tab: **Ruler** (subtle glowing bar), **Ghost** (faint line), or **Notch** (corner slot).
- **Hover delay** — Adjust how long (in milliseconds) you must hover over the docked tab before the panel expands.
- **Trigger distance** — Set how close (in pixels) to the screen edge the mouse must be to activate the dock hover zone, independently for left and right sides.
- **Download History** — The same switch as the 🏷️ Hist ON/OFF badge described above; toggling it here keeps the badge and the Tampermonkey menu entry in sync.

**⚙ Advanced section**
- **Backup settings** — Export your current settings as a JSON file. This covers configuration only; download history and your group definitions are backed up separately via the History Panel's own Export/Import (see **Download History Panel** above).
- **Restore settings** — Load a previously exported JSON file to restore those settings.
- **Reset to defaults** — Reset most settings back to their defaults in one step. Download history and groups are not affected.
- **Custom Bearer Token** — An optional, manually-entered token used by the script's fallback video-extraction method. Intended for advanced/troubleshooting use; most users will not need this.
- **⚡ Performance Tweaks** — A collapsible sub-section with optional tweaks:
  - **CSS Simplify** — Removes blur/shadow/gradient effects site-wide, which can help on lower-end devices.
  - **Legacy Media Grid** — Restores the old profile media grid layout. **Currently unavailable** after a recent X update; the option remains in the panel for when a fix is found. In the meantime, the **🧱 Media Wall Tab** (described above) offers a similar mixed photo+video grid view and can be used as a practical substitute.

All settings are also accessible from the userscript manager's menu (e.g., Tampermonkey, Violentmonkey).

---

### 🎨 Theme

Both the Settings Panel and the History Panel have a small theme button in their title bar.

- **Switching** — Click the button to toggle between dark and light.
- **Custom palette** — Hover the button to reveal a small flyout with a custom theme icon; clicking it opens a window where you can set your own colours for background, text, and borders, separately for each panel. An **Enable custom theme** switch applies these colours over the current preset; turning it off reverts to the regular dark/light theme without losing your saved colours.
- **Independent panels** — By default, the Settings Panel and History Panel share the same theme. A **Sync Settings ↔ History** option inside that same custom theme window lets each panel remember its own dark/light choice instead.

---

### History Panel — Dock & Hide

The History Panel can be docked to either the left or right edge of the screen, collapsing into a thin tab when not in use.

- Drag the panel to either side until it snaps into dock mode.
- Once docked, hover over the tab to expand the panel after the configured delay.
- Long-press the docked tab for 2 seconds to force-undock and return the panel to free-floating mode.
- The dock position is automatically restored the next time you visit twitter.com or x.com.

<details open>
  <summary><small style="color: #666;">Hide video</small></summary>

  <video
    src="https://files.catbox.moe/zqe9ma.mp4"
    controls
    width="800">
  </video>

</details>

---

### 🌐 Language Support

Nine languages are built in: **English, 繁體中文, 简体中文, 日本語, 한국어, Español, Português (BR), Français, Русский**.

A **Custom Language** option is available via the Language panel:

1. Click **Export Template** to download a pre-filled JSON file with all UI strings in English.
2. Translate the values in the file. Keys, placeholders such as `{lang}`, HTML tags, and emoji must be left unchanged.
3. Click **Import Translation** and select the edited file.
4. Reload the page to apply.

A loaded custom language can be cleared at any time from the same panel, reverting the UI to English.

> Due to increasing maintenance costs, official translations are currently maintained up to Russian. Additional languages may be added based on user demand.

---

### First-Run Guide

On the first launch after installation, a brief spotlight overlay highlights the Settings Panel entry point and explains the primary controls. The guide appears only once after installation.

---

## 🔐 Security & Privacy Notice

> ⚠️ **This script reads session data from your active Twitter / X session to enable a fallback method — used only when the standard approach cannot retrieve video URLs from the timeline.**

| Data Type | Source | Purpose | Storage | Transmitted To |
|---|---|---|---|---|
| Anti-forgery token | Read from your browser's active Twitter / X session | Verify that requests originate from your own session when retrieving embedded video URLs | Never stored by the script | Twitter / X only |
| Session identifier | Read from your browser's active Twitter / X session | Identify your session when the standard video extraction method fails | Never stored by the script | Twitter / X only |
| Download history | Generated by the script on each download | Show past downloads in the History Panel | Saved locally on your device via the userscript manager | Not transmitted |
| Groups configuration | Created by you in the Settings Panel | Organise history records into named groups | Saved locally on your device via the userscript manager | Not transmitted |

**This script does not collect, share, or transmit your credentials to any server outside of Twitter / X.**

> 💡 **Cookie access only occurs when the standard video extraction method fails** — it is an automatic internal fallback, not an opt-in feature. No passwords, direct message content, or account credentials are read or stored at any point.
> Reviewing the source code before installation is always recommended.

---

- This userscript is primarily maintained on Greasy Fork.
- Built with AI assistance by a hobbyist developer. Bug fixes and updates may not be immediate.
- Feedback is welcome. Responses may be assisted by translation tools if needed.