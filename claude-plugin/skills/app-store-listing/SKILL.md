---
name: app-store-listing
description: Make a complete App Store listing for an iOS app with AppStorePack, from picking a screenshot template to exporting the finished bundle. Use when the user wants App Store screenshots, a whole App Store listing, or help getting an app ready for the App Store, and when they first set up AppStorePack.
---

# Make an App Store listing

Use this workflow when the user wants their App Store listing made or improved
with AppStorePack. The user's own instructions come first: skip, reorder or
stop steps when they ask, and don't redo work they say is finished.

## 1. Find or create the project

1. Call `list_projects`. If a project matches the app the user means, use it
   and say which one. If more than one could match, ask which.
2. Otherwise create one with `create_project`. It needs the app's name; also
   pass a one- or two-sentence `pitch` on what the app does and who it's for,
   and the `category` when it's clear. Ask the user for anything you don't
   know. Don't invent features they haven't described.
3. Call `get_account` before the user puts in much work. If their plan doesn't
   include export, tell them once, plainly, and share the `plansUrl` it
   returns. Don't quote prices or encourage upgrading. Everything before the
   export step works on every plan.

## 2. Pick a screenshot template

1. Call `browse_templates` and suggest two or three templates that suit the
   app's category and look, with one line on why each fits.
2. When the user wants a closer look at one, show it with `preview_template`.
3. Apply the template the user picks with `apply_template`. Applying a
   template resets the captions to its placeholders. On a project with other
   languages, their caption translations and screenshots don't carry over to a
   new template: ask the user first.

## 3. Add the screenshots and logo

Files go straight to AppStorePack, so never ask the user to paste images into
the chat.

- **If you can run shell commands and the files are on this computer** (as in
  Claude Code): ask the user where the files are and which screenshot goes on
  which panel. Don't guess. Call `get_design` to see the panels. For each
  panel, call `get_screenshot_upload_url` with the device and panel number and
  upload the file with the `curl` command it returns. Upload the logo the same
  way with `get_icon_upload_url`. Each link is for one file and works for 15
  minutes.
- **Otherwise**, call `request_screenshots`. It shows an upload panel where the
  user drops an app screenshot onto each panel and their logo onto the icon
  tile. Wait until the user says they're done.

Then call `get_design` to see which panels have screenshots, and mention any
panel that is still empty.

## 4. Write the captions

1. Read the caption slots from `get_design`.
2. Write one short, benefit-led headline per panel that matches what that
   panel's screenshot shows: at most 32 characters, and subtitles at most 48.
   If you can't tell what a screenshot shows, ask.
3. Save them with `set_captions`. If a line is rejected, fix it and try again.
4. Show the set with `preview_design` and offer changes: `adjust_panel` for
   layout, `add_panel` or `remove_panel` for the number of panels. Ask before
   removing a panel that has the user's screenshot.

## 5. Make the icon

If the user uploaded a logo, call `preview_icon` and offer `set_icon_style`
changes, such as a background that contrasts with the logo. If there's no logo
yet, upload one as in step 3: with `get_icon_upload_url` if you can run shell
commands, otherwise with `request_icon`.

## 6. Write the App Store copy

Call `get_store_copy_rules`, then write the name, subtitle, keywords,
promotional text and description from what the user and the project say about
the app. Save them with `set_store_copy`. If a field breaks a rule, the whole
update is rejected with the reasons: fix those fields and save again. Show the
user what was saved.

## 7. Other languages

Only when the user wants their listing in more languages:

1. Call `list_locales` to see the project's languages, and `add_locale` for
   each new one, by its App Store code (such as de-DE). If it returns
   `added: false` because of the plan, pass on what it says and its link.
2. Call `get_locale_strings` for the language and translate every string from
   the base text yourself: within each string's maxChars, keeping *asterisks*
   around the words that take the accent colour, and keeping the app's name as
   it is unless the user says otherwise.
3. Save with `set_locale_strings`, sending back each string's base_hash. If the
   call is refused, fix the strings it names and send it again. Its answer
   says how each caption fits its box, and how short one that doesn't fit has
   to be.
4. Check the screenshots with `preview_design` and the language's locale.
5. For screenshots of that language's own, upload them as in step 3, with its
   locale: `get_screenshot_upload_url` if you can run shell commands,
   otherwise `request_screenshots`.

Changing the base language doesn't change the other languages. When
`set_captions` or `set_store_copy` returns outOfDate, tell the user which
languages are now out of date and ask before updating them, unless they
already asked you to keep the languages in sync. Don't write over text the user
typed for a language unless they agree.

## 8. Finish

- **Export:** call `export_bundle` and share the download link, which works for
  one hour. If it returns `exported: false`, pass on what it says and its link;
  nothing is lost. The bundle has the project's base language; the user
  exports the other languages from the AppStorePack web app.
- **App Store Connect:** to fill in the listing in App Store Connect instead,
  call `asc_status`, then link the app with `asc_list_apps` and
  `asc_link_project` if it isn't linked yet. Call `asc_plan_push` and show the
  user exactly what will change. Call `asc_push` with `confirm: true` only after
  the user explicitly agrees to that plan, and where the plan lists languages,
  with the languages they approved and each one's digest. A push never submits
  the app for review.

## Notes

- If the user has the project open in the AppStorePack editor, ask them to
  reload it after you change something, or their open tab may overwrite the
  change.
- When a tool returns an error, say what went wrong in plain words and what
  you'll try next.
