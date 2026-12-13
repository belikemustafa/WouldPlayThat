# Would Play That

**Would Play That** (`W·P·T`) is a curated video games archive and precision game discovery studio with live PC deals, Metacritic and player ratings, editorial game dossiers, and a personal backlog.

**Live App:** [https://wouldplaythat.pages.dev](https://wouldplaythat.pages.dev)

---

## Features & Highlights

- **Swipeable Spotlight & Curated Shelves** — Interactive hero carousel (touch swipe + `←` / `→` arrow key navigation) and 5 curated home collections (*Game of the Year & Hall of Fame*, *Critically Acclaimed PC Deals*, *Acclaimed RPGs & Soulslikes*, *Essential Indie Masterpieces*, and *Action-Adventure & Narrative Icons*) backed by a 61-title curated vault.
- **Instant Online Search & Quick Explore** — Keyboard shortcut `/` focuses the search bar with instant suggestions, combining the local curated vault with live **CheapShark** PC deals and **Wikipedia** summaries/artwork (no API key required), plus one-tap Quick Explore pills (*Free to Play*, *Under $10*, *Cozy & Relaxed*, *Soulslike & Hardcore*, and franchise searches).
- **12-Control Filter Studio** — Filter by Platform & Play Mode (PC/Steam, PlayStation, Nintendo, Xbox, Steam Deck), Genre, Metacritic score, Player Score, Studios/Developers, Vibe & View, Publishers, Era & Year, Game Awards, Length & Deals, Price & Budget, and Difficulty—complete with **AND / OR** logic switches on multi-select filters and 9 sort options.
- **Game Dossier & Briefing Room** — Detailed modal cards showing critic and player scores, playtime estimates, studio/publisher credits, live PC deal pricing, and quick links to Steam, YouTube trailers, Metacritic, and HowLongToBeat, plus a dedicated **Game Briefing** editorial reader view.
- **Personal Backlog & Local Member Vault** — Save titles, track *To Play* vs. *Completed* status, and export or import your backlog as JSON. Optional local member accounts use salted SHA-256 hashing in `localStorage` to separate player backlogs on the same browser.
- **Optional Gemini AI Enhancement** — Add a Google Gemini API key (`gemini-2.5-flash`) in **Studio Settings** to unlock **AI Discover** natural-language recommendations and Search-grounded Metacritic/awards verification.
- **Customizable Dark Surfaces & Accents** — Switch between 3 dark themes (*Abyssal Carbon*, *Midnight Slate*, *Pure Obsidian*) and 5 accents (*Royal Gold*, *Silver Nitrate*, *Deep Teal*, *Oxblood Noir*, *Midnight Pine*).

---

## Mobile & Phone Compatibility

Designed mobile-first for phones across `360px–430px` viewports and tablets:

- **Responsive Phone UI** — Dedicated breakpoints (`768px`, `520px`, `480px`, `350px`) adapt grids to compact 2-column card layouts, replace top navigation with a floating bottom dock (*Home*, *Filters*, *Search*, *Backlog*), and convert filter popovers into slide-up mobile bottom sheets.
- **Safe-Area & Touch Ergonomics** — Uses `viewport-fit=cover` with `env(safe-area-inset-*)` padding for notched and home-indicator displays, touch-friendly target sizing, and `@media (hover: hover)` hover guards.
- **Virtual-Keyboard Viewport Stability** — Configured with `interactive-widget=overlays-content`, a width-locked `--stable-vh` height variable (ignoring vertical resize events while text fields are active), `window.visualViewport` `--kb-inset` bottom clearance on sheets and auth dialogs, `16px` input font sizing on mobile/coarse pointers to prevent iOS Safari focus zoom, and automatic scroll-position restoration on `focusout` so the layout does not jump when the on-screen keyboard opens or closes.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, and modular ES6 JavaScript (zero build step)
- **Data & Media:** Curated local vault (`config.js`), CheapShark API, Wikipedia REST & Action APIs, Steam static CDN assets, and optional Google Gemini API (`gemini-2.5-flash`)
- **Hosting:** Cloudflare Pages ([wouldplaythat.pages.dev](https://wouldplaythat.pages.dev))

### Project Structure

```text
.
├── index.html   # App shell, views (Home, Filter Studio, Backlog), modals, and mobile dock
├── style.css    # Dark themes, accents, responsive grids, bottom sheets, and keyboard-safe styles
├── config.js    # API endpoints, theme/accent presets, filter options, and 61-title curated vault
├── api.js       # Hybrid API client (vault, CheapShark, Wikipedia, optional Gemini, localStorage cache)
└── app.js       # UI controller, keyboard stability, filter logic, backlog/auth, and modal rendering
```

---

## Run Locally

No build tools or dependencies are required. Clone or download the repository and either open `index.html` directly or serve the directory with any static HTTP server:

```bash
# Using Node.js
npx serve .

# Or using Python
python -m http.server 8080
```

Then open `http://localhost:8080` (or the port shown in your terminal) in your browser.