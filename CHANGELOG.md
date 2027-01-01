# Changelog

All notable changes to Coby's Currency Searcher are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), version numbering follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.10] - 2026-12-31

### Changed

- Updated for World of Warcraft patch 12.1.7.

## [1.0.9] - 2026-10-25

### Fixed

- **Unused from a search no longer risks blocking transfers.** Ticking Unused in a result's popup now lets the game refresh its own list, as Show on Backpack does, so a warband transfer afterwards works as usual. In combat the old way stays: the list refreshes when you clear the search, and a transfer after that may need a `/reload` first.
- Several smaller bug fixes.

### Changed

- **Your other addons** (`/ccs addons`) now lists Coby's Coinrot, sorted A to Z, with new pictures of each addon.
- Many smaller wording improvements, among them what a Transfer does to your headers (the other groups stay collapsed until you close the tab).

### Removed

- Coby's Currency Searcher no longer has a page under the game's Options > AddOns. Open its settings with `/ccs settings`, the gear beside the funnel, or the minimap's addon list.

## [1.0.8] - 2026-10-13

### Changed

- Updated for World of Warcraft patch 12.1.5.

## [1.0.7] - 2026-10-11

### Added

- **Reset windows.** `/ccs reset windows` puts every window back to its default place and size after you confirm; your settings are not touched. The word reset is now a command, so `/ccs reset` no longer searches for it.
- **Other addons by the same author.** `/ccs addons` lists every addon Cobanyte has released, the same list in each of them: what it does, pictures you can click to see bigger, and its CurseForge link to copy into your browser. Addons you already have are marked. It only opens when you ask, and the guide's last section points to it. The list remembers its size and where you left it. The words addons, other and more are now commands, so `/ccs` no longer searches for them.
- **Newer version notice.** When someone in your guild or group has a newer version of Coby's Currency Searcher, one line in chat says which version is out and which one you have. Your copy shares its version with them quietly, so they hear about a newer one from you too. On by default; turn it off with "Tell me when a newer version is out" in `/ccs settings` (Results).

## [1.0.6] - 2026-10-06

### Changed

- **A clearer guide.** Short bullet lists, with commands and the addon's own names in color, and corrected details: what Escape and the funnel's x clear, how filters combine, and what happens to your search when a transfer can't open.

