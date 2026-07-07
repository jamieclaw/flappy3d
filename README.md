# Flappy 3D

A 3D take on Flappy Bird built with [Three.js](https://threejs.org/) — PBR materials, real-time shadows, custom GLSL sky-gradient and animated water shaders, bloom post-processing, and drifting cloud billboards. Mobile-friendly with tap controls and adaptive quality that automatically scales shadows / resolution / effects down on weaker GPUs to keep the frame rate smooth.

**▶ Play: https://jamieclaw.github.io/flappy3d/**

## Controls
- **Tap** (mobile) · **Click** · **Space / ↑** to flap
- Fly through the gaps between pipes. Don't hit anything.

## Tech
- Three.js 0.160 (via importmap CDN, no build step)
- Custom shaders: sky-dome gradient, wave-displaced water with fresnel + specular + foam
- `EffectComposer` + `UnrealBloomPass` for glow
- PCF soft shadows, ACES filmic tone mapping, sRGB output
- Adaptive quality: monitors FPS and steps down pixel ratio / shadow map / bloom if it drops below 40fps
- Single self-contained `index.html` — zero dependencies to install

## Local dev
```bash
python3 -m http.server 8842
# open http://localhost:8842
```
