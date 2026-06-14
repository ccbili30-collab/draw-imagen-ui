# Draw Imagen UI

`Draw Imagen UI` is a reusable Codex skill for UI image generation, screenshot reconstruction, and asset-assisted frontend replication.

It is built for workflows like:

- designing a UI mockup from a product brief
- recreating a screenshot into React, Next.js, Vue, Svelte, Electron, Tauri, or HTML
- locking an existing app shell and redesigning only the content area
- generating clean visual assets for regions that are too expensive to hand-code
- comparing implementation screenshots against a reference and iterating with measurable deltas

This repository contains the full skill package:

- `SKILL.md`
- `references/`
- `scripts/`

## What This Skill Is Good At

This skill is meant for cases where a normal “make me a page” prompt is not enough.

It adds a more disciplined workflow around:

- reference-image handling
- measurable layout reconstruction
- deciding code vs image asset boundaries
- first-viewport fit checks
- screenshot comparison loops

If you want an agent to both generate visuals and turn them into software more reliably, this is the use case.

## Repository Structure

```text
draw-imagen-ui/
  SKILL.md
  README.md
  references/
    html-reconstruction.md
    software-reconstruction.md
  scripts/
    ask_draw.ps1
    ask_draw.sh
    compare_mockup.py
    generate_image.py
    prepare_image_asset.py
    verify_html_mockup.sh
```

## Backend Strategy

This skill is intentionally backend-flexible.

Preferred order:

1. use the app-native image generation tool if the runtime already provides one
2. for official OpenAI API users, prefer the official image-generation route
3. use `codex-imagen2` only as a local helper for OpenAI-compatible APIs or proxies
4. use other third-party providers only when explicitly requested or when the official/native route is unavailable

That means this skill is not tied to one custom helper forever.

### Official routes for API users

For users working directly with official OpenAI APIs, the preferred routes are:

- the `Responses API` with the built-in `image_generation` tool
- the official `Images API`

`codex-imagen2` is useful because it gives local users a script wrapper around that ecosystem, but it is not the conceptual center of the skill.

## How It Works

At a high level, the skill teaches the agent to:

1. identify the target app stack
2. measure the reference UI before coding
3. classify what should be code and what should be an asset
4. generate mockups or redraw assets using an image backend
5. reconstruct the design into code
6. compare screenshots and iterate using actual visual differences

This is more useful than blindly asking a model to “copy this UI”, because it creates a structured loop that can be repeated.

## Installation

### Install into Codex skills

Clone this repository into your local Codex skills directory.

Windows PowerShell:

```powershell
git clone https://github.com/ccbili30-collab/draw-imagen-ui.git "$HOME\.codex\skills\draw-imagen-ui"
```

macOS/Linux:

```bash
git clone https://github.com/ccbili30-collab/draw-imagen-ui.git ~/.codex/skills/draw-imagen-ui
```

If you already have the folder locally, you can copy it directly instead of cloning.

Windows PowerShell:

```powershell
Copy-Item -LiteralPath ".\draw-imagen-ui" -Destination "$HOME\.codex\skills\draw-imagen-ui" -Recurse -Force
```

macOS/Linux:

```bash
mkdir -p ~/.codex/skills
cp -R ./draw-imagen-ui ~/.codex/skills/draw-imagen-ui
```

## Requirements

### Minimum

- a Codex-like agent environment that supports skill folders with `SKILL.md`
- Python 3

### Image backend options

This repository supports two backend paths:

1. `codex`
2. `zenmux`

### Codex backend

This repository can use `codex-imagen2` as a local helper inside Codex.

When `--provider codex` is used, `scripts/generate_image.py` expects this script to exist:

```text
~/.codex/skills/codex-imagen2/scripts/codex_imagen2.py
```

So in practice, if you want the local `--provider codex` helper path, install the `codex-imagen2` skill separately.

### ZenMux backend

When `--provider zenmux` is used, the script looks for `ZENMUX_API_KEY` in this order:

1. environment variable `ZENMUX_API_KEY`
2. `.env.local` in the current directory or a parent directory
3. `~/.config/see/api_key`

### Python dependencies

The scripts rely on:

- `google-genai`
- `pillow`

On Bash-compatible systems, `scripts/ask_draw.sh` auto-creates a virtual environment and installs missing dependencies.

On Windows, install them manually if needed:

