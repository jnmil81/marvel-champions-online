## Prototype 0.37

Adds a compact player identity thumbnail with an in-preview flip control and shares the displayed side with the teammate. Adds a synchronized BAM! comic impact overlay triggered by either player. The BAM overlay is visual-only in this revision; no sound is enabled. Existing database schema, camera/WebRTC and game-state structures are unchanged.

## Prototype 0.37

Improves player hero identity selection with live autocomplete suggestions limited to hero/alter-ego identity cards, small card previews and type labels, keyboard navigation, and explicit selection. The full-card hover preview is now triggered only by hovering the hero-name input, not the whole camera header.

## Prototype 0.37

Adds an inline hero identity field to the main camera header. Each player enters a hero or alter-ego identity name and presses Enter; the card is shared over the existing Supabase realtime room broadcast channel and appears as a hover preview. No database columns are added and camera/WebRTC/game-state synchronization is not changed.

## Prototype 0.37

This revision increases the custom header logo size and applies a bold, condensed, comic-inspired title treatment while retaining the compact single-line header, connection status, weather widgets, and existing comic-print texture.

## Prototype 0.37

This revision adds the user-supplied square logo to the existing header, removes the secondary tagline, and keeps the connection status beside the title. The 0.32 weather widgets and comic-print header styling are retained.

# Marvel Champions Online — Prototype 0.32

## Run locally

1. Extract the ZIP.
2. Open `marvel_champions_online_0_8/index.html` in a modern browser.
3. Allow camera access when prompted (camera access generally requires HTTPS or localhost).
4. An internet connection is required to load the MarvelCDB card catalogue.

## Prototype 0.8 updates

- Loads the complete MarvelCDB catalogue using `cards/?encounter=1`, including encounter cards.
- Adds live autocomplete suggestions to private card lookup.
- Normalizes search punctuation, apostrophes, hyphens, capitalization, and spacing.
- Keeps suggestions separate from selected-card viewing history.
- Filters villain, main scheme, and side scheme searches by card type.
- Retains manual health/threat editing, +/- counters, camera selection, and card preview/history.

## Known limitations

This is still a local browser prototype. It does not yet synchronize game state or video with a remote player. Live MarvelCDB connectivity requires internet access. The API request and filtering logic have been tested with representative fixture data, but the live API could not be reached from the build environment.


## Prototype 0.9 updates

- Makes the shared catalogue search pipeline explicit: private lookup and villain/main scheme/side scheme pickers all search the same loaded master catalogue; card type is only a result filter.
- Keeps artwork thumbnails in all search result types using the same image URL resolver.
- Reworks the left-side viewing history into a dedicated vertical, scrollable thumbnail list; selecting a prior card reopens its full card preview.
- Preserves editable player health on the player thumbnails and selected camera overlay. Both views read and update the same player health values.
- Preserves the existing game controls, camera preview, villain health, scheme threat, side schemes, and round controls.

## Notes

- Remote multiplayer synchronization is not implemented in this local prototype; player health synchronization currently means the left thumbnail and the selected feed overlay stay in sync within this browser session.


## Prototype 0.10 updates

- Renames the left panel to CARD SEARCH and removes the private-lookup explanatory label.
- Replaces clickable viewing-history thumbnails with a persistent vertical stack of full card images. Each newly searched card is added to the top; earlier cards remain visible below for scrolling.
- Removes the separate selected-card preview panel from the left lookup area.
- Renames Player 2 from opponent to teammate.
- Makes teammate health read-only on the local player's screen; only the local player's health can be edited here.
- Adds matching health controls to the selected-player main-feed overlay for Player 1, with controls hidden when viewing the teammate.
- Adds stronger visual separation between villain health and the Main Scheme section.


## Prototype 0.14 updates

- Changes searched-card history from a three-column thumbnail gallery into a single-column, scrollable stack of full-size card images.
- Keeps every history card at its natural card aspect ratio; new searches appear at the top and older cards move down without shrinking.
- Retains up to 40 searched cards in newest-first order.
- Makes villain health a solid-black counter while preserving the villain card area's existing background.
- Gives the Main Scheme area a lighter background and its threat counter a darker background for clearer visual separation.
- Preserves the existing shared catalogue search, teammate read-only health behavior, camera controls, and game-area selection.


## Prototype 0.12 updates

