# Window Stash Lite

Window Stash Lite is a lightweight Firefox extension for window-based tab management and memory optimization. It allows users to save, organize and restore tabs without maintaining every saved webpage as an open Firefox tab.

Window Stash Lite is a complete architectural rewrite of the original Window Stash extension, developed using plain JavaScript, HTML and CSS.

## Production Releases (Public)

| Component | Version | Source |
|---|---|---|
| Window Stash Lite (Main) | 0.3.0 | [Source ZIP](Window-Stash-Lite-Public-0.3.0.zip) |
| Window Lock (Companion) | 4.0 | [Source ZIP](Public-window-lock-source-4.0.zip) |
| Closing Windows (Companion) | 0.1.0 | [Source ZIP](Public-closing-windows-source-0.1.0.zip) |

## Testing Releases (Private/Unlisted)

| Component | Version | Source |
|---|---|---|
| Window Stash Lite (Main) | 0.3.1 | [Source ZIP](Window-Stash-Lite-Private-0.3.1.zip) |
| Window Lock (Companion) | 4.1 | [Source ZIP](Private-window-lock-source-4.1.zip) |
| Closing Windows (Companion) | 0.1.1 | [Source ZIP](Private-closing-windows-source-0.1.1.zip) |

The production and testing editions of Window Stash Lite share the same extension ID and functional codebase. Different version numbers distinguish the distributions.

Source availability does not indicate Mozilla approval or signing.

## Lightweight architecture

Window Stash Lite was designed from scratch to simplify development, maintenance, performance and source code review.

- Plain JavaScript, HTML and CSS.
- No Vue framework.
- No Webpack.
- No JavaScript compilation or minification.
- No external JavaScript framework dependencies.
- Human-readable source code directly within the extension package.
- Small installation package.
- Local storage of saved tab information.

## Features

- Automatically organize saved tabs by browser window.
- Preserve tab order, titles, URLs and available favicons.
- Reduce Firefox memory overhead by retaining stored-only entries instead of maintaining every saved tab as a real Firefox tab.
- Restore individual stashed tabs.
- Access saved windows through the Master Tab Stash.
- Open all stashed tabs within an individual window using the Open All Stashed Tabs button, with Yes/No confirmation.
- Restore missing tabs without unnecessarily duplicating existing open tabs.
- View saved tabs in the sidebar or a dedicated browser tab.
- Assign custom titles to saved tabs and custom names to windows.
- Display a native collapsed tab group labelled "N Tabs Stashed" at the end of each window's tab strip.
- Automatically update the stashed-tab counter.
- Recover deleted stash entries.
- Export and import saved windows and tabs.
- Support optional window protection through the Window Lock companion extension.

## User interface and appearance

Window Stash Lite provides a redesigned graphical user interface intended to integrate naturally with Firefox.

- Automatic light and dark mode adaptation.
- Compact tab listings.
- Organized window sections.
- Website favicons.
- Search and navigation controls.
- Expandable and collapsible sections.
- Compact confirmation prompts for bulk operations.

## Portable backup and restoration

Window Stash Lite supports exporting and importing saved data across Firefox profiles and computers.

Portable backups are designed to preserve:

- Saved windows and tab order.
- Tab URLs, titles and custom titles.
- Available website favicons.
- Custom window names.
- Last active tabs and pinned-tab status.
- Window protection settings.
- Deleted-item recovery information.
- Extension settings.

During import, Window Stash Lite creates new Firefox windows and associates imported saved entries with their newly assigned window identifiers.

Each restored window opens an available webpage while retaining its remaining saved entries in the stash.

Existing windows and saved entries are not intended to be removed or overwritten during import.

There is no intended 300-tab storage limit.

## Optional Window Lock companion

Window Lock provides additional per-window controls for determining which tabs remain open following Firefox restarts.

Window Lock version 3.0 is designed to communicate with both:

- Original Window Stash.
- Window Stash Lite.

Window Lock is optional and is not required for normal Window Stash Lite functionality.

The former standalone Stashed Tab Count companion is obsolete. Its functionality is integrated into the main extension.

## Installation and updates

- Install the Mozilla-signed version when available.
- Update Window Stash Lite in place without uninstalling the existing version.
- Export current stashes before installing updates.
- Maintain a separate backup of your Firefox profile.
- Test new versions using disposable tabs before relying on them for important browsing sessions.
- Install Window Lock only if its additional functionality is desired.

The original Window Stash and Window Stash Lite use different extension IDs. Migration between them should be performed through compatible export and import functionality rather than assuming automatic transfer of stored data.

## Backup limitations

Internal backups cannot protect against extension uninstallation, complete browser storage deletion or loss of the Firefox profile.

Saved entries do not preserve unsaved form contents, cookies, login sessions or complete webpage navigation history.

Firefox controls native tab-group appearance and certain browser window behaviors. Window-closure protection remains subject to Firefox API limitations.

## Source code and validation

Window Stash Lite uses directly readable source code without requiring JavaScript compilation, bundling or minification.

The source archives provided in this repository are not Mozilla-signed installation packages.

The personal/unlisted version 0.1.1 passed Mozilla's automated validation with:

- Zero errors.
- Zero warnings.

See the following files for additional information:

- [README.txt](README.txt)
- [SUBMISSION-NOTES.txt](SUBMISSION-NOTES.txt)
- [VALIDATION.txt](VALIDATION.txt)

## Privacy

Window Stash Lite is designed to manage saved tab information locally within Firefox.

Users should treat exported backup files as private information because they may contain saved website URLs, titles and browsing-related information.

## Project repository

https://github.com/WhiteDragonAddOns/Window_Stash_Lite

## License and acknowledgments

Mozilla Public License 2.0.

Window Stash Lite is a complete architectural rewrite of the original Window Stash project, which was inspired by and originally derived from [Tab Stash](https://github.com/josh-berry/tab-stash) by Josh Berry.

Applicable original attribution and third-party license notices are retained where required.

See [LICENSE](LICENSE).
