# Repository instructions

- Prefix Manus Git commit messages with `Manus AI (via Min): `. Other agents retain `OpenAI (via Min): ` unless the user instructs otherwise.
- This is a 45-minute interactive SIGIR-AP keynote authored in Quarto Reveal.js.
- Use the corrected presentation date: Monday, 14 December 2026, Singapore.
- Current phase: develop `local/notes/outline.md` with the user. The supplied keynote is “Fact Checking is Dead — Long Live Fact Checking,” by Min-Yen Kan.
- Do not draft slide content, render, or preview slides until the user agrees the outline.
- Exceptions explicitly requested by the user: render `title-slide.qmd` as a sample cover and `cover-styles.qmd` as three alternative cover designs. This does not authorize rendering or drafting the remaining deck.
- Apply the general Presentations guidelines for narrative, writing, sources, layout, and review. Apply SOCUG Light for specific style constraints.
- Prefer simple Markdown over HTML when authoring slides; use HTML only when needed for a layout or behavior that Markdown cannot express cleanly.
- Use the shared `.background-caption` image-credit class for all image credits, including foreground images. Set `data-bg-caption` and `data-bg-caption-link` on the slide heading to generate the standard caption and prompt link. Keep generated-image prompts in the shared appendix registry.
- Use `.source-citation` for compact research citations at bottom left, styled like image credits: Lead author et al. (year). “Abbreviated title.” *Abbreviated venue*. Link to the source, with a page/figure anchor where useful. Keep image credits at bottom right.
- For still-image slide backgrounds, prefer a Ken Burns effect: a slow zoom in or zoom out.
- Use the local CP4285 slides as a reference for Quarto structure and annotation delivery, without importing course-specific content requirements.
- Keep chalkboard enabled and `embed-resources: false`. When rendered output is delivered, include its supporting asset directory.
- Budget interaction instructions, audience response, synthesis, and transitions within the 45-minute plan. Confirm whether closing Q&A shares that slot when developing the outline.

- Keep working notes, outlines, literature summaries, downloaded references, and annotation backups under Git-ignored `local/`. Never force-add them or copy private research notes into public slide notes. The README documents the local-only directories.
- This checkout may be shared with a Manus agent. Read `local/notes/HANDOFF.md` when available for current context. It is intentionally absent from a fresh public clone.
- Before editing, inspect Git status and read the current file. Preserve changes made by another agent. Coordinate overlapping work in the local handoff and do not overwrite or revert another agent's edits.
- GitHub Pages uses `.github/workflows/publish.yml`. Keep its build target at `title-slide.qmd` until the main outline is agreed and the remaining slides are ready.
- The keynote and video shortlinks are in `_quarto.yml`. The video link temporarily opens the same deck. Only the keynote link gets a QR code.

## Deferred bibliography cleanup

- Remind the user about this task when finalising the deck. No timed reminder is wanted. This is deferred work, not a request to reorder references now; any agent may complete it when requested.
- Sort the full bibliography lexicographically by author surname, with standard author/year/title tie-breaks. Ignore display prefixes such as `[iGyro]` when sorting and preserve their orange styling.
- Renumber the sorted references consecutively across all reference slides.
- Audit every body-slide research citation, including `.source-citation` blocks. Show the correct bibliography number and hyperlink it to the specific reference slide containing that entry. Preserve full source/DOI links in the bibliography.
- Recheck numbering, all citation targets, and reference-slide fit after sorting or redistributing entries. Keep a reference-to-slide mapping so later changes cannot silently leave stale links.
