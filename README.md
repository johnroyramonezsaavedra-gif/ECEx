# Thyristor Lab Simulator

An interactive, single-file electronics lab simulator covering five thyristor experiments:

1. Triac as a static switch
2. Diac peak limiter
3. Diac-triac / quadrac phase control
4. UJT characteristics
5. PUT operation

Each experiment shows its circuit figure and opens a simulation window with an oscilloscope, clickable procedure steps, and a results table.

## Live demo

After enabling GitHub Pages (see below), the site is at:
`https://<your-username>.github.io/<repo-name>/`

## Offline use

The simulator is fully self-contained and works offline:

- **Any time:** download `index.html` and open it in a browser. No internet needed.
- **From the live site:** the first visit caches the app (service worker). After that it loads with no connection. On a phone or desktop Chrome/Edge you can also use *Install app* / *Add to Home Screen* to launch it like a normal app.
- **Updating:** when you change any file, bump `CACHE_VERSION` in `sw.js` so returning users get the new version.

## Run locally

Open `index.html` in any modern browser. No build step or dependencies. (Install and offline caching need the site served over HTTPS, such as GitHub Pages, or `http://localhost`.)

## Publish on GitHub Pages

1. Create a new repository on GitHub.
2. Upload all files from this folder (including `.nojekyll`) to the repository root.
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
5. Wait a minute or two, then open the URL shown on the Pages settings page.
