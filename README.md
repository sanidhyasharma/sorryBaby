# Apology page replica

A static HTML/CSS/JavaScript recreation of the linked apology dashboard. The mood meter, scratch card, promise checklist, certificate preview, timeline, and forgiveness choice run locally in the browser.

## Run locally

From this folder, start a small static web server:

    python3 -m http.server 8000

Then open http://localhost:8000.

Keep the assets folder beside index.html. It contains the logo and the Fredoka and Inter font files used by the page.

## Deploy

Upload this folder as the web root of any static hosting service. No build step or package installation is required. Publish index.html and the full assets directory together.

The music control uses the source page's public A Thousand Years audio URL. To make the page fully independent of that host, replace the src on #pageMusic in index.html with a music file you have permission to use.

## Included behavior

- Scroll-snap navigation with previous/next controls on wider screens
- Adjustable anger meter and expression changes on the bear illustration
- Pointer and touch scratching that reveals the note and confetti
- Local promise checklist and certificate preview; the preview can be printed to PDF
- Moving No choice and a local celebratory state for Yes
- Optional music toggle; no audio starts automatically

The replica contains no forms and does not send replies or promise selections to a server.
