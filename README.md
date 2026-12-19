# RoJoin

Join a Roblox private server from a pasted link, without opening
roblox.com.

RoJoin is a single static web page. Paste a private server link, press
**Join**, and it converts the link into a `roblox://` deep link right
in your browser and hands it to the Roblox app. That is the whole
trick.

## Why this exists

In Vietnam, `www.roblox.com` is blocked on some connections, so the
normal "click the private server link in your browser" flow just dies.
The Roblox app itself still works, and every Roblox app registers the
`roblox://` protocol. RoJoin skips the blocked website entirely and
talks straight to the app.

It also makes sharing easier: send friends this page plus your private
server link, and they can join from a phone, a PC, or whatever they
have, with nothing to install.

## How to use

1. Open the page.
2. Paste a private server link, or press **Paste** to fill it from your
   clipboard.
3. Press **Join**. Allow the browser prompt if it asks to open Roblox.
4. Optional: press **Save** to keep the server in the list for next
   time. Saved servers live in your own browser only.

On iPhone, Share, then Add to Home Screen makes it feel like an app.

## Which link do I paste?

Paste the normal private server link, exactly as Roblox gave it to
you. Both forms work:

**Share link** (`share?code=`), the original link you get from
Customize on the Roblox website:

```
https://www.roblox.com/share?code=dd625b44...&type=Server
```

(the `...` part is cut off here on purpose, your real link has the full code. Never post your real code in public, covering only the last few characters is not enough)

**Private server link code** (`?privateServerLinkCode=`), the form
you end up with after opening a share link in a browser, and the form
emulator tools usually show:

```
https://www.roblox.com/games/2753915549/Blox-Fruits?privateServerLinkCode=037388428235...
```

So if your link came from Customize on the web, it looks like the
first one. If it came from your browser address bar after the page
loaded, or from an emulator, it looks like the second one. Either way,
paste the whole thing and press Join.

Also accepted: `roblox://` links, job ID links, bare place IDs, and
links pasted with chat text around them.

## How it works

Everything happens client-side in one `index.html`. There is no
backend, no build step, and no dependencies.

1. **Parse.** The pasted text is searched for a Roblox link. The place
   ID and link code (or the share code) are pulled out and validated:
   place IDs must be digits, codes are URL-encoded before use. Links
   to non-Roblox hosts are rejected.
2. **Convert.** The result becomes one of these deep links:
   - `roblox://experiences/start?placeId=<id>&linkCode=<code>` for
     private servers (the modern form)
   - `roblox://navigation/share_links?code=<code>&type=Server` for new
     share links. The share code does not contain the place ID or link
     code, and this page never contacts roblox.com to look it up. The
     Roblox app resolves it internally over its own connection, the
     same way the website would have redirected your browser to the
     `?privateServerLinkCode=` form.
   - `roblox://placeID=<id>&linkCode=<code>` if you pick the legacy
     launch method, kept as a fallback for older clients
3. **Detect the platform.** The page checks the user agent (including
   iPads that pretend to be Macs) and tailors the launch:
   - **Android** gets a Global / VNG picker. Picking one uses a Chrome
     intent URL that names the exact app package
     (`com.roblox.client` or `com.roblox.client.vnggames`), so the
     right app opens even with both installed.
   - **Windows and iOS** use the standard `roblox://` link and get a
     hint about the browser prompt.
   - **macOS** uses the same link as Windows. Untested, nobody here has
     a Mac.
   - **Linux** has no official Roblox client, so Join may do nothing.
     The page says so instead of pretending.
4. **Launch.** The browser navigates to the deep link from your tap,
   which is what iOS Safari requires, and the Roblox app opens in the
   private server. The input box is cleared as soon as you press Join.

## Privacy and security

- The pasted link is never sent anywhere. Conversion is local, and the
  page makes no network requests after it loads.
- The inline script is pinned by a Content Security Policy sha256
  hash, and `connect-src 'none'` blocks it from phoning home even if
  it wanted to.
- Nothing is stored unless you press **Save**. Saved servers go to
  `localStorage` on your device and are never uploaded. Clear them
  with the Delete button or by clearing site data.
- No accounts, no cookies, no analytics, no tracking.

One warning for anyone forking this: never commit a real private
server link to the repo. The page is public, and so is everything in
it.

## Run your own copy

It is one file, so hosting is trivial:

- **GitHub Pages:** put `index.html` in a public repo, then Settings,
  Pages, deploy from the main branch, root folder.
- **Any static host:** Cloudflare Pages, Netlify, or a plain web
  server all work.
- **Locally:** just open `index.html` in a browser. Everything works
  except clipboard Paste may need a secure context.

## Limitations

- The share-link route on desktop is less tested than the old
  `privateServerLinkCode` form. If a share link does nothing on
  Windows, try the legacy launch method or the old link form.
- Consoles (Xbox, PlayStation, Quest) have no paste-a-link route, so
  this cannot help there.
- If Roblox changes its deep link formats, this page breaks until the
  parser is updated. That is the deal with unofficial tools.

## About this project

Yes, this is vibe coded, even the README that you're reading right now. Me, a.k.a. the owner, didn't do much work :(

Made for Vietnamese players who wanted to experience private servers without having to use a VPN, which decreases their network speed.

Not affiliated with Roblox Corporation.