- Removes the round counter and all round-tracking controls.
- Simplifies the selected camera feed health overlay to show only HP and plus/minus controls.
- Integrates the health controls into a full-width bottom strip within the camera feed instead of a floating bubble.
- Adds fallback MarvelCDB artwork URL attempts based on card code when the catalogue image path is missing or fails, covering search results, card history, previews, villains, and main schemes.
- Preserves the working full-size search history, teammate terminology/read-only behavior, and villain/Main Scheme color separation.


## Prototype 0.14 updates

- Moves Start my camera and Stop camera into the top header beside the app title.
- Moves Switch player view and Expand view onto the right side of the camera overlay, sharing one line with the HP controls on the left.
- Makes the camera overlay more transparent and compact to preserve visible camera area.
- Changes the local camera thumbnail from cropped fill to full-frame contain so the complete camera image is visible.
- Preserves existing card search/history, game-area styling, and health behavior.


## Prototype 0.14 updates

- Adds a structured, styled card fallback whenever card artwork is missing or an image URL fails. The fallback uses the catalogue record's name, stage/type, pack, attack, scheme, health, traits, and rules text when those fields are available.
- Uses the same artwork-or-fallback renderer in search results, searched-card history, card preview, main villain, main scheme, and side scheme displays.
- Keeps original artwork whenever an image loads successfully.
- Changes player camera thumbnails to a full-frame 16:9 preview with `object-fit: contain`, preserving the whole camera image rather than cropping it.
- Preserves the existing catalogue and game controls.


## Prototype 0.15 updates

- Shows the exact MarvelCDB `stage` value in villain and main-scheme search results and custom fallback cards. The app does not calculate or guess stage numbers: it displays the catalogue value as supplied.
- Distinguishes villain stages (for example, `1` or `II`) from main-scheme stages (for example, `1A` and `1B`).
- Improves fallback-card rules readability with larger text, more generous line spacing, and separate paragraphs for source paragraph breaks.
- Preserves existing camera/feed dimensions and controls.

## 0.15 validation

- JavaScript syntax check passed.
- Focused tests passed for villain stage `1`, villain stage `II`, main-scheme stages `1A` and `1B`, side-scheme labeling, and paragraph-break preservation.
- ZIP integrity is checked at packaging.
- The live MarvelCDB API could not be reached from the build environment, so a live catalogue fetch and live search-result verification were not possible here. Stage labels are wired directly to the API's documented `stage` field; when a card record omits that field, the UI explicitly says the stage was not provided rather than inventing one.


## Prototype 0.17 — Supabase multiplayer foundation

- Adds Supabase anonymous authentication and room creation/joining using invitation codes.
- Connects to the configured Supabase project using its Project URL and browser-safe publishable key.
- Loads and synchronizes shared villain selection/health, main scheme selection/threat, and side schemes.
- Synchronizes player health through each authenticated player's own `game_players` row.
- Uses Supabase Realtime subscriptions for shared game state and player health changes.
- Search-result selection opens the enlarged card preview.
- Custom fallback cards display catalogue threat/target/escalation fields when those fields exist in the returned card record.

## Multiplayer limitations and validation

- This build requires the Supabase SQL setup from the project setup conversation and anonymous sign-ins enabled.
- Both players must open the app from a secure origin (HTTPS or localhost) for camera permissions; Supabase authentication and Realtime also require internet access.
- Remote camera/video streaming is not implemented in this version. The current camera remains local; a separate WebRTC signaling/media layer is needed for remote video.
- Automated checks cover JavaScript syntax and static integration wiring. A live Supabase sign-in, room creation, and two-browser synchronization test was not performed in this build environment.


## Prototype 0.20 update
- Search result selection adds the card to the history list without opening the full-screen preview.
- Clicking a card in the history list deliberately opens the enlarged preview.
- Added a lightweight 1.2-second room-state polling fallback alongside Supabase Realtime, so missed realtime events do not leave player health or shared game state stale.


## Prototype 0.21 — Per-player health identity fix

- Resolves the local player and teammate rows by authenticated Supabase user ID, rather than relying on row position.
- Writes health only to the current authenticated user's `game_players` row, scoped by both room ID and user ID.
- Requests the updated row back from Supabase and reports a clear `PLAYER RECORD MISSING` status if no matching player row was updated.
- Keeps each browser's own and teammate health values mapped independently when player rows refresh.

Validation: JavaScript syntax and ZIP integrity checks passed. A live two-browser Supabase test was not available from the build environment.


## Prototype 0.23 — remote camera streaming

This version adds browser-to-browser video using WebRTC. Supabase Realtime Broadcast on the existing room channel carries the WebRTC offer, answer, and ICE-candidate signaling; video itself is sent peer-to-peer and is not stored in Supabase. Each player must join the same room and press **Start camera**. The teammate preview appears in the left player tile, and **Switch player view** displays the teammate feed in the main stage.

