# Daily Routine Unity WebGL

Public browser build of the private Unity calendar project. This repository contains compiled website files only.

Source: Unity project codex/merge-api-integration commit 5abc121 (includes teammate yuxuan updates). Unity 6000.3.13f1.

- Month navigation, year selection, annual puzzle review, search, event editing and undo run in the browser.
- Use the top Sync API button to request live team events. Suggestions require Join before becoming local events.
- Saved events use browser IndexedDB and are separate for each browser. They do not modify the Unity Editor save or other members' calendars.
- The WebGL-only clear button clears this browser after confirmation; it cannot clear the shared backend.
- API requests use a read-only proxy. The team backend must remain online for live suggestions.
- The original Unity source repository remains private.

## Update

Build the desired Unity calendar revision for WebGL, using Gzip with decompression fallback. Replace the Build files and update the hashed paths in index.html. Keep autoSyncPersistentDataPath enabled. Commit and push to main; GitHub Pages publishes from main / (root).

The read-only API bridge is hosted separately through Sites and accepts only GET /events. There are no write or delete routes.

## Fixed 16:9 presentation

The website renders Unity at 1920x1080. ResizeObserver scales the complete canvas uniformly and centers it with blank margins. Browser resizing, portrait phones and fullscreen do not rearrange the Unity UI. The Unity scene contains Calendar Design Surface with CalendarFixedAspectLayout and a RectMask2D; child layout values remain unchanged. The new NTUT iLife layout and clickable annual review are included.

For updates, retain matchWebGLToCanvasSize=false, the canvas width/height attributes and the stage fullscreen handler. Replace only rebuilt hashed resources and their paths. The live team API may be offline; local calendar operations remain available.