- **Clearer messages and tooltips.** The empty results say what to check next, the Transfer button says when your search and filters come back, the filter tooltips (the funnel's x included) say exactly what each one keeps or clears, and the Go to Currency window and the combat messages say what to do next.

- The funnel's menu now has a solid background, so the currency list no longer shows through it.

- The settings gear now has the same red plate and grey rim as Blizzard's close X, with a larger gold gear. Its tooltip reads "Coby's Currency Searcher settings".

- The guide's scroll bar is slimmer, and the settings scroll bar is easier to grab.

- In the flat list, each currency now shows just its own group after its name (Crests rather than Midnight > Crests), in a lighter gray, so long names are no longer cut off.

- **Settings:** the Cancel button is now **Undo edits**, with the same job: it drops changes you have not applied.

- The Favorites page's "Search results" picture now shows a search box above the starred rows. The Clear all favorites confirmation is tighter and its button reads "Clear favorites".

### Fixed

- After **Go to Currency**, `/ccs <text>` sometimes opened the Currency tab with an empty search box; the search now always arrives.
- When Transfer left a currency below the first screen of the game's list, the chat line could read just "Honor is." It now says where to scroll and what to click.

## [1.0.5] - 2026-10-01

### Added

- **In the minimap's addon list.** Click Coby's Currency Searcher there to open the settings.

- **Clear all favorites.** The settings' Favorites page counts your favorites and can remove them all at once, on every character, after asking. Cancel and Defaults don't bring them back.

### Changed

- **A new look for the settings.** The pages are now Results, Favorites and Search box, with picture tiles for the two layouts and the three places stars can show, and a short line under every option. Your settings carry over.

- The Go to Currency window has larger text and says the click is usually needed only once: `/ccs <text>` then opens straight to Currency until the window is left on another tab or you reload.

### Fixed

- Go to Currency could open the Currency tab without your search, mostly right after a login or reload.

- Clicking Transfer with two modifier keys held (Ctrl and Shift, for example) could switch tabs and clear your search. It now does nothing, as with one key.

## [1.0.4] - 2026-10-01

### Added

- **Feature guide.** `/ccs guide`, or the new Guide button in the settings window, opens a short guide: searching, filters, favorites and what clicking a result does. It opens by itself once for new players; if you already use the addon, nothing pops up.
- **What's New.** `/ccs changelog` shows what changed in each version. From the next update on, it opens by itself at login with the new versions shown, once combat is over.
- Coby's Currency Searcher is now listed under Options > AddOns, with a button that opens its settings.

### Changed

- The commands match the other Coby addons: `/ccs options` also opens the settings and `/ccs tutorial` the guide. `/ccs show` and `/ccs config` still open the settings.
- The words guide, tutorial, changelog, change, whatsnew, news and options after `/ccs` are now commands, not searches. To find a currency by one of those words, type it in the search box on the Currency tab.
- Typing just `/ccs` now opens the settings, as in the other Coby addons. `/ccs help` lists every command, and `/ccs <text>` still searches.
- The settings window shows the addon's icon in its title.

### Fixed

- Dragging the settings window's corner past the right or bottom edge of the screen no longer pushes the window away; the corner now stops at the screen edge.

## [1.0.3] - 2026-09-29

### Changed

- **Windows no longer stay on top of the game's own windows.** Coby's Currency Searcher's windows now sit with the game's panels: clicking any window brings it to the front, and a window opens in front. Only questions that need an answer, such as confirmations, stay above everything.
- The settings window can now be made bigger by dragging its bottom-right corner, and it remembers its size.
- Settings sections sit closer together, so each group reads as one block.
- The command list in chat (`/ccs help`) is easier to read: commands in gold and their descriptions in white.
- `/ccs <text>` no longer switches the character window to its Currency tab by itself. When the window was last left on the Currency tab, it opens and searches right away as before; otherwise a small window asks you to click **Go to Currency**, and your search runs as soon as the tab opens. The game only lets your own click change that tab without later blaming the addon for blocked actions on it, such as warband transfers. In combat, `/ccs` waits and asks once combat ends.

## [1.0.2] - 2026-09-21

### Changed

- Redesigned settings window, with Search, Favorites and Filters as categories on the left.
- Changes take effect when you press Apply. Cancel, or closing the window, throws them away. The Defaults button fills in every default for you to check, and nothing changes until you press Apply. It never unticks your filters.
- The settings window opens in combat, even the first time.
- Escape closes the debug log window.
- `/ccs help` is in color: the command, what you fill in and its description each stand out.

### Fixed

- Show on Backpack from a search, with the popup's checkbox or Shift-click on a result, now updates Blizzard's own list underneath in the same click. After you clear the search, the next Shift-click on that currency in Blizzard's list reverses the check instead of repeating it, and with a full backpack bar the "too many" error no longer comes back on every click. You hear the character tab sound when this happens, and an open transfer menu closes. In combat the currency still goes on or off your backpack bar, but Blizzard's list underneath only gets its check mark updated, as before, until Blizzard's list next refreshes.
- A damaged saved setting goes back to its default at login instead of causing errors.
- Works correctly beside other Coby addons of different versions: each addon now carries its own private copy of the shared code, so an older one can no longer replace a newer one's.

## [1.0.1] - 2026-09-09

### Added

- Favorites. Every currency row now starts with a star; click it to mark that currency. Blizzard's warband badge, which appears when you hover a transferable currency, sits right of the star. Stars are saved for your whole account and never change the order of the list. Tick "Favorites" in the filter menu to see only your starred currencies.
- Filter icon (funnel) next to the search box. Tick "Transferable" to show only the currencies that can be transferred between the characters of your Warband, "Owned" to hide every currency you have none of, "Capped" for currencies at their maximum or this week's cap, "Weekly" for currencies with a weekly earning limit, or "On Backpack" for the ones on your backpack bar, with or without search text. Filters combine. A red x on the icon marks an active filter and clears it.
- Settings gear beside the funnel; it opens the same window as `/ccs settings`.
- "Filters persist between logins" setting, off by default. On, the filters you left ticked are back at your next login.
- More settings: focus the search box when the tab opens, keep the search text while the window is closed, a search delay slider, flat results (currencies only, with their group dimmed after the name), and where the favorite star shows (every row, search results only, or only under the mouse, with starred currencies optionally keeping their star).

### Fixed

- "Match descriptions too" works: the currency list does not carry descriptions, so they are now fetched per currency.

### Changed

- Clicking a result now opens its options right in the results (Unused, Show on Backpack, Transfer) and the search stays. Transfer opens the transfer menu for that currency beside the window and your search stays put. Amounts in the results update as soon as a transfer lands.
- `/ccs <text>` now opens the character window on the Currency tab and searches right away, instead of waiting for you to open the tab. Warband transfers from those results still work.

## [1.0.0] - 2026-09-08

Initial release of Coby's Currency Searcher.

- Search box on the Currency tab of the character window. Matches are shown as you type, in Blizzard's own row style, with no gaps.
- Currencies inside collapsed expansion headers are found without changing your headers.
- Clicking a result selects that currency in Blizzard's own list with its options popup open, so Unused, Show on Backpack and warband Transfer all work from a search. Your headers are restored when you close the tab. In combat a small options popup opens instead.
- Results support tooltips, shift-click linking, and the modified click that toggles the backpack watch.
- Typing a header name (for example "Midnight") shows every currency under it.
- Escape, the clear button, and closing the window all clear the search. Collapsing a header inside the results only hides its rows there.
- "Match descriptions too" option to search description text as well as names.
- `/ccs <text>` searches the Currency tab for the text, or arms the search until you open the tab; `/ccs settings`, `/ccs debug`, `/ccs version`, `/ccs help`.

[Unreleased]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/compare/v1.0.10...HEAD
[1.0.10]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.10
[1.0.9]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.9
[1.0.8]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.8
[1.0.7]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.7
[1.0.6]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.6
[1.0.5]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.5
[1.0.4]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.4
[1.0.3]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.3
[1.0.2]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.2
[1.0.1]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.1
[1.0.0]: https://github.com/HackyThings/CobySuite-CobysCurrencySearcher/releases/tag/v1.0.0
