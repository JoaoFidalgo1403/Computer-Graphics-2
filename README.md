# Computer Graphics 2: Mathematical Carousel

Second project for the **Computer Graphics (CG)** course at Instituto Superior Técnico, 2023/2024.

An animated **carousel of mathematical surfaces** built with **Three.js**: three rotating rings carrying parametric shapes, a Möbius strip at the centre, a textured sky dome, several kinds of light and material you can switch between, and support for **virtual reality**.

<p align="center">
  <img src="docs/carousel.gif" alt="The carousel in motion" width="480">
</p>

## Course Objectives

- Learn the basics of interactive computer graphics
- Understand how synthetic images are created from 3D scenes
- Master the elementary geometric transformations and every stage of the 3D viewing pipeline
- Design and build interactive graphics applications

## What It Does

- **The carousel:** a central disk and three concentric rings, each spinning at its own speed and direction. Each ring can also move up and down independently.
- **Parametric surfaces:** the rings carry objects generated from our own parametric equations, such as a hyperboloid, hollow and irregular cylinders, cones and a twisted plane, each spinning on its own axis.
- **Möbius strip:** a Möbius strip, also built from its parametric equation, sits above the centre.
- **Sky dome:** the scene sits inside a dome textured with a painting by Oskar Fischinger.
- **Lighting:** a directional light, a soft ambient light, a ring of point lights around the centre and a spotlight under each parametric object, each group switchable on and off.
- **Materials:** every object can switch between Lambert, Phong, Toon and Normal shading, or turn lighting off entirely.
- **Virtual reality:** with a WebXR headset, the scene can be viewed in VR, from a camera placed as if riding on the carousel.

## Controls

| Key | Action |
|---|---|
| `1` / `2` / `3` | Start or stop the inner, middle or outer ring moving up and down |
| `4` / `5` | Overview camera / rider's-eye camera |
| `9` | Toggle wireframe |
| `D` | Toggle the directional light |
| `P` | Toggle the point lights |
| `S` | Toggle the spotlights |
| `Q` / `W` / `E` / `R` | Lambert / Phong / Toon / Normal material |
| `T` | Turn lighting calculations off or back on |

## Running

The project is a static web page. Serve the folder with any local web server and open it in a browser:

```bash
python3 -m http.server
# then open http://localhost:8000
```

## Repository Structure

```
index.html            # Page and Three.js import
js/carousel.js        # Scene, parametric surfaces, lights, materials, cameras and animations
OskarFischinger.png   # Sky dome texture
```
