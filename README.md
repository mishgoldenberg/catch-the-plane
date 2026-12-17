# Catch the plane

A tiny pixel world that runs as a Telegram Mini App: one HTML page, opened by a bot right inside the chat.

Tap the paper plane before it flies off. 20-second rounds, best score saved per player.

## Ship your own
1. Make a bot with @BotFather (`/newbot`).
2. Host one HTML page on HTTPS (this repo uses GitHub Pages).
3. In @BotFather: Bot Settings → Menu Button → paste the page URL.

The page loads `telegram-web-app.js` for fullscreen, haptics and cloud-saved best scores, and still plays in a normal browser.
