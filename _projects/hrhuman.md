---
title: "HRHuman: Tuning-Free Higher-Resolution Human Generation"
importance: 2
dates: 2024.08–2025.02
meta: First author | IEEE ISCAS 2025
img: /assets/img/projects/hrhuman.png
alt: Grid of generated human images at 2K and 4K resolution with zoomed-in details
link: https://ling27.github.io/human-centric-vision-demos/HRHuman/index.html
link_text: Project demo
paper: https://doi.org/10.1109/ISCAS56072.2025.11043860
---

Generates 2K/4K human images from a pretrained diffusion model without fine-tuning. Prompts are split into body-part phrases and matched to parsed body regions, which avoids repeated subjects and distorted anatomy.

On 1,000 human-centric prompts, it reduced 4K FID by 73% versus direct SDXL inference (224.8→61.7) and by 28% versus ScaleCrafter.
