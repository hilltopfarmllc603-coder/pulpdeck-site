# pulpdeck.com

Static landing page for Pulpdeck, served by GitHub Pages at https://pulpdeck.com.
Source of truth is `site/` in the private app repo; copy changes here to publish.

`f/index.html` is the friend link page (`pulpdeck.com/f/#CODE`): it opens the app at `pulpdeck://friend/CODE` (an Android intent link on Android) and shows the code to type in by hand. The code stays in the URL fragment, so it never reaches the server.
