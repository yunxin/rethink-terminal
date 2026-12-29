# Landing page illustration, December 29, 2026

Gold stars mark the agent’s replies in Code, the document, Chrome’s side panel and the phone. The first line in Code runs across the window. Create covers part of the lines below it and the prompt, so readers can see how the windows overlap.

The [illustration](../../docs/assets/agentterm-portal-chrome-b50dfc1709a4.jpg) is a 1380 × 920 JPEG. It sits in the center of the text column at 544 pixels wide on desktop and 350 pixels wide on a 390-pixel phone. The browser and phone share a right edge.

## Sources

1. [December 15 illustration](../../docs/assets/agentterm-portal-combined-view-d8fcad2c0336.jpg)
2. Social preview C in the local launch checkout at `agentterm-launch/assets-draft/social-preview-chrome-2026-12-29/panel.png`

The built-in image_gen tool edited the December illustration using the social preview as the browser reference. The second pass used the December illustration as a geometry reference. Each subsequent edit used the preceding result. The chosen export keeps both right edges on the same pixel column in the JPEG and in the desktop and phone previews.

```sh
sips -Z 1380 -s format jpeg -s formatOptions 90 final.png --out docs/assets/agentterm-portal-chrome-b50dfc1709a4.jpg
```

<details>
<summary>Image generation prompts in order</summary>

## Browser and side panel

```text
Use case: precise-object-edit. Single landing page illustration 1536 × 1024, landscape 3:2. Image 1 is the EDIT TARGET and determines the framing, large scale, composition, style, background, lettering and all objects. Image 2 is a DETAIL REFERENCE ONLY for the rear purple browser with its open agent side panel. Keep the tight framing of Image 1, ignoring the panoramic outer margins of image 2.

Replace just the rear purple “Publish” window in Image 1 with the browser from Image 2. Keep it behind the Create window in the upper right, spanning roughly x 880 to 1430, y 65 to 278. Leave a small clear gap of white background between the bottom of the browser and the top of the phone. The browser has a thin bright purple outline, black tab strip with 3 traffic lights, one dark raised tab labeled “Publish” with a white × then a plus, and a second row with a white back arrow, reload icon and short pale blank rounded address field ending just before the right edge of the orange Create window. Show a sliver of light webpage past that edge, a narrow slate divider, and a dark vertical AI SIDE PANEL all INSIDE the purple border. The panel starts immediately below the tab strip and extends to the bottom edge. Give it one clear golden four-point sparkle and two short pale gray strokes directly underneath, as in image 2. The star belongs to the response in the side panel, separate from the address bar. Keep it crisp and recognizable at phone scale.

For a subtle optical counterweight to the dark phone, extend the left edge of the rear blue Code window to about x 70, so the white left margin matches the white right margin beyond the phone. Keep the right edge of Code where it is. Expose a little more of its original colorful code strokes and braces on the left. Do not add objects.

Preserve the entire foreground of Image 1. Keep the large front orange Create window, upright black phone, and three centered Dock tiles at their original size and locations. Preserve Create’s black title bar and centered white document with blue text caret, peach inline reply with one gold star, faint terminal history on both sides, vivid black and green terminal answer on the right level with the inline reply, and tiny outlined cursor at bottom right. The only readable words in the drawing are exactly “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. Three gold four-point stars total, one each in the document, browser side panel and phone. Match the clean, bold, flat, front-facing editorial illustration. White background, subtle shadows. No perspective, no zooming out, no labels or extra decoration. One illustration only.
```

## Window alignment and spacing

```text
Use case: precise-object-edit. Repair the geometry of this single 3:2 illustration, 1536 by 1024. Image 1 is the exact edit target. Image 2 is a geometry reference only for the front orange frame. Lock the rest to Image 1.

Fix the orange frame of the foreground Create window so it is a geometrically perfect straight-on rectangle like in Image 2. The two outer orange side borders must be EXACTLY VERTICAL all the way from top to bottom, parallel to the page edges and the dividers inside it. Straighten the tilted upper right edge by widening the top right of the Create window so its top and bottom right corners are precisely at the same x position. Match the horizontal title bar width to the full bottom bar width. Keep evenly rounded corners, straight edges, and a narrow even white gutter from top to bottom separating the orange window from the phone. Leave all document and terminal contents unchanged.

Lift the whole purple browser in Image 1 upwards just a little, about 22 pixels, so there is a crisp visible white gap of about 26 pixels between the browser's bottom purple border and the top of the blue phone. Preserve that browser and its AI side panel including the golden star, short address field, tab and strokes from Image 1 in every other detail.

Preserve Image 1 exactly otherwise, especially the wider blue Code window, large Create document, phone, three colorful Dock tiles, narrow outer margins, white background, text and color. Keep all six labels exactly “Code”, “Publish”, “Create”, “Cod”, “Cre”, “Publ”. Three golden four-point stars. Clean, precise flat vector style. No other changes, no perspective, no tilt, no distortion. One single illustration.
```

