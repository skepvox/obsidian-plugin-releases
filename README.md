# skepvox

Choose a font for your notes and interface, then pick a palette for daylight and another for after dark. All five fonts and eight palettes work offline with the [skepvox theme](https://github.com/skepvox/obsidian). You can use them without a skepvox account.

**Book downloads are limited to the skepvox Owner during testing.** The library shows the available titles. Public downloads and registration are closed.

![The desktop panel with Google Sans selected, Rosé Pine Dawn for light mode and Dracula for dark mode](./images/desktop-dracula.png)

## Set up your vault

1. In Obsidian 1.16.2 or later, open **Settings → Appearance → Themes**. Install or update **skepvox** to 1.0.12 or later and select it.
2. Enable **skepvox** under **Community plugins**. Open **Settings → skepvox** or run **skepvox: Choose fonts and colors** from the command palette.
3. Select a font and one palette for each mode. A check mark shows each choice. The current mode updates as soon as you make a selection.

For warm coral text on black, choose **skepvox Midnight Reading** under **Dark mode palette**. The colors also apply to Files, buttons, Settings, the Library and Bases. Update the theme along with the plugin for the latest Kanban styling and the fine link underlines shared by every palette.

Keep using **Settings → Appearance** to change the font size or follow your system’s light and dark modes. A font set explicitly in Obsidian takes precedence. If a choice seems to have no effect, check your interface, text and monospace font overrides.

<p align="center">
  <img src="./images/iphone-literata.png" width="43%" alt="The iPhone settings panel with Literata and Rosé Pine Dawn selected">
  <img src="./images/iphone-palettes.png" width="43%" alt="The iPhone settings panel in Dracula with both palettes and the Owner-only notice">
</p>

## Choose a typeface

**skepvox Mono** is the default. **Literata** uses the same letter spacing as the skepvox website and keeps file names in skepvox Mono. **Google Sans** pairs with Google Sans Code for file names. **Obsidian Mono** uses the app’s monospace font throughout. **Obsidian** uses the app’s usual fonts. Both Obsidian options keep file names monospaced.

![An example note in Literata with monospaced file names and the Rosé Pine Dawn palette](./images/desktop-literata.png)

## Library preview

The skepvox mark in the ribbon opens **Library**. Connecting never downloads a book automatically. The Owner can sign in through **My account**, create a one-time code under **Read in Obsidian**, then return to the plugin and select **Connect**.

<p align="center">
  <img src="./images/iphone-library.png" width="310" alt="Library on iPhone with the Owner-only notice, a blank one-time code field and the list of books">
</p>

A downloaded book opens in Reading view. To annotate it, switch to editing and write below the **Reading Notes** callout. Restoring a passage replaces the text above the notes and saves a backup. Keep the numbered links, divider and notes heading in place. **Remove** follows your vault’s deletion preference for unchanged books and moves edited books, including your notes, to the Backups folder inside skepvox. Turning off the plugin leaves the Markdown files in your vault.

## Privacy and support

The appearance controls use local settings and bundled fonts. The plugin verifies existing copies in the skepvox folder and stores the original edition locally for restoration. Reading positions stay on the device. The plugin never sends your notes or other vault files to skepvox.

Only account and library actions use the network. **My account** opens [skepvox.com](https://www.skepvox.com/) in your browser. The plugin exchanges a one-time code for a short-lived connection, checks the account’s choices and requests the selected edition from the same site. The website records the chosen book, edition and time. Connection tokens stay in memory. Select **Disconnect** or sign out on the website to end access. See the [website privacy notice](https://www.skepvox.com/en/privacy/).

For help, [open an issue](https://github.com/skepvox/obsidian-plugin-releases/issues). Include your Obsidian version and the steps to reproduce the problem. Keep sign-in codes, account details and private notes out of reports.

## License

skepvox is closed source and free for personal use only. The [license](./LICENSE) covers the plugin. The theme, books and reader notes have separate terms. Literata, Google Sans and Google Sans Code are distributed under the SIL Open Font License. The stylesheet includes the font files, credits and license notices.
