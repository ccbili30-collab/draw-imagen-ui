---
name: draw-imagen-ui
description: >
  Draw Imagen UI: generate UI mockups, reconstruct screenshots into software, and fill hard visual regions with generated image assets.
  Use for UI design, image generation, screenshot-to-frontend replication, HTML/CSS reconstruction, landing pages, app screens, and visual assets.
  Trigger on requests to generate images, draw UI, design UI, create mockups, recreate screenshots as HTML/frontend code, or when another skill needs image generation.
  Prefer official image-generation routes first. Use app-native image tools or official OpenAI image generation when available. Use codex-imagen2 only as a general API/proxy fallback.
---

# Draw Imagen UI Skill

Prefer the official route first:

1. If the runtime has a built-in image generation tool, use that first.
2. If the user is building with official OpenAI APIs, prefer the official image-generation route:
   - the `Responses API` with the built-in `image_generation` tool
   - or the official `Images API`
3. Use `codex-imagen2` only when the user wants a local script, their own API/proxy path, debugging help, or the native image tool is unavailable.
4. Use ZenMux only when the user explicitly asks for it, when official/native routes fail, or when comparing provider behavior.

This skill is meant to be backend-flexible. It should not assume one specific helper skill is always installed.

## Required First Step For UI Replication

When reconstructing a screenshot, generated mockup, reference image, or approved UI preview into frontend code, do not begin by guessing component sizes. First convert the reference image into a measurable coordinate spec.

Create or infer a percentage Cartesian coordinate system. For human-readable UI replication, prefer an edge-ruler overlay instead of a full-screen dense grid:

- Horizontal axis: `x = 0..100vw`
- Vertical axis: `y = 0..100vh`
- Origin: top-left corner
- Default diagnostic overlay: 1% tick marks on the four edges, longer 5% ticks, and only 10% full-screen guide lines through the image body
- Use labels at 10% intervals and highlight the 50% axes
- Use a full-screen 1% grid only for machine measurement, small cropped regions, or when the user explicitly asks for it
- Large regions: express as percentage bounding boxes
- Small controls: express as tokens with min/max constraints
- Strokes, dividers, ECG lines, borders, and tiny symbols: keep as fixed thin values unless the reference clearly scales them

Record:

- Reference image size, such as `720x1600`
- Target viewport size, such as `437x898`
- Key element bboxes: `x1%`, `y1%`, `x2%`, `y2%`, `w%`, `h%`
- Layout budget: top bar, main panel, card band, side drawers, bottom dock, safe areas
- Scaling policy: which areas are percentage-based, token-based, fixed-pixel, or asset-based
- First-viewport fit: whether all reference elements that appear in the first viewport also fit in the implementation at the target viewport
- Content provenance: which text/data comes from real app state, approved fixture/mock data, or must remain empty

Recommended bbox table:

```text
reference: 720x1600
target: 437x898

element            x1%  y1%  x2%  y2%  notes
top-status-bar      4    3   96   10   compact shell area
main-text-panel     8   16   92   43   empty content marker only
card-band          10   48   90   63   cards must fit inside this band
composer-dock       5   80   95   95   clear bottom interaction zone
left-drawer         0    0   42  100   only when open
right-drawer       58    0  100  100   only when open
```

If possible, produce two diagnostic overlays before implementation:

- Reference image with the edge 1% ruler, 5% long ticks, 10% body lines, and bbox labels
- Current app screenshot with the same edge-ruler overlay and bbox labels

Use measurable differences to drive corrections. Prefer statements like `dock reference: 12vh; candidate: 23vh` or `card reference: 24vw x 11vh; candidate: 42vw x 18vh`. This prevents semantic component names such as "card", "panel", or "dock" from inflating the UI.

The edge-ruler overlay is the default because it preserves readability of dark glass UI, thin borders, ECG lines, text, and atmosphere while still allowing 1% precision from the image edges. Avoid covering the whole image with 1% interior grid lines unless the dense overlay is necessary; dense grids can hide the real component edges and lead to worse reconstruction decisions.

## Content Authenticity And Empty States

Do not treat generated screenshot text as real product data. Before implementation, classify visible content:

- Real app data: already present in state, API, registry, user profile, fixture contract, or user-approved source.
- Approved fixture/mock data: acceptable only when the user is explicitly asking to reproduce a mock or demo screen.
- Reference-only text: visual guidance from the generated image; do not persist it into business logic.
- Missing data: render the requested empty marker such as `无`, an empty state, or nothing, according to the product rule.

If the user says "没有就没有" or gives a similar rule, preserve empty states even when the reference image contains plausible sample content. Record the empty-state decision in the visual spec so later agents do not reintroduce fake content.

For profile, wallet, detail, feed, and account screens, be especially strict with IDs, dates, counts, bios, comments, transaction records, and user-generated text. These should not be invented unless the user explicitly marks the screen as fixture-only.

## Mobile Density Guardrail

For mobile UI replication, after the first screenshot pass verify the first viewport as a layout contract:

- Any element visible in the reference first viewport should be visible in the candidate first viewport unless intentionally moved behind scroll.
- If a bottom CTA, card group, or third feed item is clipped, reduce vertical rhythm before polishing colors.
- Compare section heights in `vh`, not just component names. Example: `profile form reference first viewport: save button bottom at 97vh; candidate: 104vh`.
- Prefer tightening row heights, image sizes, gaps, and padding before shrinking readable text.
- Do not accept "scrollable page" as an excuse when the reference shows the content fitting in one viewport.

