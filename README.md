<img src="icons/logo.png" width="140" alt="The رتّب logo">

# رتّب (Rattib)

A simple drag and drop design app. Make posters, invitations, cards and social posts from templates, text, shapes and your own photos, then download them as a PDF, PNG or JPG.

The whole app is one file, `index.html`, with the logo in `icons`. There is nothing to install or build: open it in a browser.

- Designs and photos are saved in the visitor's own browser (IndexedDB). Nothing is sent to a server.
- The internal storage names still say `design-maker`. Changing them would hide designs that people have already saved.
- "Describe it", which asks Claude for a design, only appears when the app runs as a claude.ai artifact.

Live at https://design-maker-one.vercel.app/. Every push to `main` is published there by Vercel.
