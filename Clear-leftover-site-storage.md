Firefox keeps a folder for every site that has stored anything, in `storage/default` inside your profile. An extension can't delete those folders (see [[What it can't erase|What it cannot erase]]), but Firefox's own settings can. Open Firefox Settings (`about:preferences`), go to **Privacy & Security** and find **Browsing data**:

- **Clear data for specific sites** lists the sites that still hold data and when each was last used. Removing a site there deletes its folders. Folders that are already empty aren't listed.
- **Clear browsing data**, with **Cookies and site data** ticked and the time range set to **Everything**, deletes every folder, empty ones included. It also signs you out of every site. Doing it once after installing Nepenthe removes what was left from before.
- **Clear cookies and site data every time you close Firefox** does the same on each exit. **Manage exceptions** takes the sites to leave alone.

Older Firefox versions call these **Manage Data**, **Clear Data** and **Delete cookies and site data when Firefox is closed**, under **Cookies and Site Data**.
