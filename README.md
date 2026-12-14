# Lead Agent

Finds local businesses that have no website (Google Places), writes a WhatsApp message for each, and tracks who replies.

## Use it on GitHub Pages
1. Google Cloud → enable **Places API (New)** → turn on billing → create an API key.
2. Restrict the key: *Application restrictions → Websites* → add `https://leadagentindia.com/*` (and `https://vanapalliveerasankar427.github.io/*` if you still use that link). *API restrictions → Places API (New)*.
3. Open the app → Settings → Google → paste the key.
4. Phone alerts: install the free **ntfy** app, subscribe to a secret topic, and type the same topic in Settings → Alerts → Send test alert.

Only real businesses from Google are shown, with their real phone numbers. Messages are sent by you through WhatsApp (one tap opens WhatsApp with the message ready).

Accounts and data are stored in Supabase (one private row per user, protected by row-level security), with a copy in the browser for speed. If you use the app on two devices, their changes are merged lead by lead.

Searches run inside the app: keep it open until a search finishes. If it closes mid-search, open Find and tap **Resume**. Big searches (more than 40 Google requests) ask before starting, because Google charges per request.

Automatic WhatsApp sending, the automatic reply bot and AI calls need the server version.

## Updates
Installed apps update themselves. When you push a change, the app notices it the next time someone opens it or comes back to it (and every 15 minutes while open), then reloads with the new version, so nobody needs to uninstall and reinstall. If they're in the middle of something (a search, an open sheet, typing), it waits and shows an **Update** button. The home-screen icon and app name are cached by the phone, so a new icon shows only after reinstalling.

## iPhone
iPhones have no Install button. The app shows iPhone users a step-by-step guide: Share → Add to Home Screen → Add. If the page was opened inside another app (Instagram, etc.) it tells them to open it in Safari first.
