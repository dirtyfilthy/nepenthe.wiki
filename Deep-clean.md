`tools/deep_clean.py` removes what [[Firefox won't let an extension delete|What it cannot erase]]. It isn't part of the extension and isn't on addons.mozilla.org: it edits the profile's files directly, so it runs from a checkout, on macOS, with Python 3 and nothing else. It can only change anything while Firefox is closed.

It reads Nepenthe's limit and keep list from the profile and counts a site as active the way the extension does: visited within the limit, on the keep list, or open in a tab. For every other site it deletes the storage folders (third-party ones filed under it too), permissions, bounce-tracking record, per-site preferences such as zoom, HSTS and Alt-Svc records, service worker records and unused favicons. It also deletes page-interaction records and thumbnails older than the limit, and the session backups Firefox keeps from before each update.

```bash
python3 tools/deep_clean.py preview     # counts of what a clean would remove; changes nothing. --sites names the sites
python3 tools/deep_clean.py clean       # clean now; refuses while Firefox is open
python3 tools/deep_clean.py restart     # quit Firefox, clean, reopen it with its tabs
python3 tools/deep_clean.py install     # once a day, ask to do that; `uninstall` removes it
```

`install` copies the script to `~/Library/Application Support/nepenthe-deep-clean/` and adds a launchd job that checks every hour. When the last clean is more than 24 hours old it cleans silently if Firefox is closed. If Firefox is open it asks, with **Clean and restart** and **Later**; Later waits three hours before asking again.

It records the time and the counts of the last clean, never site names. Copies of the databases it edits are kept in the same folder until the next clean replaces them, so one bad run can be undone; those copies do name sites, and `--no-backup` skips them. Deleted storage folders aren't copied.
