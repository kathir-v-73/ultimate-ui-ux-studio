# Ultimate UI/UX Studio — 105 Templates, 100 Animations, 4-Color Wheel & BG Auto-Optimizer

A self-contained, single-file interactive UI/UX design system playground built in HTML, CSS, Tailwind CSS (CDN), and vanilla JavaScript. It lets you preview **105 design templates**, **100 live CSS animations**, an interactive **4-Color Wheel** (60/30/10 rule), a **Background & WCAG Auto-Optimizer**, **6 project domain presets**, **live inline content editing**, and a **real-time CSS extractor**.

---

## Project Structure

```text
e:\templates and colour palet\
├── complete_ui_ux_design_styles_4_color_wheel_studio (1).html   # Full single-file web application (2,042 lines)
└── README.md                                                      # Project analysis & run guide
```

### Tech Stack & External Dependencies
- **Markup & Layout**: HTML5 + [Tailwind CSS CDN](https://cdn.tailwindcss.com)
- **Typography**: Google Fonts (`Inter`, `JetBrains Mono`, `Playfair Display`, `Space Grotesk`)
- **Logic & Rendering**: Vanilla JavaScript (`<script>` embedded in the HTML file) + HTML5 `<canvas>` for the interactive 4-Color Wheel
- **Build Step**: None required (zero npm/Node dependencies)

> **Note:** An internet connection is recommended when opening the page so the Tailwind CSS CDN and Google Fonts load properly.

---

## Total Analysis of Features

### 1. 3-Pane Studio Workspace
1. **Top Studio Bar (`56px`)**
   - Toggle buttons for the Left Panel (`105 Templates · 100 Anims`) and Right Panel (`Wheel · BG · CSS`).
   - Previous / Next template switcher (`ArrowLeft` / `ArrowRight` keyboard shortcuts supported when not typing or editing).
   - **Project Auto-Optimizer** dropdown to switch domain content & recommended styling.
   - **Edit Content** toggle (`✏️`) to click and edit text directly inside the live preview.
   - **Copy CSS** quick-export button.

2. **Left Panel — Templates (105) & Animations (100)**
   - **105 Categorized UI/UX Templates** across 7 categories (`All (105)` filter + 7 groups):
     - *Morphism & Poly/Iso* (14) — e.g., Polymorphism UI, Isomorphism UI, Glassmorphism, Neumorphism, Claymorphism, Skeuomorphism, Liquid Glass, Minimorphism
     - *Vol. 3 Patterns* (20)
     - *Clean & Modern* (16)
     - *Enterprise & Grid* (13)
     - *Bold & Retro* (16)
     - *Dark & Dev* (14)
     - *Luxury & Editorial* (12)
   - **100 Live CSS Animations** across 5 categories (20 each):
     - *Entrance* (20)
     - *Hover & Motion* (20)
     - *Loop & Ambient* (20)
     - *Attention* (20)
     - *3D & Morph* (20)
   - Includes search filtering, replay button (`▶`), **Target selector** (`Cards & KPIs`, `Everything`, `Buttons`, `Welcome Banner`), and **Speed slider** (`0.3s` – `2.5s`).

3. **Center Preview — Live Editable App**
   - Simulates a multi-page business application with an internal sidebar (`Dashboard`, `Billing & Sales`, `Inventory`, `Production`, `Ledgers`, `Reports`), topbar, welcome banner, 5 KPI cards, `7-Day Performance` chart, `Health & Stock` ring, `Quick Actions`, and `Recent Transactions` table.
   - Includes an interactive **Edit Stock Modal** for inventory items.
   - **6 Project Presets** (`PROJECT_PRESETS`):
     - `Billing & Inventory` (default: *Sri Angalamman Fittings*)
     - `SaaS Analytics` (*NexaCloud*)
     - `E-Commerce Store`
     - `Fintech & Banking`
     - `Healthcare Clinic`
     - `Restaurant POS`

4. **Right Panel — 4-Color Wheel, BG Auto-Optimizer & CSS Output**
   - **4-Color Wheel**:
     - Interactive HTML5 `<canvas>` color circle with hue readout.
     - 4 Harmony modes: `Contrast Split`, `Tetradic`, `Split-Comp`, `Analogous+`.
     - **4-Color Combo Roles** (`--c-primary`, `--c-accent`, `--c-surface`, `--c-secondary`) following the 60/30/10 principle, plus **8 Curated 4-Color Combos**.
   - **BG & Optimize**:
     - **Auto-Optimize Engine**: Computes relative luminance (`getLuminance`) and automatically adapts text, card surfaces, borders, and contrast tokens (`--c-text`, `--c-muted`, `--c-card-bg`, `--c-topbar-bg`, `--c-on-primary`, `--c-on-accent`, `--c-on-secondary`) for WCAG readability.
     - Solid background color picker + hex input.
     - **12 Background Presets** (solids, gradients, meshes, and grid/dot patterns).
     - **Custom Background Image** via URL or local file upload (`FileReader`) with a **Backdrop Dim / Tint** slider (`0%` – `80%`).
     - **Custom Geometry Tweaks**: Corner Radius (`0px` – `32px`) and Glass Blur (`0px` – `24px`).
   - **CSS Output (Live CSS Extractor)**:
     - Generates ready-to-paste CSS (`:root` variables, `body`, `.app-card`, and active `@keyframes` animation rules).
     - Individual copy buttons for **Complete CSS**, **Anim CSS**, and **4-Color Vars**.

---

## How to Run the Project

### Option 1: Using Python Local HTTP Server (Recommended)
1. Open a terminal (PowerShell or Command Prompt) in the project folder:
   ```powershell
   cd "e:\templates and colour palet"
   ```
2. Start a local HTTP server on port `8080`:
   ```powershell
   python -m http.server 8080
   ```
3. Open your browser and visit:
   ```text
   http://localhost:8080/complete_ui_ux_design_styles_4_color_wheel_studio%20(1).html
   ```

### Option 2: Direct Browser Open
You can also double-click `complete_ui_ux_design_styles_4_color_wheel_studio (1).html` directly in File Explorer to open it via `file:///`. Using a local HTTP server (Option 1) is preferred for consistent browser behavior.

### Option 3: VS Code Live Server
If you use VS Code, right-click `complete_ui_ux_design_styles_4_color_wheel_studio (1).html` and choose **Open with Live Server**.

---

## Verification Notes
- Verified locally via `python -m http.server 8080` in a headless browser:
  - Loaded with HTTP `200 OK` and `0` console/runtime errors.
  - All 3 panes, 105 templates, 100 animations, 4-Color Wheel, BG Auto-Optimizer, and Live CSS Extractor rendered and switched tabs cleanly.
  - **Layout tip**: On smaller viewports (e.g., `<= 900px` wide) or when the center preview looks tight, use the top-bar toggle buttons (`105 Templates · 100 Anims` or `Wheel · BG · CSS`) to collapse either side panel for a wider preview.
