# Window Stash Lite — Organize, Save and Restore Firefox Windows & Tabs

Window Stash Lite is a lightweight Firefox extension that helps you organize browser windows, save tabs for later, and return to your browsing activities whenever you need them.

Too many tabs? Save entire Firefox windows for later, organize them into customizable folders, and restore the pages you need with a click.

Keep hundreds of webpages organized without keeping every tab open. Give windows meaningful names, find saved tabs quickly, and return to previous browsing activities through the Master Tab Stash.

Whether you are researching a topic, managing business activities, shopping, studying or simply saving interesting webpages for later, Window Stash Lite helps keep your Firefox workspace organized.

Window Stash Lite also lets you recover deleted windows and tabs, create automatic backups, export your browsing collections, customize colors, and automatically stash eligible tabs whenever Firefox restarts.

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

The testing edition is intended for Mozilla's unlisted distribution channel. Source archives are provided for inspection, development and review.

Source availability does not indicate Mozilla approval or signing.

---

## Automatic Stashing on Firefox Startup

Window Stash Lite can automatically stash eligible tabs every time Firefox restarts, helping you return to a cleaner browser workspace without manually stashing tabs after every session.

- Automatic startup stashing is enabled by default.
- Keep locked tabs open when using the optional Window Lock companion.
- Without locked tabs, keep the last active tab open.
- If the last active tab cannot be determined and no locked tabs exist, open the first restorable stashed tab.
- Keep Firefox-pinned tabs open by default.
- Keep tabs playing audio open by default.
- Keep tabs actively sharing the screen or using the microphone or camera open by default.
- Independently change these protections in Settings.
- Disable automatic startup stashing entirely if you prefer manual stashing.
- Keep automatically stashed tabs organized in their original windows.
- Verify saved stash data before automatically closing eligible tabs.
- Leave hidden tabs and unsupported pages open during automatic stashing.

Automatic stashing runs after Firefox session restoration has settled. Installing or updating Window Stash Lite does not itself trigger automatic tab closure.

## Automatic Window Recovery

If Firefox fails to restore a previously open window after restarting, Window Stash Lite can recover it from the Master Tab Stash.

- Detect previously open windows that Firefox did not restore.
- Reopen the last known active tab and any locked tabs.
- If the last active tab is unknown, restore the locked tabs.
- If neither a last active tab nor locked tabs are available, open the first restorable stashed tab.
- Avoid duplicating tabs that are already open.
- Preserve remaining tabs in the stash.
- Leave previously saved Closed Windows closed until you choose to restore them.
- Skip automatic stashing for windows recovered during that startup.

Firefox remains responsible for restoring its own browser session. Window Stash Lite supplements windows that Firefox missed.

## Window and Tab Management

Organize your browsing around entire Firefox windows.

- Automatically organize saved tabs by browser window.
- Preserve tab order, webpage titles, URLs and available favicons.
- Assign custom names to windows and custom titles to saved tabs.
- Access all saved windows through the Master Tab Stash.
- Open the management interface in the sidebar or a dedicated browser tab.
- Search saved windows and tabs.
- Expand and collapse window objects.
- Focus an existing browser window by clicking the available space in its window header.
- Restore a closed window from its window header.
- Keep remaining tabs stashed until needed.
- Use the window menu for additional window management options.

## Organizational Folders

Group related windows into customizable folders.

- Create and name folders.
- Group windows by activity, subject, interest or purpose.
- Move windows into or out of folders using the window menu.
- Expand or collapse folders to keep the Master Tab Stash organized.
- View separate counts of open and closed windows.
- Access a dedicated Closed Windows section within each folder.
- Keep closed windows associated with their original folders.

## Tab Restoration

Return to saved webpages whenever you need them.