## Taller Code window

```text
Use case: precise-object-edit. The input illustration is the edit target. Output the same single 1536 by 1024 landscape 3:2 illustration with just ONE localized edit. Extend the blue-outlined black “Code” window at the upper left downwards behind the orange foreground window. Keep its top and sides exactly where they are. Lower its bottom edge from y=390 to y=525 (about halfway down the entire image), so the horizontal blue bottom border of Code is level with the lower edge of the peach comment box in the white document. This makes the Code window about 45 percent taller, still far above the bottom of the orange Create window. Keep its rounded lower left corner and subtle shadow. In this extra black space, continue the existing code pattern with just three more short rounded strokes, one cyan accent and muted slate gray, in the same scale and spacing as above. No extra text or stars.

Keep everything outside the left window EXACTLY as in the input. Lock the original composition, scale, all margins, white background, colors, lettering, precise rectangular geometry, and straight edges, no perspective. Preserve the orange Create window in front completely, with centered document, peach reply, faint history, caret and lit terminal reply. Preserve the purple Publish browser with its side panel and gold star, the gap above the phone, the phone, and three tiles. Only labels “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. Render one illustration, no comparison.
```

## Aligned title bars

```text
Use case: precise-object-edit. The provided 1536 by 1024 landing illustration is the exact EDIT TARGET. One tiny alignment change, only in the upper-left corner of the illustration. Lift the dark title bar of the blue Code window by 34 pixels so that the TOP EDGE OF THE BLUE CODE WINDOW AND THE TOP EDGE OF THE PURPLE PUBLISH WINDOW FORM A PERFECTLY LEVEL PAIR. Both top edges start at y=66, with identical white margin above each. The three traffic lights on the left must be level horizontally with the three traffic lights on the right. Keep the identical title-bar lettering, height, colors, and outline. Extend Code's black interior upwards to meet the bar. The lower blue edge stays exactly where it is now at half the image height, level with the bottom of the inline comment in the document. Preserve its width and the existing abstract code markings. Keep the white gap between the two rear windows.

Keep the source artwork locked in all other respects. In particular preserve the foreground orange Create window, its white document, caret and strokes, the two faded panes and lit reply. Leave the purple Publish browser, its address bar, AI side panel and gold star, the phone, three colored tiles, object sizes, white outer margins, soft shadows, and flat crisp drawing unchanged. Only the words “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. No guide lines. No perspective, no distortion or zoom. One 3:2 illustration.
```

## Full-height Code window

```text
Use case: precise-object-edit. Single 1536×1024 landscape 3:2 landing page illustration. The input is the edit target. Change only the lower-left area. Make the dark blue-bordered Code window much taller, all the way DOWN to EXACTLY the same baseline as the phone and the orange Create window. Their three bottom edges must be perfectly aligned on one horizontal line at y=809. Code starts exactly where it does now, level with the top of Publish, and ends at the very bottom of Create, immediately above the row of Dock tiles. Continue its perfectly vertical blue left edge at x=60 through the empty space below its current bottom edge. End it at y=809 with a rounded corner and thin blue horizontal bottom border running rightward behind the foreground orange window. Keep it visibly behind the orange window. It should fill the entire white void below Code as far down as the bottom of the phone.

Keep the existing code marks. Add just a few muted slate gray rounded strokes in one or two loose groups inside the new lower stretch, like more quiet code, with one small subtle colored accent. Keep this area dark and quiet, with breathing room. No extra words or stars. Keep the original black Code title bar, top and width exactly as shown. Maintain perfect top alignment of the two rear windows.

Keep everything else fixed, including all dimensions, white margins, white background and subtle shadows, exact centered orange Create foreground window, its document caret and inline reply, both faded panels and the active reply, three colored tiles, the purple Publish browser with its gold-star side panel, the phone, and three gold stars total. Preserve “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. Straight-on precise flat style. No tilt, no guidelines, no perspective or reframing. One illustration.
```

