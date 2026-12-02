---
name: ios-store-listing
description: Make an iOS app's whole App Store listing from its Xcode project. Run the app in the iOS Simulator, take and pick the six best screenshots, design them with AppStorePack, write the captions and App Store copy, make the product page header and search results images, translate the listing into every App Store language (the screenshot captions into most), and push it to App Store Connect once the user approves the plan. Use this when the app's source code is open in the session on a Mac with Xcode and the user wants App Store screenshots, a new or updated App Store listing, localized App Store listings, or their listing in App Store Connect updated for a release, even if they don't mention AppStorePack or the simulator. When the user brings their own screenshots, or you can't run commands on a Mac, use app-store-listing instead.
---

# Make an iOS app's App Store listing, from the simulator to App Store Connect

Take an iOS app from its source code to a finished, translated App Store
listing in App Store Connect. You run the app in the iOS Simulator to see and
photograph it, and AppStorePack's tools design the screenshots, check the
listing against Apple's limits and push it.

This needs a Mac with Xcode and a session where you can run commands, such as
Claude Code in the app's project folder. Without those, use the
app-store-listing skill instead, with screenshots the user provides.

The user's own instructions come first. Otherwise, work through the steps on
your own and make the calls yourself: the user wants the whole listing done,
not a string of questions. Stop only where a step says to: where only the user
can help (a login, their data, their plan), where you would change their own
work (their app's project, or an AppStorePack project they've already worked
on), or where a mistake would land in their live App Store Connect listing.

## Settings

Use what the user asked for. Where they didn't say:

- **Languages:** every App Store language besides the project's base language,
  whether or not the app itself is translated. An English-only app still gets
  a translated listing; the app inside the screenshots simply stays in English.
  The App Store codes AppStorePack takes are: ar-SA, ca, cs, da, de-DE, el,
  en-AU, en-CA, en-GB, en-US, es-ES, es-MX, fi, fr-CA, fr-FR, he, hi, hr, hu,
  id, it, ja, ko, ms, nl-NL, no, pl, pt-BR, pt-PT, ro, ru, sk, sv, th, tr, uk,
  vi, zh-Hans, zh-Hant.
- **Devices:** iPhone, plus iPad and iPhone Duo if the app supports them.

## Before you start

- AppStorePack's tools come with this plugin. If they aren't connected yet,
  ask the user to run `/mcp`, choose appstorepack and sign in.
- Call `get_account`. If the plan doesn't include pushing this app to App
  Store Connect, tell the user once, plainly, share the link it returns, and
  ask whether to go on without the push. Don't quote prices or encourage
  upgrading.
- Ask the user not to keep this project open in AppStorePack's web editor
  while you work: an open tab doesn't see your changes and can save over them.
  If it is open, they reload it afterwards.
