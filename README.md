# Pyro - VPython Browser Editor

A modern single-page web application for writing and running VPython code directly in the browser with 3D visualization.

## Features

- **CodeMirror 6 Editor** - Python syntax highlighting, autocomplete for VPython objects/functions, One Dark theme
- **GlowScript VPython 3.2** - Browser-based VPython implementation for 3D graphics
- **Live Execution** - Run your VPython code and see results immediately in a sandboxed iframe
- **Output & Instructions Tabs** - Switch between simulation output and markdown instructions for each example
- **Dynamic Examples** - Examples loaded from `src/examples/`; each has a `.py` file and matching `.md` instructions
- **Collapsible Sidebar** - Run, stop, snippets (save and load), download, console, reset, full screen, font size, shortcuts, and theme controls
- **View Modes** - Switch between code-only, split (half/half), and output-only views via the top bar
- **Font Size Controls** - Increase or decrease editor font size from the sidebar
- **Dark / Projector Themes** - Dark mode (default) and a light projector mode for presentations (WCAG-compliant)
- **Console Panel** - Toggleable console output for `print()` statements
- **Keyboard Shortcuts** - `Ctrl+Enter` / `Cmd+Enter` to run, `Ctrl+S` / `Cmd+S` to open the save/load snippets dialog, `?` for shortcuts
- **Local Storage** - Code is automatically saved to and loaded from the browser's local storage, plus named snippets you can save and reload
- **Python Linting** - Ruff (WASM) lint gutter with VPython-aware suppressions
- **Resizable Panels** - Drag the gutter between editor and output to resize
- **Responsive Layout** - Works on desktop and tablet devices
- **Embeddable** - Configurable via URL parameters for iframe embedding ([docs](docs/embedding.md))

## Usage

1. Write VPython code in the editor panel (or load an example from the dropdown)
2. Click **Run** in the sidebar (or press `Ctrl+Enter`) to execute
3. View the 3D visualization in the **Output** tab, or read **Instructions** for the current example
4. Use the **view mode buttons** in the top bar to toggle between code-only, split, and output-only views
5. Adjust editor font size with the **Font Larger** (A+) / **Font Smaller** (A-) buttons in the sidebar
6. Toggle the **Console** to see `print()` output
7. Switch between **Dark Mode** and **Projector Mode** for different environments

### URL Parameters

Pyro supports URL query parameters for customizing the initial state:

| Parameter  | Example                  | Description                               |
| ---------- | ------------------------ | ----------------------------------------- |
| `header`   | `?header=false`          | Hide the top navigation bar               |
| `sidebar`  | `?sidebar=false`         | Hide the sidebar completely               |
| `example`  | `?example=bouncing-ball` | Load a specific example                   |
| `view`     | `?view=output`           | Set view mode (`code`, `split`, `output`) |
| `tab`      | `?tab=output`            | Set active tab (`output`, `instructions`) |
| `console`  | `?console=true`          | Show the console panel                    |
| `theme`    | `?theme=light`           | Set theme (`dark`, `light`)               |
| `fontSize` | `?fontSize=18`           | Set editor font size (10-28)              |
| `run`      | `?run=true`              | Auto-run code on load                     |

Parameters can be combined: `?theme=light&fontSize=18&run=true`

For detailed embedding documentation, see **[Embedding Guide](docs/embedding.md)**.

## Example Code

```python
from vpython import *

# Create a simple scene
sphere(pos=vector(0, 0, 0), radius=1, color=color.red)
box(pos=vector(3, 0, 0), size=vector(1, 1, 1), color=color.blue)

# Animation example
ball = sphere(pos=vector(-5, 0, 0), radius=0.5, color=color.green, make_trail=True)
ball.velocity = vector(1, 0, 0)

while True:
    rate(60)
    ball.pos = ball.pos + ball.velocity * 0.05
    if abs(ball.pos.x) > 5:
        ball.velocity.x = -ball.velocity.x
```

## Adding Examples

Examples live in `src/examples/`. Each example needs:

- `example-name.py` - The VPython source code
- `example-name.md` - Markdown instructions (shown in the Instructions tab)

Add a new pair of files to include it in the examples dropdown automatically.

## Local Development

Requires Node.js 26 or later and npm 10 or later (see `engines` in `package.json`).

```bash
npm install
npm run dev
```

Then open `http://localhost:8080` in your browser.

To build for production:

```bash
npm run build
```

Output will be in the `dist/` directory.

### Scripts

