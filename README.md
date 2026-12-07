# Pay Scale 2026 Dashboard – Quetta Water and Sanitation Authority

A static dashboard of existing and revised pay scales (BPS 1 to 22) w.e.f. 01-07-2026, with scale selection, existing/revised/compare views, stage lookup, conveyance allowance, five colour themes, Excel upload and download, and a voice assistant (for example "scale 12", "compare", "maximum of scale 7").

Prepared by Sheikh Inam Ul Haq, Computer Programmer, Q-WASA, Quetta.

## Publish on GitHub Pages
1. Create a new public repository on GitHub (for example `pay-scale-2026`).
2. Upload `index.html`, `.nojekyll` and `README.md` to the repository root.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then **Save**.
4. After a minute the site is live at `https://YOUR-USERNAME.github.io/pay-scale-2026/`.

## Notes
- No build step. Excel upload/download uses the SheetJS library loaded from cdnjs, so visitors need an internet connection.
- Voice input needs HTTPS (GitHub Pages provides it) and microphone permission. Best in Chrome or Edge.
- Uploaded Excel files must use the same layout as `Pay_Scale_2026.xlsx`.
