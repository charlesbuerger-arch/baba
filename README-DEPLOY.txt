FOREST TALES: BABA LION AND HIS LITTLE LION (v4 — Zero-Artifact Pre-Decoded Master Edition)
Single-Container Netlify & Google Sites Package
===========================================================================================

CONTENTS (32 ENTRIES)
- index.html                                 (Zero-Artifact Audio-Synced Dual-Edition Flipbook)
- Story.mp3                                  (10:22 Master Bedtime Narration Audio)
- _headers                                   (Allows Google Sites Full-Page Embed + Safari Audio Range Streaming)
- assets/plate-01.jpg ... plate-06.jpg       (6 Resolution-Upgraded 1440x960 Framing Plates: Spreads 01, 02, 08, 09, 20, 24)
- assets/spread-03.jpg ... spread-07.jpg     (5 Act I Vertical 1200x1600 Standalone Painted Plates: Spreads 03–07)
- assets/spread-10.jpg ... spread-19.jpg     (10 Act II/III Vertical 1200x1600 Standalone Painted Den Plates: Spreads 10–19)
- assets/spread-21.jpg ... spread-23.jpg     (3 Act III Vertical 1200x1600 Standalone Miyazaki Ma Plates: Spreads 21–23)
- assets/uncle-oakhart-turnaround.jpg        (6-Panel Character Reference Sheet)
- docs/Baba-Lion-Design-Specification.pdf    (29-Page Master Production Specification)
- docs/Baba-Lion-Evening-Edition.pdf         (5-Page Painted Evening Edition PDF)
- docs/original-prototype.html               (Original Prototype Archive)

WHAT'S NEW IN V4 (SCREEN-RECORDING ARTIFACT FIXES)
1. Zero-SVG Artifact Lock: Completely suppresses the legacy vector SVG fallback layer whenever a
   painted JPEG plate is assigned, preventing geometric vector shapes from ever showing between turns.
2. Live DOM Plane-Swapping & Memory Pre-Decoder: Eliminates the double innerHTML rebuild at the start
   and end (655ms) of each 3D page curl by promoting the already-decoded incoming DOM plane directly
   and pre-decoding all 24 spread bitmaps into memory on load.
3. 5G Range-Seek Guard & Click-Free Foley: Prevents cellular HTTP 206 audio range seeks from snapping
   pages backward during rapid flipping, and adds smooth 12ms voice-stealing fadeouts to "Shhh" foley.
4. Responsive Short/Wide Preview Iframe Framing: Automatically switches 3:4 portrait plates to
   uncropped bleed-mat framing and compact readable vellum typography inside short preview iframes
   (such as Netlify's mobile preview pane and horizontal Google Sites embeds).

HOW TO DEPLOY ON NETLIFY (10 SECONDS)
1. Go to https://app.netlify.com/drop (or your Netlify dashboard -> Sites -> Drop new files).
2. Drag Forest-Tales-Baba-Lion-Container-v4.zip straight onto the drop zone.
3. Tap "Open the preview in a new tab" (or your live .netlify.app URL) for full-screen portrait reading.