- `npm run dev` (alias `npm run serve`) - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run check` (alias `npm run lint`) - Lint and format check (Biome)
- `npm run format` - Format with Biome
- `npm run lint:fix` - Auto-fix lint and format issues

## Deployment

This is a static site suitable for GitHub Pages. The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) for automatic deployment:

1. Fork and push to the main branch
2. GitHub Actions builds and deploys to GitHub Pages
3. Access via `https://<username>.github.io/pyro/`

## Technical Stack

- **Language**: TypeScript 7
- **Build Tool**: [Vite 8](https://vitejs.dev/)
- **Editor**: [CodeMirror 6](https://codemirror.net/) with Python language support, custom VPython autocomplete, and a [Ruff](https://docs.astral.sh/ruff/) WASM lint gutter
- **Runtime**: [GlowScript VPython 3.2](https://www.glowscript.org/)
- **Linting & Formatting**: [Biome](https://biomejs.dev/)
- **Markdown**: [marked](https://marked.js.org/) with [DOMPurify](https://github.com/cure53/DOMPurify) for rendering instructions
- **Math Rendering**: [KaTeX](https://katex.org/) for LaTeX equations in instructions
- **Styling**: Custom CSS (no framework)

## Architecture

The codebase follows a modular architecture with clear separation of concerns:

- **Bootstrap** (`main.ts`) - Minimal entry point that imports styles and calls init
- **Initialization** (`init.ts`) - DOM setup, component wiring, query parameter application
- **Handlers** (`handlers.ts`) - All user interaction event handlers
- **Configuration** (`config.ts`) - Centralized constants (timeouts, sizes, storage keys)
- **DOM** (`dom.ts`) - Lazy-evaluated DOM element references
- **Events** (`events.ts`) - Type-safe event bus for decoupled communication
- **State** (`state.ts`) - Small mutable runtime flags (running, font size, sidebar, fullscreen)
- **Services** (`services/`) - Abstracted operations (storage, etc.)
- **Utilities** (`utils/`) - Helper functions (error boundaries, etc.)

## File Structure

```
/
├── index.html              # Main HTML file
├── package.json            # Dependencies & scripts
├── biome.json              # Biome lint/format configuration
├── tsconfig.json           # TypeScript configuration
├── vite.config.ts          # Vite build configuration
├── public/
│   └── favicon.svg         # Application favicon
├── docs/
│   └── embedding.md        # iframe embedding documentation
├── src/
│   ├── main.ts             # App bootstrap (imports & init call)
│   ├── init.ts             # Initialization sequence & query params
│   ├── handlers.ts         # Event handlers (run, stop, download, etc.)
│   ├── config.ts           # Centralized configuration constants
│   ├── dom.ts              # Lazy DOM element references
│   ├── state.ts            # Mutable runtime flags
│   ├── events.ts           # Type-safe event bus
│   ├── editor.ts           # CodeMirror initialization & font size
│   ├── completions.ts      # VPython autocomplete definitions
│   ├── snippets-completions.ts  # Python keyword snippet expansions
│   ├── tooltips.ts         # Hover docs for completion items
│   ├── linter.ts           # Ruff WASM lint gutter
│   ├── executor.ts         # Code execution in sandboxed iframe
│   ├── markdown.ts         # Markdown/KaTeX rendering utilities
│   ├── examples.ts         # Loads examples from src/examples/
│   ├── examples/           # Example .py and .md files
│   ├── queryParams.ts      # URL query parameter parsing
│   ├── viewMode.ts         # Code / split / output layouts
│   ├── theme.ts            # Dark / projector theme switching
│   ├── resizable.ts        # Panel resize handling
│   ├── shortcuts.ts        # Global keyboard shortcuts
│   ├── shortcutsDialog.ts  # `?` keyboard-help dialog
│   ├── sidebar.ts          # Sidebar UI component
│   ├── ui.ts               # UI utilities (notifications, console, errors)
│   ├── snippets.ts         # Snippets business logic
│   ├── snippetsDialog.ts   # Save/load snippets UI
│   ├── confirmDialog.ts    # Reusable confirmation modal
│   ├── icons.ts            # Inline SVG icons
│   ├── rainbowbrackets.d.ts # Type shim for rainbowbrackets
│   ├── types.ts            # TypeScript type definitions
│   ├── services/
│   │   └── storage.ts      # LocalStorage operations
│   ├── utils/
│   │   └── safeCall.ts     # Error boundary utilities
│   └── styles/
│       └── main.css        # Application stylesheet
└── .github/
    └── workflows/
        ├── ci.yml          # CI (delegates to the relay fleet workflow)
        └── deploy.yml      # GitHub Pages deployment
```

## Browser Support

Works in modern browsers with WebGL support:

- Chrome / Edge (recommended)
- Firefox
- Safari

## License

GNU Affero General Public License v3.0 or later (see `license` in `package.json`).
