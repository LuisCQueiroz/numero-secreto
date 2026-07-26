# AI Agent Guidance

## Project Overview
- Static client-side web game with `index.html`, `style.css`, and `app.js`.
- Portuguese language UI and text content.
- Uses `responsiveVoice.speak(...)` from an external voice library to speak game messages.
- No build, package manager, or backend: preview by opening `index.html` in a browser or using a simple static server.

## Key Files
- `index.html` — main page structure and inline `onclick` handlers.
- `app.js` — game logic: secret number generation, guess validation, restart, and UI updates.
- `style.css` — page styling and responsive layout.
- `img/` — image assets used by the UI.

## Guidance for AI Coding Agents
- Treat this as a static website project, not a framework app.
- Preserve Portuguese text and voice output behavior when updating UI messages.
- Keep HTML/CSS/JS structure simple and avoid introducing unnecessary tooling.
- Use `app.js` for JavaScript changes; avoid adding a build step or new runtime unless the user requests it.
- Keep number input validation consistent with the intended range `1` to `10`.
- Avoid removing or altering the external `responsiveVoice` dependency unless the user asks for an alternative.

## Preview / Testing
- Open `index.html` in a browser to verify changes.
- Changes should be visible immediately after saving; no compile step is required.