- Restore individual stashed tabs.
- Restore all stashed tabs belonging to a specific window.
- Confirm bulk restoration before opening large numbers of tabs.
- Restore missing tabs without unnecessarily duplicating existing open tabs.
- Restore closed windows without opening every saved tab at once.
- Restore locked tabs when applicable.
- Use the first restorable stashed tab when the last active tab cannot be determined and no locked tabs are available.

## Window and Folder Reordering

Arrange your Master Tab Stash in the order you prefer.

- Unlock reordering to rearrange windows and folders.
- Drag window and folder cards into their desired positions.
- See surrounding objects reposition while dragging.
- Identify the object being moved through temporary header highlighting.
- Perform multiple reordering operations before locking reordering again.
- Finalize default window numbering when reordering is locked.
- Preserve custom window and folder names.
- Use the reordering lock near the Master Tab Stash controls.

## Closed Windows

Save entire windows for later while keeping their tabs organized.

- Retain closed windows and their saved tabs in the Master Tab Stash.
- Restore closed windows when needed.
- Keep closed windows organized within their original folders.
- Save and close a browser window using the optional Window Stash - Closing Windows companion.
- Use the configurable keyboard shortcut to save and close a window.
- Delete unwanted windows from the stash.
- Restore a window without opening every stashed tab at once.
- Use local save verification before closing windows through the standard save-and-close process.

## Selected Tab Stashing

Choose exactly which Firefox tabs you want to save.

- Select multiple Firefox tabs and stash them together.
- Use the Stash Selected Tab(s) command from Firefox's tab context menu.
- Optionally use Shift+Click to stash and close other eligible tabs while keeping the selected tabs open.
- Enable or disable Shift+Click behavior in Settings.
- Retain saved entries in their original window's stash.

Manual stashing may skip pinned tabs, tabs playing audio, actively sharing tabs and restricted pages.

## Deleted Windows & Tabs History

Recover items you previously deleted from the stash.

- Recover deleted windows and tabs.
- Restore deleted folders and their contents.
- Restore individual windows or tabs from deleted history.
- Browse deleted items by date.
- Expand or collapse deleted window and folder objects.
- Use Clear All History to permanently remove deleted history.
- Disable future deleted-history recording in Settings.
- Keep existing history when recording is disabled until you choose to clear it.
- Use Quick Delete to remove items without individual confirmation prompts.

## Customizable Colors and Appearance

Personalize the appearance of your browsing workspace.

- Customize window and folder outline colors.
- Customize active-window, active-folder and active-tab highlights.
- Apply colors individually, globally or to groups of windows.
- Apply colors to standalone windows separately from windows inside folders.
- Override previously configured colors when desired.
- Reset highlight colors to their inherited defaults.
- Enable rotating outline colors for folders or windows.
- Automatically adapt the interface to Firefox's light or dark appearance.
- Resize the sidebar using Firefox's sidebar controls.
- Use compact, expandable window and folder cards.

## JSON Export and Import

Transfer or back up your saved browsing collections.

- Export all stashed windows and tabs to a portable JSON backup.
- Import saved browsing collections into Firefox.
- Preserve window names, tab titles, URLs, tab order and available favicons.
- Preserve folder organization, window states and applicable protection settings.
- Include extension settings in backups.
- Choose whether to restore settings during import.
- Merge imported data with existing collections using persistent internal identifiers.
- Preserve existing object locations when matching imported items.
- Import a separate copy with new identifiers when desired.
- Recover deleted-history entries included in a backup.
- Transfer saved collections between Firefox profiles and computers.

Only import trusted JSON files. Importing saved open windows can cause Firefox to open their webpages.

## Automatic and Manual JSON Backups

Create regular backups of your saved browsing activity.

- Create manual JSON backups.
- Enable automatic export backups.
- Select hourly, daily or weekly backup schedules.
- Enable multiple backup schedules.
- Retain up to 24 hourly, 7 daily and 12 weekly automatic JSON backups when the corresponding schedules are enabled.
- Automatically check whether a scheduled backup is overdue when Firefox starts.
- Store automatic exports under the Window Stash Lite - Backup Exports folder in Firefox's Downloads directory.
- Use manual exports to choose a save location through Firefox.
- Manage older automatic backups through rotating backup slots.

