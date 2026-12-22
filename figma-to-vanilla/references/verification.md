# Result Verification and Local Development Server

This reference defines the required visual verification process, local HTTP server setup, responsive testing, and final result verification.

The main task is to verify visual consistency with the design, responsive behavior, HTML/CSS/JS structure, Fluid Responsive, containers, assets, and production requirements, as well as to perform visual verification through a local HTTP server before completing the task.

## 1. Visual Consistency Verification

Verify the implementation progressively during development, comparing each implemented section or page with the corresponding Figma design.

After completing a page, perform a final visual verification of the entire page against its main Figma Frame.

For Multi-page projects, perform this verification separately for each implemented page.

Check:

- overall structure;
- dimensions;
- padding;
- spacing;
- positioning;
- typography;
- font sizes;
- font weights;
- `letter-spacing`;
- `line-height`;
- colors;
- borders;
- border radii;
- shadows;
- images;
- icons;
- components;
- component variants;
- responsive behavior, if responsive designs are provided;
- container behavior at resolutions above 1920px;
- compliance with Figma container `max-width` values;
- container centering using `margin: 0 auto`.

Do not consider the task complete simply because the HTML technically works.

The result must be visually compared with Figma.

### Measurable Verification (pixel diff)

"Compared visually" is an assertion, not a check. A layout is not done until it has a number:

1. **Reference:** the frame exported at 1:1 — a file export at `scale=1`, not a screenshot. A screenshot that passes through a vision model is resampled (≈0.98×) and reports differences that do not exist.
2. **Render:** headless Chromium at exactly the frame size — `--force-device-scale-factor=1 --hide-scrollbars --window-size=<W>,<H> --screenshot`. Same size in, same size out; any rescale invalidates the numbers.
3. **Metrics — all three:** share of pixels with ΔE>30, share with ΔE>100, RMSE. ΔE>30 alone is too forgiving for thin type.
4. **Mask text when checking geometry:** anti-aliasing on glyphs produces non-zero ΔE on an otherwise exact layout (a masked comparison can read 0.0000 % while the global figure is ~0.7 %).
5. **Zones:** compute the same metrics per section. A comfortable global figure hides cliffs — a page at 1.1 % global contained a 3.3 % footer and a 2.95 % header, and only the per-zone table pointed at them.
6. **Element assertions:** pin bounding boxes of fixed elements (button rows, nav, footer bars) and diff them numerically; a 2 px shift passes the eye and fails the box.
7. **Repeat above the design width** (e.g. 2560×1200): the container must stay centred and fixed, with no overflow.

Calibration for this project family: ΔE>30 of 0.5–1.2 % is a good page result; a fix that actually matters moves the figure on the order of 1.34 % → 0.48 %.

### What the User Sees

Measuring is half of the check. The other half is what arrives in the report: a number alone ("ΔE>30 is 0.44%") tells the user nothing, and "looks right" is not a criterion.

Every completed measurable pixel-diff verification must include the following four artifacts, delivered together:

1. **Both screenshots, labelled** — what each one is and at which scale:
   - `Design — frame 313:33 exported at 1:1, 1600×900`
   - `Layout — headless render, 1600×900, device-scale-factor=1`
2. **An overlay map with a legend.** Design in the red channel, layout in the green channel: where they coincide the pixel is neutral, a shift reads as red or green fringing, and the colour tells **which way** it moved. A legend line is mandatory — an unexplained coloured image is not evidence.
3. **An amplified diff (×5)** for thin type, where ΔE lives in the anti-aliasing and the overlay looks clean.
4. **The findings**, as a list: each hotspot with its coordinates from the zone grid, the cause, and the fix — or an explicit "no discrepancy in this zone" verdict.

If the environment prevents measurable pixel-diff verification, do not fabricate or substitute these artifacts. Report which verification steps could not be performed and why.

### Reading the maps

| What the map shows | Cause | Fix |
| --- | --- | --- |
| Vertical red or green fringe along text | shift on X: tracking, container width, `letter-spacing` in px instead of `em` | check the node's `letterSpacing`, convert % to `em`, re-measure |
| Double contour at the bottom of a paragraph | `line-height: normal` against Figma AUTO (1.25em vs ≈1.21em) | explicit integer `rem` step, re-measure the line step |
| A whole section offset by N px | section height or the seam between sections | compare `absoluteBoundingBox` of the sections, fix padding/min-height |
| Rainbow fringe around an image | resampling: the comparison is not 1:1, or the asset was re-encoded | re-render at 1:1, place the exported file, not a resized copy |
| Solid red patches where an icon sits | wrong icon, wrong size, or a reconstruction instead of the SVG from the file | take the SVG from the file at the node's size |
| A missing soft shadow or gradient | the node's `effects` were not transferred | read `effects` from the node and reproduce them as-is |
| Differences only in glyph anti-aliasing | sub-pixel rendering differs from Figma's renderer | mask the text and check geometry separately: if it reads 0.0000%, this is not a defect |

### Rules

