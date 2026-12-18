# Surprise Planner Repository

This repo contains standalone interactive surprise planners built with vanilla HTML, CSS and JavaScript. Planners present personalised trips, events and experiences through engaging reveals, curated content and purposeful interactions.

Prioritise simplicity, visual storytelling and the surprise experience. Practical planning features are optional rather than default requirements.

Pages open directly in a browser without a build step, package installation or backend.

## Repository layout

- `sp.txt` is the working outline containing the current planner's context, visual identity, content, interactions and requirements. It does not control the live site.
- `archive/` contains standalone planner implementations using sequential filenames such as `sp01.html`, `sp02.html` and `sp03.html`.
- `index.html` is the published homepage. It contains a full copy of the selected planner, not a redirect. Check its title and compare it with the archive to identify the selected planner; don't assume the newest archive is live.
- `AGENTS.md` defines repository conventions and development instructions.

## Start a new planner

1. Write a fresh outline in `sp.txt`. Confirm the purpose, occasion, dates, content, visual direction and interaction flow before building.
2. Identify the next available sequential filename in `archive/`. Do not overwrite existing implementations when creating a new planner.
3. Build a single self-contained `archive/spXX.html` based on the working outline.
4. Keep the working outline in `sp.txt`; do not create matching `.txt` files in `archive/`.
5. Preserve existing planners and keep `index.html` untouched while drafting and previewing.

When revising an existing planner, update the explicitly selected archived HTML rather than creating another sequential file unless requested.

Treat `sp.txt` as the source of truth for the current planner's requirements. Follow the latest explicit user instructions when they supersede the working outline.

Do not introduce unnecessary features or invent unconfirmed arrangements.

## Design and experience

- Follow the visual identity and interaction requirements defined in `sp.txt`.
- Prioritise simplicity, anticipation and meaningful reveals.
- Use a mobile-first layout with responsive desktop support.
- Maintain clear content hierarchy, readable typography and consistent spacing.
- Use imagery that complements the content and visual direction.
- Use purposeful animations and smooth transitions without unnecessary visual distractions.
- Keep decorative elements clear of important content and controls.
- Support keyboard navigation, visible focus indicators and reduced-motion preferences.
- Avoid unnecessary navigation, controls and interactions when content can be presented directly.

## Planner functionality

Implement only the functionality required by `sp.txt`.

A simple surprise planner may consist of:

- Opening cover.
- Primary reveal interaction.
- Trip or event introduction.
- Itinerary or experience content.
- Closing message.
- Background music controls.
- Replay experience.

Introduce advanced functionality only when explicitly required. This may include activity checklists, progress tracking, date-aware navigation, location links, personal notes and preparation tools.

Keep unconfirmed dates, timings, reservations and arrangements clearly identified. Do not present estimates as confirmed information.

## Imagery and assets

- Select imagery that supports the planner's context, content and visual identity.
- Prefer accurate destination photographs when presenting real-world locations.
- Compile a cohesive collection of images rather than using unrelated or repetitive visuals.
- Maintain consistent image composition, colour treatment and presentation.
- Use original or appropriately licensed images, illustrations, fonts and audio.
- Do not present generated illustrations or generic photographs as accurate depictions of actual destinations.
- Disclose when requested imagery cannot be obtained or verified.
- Optimise images for mobile performance using suitable dimensions and compression.
- Provide descriptive alternative text for meaningful images.
- Embed required visual and audio assets directly into the standalone HTML using appropriate data URLs, inline SVG or other self-contained techniques.
- Avoid externally hosted assets that may expire, become unavailable or prevent the experience from working offline.
- Keep the final HTML file reasonably sized without unnecessarily compromising visual quality.

## State management

- Avoid persistent state unless required by `sp.txt`.
- Use temporary in-memory state for simple reveal interactions and playback controls.
- Use `localStorage` only when persistent progress, preferences or notes are explicitly required.
- Assign a unique storage namespace to each planner when persistent storage is used.
- Handle unavailable or invalid stored data gracefully.
- Require confirmation before clearing meaningful saved progress or personal notes.
- Use the relevant local timezone when date-aware functionality is required.

## Music and animations

- Keep the page silent until the user explicitly activates an interaction that starts music.
- Make the music-starting behaviour clear through the primary interaction or accompanying text.
- Use appropriately licensed or original audio.
- Provide accessible playback controls that reflect the actual playback state.
- Use gentle audio transitions where appropriate.
- Ensure the main experience remains functional if audio playback fails.
- Replay must stop and rewind music, clear temporary animation elements and restore the opening experience.
- Music must not restart automatically after replay.
- Preserve persistent planner data during replay unless the requirements explicitly specify otherwise.
- Respect reduced-motion preferences and remove completed animation elements.

## Technical requirements

- Use vanilla HTML, CSS and JavaScript.
- Deliver each planner as a single self-contained HTML file.
- Embed required styles, scripts and assets directly into the HTML.
- Do not introduce frameworks, package managers, build tools or backend services.
- Avoid external dependencies unless explicitly required.
- Ensure the core experience works offline when opened directly in a browser.
- Ensure compatibility with static hosting.
- Keep implementation code readable and organised.
- Do not expose credentials, private information or sensitive arrangements.

## Preview and testing

- Do not start a development server, including a local static file server, unless the user explicitly asks for one. For a requested preview, open the archived HTML directly in a browser instead.
- Do not run automated tests or browser automation unless the user explicitly asks for automated testing. A request to build or edit a planner does not authorise either a server or automated testing.
- When the user requests testing, check the opening cover, reveal interaction, content presentation, image rendering, mobile layout, keyboard navigation and reduced-motion behaviour.
- Where applicable, verify embedded assets, music playback, replay behaviour, date handling, persistent state and external links.
- Verify that the core experience does not depend on unavailable external resources.
- Report what was actually tested and disclose any limitations or unverified requirements.

## Publish a planner

Only publish when the user explicitly selects a planner to host.

**“Host [archive-file]” means copy the named archived HTML over `index.html`, commit it, push it and verify the live page.** If the filename is missing or ambiguous, ask which planner to publish.

1. Check the working tree, branch, remote and GitHub Pages configuration before editing. Verify the deployment repository and publishing source rather than assuming them.
2. Copy the selected archive over `index.html` without moving or modifying the original. Verify that `index.html` matches the selected file byte-for-byte.
3. Stage `index.html` and the selected archived HTML if it is new or has changed. Leave `sp.txt`, `.DS_Store`, unrelated changes and unpublished drafts out.
4. Commit and push to the configured publishing branch without force-pushing.
5. Check the public homepage after deployment to confirm it serves the selected planner, not merely that the push succeeded. This live-page check is part of the publish request and does not require a local server or automated tests.
6. Share the public URL and report whether deployment was verified or is still pending.

## Privacy

Treat published planners as publicly accessible. Pushed files in `archive/` may be opened by direct URL even when they are not the homepage.

Keep private drafts, sensitive personal information, reservation references and confidential travel arrangements local.

When persistent storage is used, data stored in `localStorage` remains browser-specific and does not synchronise between devices.