Firefox may delay scheduled backups while the browser is closed or the computer is asleep.

## Firefox Bookmark Backups

Keep an additional copy of your browsing collections as Firefox bookmarks.

- Save browsing collections as actual Firefox bookmarks.
- Organize bookmark backups under a Window Stash Lite parent folder.
- Preserve open windows, closed windows, organizational folders and deleted-history entries.
- Store individual windows in their own bookmark folders.
- Keep individually deleted tabs in a separate section.
- Create manual bookmark backups.
- Select how many manual backups to retain.
- Schedule automatic hourly, daily or weekly bookmark backups.
- Keep manual backups separate from automatic backup retention limits.

Bookmark backups include regular HTTP and HTTPS webpages. Firefox internal pages, extension pages, local files and other unsupported URL types are skipped.

Use JSON exports for the most complete backup of stored Window Stash Lite data.

## Integrated Stashed-Tab Counter

See how many additional webpages are saved for each window.

- Display the number of stashed tabs directly within the browser's tab strip.
- Automatically update the counter as tabs are stashed or restored.
- See how many saved tabs remain without opening the Master Tab Stash.
- Use the integrated counter without installing a separate counter extension.

Firefox controls the appearance of native tab groups.

## Optional Window Stash — Window Lock

Window Stash — Window Lock provides additional controls for locking tabs within individual browser windows.

- Configure tab protection for individual browser windows.
- Protect currently open tabs or all tabs in a window, depending on the selected mode.
- Keep protected tabs open during automatic startup stashing.
- Preserve applicable lock states with saved window information.
- Control which tabs remain open across Firefox restarts.

Window Stash — Window Lock is optional and is not required for normal Window Stash Lite operation.

The main extension stores and applies the lock states. The companion provides the controls for selecting the desired lock mode.

## Optional Window Stash - Closing Windows

Window Stash - Closing Windows provides a dedicated toolbar button for saving and closing browser windows.

- Save and close the current Firefox window with one click.
- Keep the window and its tabs in the appropriate Closed Windows section.
- Restore the saved window later through Window Stash Lite.
- Let the main extension handle saving, verification and window closure.

Window Stash - Closing Windows is optional and is not required for normal Window Stash Lite operation.

The main extension also provides a configurable save-and-close keyboard shortcut.

## Window Closure Protection

Window Stash Lite includes optional experimental protection for closing browser windows.

- Configure window closure protection in Settings.
- Save and close windows through the main extension's commands.
- Use the configurable keyboard shortcut, initially set to Ctrl+Space.
- Optionally limit additional closure protection to the last normal browser window.
- Configure additional confirmation warnings for deleting live windows and folders.

Firefox controls native close-confirmation behavior. Experimental protection is subject to browser API limitations.

Some native window closures, crashes and rapid browser shutdowns cannot be distinguished reliably.

## Memory Optimization

Keep large browsing collections available while reducing unnecessary browser clutter.

- Save webpages without keeping every saved webpage open as an actual Firefox tab.
- Reduce unnecessary browser memory consumption by keeping inactive collections in the stash.
- Automatically stash eligible tabs on browser restart.
- Restore individual tabs whenever needed.
- Maintain large collections of saved webpages without unnecessarily expanding Firefox's active tab count.
- Keep saved browsing collections available across browser restarts.

## Lightweight Architecture

Window Stash Lite is a complete architectural rewrite of the original Window Stash extension.

- Built with plain JavaScript, HTML and CSS.
- No external JavaScript frameworks.
- No Vue framework.
- No Webpack dependency.
- No JavaScript compilation, bundling or minification required.
- Human-readable source code included directly within the extension package.
- Designed to minimize unnecessary processing and browser overhead.
- Local storage of saved tab information.

