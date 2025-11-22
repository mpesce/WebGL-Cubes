# WebGL Cubes - Modern Version

A modernized version of the famous [AlteredQualia WebGL Cubes demo](https://alteredqualia.com/three/examples/webgl_cubes.html), updated to use the latest three.js framework (r169) with comprehensive line-by-line documentation.

## What is this?

This demo renders **150,000 individual cubes** (1.8 million triangles) animated entirely on the GPU using custom GLSL shaders. Each cube rotates around its own center at varying speeds, creating a mesmerizing visual effect.

## Features

- **Modern three.js**: Updated from legacy three.js (r49-r60 era) to latest version (r169)
- **Single HTML file**: Completely portable - just open in a browser
- **Fully commented**: Every single line is explained in detail
- **GPU-powered animation**: All rotation calculations happen in vertex shaders
- **Custom lighting**: Three light sources (1 directional, 2 point lights) with distance attenuation
- **Optimized rendering**: Single draw call, single geometry, 1.8M triangles per frame

## Technical Details

### Performance Optimizations

1. **BufferGeometry**: All 1.8M triangles stored in typed arrays for efficient GPU transfer
2. **Single draw call**: All cubes use one mesh instead of 150,000 separate objects
3. **GPU animation**: Quaternion rotations calculated in vertex shader, not CPU
4. **Vertex color trick**: Cube center positions stored in color attributes to minimize data transfer

### Shader Magic

- **Vertex Shader**: Rotates each cube around its center using quaternion math
- **Fragment Shader**: Implements custom Phong-style lighting with three colored lights

### Key Modernizations

The original code used many deprecated APIs that have been updated:

| Old API | New API |
|---------|---------|
| `geometry.attributes = {...}` | `geometry.setAttribute(...)` |
| `vector.multiplySelf()` | `vector.multiply()` |
| `vector.multiplyVector3()` | `vector.applyMatrix4()` |
| `vector.crossSelf()` | `vector.cross()` |
| `THREE.Math.randFloat()` | `THREE.MathUtils.randFloat()` |
| `vertexColors: THREE.VertexColors` | `vertexColors: true` |
| Old renderer options | Modern constructor syntax |

## Usage

Simply open `webgl_cubes_modern.html` in any modern web browser that supports WebGL. No build process or dependencies required!

```bash
# Open in your default browser (macOS)
open webgl_cubes_modern.html

# Open in your default browser (Linux)
xdg-open webgl_cubes_modern.html

# Open in your default browser (Windows)
start webgl_cubes_modern.html
```

## Requirements

- A modern web browser with WebGL support (Chrome, Firefox, Safari, Edge)
- Decent GPU (integrated graphics should work, but dedicated GPU recommended)

## Credits

- **Original demo**: [AlteredQualia](https://alteredqualia.com/)
- **three.js**: [mrdoob and contributors](https://threejs.org/)
- **Modernization**: Updated for educational purposes with extensive documentation

## Learn More

This demo is an excellent learning resource for:

- Understanding BufferGeometry and attribute buffers
- Writing custom GLSL shaders (vertex and fragment)
- Implementing GPU-based animation techniques
- Quaternion rotation mathematics
- Custom lighting models in WebGL
- Performance optimization for large-scale 3D scenes

## Sources

- [WebGL Cubes by AlteredQualia - Experiments with Google](https://experiments.withgoogle.com/webgl-cubes)
- [three.js examples](https://threejs.org/examples/)
- [trueinteractions/ti-tests - GitHub](https://github.com/trueinteractions/ti-tests/blob/master/webgltest/webgl_cubes.html)
