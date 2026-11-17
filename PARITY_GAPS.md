# Word-Office Parity Gaps

Generated 2026-11-13 from word-parity-contracts.json (668 entries, census-oo walk).

This report is the explicit replacement for the implicit "covered" balance: every OO control that WO does NOT fully mirror appears here with tab, control, and what exactly is missing.

## Known gaps with failing contract (0)


## Stubs (0)

none — every shipped control has a real contract target.

## Unverified — contract red (0)

none — all executed contracts green (gate PASS).

## Covered clusters awaiting sub-feature mapping (0 controls in 0 tabs)

These WO controls map to MULTIPLE OO controls (one WO button absorbs an OO dialog with 10-20 options). Presence is proven; behavior is not contracted per sub-feature yet. Each cluster needs: OO original dialog walked once, active controls recorded as selector list, override subFeatures[] filled.


## Census walk gaps (surfaces the manifest cannot see)

- **OO right panel** — the OO properties panel reference is captured (census-oo-deep.json .rightPanel: section titles + toggles) but NOT yet contracted as a WO surface; WO's right settings panel (btn-right-panel-toggle / Ctrl+Shift+P) has no section-coverage contract yet.
- **Backstage deep walk** — census-oo-deep.json .backstage holds the OO backstage reference; WO backstage has 6+6 contract rows, per-option sub-features not contracted.
(Context menu: covered — census-ctx.json + 115 contract rows.)
- **Ribbon rows overflow the viewport at desktop widths** (found 2026-05-30, ledger dialog-l4; REVISED 2026-05-30 after chevron probe) — Layout/View ribbon rows are ~1960px wide; at 1280–1920 the trailing controls (`#pagecolor`, `#btn-speech`, …) sit off-screen. NOT unreachable: the CHROME1 chevron scroll (`#rib-scroll-left/right`, transform translate) brings them in — verified live (1 chevron click moves #pagecolor x1883→1001 at 1280). Residual notes: (a) OO collapses groups instead of scrolling — divergence, deliberate CHROME1 choice; (b) Playwright `page.click` cannot auto-scroll transform-based overflow — tests must use a ≥2000px viewport (ledger dialog-l4 uses 2300) or click chevrons explicitly.

