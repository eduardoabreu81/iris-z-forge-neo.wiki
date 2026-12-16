# Iris-Z on reForge

The extension runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) with the same install as on Forge Neo. reForge loads FLUX.2 [klein] by itself; the extension adds Iris-Z to it in memory, when the WebUI starts, and changes no reForge file. Removing the extension leaves reForge as it was.

## Setup

| Part | File | Folder |
| :--- | :--- | :--- |
| Iris-Z checkpoint | `iris-z-small_int8_convrot`, or a Turbo one | `models/Stable-diffusion` |
| Text encoder | `qwen_3_8b_fp8mixed` | `models/text_encoders` |
| VAE | `flux2-vae` | `models/VAE` |

With **Text Encoder** and **SD VAE** on **Automatic**, reForge finds the two files by these names.

| Checkpoint | Sampler | Schedule type | Steps | CFG |
| :--- | :--- | :--- | :--- | :--- |
| Iris-Z | Euler | Flux2 | 50 | 4 |
| Iris-Z Turbo | Euler | Flux2 | 8 | 1 |

**Flux2** is a schedule the extension adds to reForge's list.

## Depth

The **Iris-Z** accordion in img2img works as on Forge Neo. Both pictures on the right were made on reForge:

<a href="images/reforge-depth.jpg"><img src="images/reforge-depth.jpg" alt="A couple running down a street in Lisbon in the rain, its depth map, and the same scene repainted as a neon city" width="900"></a>

Depth to Image, 1024x1024, 50 steps, CFG 4, seed 42:

```text
A cinematic night view of a steep street in a futuristic city in the rain: a young couple in glowing raincoats runs downhill laughing, a driverless pod tram with a bright headlight climbs behind them, holographic signs and neon tubes in magenta and cyan cover the facades, the wet pavement mirrors the lights
```

## Compared with Forge Neo

- The same prompt, settings and seed give nearly the same picture, not the same pixels. Parts of the scene can come out different, for better or worse
- Times on an A40 with the INT8 checkpoint at 1024x1024: about 2 and a half minutes for 50 steps at CFG 4 on both
- Iris-Z-big is not supported on either