This check prevents attractive but oversized cards, images, and text blocks from breaking mobile composition.

## UI Reconstruction Workflow

1. Identify the target app stack. For TypeScript, React, Next.js, Vue, Svelte, Electron, Tauri, or an existing frontend repo, read `references/software-reconstruction.md` before coding.
2. Build the coordinate spec from the reference image before implementation.
3. Classify content provenance and empty-state behavior before copying any text from the reference.
4. Decide what should be native UI and what should be generated or extracted bitmap assets.
5. Implement the layout using the coordinate spec and the existing app design system where possible.
6. Capture a candidate screenshot at the target viewport.
7. Compare the candidate against the same 1% grid and bbox table, including first-viewport fit.
8. Iterate on structure first, then typography, then texture, glow, and decorative details.

Static HTML is a fallback only when no app stack is available or the user explicitly asks for standalone HTML.

## Expo / React Native Web Notes

When the target is Expo, React Native, or React Native Web:

- Prefer real `View`, `Text`, `Pressable`, `ScrollView`, and `Image` components over web-only HTML primitives.
- Import local runtime assets through the project's existing `require(...)` or asset manifest pattern; do not assume Vite/Next-style image imports.
- Keep full icon libraries, rejected generations, and source references out of runtime `assets/` when the project has a separate `design-assets/` or reference folder.
- Use `npm.cmd` in Windows PowerShell when `npm.ps1` execution policy blocks scripts.
- For screenshot verification, Playwright's bundled browser may be missing. Try an installed browser channel such as `msedge` or `chrome` before asking to install browsers.
- If a secondary page should replace the first-level shell, hide the bottom navigation and verify the full target viewport, not only the embedded content area.

## Asset Strategy

Prefer code-native UI for:

- Layout regions
- Text
- Buttons and controls
- Simple borders
- Basic gradients
- Responsive behavior

Use generated or extracted bitmap assets for:

- Hard visual regions that are expensive or brittle in CSS
- Complex illustration
- Background atmosphere
- Decorative frames with nontrivial texture
- Symbols whose shape matters more than DOM semantics
- ECG/heartbeat lines or repeated ornaments when CSS/SVG reproduction is wasting time

When a symbol is important and repeated, turn it into a reusable asset or SVG instead of redrawing it differently in many components.

## Reference Image Strategy

Reference images strongly influence output. Choose the reference mode deliberately:

- No screenshot: generate freely from the brief.
- Clean frame screenshot: use when navigation, border, or shell layout must be preserved but content should not leak into the design.
- Full screenshot: use when the overall style must match closely and the content influence is acceptable.
- Multiple screens: process serially, one screen at a time, to keep visual consistency and avoid provider instability.

If the user says the UI should be a pure shell, do not invent content. Empty fields should use the user's requested empty marker.

## Prompt Construction

Keep prompts compact, usually under 800 Chinese characters or equivalent. Long prompts increase instability and disconnect risk.

Use concrete style and content constraints:

- Name the product/page and its primary function.
- Say which reference regions must remain stable.
- Provide real sample data when content is desired.
- Provide exact empty-content rules when content is not desired.
- Use HEX colors when color precision matters.
- Avoid over-specifying every pixel in image-generation prompts; use the coordinate spec for implementation instead.

Two useful prompt modes:

- Analogy mode for creative exploration: describe what the product should feel like.
- Checklist mode for stable implementation: list required information and constraints.

## Backend Preference

When choosing how to generate images:

- Official app-native image tool: first choice when available
- Official OpenAI image generation: preferred for API users
- `codex-imagen2`: local script fallback for OpenAI-compatible APIs and proxies
- ZenMux: optional fallback/provider comparison path

## Commands

Windows entry point:

```powershell
scripts\ask_draw.ps1 --provider codex --mode replicate --type wide --frame C:\path\reference.png --name screen --prompt "Recreate this UI screen closely."
```

Cross-platform entry point:

```bash
scripts/ask_draw.sh --provider codex --mode replicate --type wide --frame /path/reference.png --name screen --prompt "Recreate this UI screen closely."
```

Examples:

```bash
# No reference image
scripts/ask_draw.sh --provider codex --type wide --name "screen-name" --prompt "..."

# With a reference image
scripts/ask_draw.sh \
  --provider codex \
  --frame /path/to/reference.png \
  --type wide \
  --name "screen-name" \
  --prompt "..."
```

Successful script output includes:

```text
output_path=<path>
```

## Options

| Flag | Meaning | Default |
|------|---------|---------|
| `--provider` | `codex` or `zenmux` | `codex` |
| `--type` | `wide` 16:9, `square` 1:1, `portrait` 3:4, `classic` 4:3 | `wide` |
| `--prompt` | Prompt text | required |
| `--frame` | Primary reference image path | none |
| `--ref` | Extra reference image path, repeatable | none |
| `--name` | Output file name | auto |
| `-o` | Custom output directory | provider default |

For official or OpenAI-compatible API users, `codex` is the generic local-script path.

API key lookup for ZenMux, when used:

```text
ZENMUX_API_KEY environment variable -> .env.local from current directory upward -> ~/.config/see/api_key
```