## Partly hidden code, reply and prompt

```text
Use case: precise-object-edit. The input image is the exact edit target. Produce one clean flat illustration 1536 × 1024, 3:2, same framing as the input. Preserve the entire front orange Create window, the phone, the Dock and the white margins exactly. Make these two small edits.

1. The blue Code window is a wide terminal running BEHIND the orange Create window. Give it convincing depth by showing its content partially hidden. Keep the blue outer frame at its full current height and width. Revise ONLY the black interior as follows.

Above the top of Create is a clear horizontal strip across the full width of the blue terminal. Add a SINGLE LONG, UNBROKEN, muted cool gray rounded text stroke stretching from x=95 all the way to x=525 at y=169 in this strip. It extends FAR PAST the left edge of Create, illustrating the full width of the rear terminal.

Below that strip, KEEP the existing braces and a few cyan, violet and yellow code strokes. Crucially, extend several of the colored and gray strokes all the way rightward UNDER the foreground window. They must visibly run straight INTO the orange frame and be abruptly occluded by its left vertical border, without a rounded end, and with NO black padding at the right edge. The strokes vanish behind the foreground, never cross over the orange frame. Vary between a few indented short lines and much longer lines visibly cut off by the frame. This is a partially covered terminal, no narrow separate column.

In the lower part of the blue window simplify the extra markings. Replace the little green accent and the old lower block with ONE small warm gold four-point sparkle, the shape of the star in Publish, followed by two subdued slate gray text strokes, the longer stroke visibly cropped by Create. Keep it understated with some space above. Near the bottom add a very simple terminal input line, a subtle slate outline on dark charcoal with a tiny light hollow rectangular cursor near the left. The input area starts at x=91 about y=710 and its right end disappears completely UNDER the orange Create window. No visible right corner of the input box. No additional icons. Keep the area calm.

2. Align the right edge of the purple Publish browser with the right edge of the phone. Extend the browser's outer right edge horizontally about 36 pixels to x=1463, maintaining the white gap above the phone. Retain the open agent side panel with gold star. The phone stays exactly where it is.

Keep the original straight verticals, level top edges of Code and Publish, and level bottoms of Code, Create and phone. Lock the document, terminal margins, active reply, orange window outline and title bar, browser controls, phone, and tile row. Four gold stars total, in Code, document, Publish panel and phone. Only the six labels “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. No new lettering, perspective, zoom or tilt. Preserve scale, line weights and crisp, quiet front-facing product artwork.
```

## Code line lengths and browser width

```text
Use case: precise-object-edit. The input is the exact 1536 × 1024 illustration to refine. The input is almost perfect. Make only the following very small adjustments. No redesign.

Precisely align the two rightmost edges: the outer right edge of the purple browser must sit DIRECTLY ABOVE the outer right edge of the blue phone in the same vertical line. Nudge the purple browser's right border INWARD to the left by just 11 pixels so its outside edge is at x=1465 and the white margin at the right of the purple browser matches the 71-pixel white margin beside the phone. Keep the phone fixed and keep the horizontal white gap above it. Preserve the browser contents, blank address bar, and the dark agent panel with its gold star and two pale strokes.

In the blue Code window on the left, there is a group of three equal-length code strokes below the closing brace: slate, bright cyan, slate. SHORTEN ONLY THE BRIGHT CYAN MIDDLE STROKE of these three to half its present length with a rounded end, as a small quiet cyan accent. The two gray strokes around it must still disappear under the orange frame, just like the purple and yellow strokes above them. Preserve the full-width gray line above Create and all the other details of Code, especially the little gold star, two reply lines, and the clipped prompt area with the little hollow cursor at bottom.

Every other element must remain identical to the source. Preserve all four gold stars, all six exact labels, all margins, straight-on rectangular geometry, aligned tops and bottoms. Keep the entire foreground Create window, doc with blue caret, faint terminal panes, active reply, tiles and phone exactly unchanged. No new elements, no crop, no lines added. Single clean landscape 3:2 image.
```

## Remove the low star

