# STDFuse

**STDFuse: Region-Aware Spectral Teacher Distillation for Multi-Modality Image Fusion**

Meiling Li, Chunyang Cheng, Yanglin Deng, Tianyang Xu

*Accepted to AAAI 2027*

---

## Overview

Most image fusion methods apply a spatially uniform fusion strategy, overlooking the
fact that different regions of a natural image require different fusion objectives.
STDFuse addresses this with three components:

1. **Spectral vision layers** — partition an image into structurally coherent regions
   via spectral decomposition.
2. **Region-aware multi-teacher distillation** — assign teachers to regions through
   Hungarian matching, providing region-specific supervision.
3. **Ultra-compact student** — distil the learned knowledge into a student model of
   only **6 KB**, preserving both global consistency and local detail.

## Code Release

🚧 **The training and testing code, together with the pretrained models, will be
released soon.**

Please **watch** or **star** this repository to be notified when the code becomes
available. In the meantime, feel free to contact us with any questions about the paper.
