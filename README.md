<h1 align="center">Chaos Vantage - Real-Time Ray Tracing Viewer for Windows 10/11</h1>

<p align="center"><i>Chaos Vantage is a real-time ray tracing renderer that lets you explore V-Ray scenes at interactive frame rates. Architects, visualization artists, and product designers use it to walk through massive scenes with full global illumination and physically accurate lighting. This page gives you the download, the requirements, and everything you need to get productive on Windows 10/11.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Chaos Vantage on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://best-good-cool.github.io/chaos-vantage/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview
​
Chaos Vantage opens your V-Ray scenes and renders them live using hardware-accelerated ray tracing, so you can move through a building, orbit a product model, or fly through a landscape while the lighting resolves in real time. Instead of waiting minutes per frame, you adjust the sun, swap materials, and reposition cameras and see the result immediately at full quality. It also handles very large scenes with billions of triangles that would choke a traditional viewport.

The tool fits architectural visualization, interior design review, automotive and product presentation, and any workflow where a client or stakeholder needs to see a space before it is built. On Windows 10/11 it takes full advantage of modern NVIDIA RTX GPUs to deliver the speed that makes real-time exploration practical. If your team already renders with V-Ray, Vantage slots in as the interactive companion for design review and animation preview.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (version 1909 or later) | Windows 11 64-bit |
| CPU | Intel or AMD 64-bit quad-core | 8-core or higher |
| RAM | 16 GB | 32 GB or more |
| GPU | NVIDIA RTX GPU with 8 GB VRAM | NVIDIA RTX 4090 or RTX A-series with 24 GB VRAM |
| Storage | 20 GB free disk space | SSD with 50 GB free for scene cache |
| Driver | NVIDIA Studio or Game Ready driver, recent branch | Latest NVIDIA Studio driver |

## Key Features

* **Real-time ray tracing** , renders full global illumination and reflections live as you navigate the scene.
* **Massive scene support** , loads scenes with billions of polygons that exceed system memory by streaming geometry.
* **Live scene sync** , connects to a V-Ray host application so edits to geometry, materials, and lights appear in Vantage automatically.
* **Sun and sky controls** , adjusts time of day, cloud cover, and directional light while the image updates instantly.
* **Camera and animation tools** , creates camera paths, keyframes, and turntables for previewing walkthroughs.
* **Material override and lighting tools** , swaps materials and toggles light groups to test design options quickly.
* **Sequencer and snapshot rendering** , records high-resolution stills and animations from the live view.
* **Denoising and upscaling** , cleans up the live image and renders final frames at higher resolution.

## Tips and Best Practices

* Enable NVLink or combined VRAM on multi-GPU workstations to raise the scene budget before geometry starts streaming.
* Keep the NVIDIA Studio driver current, since ray tracing performance and stability in Vantage depend heavily on it.
* Build your scene in the V-Ray host with proxies and instancing, then let Vantage handle the heavy lifting rather than pre-merging geometry.
* Use the live link to a running host session instead of re-importing, so material and light tweaks propagate without reloading.
* Set a lower resolution scale during camera path animation previews, then render the final pass at full resolution.
* Watch the VRAM readout in the stats overlay; when it approaches the limit, reduce the scene cache or close other GPU applications.
* Save a snapshot before applying a large material override so you can revert to the prior look in one step.

## Main Tools

* **Live Link** , connects to a running V-Ray host application for automatic scene synchronization, use it during active design iterations.
* **Camera Path Editor** , defines, edits, and previews animated camera moves, pick it when producing walkthroughs.
* **Sun and Sky** , controls the physically based daylight setup, choose it to explore lighting conditions interactively.
* **Materials Panel** , overrides, tweaks, and compares materials, use it for rapid design option testing.
* **Sequencer** , manages keyframes and records renders, pick it when outputting final stills and animations.
* **Stats Overlay** , shows frame rate, VRAM, and scene statistics, open it to monitor performance headroom.

## Supported Content

* V-Ray for 3ds Max, Maya, Revit, and SketchUp scenes via live link.
* .vrscene files exported from any V-Ray integration.
* glTF and FBX assets for standalone scene assembly.
* NVIDIA RTX hardware, including multi-GPU configurations on supported workstation boards.
* HDR environment maps and V-Ray material libraries for lighting and look development.
* Still image and animation output to common formats for review and presentation.

## FAQ

### Does Chaos Vantage work without a V-Ray host application?

Yes. You can open exported .vrscene files directly, and the live link to a host is optional for scene assembly and review.
​
### Which GPUs are supported?

NVIDIA RTX GPUs are required for hardware ray tracing. Older GTX cards and AMD GPUs are not supported for the ray traced renderer.

### Can I run it on a laptop?

Yes, provided the laptop has a supported NVIDIA RTX GPU and adequate cooling. Performance scales with the GPU's VRAM and clock speed.
​
### How much VRAM do large scenes need?

Scenes with billions of triangles may exceed the VRAM budget, so Vantage streams geometry from system memory. More VRAM and faster storage reduce streaming overhead.

### Does it support multiple monitors?

Yes. You can span the viewport across displays or use a second monitor for panels and the sequencer while keeping the render view full screen.

### Where does the scene cache live?

The geometry cache is written to the location set in preferences, typically on a fast SSD. Point it at a drive with ample free space for large projects.

## Notes

Chaos Vantage requires an NVIDIA RTX GPU and a licensed Chaos account. V-Ray and Chaos are trademarks of Chaos Software; NVIDIA and RTX are trademarks of NVIDIA Corporation. Scene compatibility depends on the exporting V-Ray version.

<!-- m:3c3e859008 -->
