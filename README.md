# BeyondFrame-I2V

**Single-image-to-video generation with scene expansion and object insertion**

[Read the research proposal (PDF)](proposal/BeyondFrame-I2V.pdf) · [View the architecture](assets/architecture.png) · [View the concept illustration](assets/conceptual_example.png)

**Project status:** Research proposal. Implementation and experimental validation are pending.

## Overview

Imagine a photograph of a lake. A user asks for a wider view and a red sailboat moving across the water. The boat starts outside the original photograph, crosses its boundary, and continues into the familiar part of the scene. The shoreline should line up at the boundary, the sail should stay red, and the reflection should change as the boat moves.

BeyondFrame-I2V investigates whether a pretrained image-to-video diffusion model can generate that sequence from one image and a text prompt. Users can optionally specify bounding boxes or a trajectory to guide where the object appears and how it moves.

![A lake image expands on both sides. Three illustrated frames show a red sailboat crossing the original field of view.](assets/conceptual_example.png)

*Concept illustration. The dashed lines mark the original image boundaries. The sequence illustrates the intended behavior. No model outputs are shown.*

## Research question

Can joint layout planning, reference-image conditioning, and temporal consistency training improve the placement and stability of newly generated objects while preserving visible details from the source image?

The main challenge is deciding what should stay fixed and what should change. The mountain ridge should remain recognizable. The boat should retain its identity while its position, wake, and reflection evolve. Beyond the image boundary, several different shorelines could be plausible.

## Proposed architecture

![BeyondFrame-I2V architecture showing the input image and user controls, layout planner, reference features, video denoiser, output frames, and training objective.](assets/architecture.png)

The proposed system uses a mostly frozen video diffusion backbone. The two candidates are [Stable Video Diffusion](https://arxiv.org/abs/2311.15127) and [DynamiCrafter](https://arxiv.org/abs/2310.12190). The final choice will depend on available compute and the suitability of the released weights.

| Component | Role in the proposed method |
| --- | --- |
| Layout planner | Predicts the expanded canvas, a mask for newly generated regions, and object boxes. User-supplied boxes can override predicted placements. |
| Reference-feature injection | Passes source-image features to the denoiser through cross-attention to preserve details such as the mountain ridge and shoreline. |
| Temporal consistency | Uses a feature-based identity loss and a lighting term based on mean color and brightness. A motion-aware attention bias links features of the same object across frames. |

## Training plan

The initial prototype will target **2–4 second clips** at modest resolution. The plan is to select approximately **5,000–10,000 captioned clips** with clear foreground objects and stable backgrounds from WebVid-10M or another suitable dataset, subject to licensing and access terms.

Training will use low-rank adaptation (LoRA) on the attention layers and combine the diffusion loss with the temporal consistency loss. Early experiments will measure memory use and training time to determine whether a single GPU is sufficient.

## Evaluation plan

For each held-out video, the model will receive only the center crop of the first frame as visual input. The uncropped footage provides a reference for the surrounding scene and subsequent motion. Object annotations and human judgments will help assess plausible alternatives where the input leaves the scene ambiguous.

| Question | Planned evaluation |
| --- | --- |
| How closely do generated clips resemble real videos overall? | Fréchet Video Distance (FVD) across sets of clips |
| Does the video follow the prompt? | CLIP score between frames and the prompt |
| Does the original scene remain recognizable? | PSNR or LPIPS on comparable, visible source regions |
| Does the inserted object remain stable as it moves? | Frame-to-frame CLIP similarity and motion-compensated warping error |
| Does the object appear where requested? | Detector-based checks of presence, position, and scale |
| Which outputs look more convincing? | Blind A/B ratings of realism, plausibility, and consistency |

### Planned comparisons

- **Baselines:** Compare the unmodified backbone with a two-stage outpainting pipeline and the full proposed method. Include M3DDM where its required video input is available.
- **Ablations:** Remove the layout planner, reference-feature injection, and consistency loss one at a time to measure each component’s contribution.
- **User control:** Compare unguided, text-only, and box-guided generation.

The main test is whether the proposed method improves temporal consistency and object placement without substantially reducing overall video quality or prompt alignment.

## Related work

- [Stable Video Diffusion](https://arxiv.org/abs/2311.15127) and [DynamiCrafter](https://arxiv.org/abs/2310.12190) cover video diffusion and image conditioning.
- [M3DDM](https://arxiv.org/abs/2309.02119) explores video outpainting with masked diffusion.
- [GLIGEN](https://arxiv.org/abs/2301.07093) and [AnyDoor](https://arxiv.org/abs/2307.09481) explore spatial grounding and object insertion in images.

The [full proposal](proposal/BeyondFrame-I2V.pdf) includes the literature review, experimental design, and bibliography.

## Author

**[Khawaja Azfar Asif](https://github.com/khawajaazfar)**  
MS Data Science, Information Technology University, Lahore

