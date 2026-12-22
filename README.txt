WINDOW STASH LITE — NEW ADD-ON ID / WINDOW LOCK 3.0

Public Lite 0.1.0:       window-stash-lite@window-stash.addon
Main Private Lite 0.1.1: window-stash-lite@window-stash.addon
Window Lock 3.0:         window-lock@window-stash.addon (unchanged)
Original Window Stash:   window-stash@window-stash.addon (unchanged)

SUBMISSION
1. Submit Public Lite 0.1.0 as a NEW add-on on Mozilla Add-ons (listed).
2. On the newly created Lite add-on's Developer Hub page, upload 0.1.1
   as a new self-distributed/unlisted version of that SAME add-on.
3. Upload Window Lock 3.0 as a new version of the EXISTING Window Lock
   listing. Do not create a duplicate listing or delete it.
   One 3.0 build is supplied; choose the distribution channel you want.
   If both channels are desired, submit distinct version numbers.
4. Select desktop Firefox. The minimum desktop version remains 140.0;
   Android manifest minimum is 142.0, addressing the previous warning.

Both Lite builds have identical code and source; only manifest version
differs. The next public update should be higher than 0.1.1 (e.g. 0.1.2)
if users with the unlisted 0.1.1 are to update to it.
Each XPI contains its complete readable source. No build, minification,
compilation or frameworks. Each source ZIP is an identical copy of its
XPI, for GitHub or if a reviewer requests it. The XPIs are unsigned;
Mozilla signing and approval are not guaranteed.

DATA MIGRATION — IMPORTANT
The new ID means Lite cannot directly access the original extension's
private storage. Before switching:
* Export Window Stashes from the original add-on; verify the backup.
* Back up the Firefox profile/session as well.
* Disable the ORIGINAL main Window Stash add-on, without uninstalling it.
* Install the signed Lite build. Import the exported stashes. The import
  creates new browser windows and stable IDs, opening one restorable page
  in each imported window and retaining the rest as stored entries.
* Check saved counts, titles, URLs, order, and lock modes before deleting
  anything. Existing original live windows are not automatically closed.
* Keep the original backup and extension until satisfied.
Only ONE main stash engine should be enabled at any time.

WINDOW LOCK
The companion recognizes both IDs. It uses Lite when reachable, otherwise
the original. It displays the selected add-on in the popup. Reads and locks
are directed to only one main add-on; it never repeats a failed write using
a different ID. Switching the enabled stash engine is detected on popup
opening, window focus and lock-status notifications. Toolbar state can be
stale until the next such event if the selected engine was disabled.
No new permissions. Both main extensions must NOT run simultaneously
against your real windows; Lite priority in the companion does not stop
the original stash engine from independently manipulating those windows.

All existing Lite GUI and executable stash code are unchanged from the
attached 0.2.6 build. Native group counter, bulk open, responsive light/dark
appearance, and backup features are retained. No need to resubmit or
delete the original main add-on. See VALIDATION.txt and SUBMISSION-NOTES.txt.