The implementation includes public STUN servers for NAT discovery. Some networks (school/work firewalls, carrier NAT, or restrictive Wi-Fi) require a TURN relay; no TURN service or credentials are configured in this prototype. On those networks, room/game-state synchronization may work while video fails to connect. Camera access also requires HTTPS or localhost and explicit browser permission. This version has passed static JavaScript syntax and archive-integrity checks, but has not been live-tested across two physical devices.


Prototype 0.23 camera changes: queued ICE candidates are retained even if they arrive before an offer creates the peer connection; queued candidates are flushed after remote descriptions are set. Camera-ready announcements repeat every four seconds while the local camera is active to recover missed startup broadcasts. Remote video is muted for autoplay reliability. Browser/network conditions may still require a TURN relay for cross-network connections.


## Prototype 0.24 camera subsystem update

- Reworked two-player peer-to-peer WebRTC signaling while retaining Supabase for room membership and game-state synchronization.
- Configured acknowledged Supabase Realtime broadcasts for camera signaling.
- Added room-scoped signaling messages and explicit signaling readiness.
- Uses one deterministic offerer based on player user IDs to avoid simultaneous competing offers.
- Queues ICE candidates even when the receiving peer connection has not yet been created, then flushes them after the remote description is set.
- Adds clearer camera/ICE connection status reporting and remote video playback handling.
- Uses public STUN servers only. Some network combinations may still require a TURN relay; this is not included or guaranteed by this build.
- This build has passed static JavaScript syntax and archive integrity checks; live two-device camera testing is still required.


## Prototype 0.37 camera negotiation recovery

- Existing peer connections now receive local camera tracks even when the teammate connected before local camera permission was granted.
- The deterministic offerer retries negotiation after a 9-second unanswered offer instead of remaining stuck indefinitely.
- Camera-off closes existing peer connections cleanly.
- The teammate status distinguishes video negotiation from an established live video track.
- Still uses public STUN only; a TURN relay may be required on restrictive networks.
- Static syntax and ZIP checks do not replace live two-device testing.


## Prototype 0.26 — multiplayer usability refinement

- Keeps villain and main-scheme +/- counter updates local and immediate instead of rerendering the whole game panel after every click, reducing scroll/layout movement.
- Keeps side-scheme +/- updates local and immediate without rebuilding the side-scheme list, preserving scroll position and making repeated clicks smoother.
- Preserves direct number editing for hero health, villain health, main-scheme threat, and side-scheme threat, with clearer numeric input sizing.
- Makes hero health updates optimistic in the local UI so the number responds immediately while the authenticated player's health write completes in the background.
- Adds a camera options menu to the main feed with independent 180-degree rotation and reset controls for the currently selected feed. Rotation is local display-only and does not alter the remote camera stream.
- Constrains side-scheme artwork to a compact, proportional card preview rather than allowing it to dominate the right panel.

Validation: JavaScript syntax and ZIP integrity checks are run during packaging. A live two-device Supabase/WebRTC regression test is still required before treating 0.26 as a replacement for 0.25. Prototype 0.37 remains the protected baseline.


## Prototype 0.27 — compact counters and camera menu

- Reworks villain health, main-scheme threat, and side-scheme threat into a single horizontal row: label on the left and minus/value/plus controls on the right.
- Keeps the editable numeric value and existing counter actions.
- Fixes side-scheme artwork sizing using the actual `.card-art` image class emitted by the shared card renderer; constrains artwork width and height while preserving aspect ratio.
- Wires the camera three-dot menu to open and close reliably, and wires rotate/reset actions for the currently selected feed. Rotation remains a local CSS display transform; WebRTC streams and Supabase signaling are unchanged.
- Leaves camera acquisition, peer connection negotiation, signaling, and room synchronization code unchanged.

Validation: JavaScript syntax and ZIP integrity checks pass. Live two-device multiplayer and camera-menu testing is still required before promoting this build. Prototype 0.37 and 0.26 remain unchanged.


## Prototype 0.28 — rapid counter persistence and side-scheme layout

- Coalesces rapid hero-health updates and serializes Supabase writes so bursts of +/- input do not launch competing writes or repaint the UI with stale responses.
- Serializes shared villain/main-scheme/side-scheme state writes and captures the latest values, preventing overlapping updates from arriving out of order during rapid counter input.
- Keeps optimistic local counter feedback immediate while background persistence catches up.
- Changes side-scheme presentation to match the main-scheme visual orientation: full-width proportional artwork first, followed by the card name and compact threat controls beneath it.
- Leaves WebRTC camera negotiation, signaling, and camera acquisition code unchanged.

