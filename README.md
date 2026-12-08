# Developer Portfolio — Oliwier Rogalski

Personal software engineering portfolio, served as a static site via GitHub Pages.

**Live:** https://rogal01.github.io/developer-portfolio/

## What's inside

A single-page site with zero build step — plain HTML, CSS and vanilla JavaScript.

### Sections

- **About / Hero** — short bio, focus areas, terminal-style profile card
- **Engine Lab** — interactive canvas simulation with a live 60 FPS game loop, plus side-by-side code viewer for the same system implemented in C# (Unity), GDScript (Godot) and Kotlin (Android)
- **Projects** — five featured repositories with screenshot galleries
- **Tech Stack** — grouped proficiency matrix
- **Contact** — form plus direct links

### Interactive features

- **Command palette** (`Ctrl+K`) — search and jump to sections or actions
- **Engine parity simulator** — click the canvas to place defence towers, watch entity/score/memory counters update in real time
- **Language tabs** — switch between C#, GDScript and Kotlin source for the selected game system
- **Stealth vault** — hash-verified sub-view that reveals private project notes (`vault.js`)

## Files

```
index.html    # entire page markup + inline structure
style.css     # design system: tokens, layout, components, responsive rules
vault.js      # access-key verification + vault view rendering
media/        # project screenshots
```

## Run locally

No dependencies, no build. Just open the file:

```bash
# simplest — open directly
start index.html

# or serve over HTTP (needed if browser blocks local scripts)
npx serve .
```

## Deploy

Pushes to `main` are published by GitHub Pages automatically. No CI needed —
the branch is the build.

## Design notes

- Typography: Plus Jakarta Sans (UI) + JetBrains Mono (code/terminal)
- Dark-first palette, single accent colour, generous spacing rhythm
- All animations are CSS or `requestAnimationFrame` — no JS animation libraries
- Accessibility: semantic landmarks, visible focus states, `prefers-reduced-motion` respected

## License

MIT — see [LICENSE](LICENSE).
