# Landing page illustration, December 15, 2026

The document fills the middle of the Create window. An inline comment sits level with the agent’s reply in the right margin. Older terminal output fades on both sides. The rear windows, session tiles and phone keep the [October composition](landing-page-2026-10-26.md).

The [landing image](../../docs/assets/agentterm-portal-combined-view-d8fcad2c0336.jpg) is a 1536 × 1024 JPEG. The same image appears at 544 pixels wide on desktop and 350 pixels wide on a 390-pixel phone.

## Sources

1. [Previous illustration](../../docs/assets/agentterm-portal-upright-inline-ai-f31b98022622.jpg)
2. [Combined view in AgentTerm](https://github.com/albertwujj/agent-term/blob/bc71d0d214e0eaa2574a67a15f9a7ac35c7746a7/docs/assets/combined-view-question-16559cc118f9.png)

The built-in image_gen tool edited the first image using the second as a layout and contrast reference. The JPEG was exported with macOS sips at quality 90.

## Prompt

```text
Use case: precise-object-edit. A single clean product illustration, 1536×1024 landscape 3:2.
IMAGE 1 is the EDIT TARGET. Preserve this exact composition and style. IMAGE 2 is a screenshot of the real application, LAYOUT AND CONTRAST REFERENCE ONLY. Match the drawing style of image 1 throughout, no real text or small UI details from image 2.

Change ONLY the interior of the front orange “Create” window, below its black title bar. The product now has a document flanked by quiet terminal output. Replace both the existing double-page book area AND its entire lower dark terminal with one full-height three-column composition. A visually strong white reading page in the center, light cool blue-gray terminal strips on both sides. No horizontal bottom terminal anymore. Keep all 3 columns tall from the orange hairline below the Create title right down to a narrow slate charcoal viewer bar at the bottom across all three columns. Use flat colors and crisp vertical edges.

CENTER: about 52% of the orange window width. ONE centered white document, the clear focus of the illustration. Reuse the former left page's visual language at full scale. Navy blue thick rounded heading line, three soft gray prose lines with the last noticeably shorter, vivid blue vertical text caret interrupting the second line near its right end. The page's middle contains ONE very distinct full-column shallow peach inline reply with thin coral edging, one golden four-point sparkle and two gray line strokes. Beneath that, more gray prose and a second shorter blue heading with 2–3 continuation lines of gray, spaced comfortably. This reply is between paragraphs, never at the bottom. Generous margins.

LEFT: about 24%. Flat pale cool gray scrollback panel. Two or three small groups of short, intentionally very FAINT horizontal gray strokes like quiet ghosted terminal history.
RIGHT: about 24%. Same pale cool gray terminal panel. FAINT older history strokes at the top. A single visibly active, HIGH CONTRAST reply at middle height, in the same area as the document annotation. Give this answer 2 or 3 near-black horizontal strokes and ONE rich green short stroke beneath. The rest of each side panel stays quiet. Place a very small hollow dark text cursor near bottom left of the right panel in a subtle narrow input field. No spark in the terminal. Simplify for legibility when scaled to 350 pixels wide. The middle page and active reply are all that demand attention within Create.

Preserve the rest of image 1: exact scale and placement, white background, subtle shadows, blue, orange, violet identities, black title bars with three colored traffic lights and centered white "Code", "Create", "Publish", crisp rear code strokes, gold spark and gray lines on upright black phone at right, soft dock with three matching saturated blue, orange, purple tiles labeled exactly "Cod", "Cre", "Publ". Maintain clean, quiet, front-facing flat artwork with precise geometry. No distortion, no perspective, no tilting, no grain, no arrows, no captions. Only those six existing labels are readable words in the entire drawing. Everything else uses the same bold, abstract rounded strokes as the original. Do not output a comparison or a screenshot.
```
