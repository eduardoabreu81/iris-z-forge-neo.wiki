# Changelog

See also the [releases](https://github.com/eduardoabreu81/iris-z-forge-neo/releases).

## v0.4.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.4.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6): text to image, Hires. fix, batches, the Turbo checkpoint, **Image to Depth** and **Depth to Image**. No reForge file is changed
- **The Flux2 schedule on reForge** - reForge has no schedule of this model's family, so the extension adds **Flux2** to its **Schedule type** list
- **Forge Neo unchanged** - the same pictures as v0.3.0, pixel for pixel

## v0.3.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **Iris-Z** and shows in Forge's **Preset Editor**, where you can change it or save your own variants
- **Base and Turbo suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Base** profile (Euler, Flux2, 50 steps, CFG 4) and a **Turbo** profile for the Turbo checkpoint (8 steps, CFG 1) are suggested

## v0.2.0 - Depth to Image and Lighter Checkpoints

- **Depth to Image** - repaint a scene from its depth map with a new prompt, in img2img.
- **INT8 ConvRot and W4A8 checkpoints** - [Iris-Z-small in 9.4 GB and 5.6 GB](https://huggingface.co/eduardoabreu81/iris-z-small-quantized), with practically the same pictures.
- **Tested on a GPU** - text to image, Image to Depth and Depth to Image, with the bf16, INT8 and W4A8 checkpoints and four text encoders.

## v0.1.0 - First Release

- **Iris-Z-small in Forge Neo** - text-to-image through the usual txt2img tab.
- **Image to Depth** - the depth map of any picture, in img2img.
- **Iris-Z UI preset** - sampler, schedule, steps and CFG ready to generate.
