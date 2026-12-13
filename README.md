# Lead Agent

Finds local businesses that have no website (Google Places), writes a WhatsApp message for each, and tracks who replies.

## Use it on GitHub Pages
1. Google Cloud → enable **Places API (New)** → turn on billing → create an API key.
2. Restrict the key: *Application restrictions → Websites* → add `https://leadagentindia.com/*` (and `https://vanapalliveerasankar427.github.io/*` if you still use that link). *API restrictions → Places API (New)*.
3. Open the app → Settings → Google → paste the key.
4. Phone alerts: install the free **ntfy** app, subscribe to a secret topic, and type the same topic in Settings → Alerts → Send test alert.

Only real businesses from Google are shown, with their real phone numbers. Messages are sent by you through WhatsApp (one tap opens WhatsApp with the message ready).

Data is saved in your browser. Automatic WhatsApp sending, AI calls, email password reset and shared multi-user accounts need the server version.