```powershell
python -m pip install --upgrade google-genai pillow
```

## How To Use The Skill In Codex

After installing the folder into your skills directory, trigger it with requests such as:

- `帮我设计一个写作产品的移动端个人主页`
- `Recreate this dashboard screenshot into React`
- `Keep the sidebar and top bar, redesign only the center panel`
- `Turn this hero visual into a clean asset`
- `先把这个参考图做成可测量坐标，再开始还原`

The expected behavior is:

1. the agent reads `SKILL.md`
2. it identifies the target stack or output format
3. it builds a measurable visual spec
4. it reconstructs or generates using the right mode
5. it compares and iterates

## Official-First Recommendation

If your environment already exposes official image generation, use that first.

Examples:

- a built-in image generation tool in the app/runtime
- direct use of OpenAI `Responses API` image generation
- direct use of the official OpenAI `Images API`

Use this repository's scripts when you specifically need:

- a reusable local wrapper
- reference-image CLI flows
- API/proxy debugging
- OpenAI-compatible routing through your Codex config

## Core Concepts

### 1. Measure Before Coding

For screenshot reconstruction, this skill does not want the agent to guess component sizes from vibes.

Instead, it pushes the agent to define:

- reference image size
- target viewport
- percentage-based coordinates
- key bounding boxes
- first-viewport fit

This makes iteration concrete.

Instead of saying:

```text
the panel feels too tall
```

you can say:

```text
reference panel: 28vh
candidate panel: 41vh
```

That is much easier to fix.

### 2. Code vs Asset Boundaries

This skill strongly prefers code-native UI for:

- layout
- text
- buttons
- controls
- basic gradients
- simple borders
- responsive behavior

It prefers assets for:

- complex illustrations
- textured decorative backgrounds
- glass or 3D visual blocks
- ornamental product panels
- hard visual regions that would be brittle in CSS

This avoids the two worst failure modes:

- trying to code impossible visual detail by hand
- flattening the whole page into one fake screenshot background

### 3. Content Authenticity

A generated screenshot may contain text that looks plausible but is not real product data.

This skill encourages agents to classify visible content as:

- real app data
- approved fixture/mock data
- reference-only text
- empty/missing state

That matters when reconstructing real product screens.

## Generation Modes

The scripts expose several useful modes.

### `normal`

Use this when you want a fresh UI mockup from a brief.

### `replicate`

Use this when you want to recreate a screenshot or approved mockup as closely as possible.

### `frame-lock`

Use this when the first reference image should remain visually stable.

Examples:

- sidebar
- top navigation
- app shell
- persistent branded chrome

Only the inner content area should change.

### `asset-redraw`

Use this when you want a standalone visual asset rather than a full UI screen.

Examples:

- hero illustration
- logo row
- textured card plate
- decorative panel

## Command Line Usage

### Windows PowerShell

Basic generation:

```powershell
scripts\ask_draw.ps1 --provider codex --type wide --name "dashboard" --prompt "Design a finance dashboard for creators."
```

Reference recreation:

```powershell
scripts\ask_draw.ps1 `
  --provider codex `
  --mode replicate `
  --frame "C:\path\reference.png" `
  --type wide `
  --name "dashboard-replica" `
  --prompt "Recreate this UI screen closely."
```

Frame-locked redesign:

```powershell
scripts\ask_draw.ps1 `
  --provider codex `
  --mode frame-lock `
  --frame "C:\path\app-shell.png" `
  --type wide `
  --name "content-redesign" `
  --prompt "Keep the shell. Redesign only the content area for campaign analytics."
```

ZenMux fallback:

```powershell
scripts\ask_draw.ps1 `
  --provider zenmux `
  --mode normal `
  --type portrait `
  --name "profile-screen" `
  --prompt "Design a modern mobile profile page for a writing app."
```

### Bash

Basic generation:

```bash
scripts/ask_draw.sh --provider codex --type wide --name dashboard --prompt "Design a finance dashboard for creators."
```

Reference recreation:

```bash
scripts/ask_draw.sh \
  --provider codex \
  --mode replicate \
  --frame /path/reference.png \
  --type wide \
  --name dashboard-replica \
  --prompt "Recreate this UI screen closely."
