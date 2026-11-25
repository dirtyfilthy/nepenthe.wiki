The easy way is the store: open <https://addons.mozilla.org/firefox/addon/nepenthe/> in Firefox and click **Add to Firefox**. Updates then arrive on their own.

To run it from this source instead: release builds of Firefox only install signed extensions, so pick one of these:

1. **Sign it yourself (permanent, any Firefox).** Create API keys at <https://addons.mozilla.org/developers/addon/api/key/> (sign in with a Mozilla account). In a terminal in a clone of the repository, run:
   ```bash
   export WEB_EXT_API_KEY='user:12345:67'   # "JWT issuer"
   export WEB_EXT_API_SECRET='...'          # "JWT secret"
   npm run sign
   ```
   On macOS you can keep the keys in your login keychain and skip the `export`s. Save them once, and the npm scripts read them from there whenever the variables aren't set (`-w` with no value prompts for it, so it stays out of your shell history):
   ```bash
   security add-generic-password -s nepenthe-amo -a WEB_EXT_API_KEY -w
   security add-generic-password -s nepenthe-amo -a WEB_EXT_API_SECRET -w
   ```
   This uploads the extension to Mozilla as **unlisted**: it's signed for you but not published on the store. It usually comes back within a few minutes as `web-ext-artifacts/*.xpi`. Run `npm run install-signed` to open the newest one in Firefox, then click **Add** (or open the file yourself with File → Open File). Add a version, e.g. `npm run install-signed -- 0.1.3`, for an older build. To ship an update, bump `version` in `manifest.json` and run `npm run sign` again.
2. **Firefox Developer Edition, Nightly or ESR.** Set `xpinstall.signatures.required` to `false` in `about:config`, run `npm run package`, then go to `about:addons` → gear menu → Install Add-on From File and pick `nepenthe.zip`.
3. **Try it out.** Go to `about:debugging#/runtime/this-firefox` → Load Temporary Add-on and pick `manifest.json`. A temporary add-on is removed when Firefox restarts, so this isn't good for real use.

After installing, the settings page opens. Nepenthe stays **off** until you tick "Automatically delete" and save. Before turning on, it shows what the first run would delete and asks you to confirm. You can reopen settings from the toolbar button.