- The verdict is written **per zone**, never from the global figure. A page at 1.1% global contained a 3.3% footer and a 2.95% header; only the per-zone table pointed at them.
- A fix goes from the cause to the source value (the node's data → CSS), not "nudge until the map turns white".
- After every fix, re-measure with the same grid and the same three metrics, so the change is visible as a number, not as an impression.
- Keep the artifacts in the project, not in a temporary directory:

```
previews/
  design-<node>.png      # design, 1:1
  layout-<page>.png      # implementation, 1:1
  overlay-<page>.png     # coincidence map
  diff-<page>.png        # amplified diff
  report-<page>.png      # both panels + both maps + metrics and zones
```

The composite is what the user receives: four labelled panels and a metrics line under them. The separate files stay for history and for the next measurement.

### Reference run

Frame `313:33`, 1600×900: ΔE>30 **0.44%**, ΔE>100 0.19%, RMSE 8.01. Hotspots — `(600,360)–(800,540)` 3.74% and `(800,360)–(1000,540)` 3.68% (the headline in the centre) and `(600,0)–(800,180)` 2.43% (the header navigation). The overlay map shows no large coloured areas: the differences are local and live in glyph anti-aliasing; with the text masked, the geometry matches. The verdict is therefore "no layout defect, the difference is the font renderer" — a conclusion the metrics alone could not justify.

### Final Verification

Before completing the task, make sure that:

- the HTML structure follows the established project architecture:
  - for Single-page projects, the website is implemented within a single HTML document;
  - for Multi-page projects, each implemented page has its own HTML document;
- no unnecessary HTML files, directories, components, partials, or templates have been created;
- CSS files are organized according to the established project architecture and CSS organization rules;
- JavaScript files are organized according to the established project architecture;
- CSS is connected only where it is needed, following the established global, component, and page-level styles;
- BEM classes are used;
- there are no meaningless class names;
- CSS variables are used;
- the specified Fluid Responsive system is used;
- the main 1600px desktop layout is implemented within the `max-width: 1920px` range;
- responsive layouts are implemented in the same way using their corresponding `max-width` values and Fluid Responsive;
- above 1920px, the layout is fixed and is no longer fluid;
- containers above 1920px use `max-width` according to Figma;
- containers above 1920px are centered using `margin: 0 auto`;
- fixed dimensions above 1920px are specified in `px`, not `rem`;
- dimensions within Fluid Responsive layouts are converted from px to rem by dividing by 10;
- percentage-based `letter-spacing` values are converted to `em`;
- percentage-based `line-height` values are preserved;
- when preparing the project for production, PNG/JPG/JPEG images are successfully converted to WebP;
- after successful conversion, the presence of the generated WebP files and the correctness of their paths are verified;
- original PNG/JPG/JPEG files are not automatically deleted unless this is separately specified by the project rules or explicitly requested by the user;
- SVG files remain in SVG format;
- favicon files remain in their original format and are not deleted;
- there are no invented files or URLs;
- there is no unnecessary `position: absolute`;
- there is no unnecessary JavaScript;
- there are no duplicate components;
- responsive behavior is implemented only based on the provided design;
- if minification is requested by the user or the project is being prepared for publication, the HTML documents of the implemented pages load the corresponding minified CSS and JavaScript files;
- if minification is requested by the user or the project is being prepared for publication, the minified CSS/JS files are up to date relative to their source files.

## 2. Local Development Server

For tasks involving HTML/CSS/JS, responsive behavior, or visual results, run the website through a local HTTP server.

Do not assume that the user works in VS Code. The AI coding agent must be able to start and manage the local development server independently of the editor.

### Server Selection

Before starting the server, inspect the `serving channel` results generated by the preflight script.

Available candidates may include:

- Live Server, if the VS Code extension is installed and accessible;
- `nginx`;
- `python -m http.server`;
- `npx serve`;
- a development server already provided by the user's environment.

Select an available server that can serve the current project.

Prefer an already running server when it serves the correct project and can be used for verification.

If multiple suitable options are available and the choice affects the user's existing environment, ask the user which one to use.

Do not install additional dependencies silently. If no suitable server is available, explain the missing dependency and ask for approval before installing or using an alternative that requires downloading a package.

### Starting the Server

1. Determine the actual project root and the main HTML document.
2. Select an available serving channel.
3. Start the server from the appropriate project directory.
4. Run it as a persistent background process when the environment supports background processes.
5. Determine the local URL and port.
6. Verify that the URL responds successfully and serves the expected project.

Do not assume that a server started successfully just because its command was executed.

Do not use the `file://` protocol as a substitute for an HTTP server.

Do not start a second server when an existing server already serves the correct project.

### Browser Verification

When browser access is available:

- Open the local website through its HTTP URL.
- Independently inspect the implementation.
- Compare the rendered result with the corresponding Figma design.
- Verify that the page loads without relevant errors.
- Check that the implementation updates correctly after changes to HTML, CSS, or JavaScript.

For Single-page projects, verify the implemented page.

For Multi-page projects, make all implemented pages accessible through the local server using their corresponding HTML documents.

When implementing a page section by section, verify individual sections during implementation and perform a final visual verification of the entire page after all sections have been implemented.

After making changes to HTML/CSS/JS, refresh the page through the existing server and verify the updated result.

Do not restart an already running server unless necessary.

### Server Lifecycle

Keep the local server running while it is needed for implementation and verification.

Do not terminate the server after each verification cycle.

Do not terminate the server until the user has finished working on the project or explicitly asks to stop it.

If the environment cannot maintain a persistent server process, explain this limitation and use the best available alternative with the user's approval.

### Completion

Before completing the task:

- confirm that the local URL works;
- confirm that the expected project is being served;
- provide the local URL to the user;
- report any limitations that prevented independent browser verification.

The main completion criterion remains unchanged:

> The website must not merely work technically; it must match the provided Figma design as accurately as possible.