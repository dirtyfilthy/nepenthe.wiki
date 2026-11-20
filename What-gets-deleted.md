You pick a time limit, and Nepenthe deletes:

| What | Rule |
|---|---|
| History | Every visit older than the limit, including old visits to sites you still use. |
| Cookies | All cookies of any site you haven't visited within the limit, in every container. Third-party (partitioned) cookies follow the site they were set under. |
| Site data | localStorage, IndexedDB and service workers of those same sites, plus the whole HTTP cache whenever at least one site expires. |
| Downloads list | Entries older than the limit. The downloaded files stay on disk. |
| Recently closed tabs/windows | Entries older than the limit. |

A site counts as active if it has a visit within the limit or is open in a tab. `www.example.com`, `mail.example.com` and `example.com` count as one site. `alice.github.io` and `bob.github.io` count as two sites, because sites are grouped using the bundled Public Suffix List.

Sites on the keep list never lose their cookies or site data, so you stay signed in. Their history still disappears.

Nepenthe checks every 15 minutes, or more often when the limit is short, and also a minute after Firefox starts. If Firefox has been closed for longer than the limit, the first check after startup deletes everything that expired while it was closed.

Nepenthe doesn't keep its own record of sites. Its storage holds only your settings and the counts from the last run.
