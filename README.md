# Glitch Laboratory

A theme for [Obsidian](https://obsidian.md) that looks like a slightly chaotic, experimental interface. The background is charcoal, the signal colours are acid green, red and electric blue, and the type is set in blocky capitals with its colour channels slightly out of register. Hover an internal link and it breaks up into digital interference for a moment, then settles.

Glitch Laboratory is free and always will be. If it has made your vault a nicer place to think, you can [buy me a coffee](https://buymeacoffee.com/kaveeshaonobsidian). It helps me keep this theme working as Obsidian changes, and make the next one.

<a href="https://www.buymeacoffee.com/kaveeshaonobsidian"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me a Coffee" width="217" height="60"></a>

![Glitch Laboratory](./images/gallery-reading.png)

![Glitch Laboratory in light mode](./images/gallery-light-reading.png)

<details>
<summary>More screenshots</summary>

**Headings, lists and the torn-scanline rule**

![Headings and lists](./images/gallery-lists.png)

**Tables, code and callouts**

![Tables, code and callouts](./images/gallery-tables.png)

**Graph view: the signal map**

![Graph view](./images/gallery-graph.png)

**Light mode: headings and lists**

![Light mode: headings and lists](./images/gallery-light-lists.png)

**Light mode: tables, code and callouts**

![Light mode: tables, code and callouts](./images/gallery-light-tables.png)

**Light mode: the signal map**

![Light mode: the signal map](./images/gallery-light-graph.png)

</details>

## What it looks like

- **Interference on internal links.** For a fraction of a second when you hover a link to another note, the colour channels jump apart, the line slips sideways and slices of it drop out. Then it settles into a steady split. External links stay still.
- **Glitched type.** The title and headings are set in uppercase monospace, with red and blue fringes either side.
- **Asymmetric accents:**
  - H2 headings get a red `//` and an underline that starts a third of the way in.
  - H3 headings get a `↳` return arrow.
  - H4 headings are outlined labels.
  - A short signal bar sits on the right edge of the note.
- **Distorted hovers.** Files in the explorer, tabs and table rows split their channels when you point at them. The primary button jumps and leaves its colour channels behind.
- **Unusual selection and cursor.** Selected text is inverted onto the signal colour. The editor cursor is a wide block that inverts the letter under it. Links show a small target-shaped pointer.
- **Lab details:**
  - Highlights are solid bars of signal colour.
  - Table headers are printed in reverse.
  - Tags are outlined uppercase labels.
  - Code blocks are labelled `> STDOUT_`.
  - Rules look like torn scanlines.
  - The empty tab shows dead air.
- **Brutalist callouts.** A heavy left edge, hairlines elsewhere, and a hard offset shadow.
- **Lab callouts:** `[!experiment]`, `[!signal]`, `[!noise]`, `[!corrupt]`, `[!patch]`, `[!log]`, `[!override]`.
- **Faint scanlines and grain** behind every note.
- **A light mode** that looks like a photocopy: black toner on grey stock.
- **Styled throughout:** file explorer, tabs, command palette, menus, search, graph view, canvas, Dataview, Tasks, Kanban and Calendar, with passes for mobile and print.

## Installing

**From Obsidian:** go to Settings → Appearance → Themes → Manage. Search for *Glitch Laboratory*, then choose Install and use.

**By hand:**

1. Make a folder named `Glitch Laboratory` in your vault's `.obsidian/themes/`.
2. Put `theme.css` and `manifest.json` from the [latest release](../../releases/latest) in that folder.
3. Pick the theme under Settings → Appearance.

## Settings

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to tune the theme. You can:

- pick the primary signal colour: acid green, red or electric blue
- set the glitch level: subtle, aggressive or catastrophic
- calm the links, so they don't burst on hover
- hide the scanlines and grain
- switch to a thin text cursor or a plain link pointer
- change the display, reading and monospace fonts

The theme works without the plugin and uses its defaults.

If your system is set to reduce motion, the interference burst and the button jump are switched off automatically.

## Fonts

The theme bundles no fonts and fetches nothing. It uses the first of these that your system has:

- Display: **Space Mono**, JetBrains Mono, IBM Plex Mono, Cascadia Mono or Consolas
- Reading and interface: **Space Grotesk**, Inter, or your system's sans-serif
- Code: **JetBrains Mono**, Space Mono, IBM Plex Mono or Consolas

Space Mono, Space Grotesk and JetBrains Mono are free, and the theme looks best with them installed.

## Licence

[MIT](./LICENSE)