```

## Important Flags

| Flag | Meaning | Default |
|------|---------|---------|
| `--provider` | `codex` or `zenmux` | `codex` |
| `--mode` | `normal`, `replicate`, `frame-lock`, `asset-redraw` | `normal` |
| `--type` | aspect ratio preset | `wide` |
| `--prompt` | prompt text | required |
| `--frame` | convenience alias for the first reference image | none |
| `--ref` | additional reference image, repeatable | none |
| `--name` | output base name | auto |
| `-o`, `--output` | explicit output path | auto |

### Aspect Ratio Presets

| `--type` | Ratio | Typical Use |
|----------|-------|-------------|
| `wide` | 16:9 | desktop screens |
| `classic` | 4:3 | dashboards and dense layouts |
| `square` | 1:1 | cards, modals, thumbnails |
| `portrait` | 3:4 | mobile UI |
| `ultrawide` | 21:9 | wide app scenes |

## Output

`scripts/generate_image.py` writes:

- the generated image
- a sidecar metadata JSON file

Typical output:

```text
output_path=/path/to/output.png
metadata_path=/path/to/output.png.json
```

The metadata file records:

- created time
- prompt
- raw prompt
- reference list
- provider
- mode
- model
- output path

## Reconstruction Workflow

This is where the skill becomes much more than a prompt wrapper.

### Step 1: Build A Measurable Spec

Before implementation, convert the reference image into:

- a coordinate system
- percentage-based bounding boxes
- a viewport-fit plan

This helps avoid overgrown cards, oversized spacing, and misleading “looks similar” reasoning.

### Step 2: Rebuild The Screen In Code

Use real code for:

- layout
- typography
- controls
- semantics
- responsive behavior

Do not cheat by dropping the whole screenshot into a background unless the user explicitly wants a disposable mockup.

### Step 3: Fill Hard Regions With Assets

When a region is too visually complex, regenerate it as an asset and place it back into the page.

### Step 4: Compare Against The Reference

Use `scripts/compare_mockup.py`:

```powershell
python .\scripts\compare_mockup.py `
  --reference "D:\ref\screen.png" `
  --candidate "D:\shots\candidate.png" `
  --out-dir "D:\shots\compare" `
  --prefix screen
```

This produces:

- normalized candidate
- diff image
- heatmap
- metrics JSON

Use those outputs to drive the next correction pass.

## Asset Cleanup

Use `scripts/prepare_image_asset.py` to:

- trim padding
- remove white backgrounds
- key out green-screen backgrounds
- reduce green spill
- tighten alpha edges

White-background cleanup example:

```powershell
python .\scripts\prepare_image_asset.py `
  ".\vendor-logo-white.png" `
  ".\vendor-logo-alpha.png" `
  --alpha `
  --threshold 248 `
  --feather 10 `
  --padding 16
```

Green-screen cleanup example:

```powershell
python .\scripts\prepare_image_asset.py `
  ".\input-green.png" `
  ".\output-alpha.png" `
  --key-color "#00ff00" `
  --key-threshold 62 `
  --feather 54 `
  --despill `
  --edge-contract 1 `
  --padding 10
```

## Reference Documents

### `references/software-reconstruction.md`

Use this when reconstructing into a real app codebase such as:

- React
- Next.js
- Vue
- Svelte
- Electron
- Tauri

### `references/html-reconstruction.md`

Use this when the target is standalone HTML or a disposable prototype rather than an existing app.

## Good Usage Patterns

### Use a clean frame when you want consistent chrome

If the app shell should stay stable, provide a screenshot where:

- sidebar is visible
- top navigation is visible
- content area is mostly blank

That gives the model a stable frame without contaminating the content area too much.

### Keep prompts business-focused

Good prompts describe:

- what the page is for
- who it is for
- what information/actions it should contain

Better prompt:

```text
Design a creator analytics dashboard with monthly revenue, campaign status cards, recent invoices, and a compact activity stream.
```

Weaker prompt:

```text
Use 3 columns, 24px gap, 16px radius, chart on the left, cards on the right.
```

Use the visual measurement system for reconstruction, not as the primary image-generation prompt.

### Use concrete example data

Concrete sample content often improves realism:

- `2.3M monthly listeners`
- `14 campaigns active`
- `next payout: Jun 20`

## Known Assumptions

- `--provider codex` assumes `codex-imagen2` is installed separately.
- `ask_draw.sh` bootstraps Python dependencies; `ask_draw.ps1` does not.
- This repository is optimized for local agent workflows rather than a hosted product.

## License

MIT
