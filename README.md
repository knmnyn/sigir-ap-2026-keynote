# SIGIR-AP 2026 keynote

<p align="center">
  <a href="https://knmnyn.github.io/sigir-ap-2026-keynote/">
    <img src="https://img.shields.io/badge/%E2%96%B6_View_keynote_slides-153A75?style=for-the-badge&amp;labelColor=DD7921" alt="View keynote slides" height="48">
  </a>
</p>

“Fact Checking is Dead — Long Live Fact Checking,” by Min-Yen Kan. An interactive keynote for **Monday, 14 December 2026, Singapore**, authored in Quarto Reveal.js with SOCUG Light styling and chalkboard annotations. The current delivery target is **35 minutes**, including audience polls.

The full deck is published at [GitHub Pages](https://knmnyn.github.io/sigir-ap-2026-keynote/). Edit [index.qmd](index.qmd) as the canonical source. A supplied PDF export is stored as [keynote.pdf](keynote.pdf); recent changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Working files

- `local/notes/outline.md`: develop the argument, timing, and audience interactions here first.
- `local/notes/HANDOFF.md`: local context for agents sharing this checkout, including Manus.
- `title-slide.qmd`: the separately requested sample cover, rendered with `quarto render title-slide.qmd`.
- `cover-styles.qmd`: three requested alternatives: Quiet corner, Reading rail, and Resource footer. Render with `quarto render cover-styles.qmd`.
- `includes/keynote-cover.qmd`: the current shared cover, author affiliations, and slide/participation QR links.
- `includes/cover-details.qmd`: details used by the alternative cover designs.
- `index.qmd`: canonical keynote source, research citations, polls, reveals, and contributor credits.
- `keynote.pdf`: supplied PDF export snapshot; it is not regenerated automatically by the HTML build or Pages workflow.
- `CHANGELOG.md`: public changes to the deck and delivery setup.
- `_quarto.yml`: Reveal.js settings, 1600 × 900 canvas, and chalkboard configuration.
- `styles/socug-light.scss`: shared presentation theme.
- `local/annotations/`: optional saved chalkboard drawing files.

## Workflow

1. Edit `index.qmd`, preserving the current argument and interaction plan within the 35-minute target.
2. Prefer simple Markdown. Use `.source-citation` for visible research references and the shared image-credit attributes for figures.
3. Keep speaker notes limited to Poll Everywhere links and operational instructions. Keep research, planning, and delivery notes under ignored `local/`.
4. Render and review changed slides, including all reveal states and annotation controls. Main-deck rendering and review are authorized.

Use Quarto 1.10.18, matching the GitHub Actions build:

```sh
quarto render index.qmd
python3 -m http.server 8767 --bind 127.0.0.1 --directory _site
```

Open [the local deck](http://127.0.0.1:8767/). After edits, render again and refresh the browser. Stop the server with `Ctrl+C`.

For automatic rebuilding, use `quarto preview index.qmd --port 8767` instead of the static server.

The main deck will render to `_site/index.html`. The sample renders to `_site/title-slide.html`. Serve or distribute the **whole `_site/` directory**, including each HTML file's supporting `_files/` directory and `assets/`. Chalkboard requires external supporting files, so resource embedding is disabled.

## Build and publish with GitHub Pages

The workflow in [`.github/workflows/publish.yml`](.github/workflows/publish.yml) installs Quarto 1.10.18, renders **`index.qmd`**, and publishes `_site/` with its supporting assets. `DECK_SOURCE` is already set to `index.qmd`. The separate cover designs remain local preview options.

One-time setup on GitHub:

1. Open this repository’s **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **GitHub Actions**.
3. Push the presentation source to `main`, or open **Actions → Publish keynote to GitHub Pages → Run workflow**.
4. Open the deployment URL shown by the successful run. With the default project domain it should be `https://knmnyn.github.io/sigir-ap-2026-keynote/`.

To update the hosted deck, commit the source, styles, and required public assets, then push to `main`. A successful Actions run rebuilds and deploys the full deck. Do not commit generated HTML or maintain a `gh-pages` branch. Prefix commits with `OpenAI (via Min): `; Manus commits use `Manus AI (via Min): `. The supplied `keynote.pdf` is a repository download, separate from this HTML deployment.

GitHub Actions starts from committed source, so the Git-ignored `local/` directories never enter its checkout. Do not add private material to presentation source or its speaker notes: rendered speaker notes are visible in the public HTML.

References: [Quarto on GitHub Pages](https://quarto.org/docs/publishing/github-pages.html), [GitHub Pages custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).

## Live polls and timers

The opening poll is followed by three structured audience exercises:

| Exercise | Format | Evidence reveal |
| --- | --- | --- |
| Q1: What do misinformation laws protect? | Ranking | Report Figure 5 |
| Q2: Whom do misinformation laws target? | Ranking | Report Figure 6 and governance comparison |
| Q3: What remains when the chatbot is gone? | Multiple choice | Chatbot study Figure 4 |

Each exercise has a prompt, live results with a **30-second timer**, and a research-evidence slide. The results iframes use Poll Everywhere public charts and require internet; “Open live results” links provide a fallback.

Click **Start timer** on the results slide. The control supports Pause/Resume and pauses automatically on slide exit. At zero, a short chime sounds when browser audio is available and **Reveal figure** or **Reveal evidence** appears. Click it to advance; the timer never advances the slide automatically. **Restart timer** starts another 30 seconds.

Activate/unlock the activity in Poll Everywhere before collecting responses and lock it when voting ends. The local timer does not change poll state. Presenter links and the runbook stay in `local/notes/protected-interests-ranking.md`.

The timer interaction follows the local CP4285 `cp-timer.html` pattern, adapted to SOCUG Light. Declare a timer with a Markdown `.countdown-timer` div and `data-seconds`; `includes/activity-timer.html` supplies the ring and controls.

## Annotation controls

| Key | Action |
| --- | --- |
| `C` | Toggle drawing over the current slide |
| `B` | Toggle a separate chalkboard |
| `X` / `Y` | Cycle drawing colors forward / backward |
| `D` | Download drawings as `chalkboard.json` |
| `Delete` | Clear drawings on the current slide |
| `Backspace` | Reset all drawings |
| `S` | Open speaker view |
| `F` | Toggle fullscreen |
| `M` | Open the slide menu |

Choose a bright pen color for the navy slides. Right-drag to erase. Export drawings with `D` before ending a session. Do not rely on browser storage as a backup.

To reuse drawings, save the download as `local/annotations/keynote.json`, uncomment `src` in `_quarto.yml`, and render again when rendering is authorized. The annotation file refers to slide and fragment positions, so export a fresh version after structural changes and check alignment. Remove `src` to start without loading saved drawings.

See [Quarto’s chalkboard documentation](https://quarto.org/docs/presentations/revealjs/presenting.html#chalkboard) for controls and restoration.

## Presentation links and cover options

- Slides: [soc-n.us/knmnyn-sigir-ap-keynote](https://soc-n.us/knmnyn-sigir-ap-keynote)
- Video: [soc-n.us/knmnyn-sigir-ap-keynote-video](https://soc-n.us/knmnyn-sigir-ap-keynote-video)

The video alias temporarily opens the deck and can be updated when a recording is available. The slide link has a QR code; the video URL is text-only. The slide-access QR uses navy modules with orange finder corners. Poll Everywhere uses a separate shared QR for [pollev.com/knmnyn](https://pollev.com/knmnyn), with **orange modules and navy finder corners**. Preserve the white quiet zones when resizing either code.

The presentation date is set in `_quarto.yml` and shown by the shared header. The cover omits the redundant date.

The current sample and main deck share `includes/keynote-cover.qmd` and `styles/keynote-cover.scss`, with slide and Poll Everywhere QR codes. The earlier **Quiet corner**, **Reading rail**, and **Resource footer** proposals remain separately available in `cover-styles.qmd`; they do not control the current cover.

The master header and logo use relative coordinates inside a fitted 16:9 frame. Shared geometry and effect defaults are defined once in `styles/socug-light.scss`. The VGA font is loaded through `styles/fonts.css` so its URL is independent of Quarto’s generated theme path.

## Muted image backgrounds

Add `.muted-background` and Quarto's native `background-image` attribute to a slide heading. Optional parameters:

| Parameter | Default | Meaning |
| --- | --- | --- |
| `data-bg-overlay` | `0.82` | White overlay opacity, from `0` (clear image) to `1` (white) |
| `data-ken-burns` | `out` | `in`, `out`, or `none` |
| `data-kb-duration` | `30` | Motion duration in seconds; finishes and holds |
| `data-kb-scale` | `1.10` | Maximum image scale; `1.10` means 110% |
| `data-kb-origin` | `50% 50%` | Zoom focal point: horizontal and vertical percentages |
| `data-bg-caption` | none | Caption text, shown verbatim in a rounded panel at bottom right |
| `data-bg-caption-href` | none | Optional website or slide URL linked from the caption text itself |
| `data-bg-caption-link` | none | Optional `#/slide-id` or HTTPS prompt link beside the caption |
| `data-bg-caption-alpha` | `0.85` | White caption-panel opacity, from `0` to `1` |

For example:

```markdown
## Title {.muted-background background-image="assets/gyroscope-storm-bridge.png" data-bg-overlay="0.82" data-ken-burns="out" data-kb-duration="30" data-kb-scale="1.10" data-kb-origin="35% 50%" data-bg-caption="Image: Nano Banana 3" data-bg-caption-link="#/ai-image-generation-prompts" data-bg-caption-alpha="0.85"}
```

Background-effect defaults live in the SCSS master tokens; JavaScript only applies per-slide overrides. The gyroscope uses 110% → 100% zoom.

Use native `background-position` to adjust the initial crop. Motion starts on slide entry, runs once and restarts on re-entry. Reduced-motion preferences and print output disable movement. The overlay stays still while only the background image moves.

The uncounted **AI Image Generation Prompts** appendix slide is a shared registry. Add one Markdown table row per generated image; each slide name links back to its main slide, and each prompt link opens the full prompt asset. Slide names receive an automatic square-bracketed number, such as `[4] The Information Gyroscope`, matching presentation numbering and excluding hidden/uncounted slides. Do not type the number into the source. All columns are left-aligned.

```markdown
## AI Image Generation Prompts {#ai-image-generation-prompts .background-source visibility=uncounted}

| Slide | Generator | Prompt |
| :--- | :--- | :--- |
| [Slide title](#source-slide) | Generator name | [View prompt](assets/prompts/image-prompt.txt) |
```

Keep supplied prompts verbatim under `assets/prompts/` when intended for publication. Point each image caption at `data-bg-caption-link="#/ai-image-generation-prompts"`. The shared `.background-caption` class is the image-credit style for both foreground and background images. Foreground-image slides use the same caption attributes without adding `.muted-background`.

## Compact research citations

Use a Markdown `.source-citation` block for a linked research citation at bottom left. It shares the image-credit panel styling, while image credits remain at bottom right. Use only the lead author plus `et al.`, year, abbreviated title in quotation marks, and abbreviated venue in italics. Keep full bibliographic details in References when needed.

```markdown
::: {.source-citation}
[Bakshy et al. (2015). “Exposure to diverse news.” *Science*.](https://gregoryeady.com/SocialMediaDataCourse/assets/readings/Echo_Chambers/Bakshy,%20Eytan%20et%20al.%20-%202015%20-%20Exposure%20to%20Ideologically%20Diverse%20News%20and%20Opinion%20on%20Facebook.pdf#page=2)
:::
```

## Design references

SOCUG Light supplies the white `#FFFFFF` background, navy `#153A75` text, Century Gothic typography, orange `#DD7921` accent, and NUS Computing branding. `assets/nus-computing-transparent.png` is the unmodified transparent colour logo from the NUS School of Computing template, with its proportions preserved. The header scales within a fitted 16:9 frame (14px at 1600×900). It has three regions: section name and slide-progress circles at left; SIGIR AP – Singapore (14 Dec 2026) centred; and the dynamic slide counter at right. Equal-width outer columns keep the merged event label centred on the slide. The breadcrumb shows only the Markdown section (`#`) name; slide (`##`) titles appear in circle tooltips, and section links are clickable. Circle diameter is 0.571429em of the header font (8px at 1600×900), scaling with the display. Slide circles show completed slides filled grey, the current slide filled white with a slate border, and upcoming slides open; circles link to slides in the current section. The breadcrumb group is left-aligned, with a fixed proportional section-name slot so the circles keep the same starting position across sections. Hidden and uncounted slides are excluded. The section-name slot is 8% of the frame width, and the logo is 22.5% wide on a separate row below the header. Century Gothic falls back to Arial or Helvetica when unavailable.

The local CP4285 slides inform the 1600 × 900 Reveal.js canvas, layered SCSS theme, speaker notes, and chalkboard workflow. This keynote takes its palette and branding from SOCUG Light while retaining its own content conventions.

The general Presentations guidelines govern writing, sources, layout, and visual review. SOCUG Light governs the specific visual style. Quarto in this repository is the requested authoring format and destination.

## Local-only working material

The following directories exist **only in the local checkout** and are excluded from Git by `/local/` in `.gitignore`. They will not appear in GitHub, a fresh clone, or a Git backup of this repository:

| Directory | Local contents |
| --- | --- |
| `local/notes/` | Working outline, literature summaries, planning and discussion notes |
| `local/references/` | Downloaded papers, extracted text, and source records |
| `local/annotations/` | Saved chalkboard drawings and session backups |
| `local/build/` | Temporary checks and local review scripts |
| `local/poll-prototype/` | Local polling prototypes |
| `local/contributors-four-paper-update/` | Manus contributor research, source records, and the separate candidate retained after integration |

Suggested note files are `local/notes/outline.md`, `bibliography-review.md`, `conference-style.md`, and `HANDOFF.md`. Share the complete local directory directly with Manus if those notes are needed; a public Git clone will not include them.

Public presentation source, theme, branding assets, and this README stay outside `local/`. Do not force-add files from `local/`, copy working notes into public files, or place private content in public slide speaker notes. Keep a separate local backup if needed. Restoring drawings through `chalkboard.src` includes them in the rendered deck, so enable that only when those drawings are intended for the presentation.

## Current working deck and Manus handover

The canonical keynote is `index.qmd`. Read the local handoff before editing a shared checkout, inspect `git status`, and preserve current user and agent changes. The deck covers Introduction, Governance, Dual-Use Technology, Human in the Loop, and Conclusion. Reference and prompt-appendix slides are uncounted.

The uncounted credits slide appears immediately before References. Its contributor content is authored directly in `index.qmd` using Markdown containers and linked portraits, with scoped styling in `styles/igyro-credits.scss`. The two-column conclusion lists **80 contributors**, with **15 project PIs and 65 coauthors**. The right column displays **71 photographic portraits and nine shared navy avatars** where a portrait could not be verified. Names appear on hover or keyboard focus, and portraits link to profiles. The left column holds the closing takeaways, AI disclosure, slides QR, slide/video shortlinks, and reuse licence. Five click stages reveal the three takeaways, the disclosure/resources together, then the portraits. Additional scoped layout and interaction rules live in `styles/conclusion.scss` and `styles/igyro-credits-interactions.scss`. Identity and portrait-source records stay under Git-ignored `local/notes/igyro-credits/`; do not publish those working notes.

Preserve the latest body slides and Poll Everywhere links in future edits. Keep GitHub Pages targeting `index.qmd`. The detailed handover and validation records are in Git-ignored `local/notes/HANDOFF.md` on this shared local checkout; they are absent from a public clone.

## Automatic section route maps

Level 1 (`#`) section dividers display a vertical route map generated from the deck headings. The current section is enlarged and orange, completed sections have filled circles, and future sections have open circles. Labels link to their sections. The title cover is excluded. Add, rename, or reorder Level 1 headings and render or refresh Quarto preview to update all maps automatically; there is no separate outline list to maintain.

Sections marked `{visibility=hidden}` are omitted from the route. Sections marked `{visibility=uncounted}` remain visible with dashed circles and connectors and do not affect the slide counter. This also applies to References and Appendix. The behaviour lives with the existing navigation helper; the original headings remain accessible and continue to supply section names to the header.

To name the opening section without adding a divider, add `data-section-title="Introduction"` to the existing cover heading. Optionally set `data-section-start="this-is-a-participatory-keynote"` to make its route link open the first content slide. This labels the opening breadcrumbs and adds the section to all route maps while preserving the cover title and slide count.

## Closing sequence and reveals

- The governance/technology and conclusion section dividers use `.section-route-split`: navigation stays on the left, and the two orange statements reveal separately on the right.
- The full-bleed DRIVE framework has two red outline reveals: the platform/industry row, then the first three prior-knowledge cells. Edit their SVG `x`, `y`, `width`, and `height` in `index.qmd`, using the artwork’s 3200 × 1800 coordinates.
- The blue limit interlude shows the limit notation initially and reveals “= trust” on click.
- The opening-question reprise precedes “The Future is Centaurian.” The latter uses the supplied Nano Banana image with a 30-second zoom-out and an exact prompt in the shared appendix.
- Manual reveals use Markdown `.fragment` containers. `data-fragment-index="0"`, `"1"`, and so on control their order. Timed poem reveals use `includes/automatic-fragments.html`; do not add automatic timing to ordinary click reveals.

## Reflection reveals

Use `.keybox .thinkbox .fragment` together for a reflection question that appears on a manual advance. The shared theme supplies the border-overlapping “🤔 To Think About” label; do not repeat it in the question text. Reserve clearance above the box and below the body content.

## Reuse

Original keynote text and original slide artwork are available under [CC BY 4.0](LICENSE.md), credited to Min-Yen Kan. Credited third-party material retains its own rights and terms. The conclusion slide links to this repository for reuse.

Use `.keybox .ai-disclosure` for an AI assistance disclosure. Its border-overlapping “🤖 AI Disclosure” label and body text align right, mirroring the left-aligned reflection label. The conclusion places it above the slides QR panel.

Both labels use small caps with full-sized initial capitals and an opaque backing that masks the top border beneath the text.