## Privacy and Local Storage

Window Stash Lite stores browsing collections locally within Firefox.

No external account, subscription or cloud storage service is required for normal operation.

Exported backups may contain private browsing information, including website URLs, page titles, window names, folder names and deleted-history entries.

Store backup files in a secure location.

Saved tabs preserve webpage information and applicable extension metadata. They do not guarantee preservation of unsaved forms, cookies, login sessions, page contents or complete webpage navigation history.

## Installation and Updates

- Install the Mozilla-signed version when available.
- Update Window Stash Lite in place.
- Export your current stash to JSON before installing updates.
- Maintain a separate backup of your Firefox profile.
- Test major updates with disposable tabs or a separate Firefox profile.
- Install Window Stash — Window Lock only if you want additional tab-locking controls.
- Install Window Stash - Closing Windows if you want a dedicated toolbar button for saving and closing windows.

The production and testing editions of Window Stash Lite share the same extension ID. Firefox treats them as versions of the same extension.

Uninstalling the existing extension may remove locally stored stash data. Prefer an in-place update when available.

The original Window Stash and Window Stash Lite use different extension IDs. Use compatible export and import functionality when migrating saved data between them.

## Backup Limitations

Internal backups cannot protect against extension uninstallation, complete browser storage deletion or loss of the Firefox profile.

Firefox bookmark backups preserve supported web links. JSON exports contain more complete stash information, including applicable settings, folder organization and deleted-history records.

Saved entries do not preserve unsaved form contents, cookies, login sessions or complete webpage navigation history.

Firefox controls native tab-group appearance and certain browser window behaviors.

Keep independent backups of important browsing collections.

## Source Code and Validation

Window Stash Lite uses directly readable source code without requiring JavaScript compilation, bundling or minification.

The source archives provided in this repository are not Mozilla-signed installation packages.

The main Window Stash Lite 0.3.0 and 0.3.1 packages passed automated Mozilla extension lint validation with:

- Zero errors.
- Zero warnings.
- Zero notices.

Additional testing covered:

- In-place upgrade from Window Stash Lite 0.2.3.
- Preservation of existing saved windows and tabs during updates.
- Automatic stashing after Firefox restart.
- Last-active-tab retention.
- Locked-tab retention.
- Pinned-tab protection.
- Automatic stashing settings and individual exceptions.
- Disabling automatic startup stashing.
- Recovery of windows missed by Firefox.
- Recovery with locked tabs and unknown last-active tabs.
- Preservation of tab identifiers, order and lock settings.
- Protection against tab closure when storage verification fails.

All 33 automated tests passed during development.

Firefox Developer Edition was used for browser testing.

## Repository Files

- [README.md](README.md) — Project overview and release information.
- [README.txt](README.txt) — Plain-text documentation.
- [SUBMISSION-NOTES.txt](SUBMISSION-NOTES.txt) — Mozilla submission information.
- [VALIDATION.txt](VALIDATION.txt) — Validation information.
- [LICENSE](LICENSE) — Mozilla Public License 2.0.

## License and Acknowledgments

Window Stash Lite is free to use and distributed under the Mozilla Public License 2.0.

Window Stash Lite is a complete architectural rewrite of the original Window Stash project, which was inspired by and originally derived from [Tab Stash](https://github.com/josh-berry/tab-stash) by Josh Berry.

Applicable original attribution and third-party license notices are retained where required.

See [LICENSE](LICENSE).

---

## Project Repository

Source code, documentation and optional companion extensions:

https://github.com/WhiteDragonAddOns/Window_Stash_Lite

## Important

Users should periodically export their saved browsing collections.

Uninstalling the extension or deleting Firefox profile data may remove locally stored information.

Save unfinished work in open webpages before restarting Firefox. Stashed entries preserve links and tab metadata.
