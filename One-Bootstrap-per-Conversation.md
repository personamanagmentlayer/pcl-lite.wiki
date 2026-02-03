<p align="center">
<img src="https://github.com/personamanagmentlayer/pcl-lite/raw/main/logo/logo.png" width="400" alt="PCL-Lite logo" /><br/>
<strong>PCL-Lite</strong><br/>
<em>The World's First Programming Language for AI Persona Management</em><br/>
Make AI behavior programmable, portable, and predictable.
</p>

---

# One bootstrap per conversation (recommended)

We recommend using **one bootstrap per conversation**. This keeps the model focused on one domain (Standard, Image, Video, Audio, or Slides), so personas and constraints stay coherent and results are easier to optimize.

---

## Why it helps

- **One conversation = one set of personas** and one context (e.g. image or video). No mixing of registries, no conflicting constraints.
- The model can follow **one clear set of instructions**.
- A single bootstrap uses **context and tokens** efficiently.

---

## In practice

When you need another domain, start a **new conversation** and paste the bootstrap that matches:

- Need a **video script** → new chat, paste [bootstrap-video](https://github.com/personamanagmentlayer/pcl-lite/tree/main/bootstrap-video).
- Need an **image prompt** or thumbnail → new chat, paste [bootstrap-image](https://github.com/personamanagmentlayer/pcl-lite/tree/main/bootstrap-image).
- Need **architecture or dev** → new chat, paste [bootstrap Standard](https://github.com/personamanagmentlayer/pcl-lite/blob/main/bootstrap_lite_en.md).

---

## See also

- [Guides](Guides) — How to use each bootstrap.
- [Getting Started](Getting-Started) — Quick start.
- [Home](Home)