```text
Use case: precise-object-edit. The provided 1536 × 1024 landscape 3:2 illustration is the exact edit target. Make only ONE tiny deletion: remove the little yellow four-point sparkle on the far LEFT, inside the Code window, at x=102, y=607. Restore the smooth plain near-black background only in that tiny area. Keep the two gray short and clipped lines directly below and beside it completely unchanged. Keep the outline of Code's prompt area with hollow cursor at the bottom. Keep all intersecting code strokes cut off abruptly behind the orange frame, long horizontal gray text stroke at the top, and little cyan dash below. There are precisely THREE remaining golden sparkles, one in the center document, one in Publish, one on the phone.

Everything else must remain exactly the same. Lock window positions, sizes, aligned left and right margins, framing, straight edges, flat colors, lettering, geometry, white background, all six exact labels “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”, the original foreground document and its two terminal panes, dock, aligned browser and phone, and full-height rear Code window. No new elements, no other changes. Single clean illustration.
```

## Place the star on the first line

```text
Use case: precise-object-edit. Use the supplied 1536 × 1024 illustration as the exact edit target. Add ONE small gold four-point AI sparkle to the start of the first line of terminal output in the upper left of the Code window. The sparkle and the long gray line sit together, horizontally centered vertically with each other, in the narrow black strip BETWEEN the blue title bar and the orange Create window.

Specifically, directly below the red traffic light in Code, position the small gold four-point sparkle at about x=100 and y=171, about 34 pixels across. Match the shape and warm golden color of the little sparkle inside the Publish browser on the right. Start the long gray horizontal line just after this gold star with a small clear gap, at x=137 and the same height y=171. The text stroke should run all the way across to x=590 above the orange Create window. The star should clearly mark the first reply line INSIDE the Code terminal, below its blue title-bar divider. Leave the title bars themselves alone.

Preserve the rest of the scene exactly: especially all colored and gray cut-off lines visibly disappearing under the orange border of the front window, two last gray lines with no star at the bottom, and the clipped input field and hollow prompt cursor at the bottom of Code. Keep the browser and phone aligned on the right, the two rear windows aligned at the top and the bottom edges of Code, Create and phone perfectly level. Keep the original crisp flat colors, precise rectangular geometry, the white background, the front combined document and terminal, three Dock tiles and all six labels “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. Exactly four gold stars total, one at top left in Code, one in the document, one in the Publish side panel, and one on the phone. No other changes, no text added, no new elements, no rotation or crop. One 3:2 illustration.
```

## Phone alignment

```text
Use case: precise-object-edit. Image 1 is the exact illustration to correct. Tiny optical alignment fix to the single phone on the right. Keep the browser in the upper right fixed. Move the upright dark phone FOUR pixels to the RIGHT, an extremely small nudge, so its outermost blue right edge lands on EXACTLY the same vertical axis as the outermost purple right edge of the browser above it. There must be one perfectly flush right-hand margin for the two objects, no step in or out. The phone's outer right border must reach x=1470. The phone and browser should both have a 66 px white right margin. Maintain perfectly straight vertical edges. Keep the white separation above the phone, and keep its bottom edge level with the other windows.

Preserve the original clean white background, no tint, all original contents and all other placements, sizes, strokes, flat colors, framing and geometry precisely. Four gold sparkles, one at the start of the long line in Code, one in the document, one in the browser side panel and one in the phone. Keep Code’s clipped text and prompt, the front orange window, light terminal sides and active reply, the three Dock tiles, all six labels exactly “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”. No guides, no rulers, no additions, no reflow. Single straight-on image 1536 × 1024.
```

## Final alignment and background

```text
Use case: precise-object-edit. This 1536 × 1024 flat editorial drawing is complete. Final precision pass. The thin outside purple edge on the far right should align pixel perfectly with the blue phone right edge. Extend just the browser's right outline by one pixel to the right at x=1472. Keep the phone in place. Both end at the same exact vertical grid line, 64 pixels from the right edge. Keep their corners rounded, straight vertical edges, clear small white gap above the phone. Keep all other sizes, positions and shapes unchanged.

Remove the faint pinkish background tint so the drawing sits on plain solid pure white, RGB 255 255 255. Keep the soft shadows close to the windows and preserve the foreground. This is a precise technical illustration with crisp flat edges and no color cast. Preserve all six labels exactly, “Code”, “Create”, “Publish”, “Cod”, “Cre”, “Publ”, four gold stars including one on the long first line of the Code terminal, and all other detail in the illustration, especially the foreground document with two pale scrollback panels and lit reply, the clipped code and partially hidden prompt at left, and the browser's AI panel and phone on the right. Keep the original framing and white space. One image, no added elements, no grid, no guide marks.
```

</details>
