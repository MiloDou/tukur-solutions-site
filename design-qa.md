# Festival preview design QA

**Source visual truth:** `/tmp/codex-clipboard-bf7f4426-2461-4262-a76d-33afc143b05a.png` (1862 × 917 px, 1× source bitmap).

**Implementation screenshot:** `design-qa/fipq-publicada.jpg` (1265 × 711 px browser capture) from `https://tukursolutions.com/#trabajo`.

**Viewport and state:** desktop, 1265 × 711 CSS px, browser capture at 1×, Festival project in view. The source image is displayed at approximately 648 × 319 CSS px inside the project card. The entire image is scaled proportionally; the comparison normalizes for this scale rather than comparing the two full-screen frames pixel for pixel.

**Findings:** No actionable P0, P1, or P2 differences. The source image is used verbatim as the card preview. The photograph, bird mark, title lettering, navigation, colors, and internal spacing are preserved by that asset. Tukur's own card frame and explanatory copy are intentionally outside the source image.

**Full-view comparison:** The published screenshot shows the complete Festival cover in the project card without cropping or duplicate HTML overlays. The title and bird align with the source after proportional scaling.

**Focused region:** A separate crop was unnecessary because the displayed preview uses the exact user-supplied bitmap, and the full-view comparison shows its complete bounds. Small text within the scaled preview is secondary to the adjacent accessible project title and the link to the live site.

**Fidelity surfaces:** Typography, image quality, color, copy, and spacing *within the Festival preview* are inherited directly from the supplied image. The card retains Tukur's surrounding typography and spacing to fit the portfolio layout.

**Comparison history:** One pass. No visual fix was needed after the published capture.

**Implementation checklist:** None.

**Residual gap:** Mobile layout was not captured in this visual pass.

**final result: passed**
