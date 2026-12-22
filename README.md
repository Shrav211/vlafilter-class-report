# When the Filter's World Is Wrong: class report website

Static page (HTML, CSS, JavaScript; no build step) for the class report on safety filters for vision-language-action
policies under imperfect state (The University of Texas at Dallas, December 2026).

- `index.html`: the page. `class_report.pdf`: the 12-page report.
- `videos/`: clips from the runs' own front-camera recordings (one frame per logged control step, upscaled to 512 px,
  wrist camera inset), with overlays: green ring, true obstacle centre; red cross, the filter's view; red border, contact.
- `figs/`: figures from the report.

Preview locally: `python3 -m http.server 8766` in this folder, then open http://localhost:8766.
