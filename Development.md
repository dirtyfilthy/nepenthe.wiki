```bash
npm start                   # run Nepenthe in a fresh Firefox profile; reloads on save
npm test                    # unit tests (fake browser API)
npm run e2e                 # real headless Firefox, ~90s; FIREFOX=/path/to/firefox to override
npm run release -- 0.1.6    # release a new version to addons.mozilla.org (see [[Releasing]])
npm run amo-status          # review status of every version on addons.mozilla.org
npm run listing             # show how the store listing differs from amo-metadata.json; add `-- --push` to update it
npm run sign                # sign an unlisted build on addons.mozilla.org
npm run install-signed      # install the newest signed build in Firefox
npm run build-psl -- public_suffix_list.dat   # refresh src/psl-data.js from a new Public Suffix List
npm run build-icon          # redraw amo-icon.png, the store listing's icon, from icons/icon.svg
npm run wiki                # show what the wiki would gain from this README; add `-- --push` to update it
```

The [wiki](https://github.com/dirtyfilthy/nepenthe/wiki) is a copy of this README, one section per page, built by `tools/wiki.mjs`. Edit the README, not the wiki: the next `npm run wiki -- --push` overwrites the wiki's pages.

## Layout

- `src/sweep.js`: decides what is stale and deletes it.
- `src/domain.js`: groups hosts into sites.
- `src/background.js`: scheduling and messages.
- `options/`: the settings page.

Releases are covered in [[Releasing]].
