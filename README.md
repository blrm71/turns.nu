# turns.nu

The website for Turns, the app that lets your Apple Music playlists take turns.

Plain HTML and one stylesheet, with no build step. GitHub Pages serves this folder
as it is, so whatever is on `main` is live at https://turns.nu.

| File | What it is |
|---|---|
| `index.html` | Home |
| `join.html` | Where a party's QR code and invite link go, at `/join`. The party's details are after the `#`, so they never reach the site. |
| `support.html`, `privacy.html` | Linked from the App Store |
| `press.html`, `press-kit/` | The press page at `/press`, and the pictures and zip it hands out. The folder can't be called `press`, or the two would share an address. |
| `404.html` | Any address that doesn't exist |
| `site.css`, `fonts/`, `images/` | Shared by every page. The font is Figtree, served from here so no page loads anything from another company. |
| `.well-known/apple-app-site-association` | Lets iPhone, iPad, Mac, and Apple Vision Pro open `/join` links in Turns |
| `.nojekyll` | Without it, GitHub Pages leaves out `.well-known` |
| `CNAME` | The domain. GitHub writes this one. |

## Keep these true

- The site stays at `turns.nu`, not `www`. The apps are set to that host, and Apple
  doesn't follow a redirect to reach the file in `.well-known`.
- No cookies, analytics, or anything loaded from another site. The privacy policy says so.
- The Pro price in `index.html` and `press.html`, and the list of what's free and what's
  Pro, match the App Store and the app.
- The songs and playlists in the opening and in "Try a mix" are made up, so they need no
  one's permission. The device pictures come from the App Store screenshots, except
  the screen in `iphone-now.webp`, which is a real screenshot from an iPhone.
- `join.html` reads the same link format as `PartyInviteLink` in the apps. Change them together.

## When Turns for Android is out

1. Add `.well-known/assetlinks.json` for `com.nuvo.turns`, with the SHA-256 fingerprint of
   the app signing key from Play Console (Test and release › App integrity).
2. Set `googlePlayUrl` in `join.html`. Android guests then get that button in place of the
   note that Turns isn't on Android yet.
3. Cover Android in the privacy policy and on the support page.
