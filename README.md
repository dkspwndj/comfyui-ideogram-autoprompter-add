# ComfyUI Ideogram 4 Autoprompter - Manual Tools Build

This is an **unofficial modified build** of:

- Original project:  
  https://github.com/collbroGTR/comfyui-ideogram-autoprompter

Additional manual drawing/editor functionality was adapted from or inspired by:

- KJNodes for ComfyUI by Kijai:  
  https://github.com/kijai/ComfyUI-KJNodes

This modified build is distributed under **GPL-3.0**, following the license of the original projects.

---

## What is this?

An AI autoprompter node for **Ideogram 4's structured JSON caption format**.

Describe an idea, or drop a reference image into the node, click **Generate**, and a vision LLM builds a full Ideogram-style JSON caption:

- high-level description
- background
- placed elements
- bounding boxes
- descriptions
- rendered text
- color palettes

The generated regions remain editable on a visual canvas.

This modified version adds extra manual correction tools so that the user can more easily adjust or improve the generated bounding boxes before exporting the final JSON prompt.

---

## Main modifications in this build

Compared to the original Autoprompter node, this build adds:

- Background image workflow improvements
- Manual ellipse / circle tool
- Manual diagonal line tool
- Manual closed diagonal shape tool
- Manual curve tool
- Manual Bezier tool
- Editable color for manually created regions
- Improved manual bbox correction workflow
- Better visual editing workflow for Ideogram 4 JSON prompt construction

The final prompt output is still **bbox-centric** and compatible with the original Ideogram 4 JSON prompt workflow.

---

## Important note

This is **not an official release** from collbroGTR or Kijai.

This is a personal / community modification intended to demonstrate a more controllable Ideogram 4 workflow using visual bbox editing and manual composition tools.

If you need the original version, use:

https://github.com/collbroGTR/comfyui-ideogram-autoprompter

If you need KJNodes, use:

https://github.com/kijai/ComfyUI-KJNodes

---

## Install

Copy this folder into:

```text
ComfyUI/custom_nodes/

Then install requirements into the ComfyUI Python environment:

pip install -r requirements.txt

torch is provided by ComfyUI.
For the optional 4-bit local-model toggle, also install:

pip install bitsandbytes

Note: bitsandbytes is CUDA-only. Without it, the local model simply loads in full precision.

Engines

Local
Default local model:

https://huggingface.co/huihui-ai/Huihui-Qwen3-VL-4B-Instruct-abliterated

It is downloaded automatically on first generation via transformers.
The model is unloaded after each generation by default. You can point the model-id field to another compatible Qwen3-VL checkpoint.

Gemini
Paste a Gemini API key, click Fetch models, select a model, then click Generate.
The API key is kept in memory for the current session only. It is not saved into the workflow.

Usage
Add the Ideogram 4 Autoprompter node.
Pick an engine.
Type an idea and/or load a reference image.
Click Generate.
The node generates an Ideogram 4 JSON-style prompt with bbox regions.
Edit the generated regions on the canvas.
Use the manual tools if needed:
Select
Ellipse
Diagonal
Closed diagonal
Curve
Bezier
Adjust region descriptions, object/text type, and color palettes.
Use the prompt output as the final Ideogram 4 JSON caption string.
Use the preview output to check the visual layout.

Generation happens on the node UI via the Generate button, not during graph execution.

Why this modification exists

Natural-language-only prompting often produces attractive images, but it can fail to match the exact composition the user has in mind.
This modified build is intended for users who want more control over:

object placement
character position
diagonal body direction
circular / oval composition guidance
manual bbox correction
visual JSON prompt editing

It is especially useful for testing Ideogram 4-style structured prompting workflows.

License

This project is distributed under GPL-3.0.
This build is based on:

collbroGTR/comfyui-ideogram-autoprompter
kijai/ComfyUI-KJNodes

Please keep the original license and credits when redistributing modified versions.