Validation: JavaScript syntax and ZIP integrity checks pass. Live two-device multiplayer testing is required to verify rapid-input behavior and side-scheme layout on actual devices. Prototype 0.37, 0.26, and 0.27 remain unchanged.


## Prototype 0.29 — stale realtime update protection

- Adds a local-write timestamp guard so delayed Supabase Realtime events and fallback polling snapshots cannot overwrite a newer locally edited villain or scheme counter.
- Prevents player-row refreshes from repainting the local hero health display while a local health write is pending or in flight.
- Tightens the short debounce window for rapid input bursts while retaining serialized database writes and immediate local counter feedback.
- Keeps the 0.28 side-scheme full-width visual layout and compact counter design unchanged.
- Does not change WebRTC camera acquisition, peer connection negotiation, or signaling.

Validation: JavaScript syntax and ZIP integrity checks pass. Live two-device testing is required to confirm rapid-input responsiveness and synchronization. Prototype 0.37–0.28 remain unchanged.


## Prototype 0.31 — restore 0.29 camera implementation

- Rebuilt directly from Prototype 0.29 rather than carrying forward the 0.30 package.
- The only functional-source difference is the browser title version. The teammate status label is visually hidden with `visibility:hidden`, preserving its element and layout footprint so existing camera status updates continue normally.
- All camera HTML, video elements, WebRTC, Supabase signaling, and connection/recovery code are inherited unchanged from 0.29.
- This is intended to retain the 0.29 camera behavior while hiding the flashing teammate thumbnail status text.

Validation: JavaScript syntax and ZIP integrity checks pass. A two-device camera test is still required to confirm video transmission is restored.


## Prototype 0.32 — hometown weather and comic-print header

- Adds compact current weather for Bealeton, Virginia and St. Petersburg, Florida on the existing header line, with current temperature and daily high/low.
- Uses the Open-Meteo forecast API directly from the browser; no API key or server-side service is required. Weather refreshes every 15 minutes. If the service or network is unavailable, the header displays a compact unavailable state without affecting the tabletop.
- Adds a restrained monochrome halftone print texture and fine ink-like panel separators to the existing header only. Keeps the dark interface, gold accents, and existing header height.
- Leaves the game, card catalogue, Supabase, health, and WebRTC implementation unchanged.

Validation: JavaScript syntax and ZIP integrity checks passed. Live weather availability depends on the user's browser/network; live two-device multiplayer regression testing remains necessary.


Prototype 0.41 changes: hides identity preview until an identity is selected; preview appears only while hovering the selected identity chip or preview panel; adds a randomized compact comic quote and attribution after the BAM button in the header.


Prototype 0.41: randomized comic-book impact silhouettes, inked outlines, halftone texture, palettes, and rotation.


## Prototype 0.42 updates
- Replaced the CSS-generated BAM burst with the ten supplied comic impact artworks in `assets/`.
- The initiating player randomly selects an artwork and broadcasts its index so both players see the same impact image.
- Added a Next control beside the header quote for manually cycling to another quote.
- The original 0.41 build remains separate and unchanged.


## Prototype 0.43 updates
- Tightened spacing between the comic quote and its Next control to reclaim header space.
- Added a circular flip control beside the identity edit pencil in the camera header. It flips between the selected hero and linked alter ego and uses the existing synchronized identity broadcast.
- Removed the need to move the pointer down to the preview card's flip button; the preview's old flip action is hidden.


## Prototype 0.44 updates
- Moved Start camera and Stop camera beneath the Marvel Champions Online title/logo, freeing the room controls area in the top bar.
- Replaced the header flip control with two adjacent identity chips: the selected identity and its linked hero/alter-ego counterpart.
- Hovering either chip previews that exact card; both identities are displayed together when the catalogue supplies a linked counterpart.
- Existing card selection and multiplayer identity broadcast are retained.


## Prototype 0.45 updates
- Removed the duplicate Start camera / Stop camera controls from the right-hand room bar; the only camera controls are beneath the app title on the left.
- Removed the obsolete circular flip-arrow control beside the identity chips.
- Standardized the hero and alter-ego chips so they share the same rounded style and both show a small card thumbnail.
- Expanded the rotating quote pool with additional Marvel character lines from films, series, and comics.
