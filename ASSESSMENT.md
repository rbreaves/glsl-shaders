# glsl-shaders assessment

Reviewed 2026-12-22 against `45a37b2e7c3f50c3f392614315d13345bdcbf5f0`. Static review only.

Shallow fork of the upstream libretro GLSL shader collection, carried on a feature branch that adds a soft-light overlay blend pass layered on the handheld retro-v2 shader. Three presets (default, subtle, and with image adjustments) plus border and shine textures are implemented, with optional 8:7 aspect boxing and border variants. Gaps are a large unreferenced texture left after the switch to 720p overlays and no documentation for the new presets.

## Evidence

- `reshade/retro-v2-softlight.glslp`
- `reshade/retro-v2-softlight-subtle.glslp`
- `reshade/retro-v2-softlight-image-adjustments.glslp`
- `reshade/shaders/blendsoftlight/blendsoftlight.glsl`
- `reshade/shaders/blendsoftlight/shine_subtle.png`

## Initial suggestions

- [Remove unreferenced full-size subtle shine texture](cards/fa74a454-4918-583a-9043-d2405fe52167.md)
- [Document soft-light presets and parameters](cards/7ba14937-af0b-5062-beb2-875d65fae21a.md)
