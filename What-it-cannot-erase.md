These are limits of what Firefox lets extensions do:

- **Search and form history.** This is what you've typed into search boxes and web forms. Firefox offers extensions no way to delete it by site or once it's older than a limit (only everything since a time, which the [[Bad night]] button uses), so stop Firefox saving it (see [[Turn off search and form history]]).
- **Site permissions and per-site settings,** such as notifications, camera, zoom and cookie exceptions, plus **HSTS records.** Extensions can't reach these.
- **Bookmarks and saved passwords.** These are kept on purpose. A bookmarked page loses its visits but the bookmark stays.
- **Clearing one site's cache.** Firefox's per-site cache clearing silently does nothing, because network partitioning (on by default) stores every cache entry under the top-level site and the per-site delete doesn't match those entries. So whenever a site expires, Nepenthe clears the whole HTTP cache. Pages load a little slower until the cache refills, but no cached file outlives its site.
- **Storage that third-party iframes kept under a stale site.** Their cookies are deleted, but their localStorage and IndexedDB can't be targeted. Data with no cookie and no history entry is invisible to extensions.
- **Firefox Sync.** Other devices keep whatever they already synced.
- **If Firefox is set to "Never remember history",** no site ever counts as active, so every site not open in a tab loses its cookies on each run. The preview warns about this.
