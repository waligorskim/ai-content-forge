# production workflow

Standard pipeline for AI video content projects.

---

## phase 1 — pre-production

1. write storyboard (`storyboard.md`)
2. write dialogue script (`dialogue-script.md`)
3. collect reference images → `assets/reference-images/`
4. generate prop images via Midjourney/Flux using `prop-image-prompt.md`
5. select best prop images → `assets/prop-designs/`

## phase 2 — AI video generation

1. generate scenes in **Kling** using character reference + scene prompts
   - scenes: 1, 2, 5 (wider shots, physical comedy)
2. generate scenes in **Higgsfield** for emotional/facial acting
   - scenes: 3, 4 (deadpan delivery, the bite)
3. generate 3–5 variations of each scene, pick best

## phase 3 — post

1. stitch scenes in CapCut or Premiere
2. add end card text overlay ("He did not finish it for lunch.")
3. add subtle sound design: metallic CLANGs, spark sfx
4. colour grade: slightly desaturated, warm — iPhone aesthetic
5. export: 9:16 vertical, 1080x1920, H.264

## phase 4 — distribution

- Instagram Reel (primary)
- LinkedIn video post (CEO account for max irony)
- TikTok
- X/Twitter

---

## tools quick reference

| tool | use case | url |
|------|----------|-----|
| Kling | character-consistent video gen | klingai.com |
| Higgsfield | expressive motion/acting | higgsfield.ai |
| Midjourney | prop/scene image gen | midjourney.com |
| Flux 1.1 Pro | alt image gen | fal.ai |
| CapCut | mobile video stitching | capcut.com |
| RunwayML | inpainting / cleanup | runwayml.com |
