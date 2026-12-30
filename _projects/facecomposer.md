---
title: "FaceComposer / FaceComposer++: Reference-Guided Face Composition"
importance: 1
dates: 2025.03–2026.07
meta: First author | IJCNN 2026 | <em>Pattern Recognition</em> (under review)
img: /assets/img/projects/facecomposer.png
alt: A source face, a reference face, and the composed result that takes facial components from the reference
link: https://ling27.github.io/human-centric-vision-demos/faceComposer/index.html
link_text: Project demo
paper: https://doi.org/10.1109/IJCNN69854.2026.11729126
---

Transfers selected facial components (such as eyes, nose, or mouth) from reference images while preserving pose, expression, and skin tone. A multi-stage DiT/LoRA framework is trained on self-reconstruction and pseudo-composition pairs, because no paired ground truth exists.

Tested on 2,000 held-out cases against 14 methods; in a 44-participant blind study it had a 53.3% average preference rate, about 3× the runner-up.
