# Breakpoints and testing evidence

Prepared by Codex on 28 October 2026. This is an AI-authored technical record, not a student reflection or a claim of unaided work.

## Implemented choices

- **640 px:** Gallery and Contact become two columns so each card has approximately 288 px before its internal padding; Gallery captions fit in the captured 640 px preview, while the 320 px view uses one column.
- **720 px:** The brand and four navigation labels may share a row, and About may use two columns; the 768 px view visibly has room for both, while the narrow view keeps the brand above navigation.
- **960 px:** Home may place its large heading beside the photograph; the 768 px view deliberately stays stacked and the 1440 px view shows the full heading and photo side by side without visible overlap.

These thresholds are design choices informed by content, not uniquely proven failure points. Safari's displayed 720 and 960 px boundary previews appeared to retain narrower layouts; nearby 724 and 964 px previews changed layout. Effective viewport and matchMedia values were not successfully captured, so exact boundary activation remains unverified. The earlier 761 px discrepancy is likewise unresolved. Do not infer a CSS defect solely from those preview fields.

## AI challenges and evidence-based responses

**Why not use one breakpoint for every section?** Gallery captions need less horizontal space than the large Home heading. Gallery is two columns at 768 px, while Home remains stacked; see after-gallery-768.png and after-home-768.png.

**What proves 640 px is the only correct point for two cards?** Nothing proves uniqueness. The 640 px preview shows readable wrapped captions without visible clipping. Alternative widths are valid if tested against the same content.

**Did the original Home layout actually fail at 768 px?** No overlap was reproduced. before-home-768.png shows a compact but functional layout. The later stacked layout is a design preference and a larger text area, not a verified bug fix.

**Are exact breakpoint boundaries proven?** No. Safari's nominal boundary fields produced discrepancies. A follow-up should record innerWidth and matchMedia at each threshold and one pixel either side, with a reload.

**What about long content, zoom, and reduced motion?** Long text can wrap and grid children can shrink. All four pages were visually checked at 320, 768, and 1440 px, but arbitrary replacement text and 200% text zoom were not tested. Reduced-motion support is verified in CSS source, not through an OS preference toggle.

## Implementation and history

The source already used Flexbox, Grid, and viewport tags. This update changes layouts to mobile-first, adds three width queries, allows long text to wrap, gives navigation/buttons a 44 px minimum height, and adds 150 ms colour transitions disabled by the reduced-motion query.

The submitted repository preserves original commit 2947436. Two new, honestly labelled commits were made in the submission copy: 636e721 snapshots the supplied pre-update portfolio, and 0b319dd contains the responsive update. They were created during packaging and are not historical student milestones. Existing staging in Downloads was not committed or reset. The original four milestone commits were not fabricated.

## Scope and limitations

The screenshots were captured in Safari Responsive Design Mode from local files. Width labels show 320, 768, and 1440; display scaling varies and pixel ratio is 2x. Main before/after Home pairs use a height of 1800. These are visible browser screenshots, not automated full-page overflow measurements. Before views were captured after implementation from the exact stylesheet backed up before editing, with the same HTML and assets.

No file was uploaded to the school portal or pushed to GitHub. Retain the complete chat export separately for the full AI interaction log. Any required student reflection, personal hypotheses, and signed disclosure must be reviewed and completed by the student; this record does not impersonate those statements.
