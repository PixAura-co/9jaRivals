# 9ja Rivals — mobile and gameplay revision

## Included
- Externalized 3D assets in `rbglb/` so the HTML is smaller and models load as separate requests.
- Replaced the camera-projected map overlay with a player-centred overhead Lagos map so map labels and locations remain visible regardless of camera direction.
- Reduced hunger and thirst drain to 0.035 and 0.05 points per 30-second active-game tick.
- Added geometry-based hairstyle choices (natural, low cut, afro, locs and braids) in the Wardrobe.
- Added a daily `Lagos Life` phone app with beach, city-errand and driving-distance objectives and cash rewards.
- Adjusted collision height filtering so furniture and tree colliders are not skipped merely because their bounding boxes begin above ground level.
- Retained the earlier beach destination and menu return safeguard.

## Run locally
Serve this folder from a local HTTP server; do not open `index.html` as a `file://` URL because the game loads separate model files.

Example with Python:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## GitHub Pages
Upload `index.html`, this README, and the complete `rbglb/` folder while preserving the folder structure. Enable GitHub Pages for the branch and folder containing `index.html`.

## Verification notes
The main module passes a JavaScript syntax check. A full mobile-browser playthrough has not been performed. The map is now a functional overhead 2D map overlay, not a fully rendered 3D satellite-style map. NPC schedule logic already existed in the source and was retained. Non-Ferrari cars are still procedural/stylised models; this package does not include licensed or photorealistic replacement vehicle assets. A complete 3D vehicle asset replacement and full art-direction pass still require suitable model assets and visual testing.

## Boot and first-run welcome
- Added a controller-to-`P` animation as a separate boot accent. The existing Pixaura Studio logo image layers are preserved unchanged.
- Added a first-launch Beta 0.9 welcome page introducing the first playable build and its current scope. It appears once per browser/device and can be dismissed with “Enter the Beta” or “Skip”.
- The welcome page is shown after the boot splash and before the existing first-run setup flow.
