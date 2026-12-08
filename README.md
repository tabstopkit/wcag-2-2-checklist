# WCAG 2.2 AA audit checklist (EN 301 549 V4.1.1 clause references)

A free, open checklist of the 55 WCAG 2.2 success criteria at Level A (31) and Level AA (24), each with a short plain-English check and the matching EN 301 549 V4.1.1 clause. The six criteria that are new in WCAG 2.2 at Level A or AA are flagged. Use it as the outline of a WCAG 2.2 audit. The same list is available as `checklist.csv`, with empty "Result" and "Notes" columns to fill in.

## How to use

1. Choose a sample of pages and templates, and write down which ones. Test them, not only the home page.
2. For each row record Pass, Fail, Not applicable or Not tested in the "Result" column of `checklist.csv`, with a note of the page and what you saw.
3. Combine a few automated checks with manual tests: keyboard-only use, zoom to 200% and 400%, and a screen reader. Automated tools cannot decide many of these criteria.
4. For every failure, log the page, the criterion, who is affected and a fix.
5. Read the full success criterion, including its exceptions, before you record a result. The checks below are short summaries, not the W3C wording.

## The checklist

New in 2.2: 2.4.11, 2.5.7, 2.5.8, 3.2.6, 3.3.7 and 3.3.8.

| SC | Name | Level | New in 2.2 | EN 301 549 V4.1.1 clause | Plain-English check |
|---|---|---|---|---|---|
| 1.1.1 | Non-text Content | A |  | 9.1.1.1 | Every image, icon and other non-text item has a text alternative that serves the same purpose, or is marked as decorative. |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A |  | 9.1.2.1 | Prerecorded audio-only content has a text transcript. Silent video has a transcript or an audio track. |
| 1.2.2 | Captions (Prerecorded) | A |  | 9.1.2.2 | Prerecorded video with sound has synchronised captions. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A |  | 9.1.2.3 | Prerecorded video has an audio description or a full text alternative for what is shown. |
| 1.2.4 | Captions (Live) | AA |  | 9.1.2.4 | Live video with sound has real-time captions. |
| 1.2.5 | Audio Description (Prerecorded) | AA |  | 9.1.2.5 | Prerecorded video has an audio description track that covers important visual information. |
| 1.3.1 | Info and Relationships | A |  | 9.1.3.1 | Structure shown visually (headings, lists, tables, form groups) is also present in the code. |
| 1.3.2 | Meaningful Sequence | A |  | 9.1.3.2 | The reading order in the code matches the visual order and keeps the content meaningful. |
| 1.3.3 | Sensory Characteristics | A |  | 9.1.3.3 | Instructions do not rely only on shape, size, position or sound to be understood. |
| 1.3.4 | Orientation | AA |  | 9.1.3.4 | The content works in both portrait and landscape unless one orientation is essential. |
| 1.3.5 | Identify Input Purpose | AA |  | 9.1.3.5 | Form fields that collect personal data have the right autocomplete attribute. |
| 1.4.1 | Use of Color | A |  | 9.1.4.1 | Colour is not the only way to show information, errors, links or states. |
| 1.4.2 | Audio Control | A |  | 9.1.4.2 | Audio that plays automatically for more than 3 seconds can be paused, stopped or muted. |
| 1.4.3 | Contrast (Minimum) | AA |  | 9.1.4.3 | Text has at least 4.5:1 contrast with its background (3:1 for large text). |
| 1.4.4 | Resize Text | AA |  | 9.1.4.4 | Text can be enlarged to 200% without losing content or function. |
| 1.4.5 | Images of Text | AA |  | 9.1.4.5 | Real text is used instead of images of text, except for logos or where the image is essential. |
| 1.4.10 | Reflow | AA |  | 9.1.4.10 | Content fits a 320 CSS pixel wide window without horizontal scrolling, except content that needs two dimensions. |
| 1.4.11 | Non-text Contrast | AA |  | 9.1.4.11 | User interface parts and meaningful graphics have at least 3:1 contrast with their surroundings. |
| 1.4.12 | Text Spacing | AA |  | 9.1.4.12 | Content stays readable when users increase line, paragraph, letter and word spacing. |
| 1.4.13 | Content on Hover or Focus | AA |  | 9.1.4.13 | Tooltips and flyouts that appear on hover or focus can be dismissed, hovered over, and stay until closed. |
| 2.1.1 | Keyboard | A |  | 9.2.1.1 | All functions can be used with a keyboard alone. |
| 2.1.2 | No Keyboard Trap | A |  | 9.2.1.2 | Keyboard focus can always be moved away from any component using standard keys. |
| 2.1.4 | Character Key Shortcuts | A |  | 9.2.1.4 | Single-character shortcuts can be turned off, remapped or only work when the component has focus. |
| 2.2.1 | Timing Adjustable | A |  | 9.2.2.1 | Time limits can be turned off, adjusted or extended by the user. |
| 2.2.2 | Pause, Stop, Hide | A |  | 9.2.2.2 | Moving, blinking or auto-updating content can be paused, stopped or hidden. |
| 2.3.1 | Three Flashes or Below Threshold | A |  | 9.2.3.1 | Nothing flashes more than three times in any one second, unless the flashes are below the flash thresholds. |
| 2.4.1 | Bypass Blocks | A |  | 9.2.4.1 | A mechanism lets users skip repeated blocks such as navigation. |
| 2.4.2 | Page Titled | A |  | 9.2.4.2 | Each page has a title that describes its topic or purpose. |
| 2.4.3 | Focus Order | A |  | 9.2.4.3 | The keyboard focus order is logical and preserves meaning and operation. |
| 2.4.4 | Link Purpose (In Context) | A |  | 9.2.4.4 | The purpose of each link can be understood from its text or its context. |
| 2.4.5 | Multiple Ways | AA |  | 9.2.4.5 | More than one way is offered to find pages, such as navigation, search or a site map. |
| 2.4.6 | Headings and Labels | AA |  | 9.2.4.6 | Headings and labels describe their topic or purpose. |
| 2.4.7 | Focus Visible | AA |  | 9.2.4.7 | Keyboard focus is clearly visible on every interactive element. |
| 2.4.11 | Focus Not Obscured (Minimum) | AA | New in 2.2 | 9.2.4.11 | A focused item is not entirely hidden by other content such as sticky headers or banners. |
| 2.5.1 | Pointer Gestures | A |  | 9.2.5.1 | Anything that needs a multi-point or path gesture also works with a single pointer. |
| 2.5.2 | Pointer Cancellation | A |  | 9.2.5.2 | Actions are triggered on release, not on the first press, or can be aborted or undone. |
| 2.5.3 | Label in Name | A |  | 9.2.5.3 | The accessible name of a control contains its visible label text. |
| 2.5.4 | Motion Actuation | A |  | 9.2.5.4 | Functions triggered by moving the device have a normal control and can be turned off. |
| 2.5.7 | Dragging Movements | AA | New in 2.2 | 9.2.5.7 | Anything that needs dragging can also be done with a single pointer without dragging. |
| 2.5.8 | Target Size (Minimum) | AA | New in 2.2 | 9.2.5.8 | Pointer targets are at least 24 by 24 CSS pixels, or have enough spacing, unless an exception applies. |
| 3.1.1 | Language of Page | A |  | 9.3.1.1 | The main language of each page is set in the code. |
| 3.1.2 | Language of Parts | AA |  | 9.3.1.2 | Passages in a different language are marked with their own language. |
| 3.2.1 | On Focus | A |  | 9.3.2.1 | Moving focus to a component does not cause an unexpected change of context. |
| 3.2.2 | On Input | A |  | 9.3.2.2 | Changing a setting does not cause an unexpected change of context unless the user was told. |
| 3.2.3 | Consistent Navigation | AA |  | 9.3.2.3 | Navigation repeated across pages appears in the same relative order. |
| 3.2.4 | Consistent Identification | AA |  | 9.3.2.4 | Components with the same function are identified consistently across pages. |
| 3.2.6 | Consistent Help | A | New in 2.2 | 9.3.2.6 | Where help options are offered on several pages, they appear in the same relative place. |
| 3.3.1 | Error Identification | A |  | 9.3.3.1 | Input errors are identified and described to the user in text. |
| 3.3.2 | Labels or Instructions | A |  | 9.3.3.2 | Form fields have visible labels or instructions. |
| 3.3.3 | Error Suggestion | AA |  | 9.3.3.3 | When an error is detected and a fix is known, the suggestion is given to the user. |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA |  | 9.3.3.4 | Submissions with legal, financial or data effects can be reversed, checked or confirmed. |
| 3.3.7 | Redundant Entry | A | New in 2.2 | 9.3.3.7 | Information the user has already entered in the same process is not requested again, unless an exception applies. |
| 3.3.8 | Accessible Authentication (Minimum) | AA | New in 2.2 | 9.3.3.8 | Logging in does not require a cognitive function test such as remembering a password, unless an alternative is available. |
| 4.1.2 | Name, Role, Value | A |  | 9.4.1.2 | Every interface component exposes a name, a role and its current state to assistive technology. |
| 4.1.3 | Status Messages | AA |  | 9.4.1.3 | Status messages are announced to assistive technology without moving focus. |

