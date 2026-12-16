---
"ants": patch
"brain2print": patch
"browserqc": patch
"deface": patch
"degibbs": patch
"disconnectome": patch
"dwi2trx": patch
"dwicorrect": patch
"dwidenoise": patch
"edgereg": patch
"elastix": patch
"fireants": patch
"greedy": patch
"hmc": patch
"lcmodel": patch
"me-ica": patch
"n4": patch
"nesvor": patch
"noddi": patch
"phantomkit": patch
"reproin": patch
"sdc": patch
"synthsr": patch
---

Upgrade `@niivue/niivue` from `1.0.0-rc.9`–`1.0.0-rc.16` to `1.0.0-rc.33` across all 23 apps still pinned to WebGPU-default prereleases. NiiVue `1.0.0-rc.26+` defaults to `webgl2`, avoiding cross-API Vulkan-to-OpenGL DMA-BUF tiling corruption on Linux Intel Xe2 GPUs in Chromium-based browsers (Brave, Chrome, Chromium) and consolidating the lockfile onto the repository's standard `1.0.0-rc.33` release.
