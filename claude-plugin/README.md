# AppStorePack

AppStorePack makes the App Store listing for your iOS app: screenshots designed
from 48 templates, the 1024 × 1024 app icon, and the App Store copy (name,
subtitle, keywords, promotional text and description), checked against Apple's
image sizes and character limits. When the listing is ready, export the files
or push them to your app in App Store Connect.

Claude can also add other App Store languages to a project and translate them:
the App Store copy in every language, and the screenshot captions in most
([which ones](https://www.appstorepack.com/support#languages)). Each
translation is checked against the same limits before it's saved. A push to
App Store Connect covers every language in the project. For now, an export
from Claude has the project's main language only; the AppStorePack web app
exports every language.

This plugin connects Claude to AppStorePack's MCP server and adds four skills
that walk Claude through the work. In Claude Code on a Mac with Xcode, Claude
can also start from your app itself: run it in the iOS Simulator, take the
screenshots, and make, translate and push the whole listing.

## What's in the plugin

| Part | What it does |
|---|---|
| `skills/app-store-listing` | The whole workflow: project, screenshot template, screenshots and logo, captions, icon, App Store copy, other languages, then export or App Store Connect. |
| `skills/app-store-copy` | Writes or improves the App Store copy within Apple's limits, in the project's main language or an added one. |
| `skills/app-store-connect-push` | Pushes the text, the screenshots, and any product page header and search results images to App Store Connect, after showing exactly what will change and getting your OK. |
| `skills/ios-store-listing` | From your iOS app's Xcode project on a Mac: runs the app in the iOS Simulator, picks the six best screenshots, makes the whole listing, translates the App Store copy into every App Store language and the screenshot captions into most, and pushes it to App Store Connect after you approve the plan. For Claude Code, with Xcode. |
| `.mcp.json` | Connects to AppStorePack's remote MCP server at `https://www.appstorepack.com/api/mcp`. |

The plugin contains no scripts, hooks or local servers.

## Connect your account

The first time Claude uses AppStorePack, sign in to your AppStorePack account in
the browser and click **Allow**. In Claude Code, run `/mcp` and choose
`appstorepack` to sign in. You can disconnect anytime under **Connected apps**
on your [Account page](https://www.appstorepack.com/account).

## What it sends, and where

- **To AppStorePack** (`www.appstorepack.com`): the requests Claude makes for
  you, such as creating a project, applying a template, saving captions, App
  Store copy or translations, and rendering previews. AppStorePack doesn't
  receive the rest of your conversation.
- **Your screenshots and logo** go straight to AppStorePack over HTTPS, through
  an upload panel in the chat. In Claude Code, Claude uploads the files you
  point it to, or the screenshots it takes, with `curl`, to an upload link that
  works for one file for 15 minutes.
- **On your Mac, with the iOS listing skill:** Claude builds your app with
  `xcodebuild` and runs it in the iOS Simulator with `xcrun simctl`. It sets
  the simulator's status bar and appearance for the screenshots and puts them
  back afterwards, and saves the screenshots in a folder outside your project.
  To reach a screen, it may ask to add demo data or a temporary UI test to
  your project (run with `xcodebuild test`), and takes them out afterwards.
  AppStorePack receives the screenshots and icon Claude uploads and the text
  it saves, not your code.
- **To Apple, only when you ask:** if you add an App Store Connect API key on
  your Account page, AppStorePack uses it to list your apps, plan a push and
  push your listing. You see exactly what will change before anything is
  pushed, and a push never submits your app for review.

Designing and previews are free, and so is one added language, which you can
use in any of your projects. Exporting the bundle, pushing to App Store Connect
and adding more languages need an AppStorePack subscription; see
[Pricing](https://www.appstorepack.com/pricing).

## Privacy, terms and help

- [Privacy Policy](https://www.appstorepack.com/privacy)
- [Terms of Service](https://www.appstorepack.com/terms)
- [Security](https://www.appstorepack.com/security): how your App Store Connect
  key, tokens and connected apps are protected
- [Help and support](https://www.appstorepack.com/support), or email
  support@appstorepack.com

## License

MIT, see [LICENSE](LICENSE). The license doesn't cover the AppStorePack name or
logo.

AppStorePack is operated by Hecano LLC. Not affiliated with Apple Inc. "App
Store" is a trademark of Apple Inc.