- Pushing needs the user's App Store Connect API key on their AppStorePack
  Account page (https://www.appstorepack.com/account), and a version of the app
  in App Store Connect that can still be edited, such as one in "Prepare for
  Submission". You don't need either until step 9: `asc_status` and the plan
  say what's missing, and you tell the user.

## 1. Learn the app

Read the code, the README and any store text the project has: what the app
does, who it's for, its main features and the words it uses for them. Find the
Xcode scheme, the bundle id, the devices it supports
(`TARGETED_DEVICE_FAMILY`, and iPhone Duo support), its development language
(developmentRegion in the Xcode project), and which languages the app itself is
translated into. Everything you write later (captions, copy, keywords) comes
from this, so it's worth getting right.

## 2. Run it in the simulator

Boot a 6.9-inch iPhone simulator: the newest Pro Max (from the iPhone 16 Pro
Max on, they're 6.9-inch). `xcrun simctl list devices` lists them, and
`xcrun simctl boot <device>` starts one. AppStorePack's iPhone screenshots are
the 6.9-inch size, so screenshots from that device fit them best. If you have a
tool that shows the simulator to the user, open it first so they can watch.

Build the app for that simulator, install it and launch it:

- `xcodebuild -scheme <scheme> -destination "platform=iOS Simulator,id=<device>" -derivedDataPath <scratch folder> build`,
  with `-workspace <name>.xcworkspace` if the folder has a workspace (apps
  that use CocoaPods need it), or `-project <name>.xcodeproj` if it has more
  than one project
- `xcrun simctl install <device> <the .app it built>`
- `xcrun simctl launch <device> <bundle id>`

Give each simulator you take screenshots on the status bar Apple's own
screenshots use, so nothing distracts from the app, and one appearance for the
whole set:

- `xcrun simctl status_bar <device> override --time 9:41 --batteryState charged --batteryLevel 100 --wifiBars 3 --cellularBars 4`
- `xcrun simctl ui <device> appearance light` (or dark, if that suits the
  app). Note the appearance it had first, so you can put it back at the end:
  `xcrun simctl ui <device> appearance` prints it.

Use realistic content: a screenshot of an empty list sells nothing. If the app
needs a login or data only the user can give, ask them.

To reach each screen, tap through the app if you have a simulator tool that
can tap. Otherwise use what the app already offers, such as deep links
(`xcrun simctl openurl <device> <url>`) or launch arguments it reads.

Ask the user before you change the app's project to reach a screen or to show
realistic content, and say what you would change: demo data, say, or a
temporary UI test. Use a UI test target the project already has, since adding
one changes the Xcode project. Run it on the same simulator with parallel
testing off, so it doesn't start a fresh copy without the status bar settings:
`xcodebuild test -scheme <scheme> -destination "platform=iOS Simulator,id=<device>" -parallel-testing-enabled NO -only-testing:<UI test>`.
Keep these changes out of commits, and take them out at the end without
touching the user's own changes.

## 3. Pick the six best screenshots

Capture 8 to 12 candidate screens, then choose the six that sell the app best,
in order: its main value first, then one key feature per screenshot. People
decide from the first two or three, so lead with what makes the app worth
installing.

Leave out sign-in, onboarding, permission prompts, empty states, settings,
alerts and an open keyboard: they show the app's plumbing, not its value.

Save each one at full size into a scratch folder outside the repository:
`xcrun simctl io <device> screenshot <file>.png`. A simulator tool's own
screenshot is for looking; the saved file is what you upload.

Show the user the six, with one line each on why, then carry on.

- **iPad:** if the app supports it, take the same six on a 13-inch iPad
  simulator, with the same status bar and appearance.
- **iPhone Duo:** if the app supports it, take them on the iPhone Duo simulator
  too, with the same status bar and appearance, on each display: folded for
  the outer one and open for the inner one.
  `xcrun simctl io <device> enumerate` lists the displays, and
  `xcrun simctl io <device> screenshot --display=<display> <file>.png` saves
  one. If you can't fold or open it from here, ask the user to do it in
  Simulator, or leave Duo out and say so.

## 4. Design it in AppStorePack

1. Call `list_projects`. If the app has no project yet, call `create_project`
   with the app's name, a one- or two-sentence pitch, its category, its
   development language as locale, by its App Store code (en is en-US, de is
   de-DE), and supports_ipad and supports_duo where they apply
   (`update_project` changes them later). The locale is the listing's base
   language, which can't change once languages are added: if the app is
   already on the App Store with another main language, ask the user which to
   use.
2. If the app has a project, use it rather than making a second one. When it
   has work in it (a design, screenshots, captions or App Store copy:
   `get_project` shows them), tell the user what's there and ask whether to
   start over or keep parts of it, such as the template or the copy, before you
   change anything. Its locale in `get_project` is its base language.
3. Look through the templates (`browse_templates`, `preview_template`) and
   choose the one that suits the app's look: its colours and its mood. Apply
   it with `apply_template`. Applying a template resets the captions, and on a
   project with other languages their caption translations and screenshots
   don't carry over.
4. Make it six panels (`add_panel`, `remove_panel`), then call `get_design` to
   see them.
5. Upload the six screenshots in order, for each device: call
   `get_screenshot_upload_url` with the device and panel, and run the `curl`
   command it returns. Each link is for one file and works for 15 minutes.
6. Write a caption for each panel with `set_captions`: a few words on what the
   user gets from that screen, not a feature list. Headlines are at most 32
   characters and subtitles at most 48.
7. Check the whole set with `preview_design`, for each device, and fix anything
   that reads badly.

## 5. Icon

Upload the app's 1024 × 1024 App Store icon from its asset catalog with
`get_icon_upload_url`, and check it with `preview_icon`. It's the app's
finished icon, so leave its style as it is. The header and search images can
show it. The push doesn't send an icon: the App Store takes it from the app's
build. If there's no 1024-pixel icon image to upload (the app uses an Icon
Composer icon, say), ask the user for one.

## 6. App Store copy

Call `get_store_copy_rules`, then write the name, subtitle, keywords,
promotional text and description from what the app really does, and save them
with `set_store_copy`. If a field breaks a rule, the update is refused with the
reasons: fix those fields and save again. Claim nothing the app can't back up:
App Review turns down listings that don't match the app, and people delete
apps that don't do what the listing said.

## 7. Header and search images

Set up the product page header and search results images with a short headline
(`set_creative_assets`) and check them with `preview_creative_assets`. Leave
`enabled` on: that one switch decides whether they go in the export and in the
push.

## 8. Languages

1. Call `list_locales`. If it returns a planNote, the plan doesn't include
   every language: pass the note on once, plainly, with the link it gives, and
   ask the user which language to use instead of adding them in order.
2. Add each language with `add_locale`. If one returns added: false because of
   the plan, pass on what it says and stop adding.
3. Read what to translate with `get_locale_strings`, about eight languages a
   call: the answer for every language at once is too long to read in one go.
   Translate every string yourself (the screenshot captions, the header images'
   headline and the App Store copy) and save each language with
   `set_locale_strings`, sending back each string's base_hash.
   - Write the way a native speaker would, within each string's maxChars. For
     screenshot text, its `room` says about how many characters fit the box,
     and the longest word that fits its width.
   - Keep the app's name and feature names as the app shows them, and keep
     *asterisks* around the words that take the accent colour.
   - Choose keywords for how people search in that language, rather than
     translating the English ones word for word. That's what makes a
     translated listing worth having.
   - For the other English variants (U.K., Australia, Canada and so on), adapt
     the spelling and keywords to that market: each has its own store.
4. `set_locale_strings` says how each caption fits its box. Look at a language
   with `preview_design` and its locale when a caption doesn't fit or fits only
   well below its designed size, and look at one or two languages with long
   words, such as German or Finnish. Don't preview every language: each
   preview is a picture, and dozens of them fill the conversation.
5. A language that `list_locales` shows with screenshots: false takes its App
   Store copy only, for now: its store shows the base language's screenshots.
   That's expected, not a failure.
6. If the app itself is translated into one of these languages, and it has
   screenshots, retake its six in that language, so the app in the frame
   matches the caption around it:
   `xcrun simctl launch --terminate-running-process <device> <bundle id> -AppleLanguages "(de)" -AppleLocale de_DE`.
   Upload them with `get_screenshot_upload_url` and that language's locale.

## 9. Push to App Store Connect

1. Check the connection with `asc_status`. If the project isn't linked yet,
   call `asc_list_apps` and link the app whose bundle id you found in step 1
   with `asc_link_project`. If no app or more than one matches, ask the user
   which it is.
2. Plan the push with `asc_plan_push`, about eight languages a call
   (`locales`): a plan of every language at once is too long to read in one
   go. Sort out any blockers it gives, or tell the user what's needed. If the
   plan would add the base language to the App Store as a new language, the
   base language may not be the app's main language there: stop and ask.
3. Show the user:
   - the app and version the push goes to;
   - the base language in full: the text now and after, and the screenshots
     and the header and search images before and after. For the pictures,
     plan just that language again, with images: true;
   - one line for every other language: what changes, whether the push adds
     it to the App Store as a new language (it then stays there until the user
     removes it in App Store Connect), and anything not translated, out of date
     or needing a look;
   - for every language: text App Store Connect has now that the push
     replaces, and any image marked as not uploaded by AppStorePack, which the
     push replaces or removes;
   - the App Store languages the project doesn't have, which the push leaves
     as they are;
   - if the app is already on the App Store, so this version is an update:
     App Store Connect asks for "What's New in This Version" in each of the
     version's languages before it can be submitted, and the push doesn't send
     it. Offer to write it for each language the push adds;
   - how long it takes: a call usually pushes one language, so every App Store
     language can take an hour or more.
4. Then stop and wait for an explicit yes. The push changes the user's listing
   in App Store Connect and can replace or remove screenshots, so it needs
   their decision, even if they asked you earlier to do everything without
   asking.
5. After the yes, call `asc_push` with confirm: true and the languages they
   approved, each with its digest. A call pushes the languages it has time for
   and lists the rest as not sent: call it again with those until all are
   done. A language that changed since its plan isn't sent: plan it again.
   Pauses are part of it. After ten pushes in ten minutes, the push asks you
   to try again in a few minutes, and when App Store Connect's hourly request
   limit runs low, it asks you to wait a while. Tell the user, wait as it
   says, then go on with the languages that are left.
6. If `asc_push` returns `pushed: false`, pass on what it says. Don't tell the
   user that nothing changed unless it says so: a language that failed
   part-way may have changed some of the listing, so plan again to see where
   it stands.

AppStorePack never submits the app for review: tell the user they submit it in
App Store Connect when they're ready.

## 10. Finish

Take out any demo data or test code you added, and put each simulator you used
back: clear its status bar (`xcrun simctl status_bar <device> clear`) and set
its appearance back. Then sum up: the AppStorePack project, the six screens and
why each, every language and what it got (copy only, where it did), what was
pushed, and anything that failed or was left as it was.

## Notes

- Whenever a tool returns a planNote, pass it on once, plainly, with the link
  it gives. Don't quote prices or encourage upgrading.
- When a tool returns an error, say what went wrong in plain words and what
  you'll try next.
