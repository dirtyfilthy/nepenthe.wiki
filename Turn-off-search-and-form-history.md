Nepenthe can't expire what you type into search boxes and web forms, so turn it off in Firefox instead. Keep browsing history on, because Nepenthe uses it to tell which sites you still visit.

1. Open Firefox Settings (`about:preferences`) and go to **Privacy & Security**.
2. Under **History**, choose **Customize history**.
3. Click **Choose what you want Firefox to remember**.
4. Untick **Remember search and form history**. Leave **Remember browsing and download history** ticked.

Older Firefox versions show a "Firefox will" menu instead: set it to **Use custom settings for history**, then untick **Remember search and form history**.

On any version, you can instead set `browser.formfill.enable` to `false` in `about:config`.

Turning it off stops Firefox saving new entries. It doesn't erase what's already saved. To erase that, click **Clear all saved search and form history** on Nepenthe's settings page. It removes every entry at once, because Firefox can't remove them by age. Saved passwords, addresses and cards aren't touched.