## 4.1.1 Parsing

4.1.1 Parsing is obsolete in WCAG 2.2 and is "Void" in EN 301 549 V4.1.1 (clause 9.4.1.1), so it is not in the table. It still applies to WCAG 2.1 audits and to EN 301 549 V3.2.1 audits.

## Sources

- [Web Content Accessibility Guidelines (WCAG) 2.2, W3C](https://www.w3.org/TR/WCAG22/)
- [ETSI EN 301 549 V4.1.1](https://www.etsi.org/deliver/etsi_en/301500_301599/301549/)

## More free resources

- [WCAG 2.2 AA checklist: all 55 Level A and AA criteria](https://tabstopkit.github.io/wcag-2-2-aa-checklist.html)
- [EN 301 549 V4.1.1: what changed for web accessibility audits](https://tabstopkit.github.io/en-301-549-v4-1-1.html)
- [Accessibility audit report template](https://tabstopkit.github.io/accessibility-audit-report-template.html)
- [Accessibility statement template](https://tabstopkit.github.io/accessibility-statement-template.html)

Need the full audit workbook, client report and statement templates? See https://tabstopkit.github.io/#editions

## Not legal advice

This checklist summarises a technical standard. It is not legal advice and does not guarantee compliance or certify anything. Ask a qualified lawyer what applies to a particular business. Tabstop Kit is not affiliated with W3C or ETSI/CEN/CENELEC.

## License

Checklist text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), attribution "Tabstop Kit". See `LICENSE`.
