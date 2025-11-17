<!-- .github/copilot-instructions.md - guidance for AI coding agents working on this repo -->
# Quick orientation — FreshJuice (static GSAP demo)

This repository is a single-page static site. Key facts an AI agent should know to be productive immediately:

- **Project type**: Static HTML/CSS/JS site (no Node/npm, no build tools present). Main entry: `index.html`.
- **Libraries**: Uses CDN-hosted libraries: GSAP `3.12.5` and `ScrollTrigger`, and Bootstrap `5.3.3` (loaded via script/link tags in `index.html`).
- **Animation approach**: All GSAP animations live inline at the bottom of `index.html`. Common selectors: `.hero-title`, `.btn-buy`, `.juice-img`, `.floating-fruit` (with `.fruit1/.fruit2/.fruit3`), `.flavor-card`, `.about p`, and `.contact form`.

**What to change and how (concrete examples)**

- To add a new hero animation: add the element/class in `index.html` and append a `gsap.from()` call in the existing `<script>` block that registers `ScrollTrigger`. Example pattern:

  - `gsap.from('.your-new-class', { y: 50, opacity: 0, duration: 1, scrollTrigger: { trigger: '.your-new-class', start: 'top 90%' } })`

- To add a continuous floating effect for a new fruit image: give it `class="floating-fruit fruit4"` and follow existing looped pattern using `gsap.to('.fruit4', { y: -20, duration: 2, repeat: -1, yoyo: true })`.

- When modifying scroll timings or trigger positions, update the `start` values inside the `scrollTrigger` objects (examples in `index.html` use `start: 'top 90%'` and `start: 'top 80%'`).

**Conventions & constraints discovered**

- Keep animation code in the bottom `<script>` block so the DOM is present; scripts depend on the DOM structure and elements in `index.html`.
- Do not assume a build step; changes should work when opening `index.html` in a browser or via a simple local server (e.g., VS Code Live Server).
- There is no backend: the contact form is static (no `action` or API). If implementing form submission, document the new endpoint and add any server-side or client-side expectations clearly.

**Debugging & testing tips specific to this repo**

- Open `index.html` in the browser and use DevTools console to observe GSAP/ScrollTrigger logs or errors. Typical problems: missing selector, script order, or network-blocked CDN resources.
- If a new animation does not run, verify:
  - The element exists and its class matches the selector.
  - GSAP is loaded (look for `gsap` in the console). `ScrollTrigger` must be registered via `gsap.registerPlugin(ScrollTrigger)`.
- For performance: many images are external; prefer local assets or optimized images when adding large assets.

**When merging or updating this file**

- If this file already exists, preserve any repo-specific instructions in it; append or replace only sections that are stale. Keep examples that reference actual selectors found in `index.html`.

**Files to inspect when making changes**

- `index.html` — single source of truth for layout, animation code, and CDN versions.

If any behavior or build step is missing from this description (for example, a hidden `package.json` or CI workflow), tell me what to check and I will re-scan the repository and update this guidance.

— End of instructions —
