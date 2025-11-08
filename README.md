# Ray Tracer Implementation

A complete software-based ray tracing engine implemented in Python for Computer Graphics coursework at IIITM Gwalior.

## Overview

This project implements a physically-based ray tracing pipeline that renders 3D scenes with realistic lighting, shadows, and reflections. The implementation follows Peter Shirley's "Ray Tracing in One Weekend" methodology, adapted for academic requirements with interactive controls and performance benchmarking.

## Features

### Core Ray Tracing Pipeline
- **Ray Generation**: Perspective camera with configurable field of view and aspect ratio
- **Intersection Testing**: Analytical sphere-ray intersection using quadratic equation solver
- **Material System**: Physically-based materials including Lambertian diffuse and metal reflections
- **Lighting Model**: Point lights with inverse-square falloff and shadow ray casting
- **Recursive Path Tracing**: Multi-bounce global illumination (up to 50 bounces)
- **Anti-Aliasing**: Monte Carlo sampling with configurable samples per pixel

### Advanced Features
- **Multiprocessing**: Parallel rendering using CPU cores with chunked scene division
- **Progress Tracking**: Real-time progress bars using tqdm
- **Interactive Controls**: Live parameter adjustment via ipywidgets sliders
- **Performance Benchmarking**: Automated testing with visualization graphs
- **Gamma Correction**: Proper sRGB color space conversion
- **Depth of Field**: Configurable aperture and focus distance (currently disabled for clarity)

### Acceleration Structure
- **Current**: Brute-force O(n) intersection testing for all primitives
- **Extensible**: BVH (Bounding Volume Hierarchy) stub provided for optimization
- **Documentation**: AABB ray intersection algorithm explained with implementation guide

## Mathematical Foundations

### Ray Equation
A ray is parameterized as:
```
P(t) = O + t·D
```
where `O` is the origin, `D` is the normalized direction, and `t` is the distance along the ray.

### Sphere-Ray Intersection
For a sphere centered at `C` with radius `r`, solve the quadratic equation:
```
at² + bt + c = 0

where:
  a = D·D
  b = 2(O - C)·D
  c = |O - C|² - r²
```

The discriminant `Δ = b² - 4ac` determines intersection:
- `Δ < 0`: No intersection
- `Δ = 0`: Tangent (one intersection)
- `Δ > 0`: Two intersections (use nearest positive t)

### Lambertian Diffuse Shading
Diffuse reflection follows Lambert's cosine law:
```
I = max(0, N·L) × Color
```
where `N` is the surface normal and `L` is the light direction.

### Metal Reflection
Perfect reflection vector:
```
R = V - 2(V·N)N
```
With optional fuzz parameter for rough surfaces (scattered reflection cone).

## Installation

### Prerequisites
- Python 3.7 or higher
- Jupyter Notebook or JupyterLab

### Install Dependencies
```bash
pip install jupyter numpy matplotlib pillow ipywidgets tqdm pandas
```

### Enable Jupyter Widgets (if needed)
```bash
jupyter nbextension enable --py widgetsnbextension
```

## Usage

### Launch the Notebook
```bash
cd "path/to/project"
jupyter notebook ray_tracer.ipynb
```

### Run the Ray Tracer
1. **Execute All Cells**: Click "Kernel" → "Restart & Run All"
2. **Wait for Test Render**: Small preview (100×56 pixels) renders first (~5-10 seconds)
3. **Use Interactive Controls**: Adjust sliders in Cell 12 to re-render with different parameters
4. **Run Benchmark**: Cell 14 automatically benchmarks performance (optional, can be commented out)

### Interactive Parameters
- **Width**: 200-800 pixels (default: 400)
- **Height**: 100-450 pixels (default: 225)
- **Samples**: 10-200 samples per pixel (default: 50)
- **FOV**: 20-60 degrees field of view (default: 40)

Higher samples = less noise but slower render time.

## Scene Configuration

The default scene includes:
- **Ground Plane**: Large yellow sphere (radius 100) simulating infinite plane
- **Center Sphere**: Red Lambertian diffuse material
- **Left Sphere**: Silver metal with perfect reflection
- **Right Sphere**: Gold metal with slight fuzz (rough reflection)
- **Point Light**: White light positioned above the scene at (2, 2, 0)

### Customizing the Scene

Edit the `setup_scene()` function to add more objects:

```python
# Add a new sphere
blue_material = Lambertian([0.2, 0.4, 0.8])  # RGB color
world.add(Sphere([0.5, 0.5, -1.5], 0.3, blue_material))

# Add a reflective sphere
mirror_material = Metal([0.9, 0.9, 0.9], fuzz=0.0)
world.add(Sphere([-0.5, 0.3, -0.8], 0.2, mirror_material))
```

### Adjusting Camera Position

Modify camera parameters in `setup_scene()`:

```python
camera = Camera(
    lookfrom=[3, 2, 3],    # Camera position in world space
    lookat=[0, 0, -1],     # Point camera looks at
    vup=[0, 1, 0],         # Up vector (usually Y-axis)
    vfov=40,               # Vertical field of view (degrees)
    aperture=0.1,          # Aperture size for depth of field
    focus_dist=3.5         # Focus distance
)
```

### Adding More Lights

Extend the `lights` list:

```python
lights = [
    PointLight([2, 2, 0], 2.0, (1, 1, 1)),      # White main light
    PointLight([-2, 1, -1], 1.5, (1, 0.8, 0.6)) # Warm fill light
]
```

## Implementation Details

### Architecture

```
ray_tracer.ipynb
├── Cell 1: Library Imports
├── Cell 2: Mathematical Foundations (Markdown)
├── Cell 3: Vector Utilities & Ray Class
├── Cell 4: Material System (Lambertian + Metal)
├── Cell 5: Geometry (Sphere + World Scene Graph)
├── Cell 6: BVH Acceleration Documentation
├── Cell 7: Camera & Lighting System
├── Cell 8: Ray Tracing Core (trace_ray function)
├── Cell 9: Scene Setup
├── Cell 10: Rendering Engine (multiprocessing)
├── Cell 11: Test Render
├── Cell 12: Interactive Controls
├── Cell 13: Performance Benchmark Function
├── Cell 14: Benchmark Execution
└── Cell 15: Technical Analysis (Markdown)
```

### Key Classes

#### `Ray`
Represents a ray with origin and direction.
```python
ray = Ray(origin=[0, 0, 0], direction=[0, 0, -1])
point = ray.at(t=5.0)  # Point 5 units along ray
```

#### `Material` (Base Class)
- `Lambertian(color)`: Diffuse material with random reflection
- `Metal(color, fuzz)`: Reflective material with optional roughness

#### `Sphere`
Primitive geometry with analytical intersection testing.
```python
sphere = Sphere(center=[0, 0, -1], radius=0.5, material=mat)
hit_record = sphere.hit(ray, t_min=0.001, t_max=1000)
```

#### `World`
Scene container with brute-force intersection testing.
```python
world = World()
world.add(sphere1)
world.add(sphere2)
closest_hit = world.hit(ray)
```

#### `Camera`
Perspective camera with configurable parameters.
```python
camera = Camera(lookfrom, lookat, vup, vfov, aspect)
ray = camera.get_ray(u, v)  # u, v in [0, 1]
```

#### `PointLight`
Light source with position, intensity, and color.
```python
light = PointLight(position=[2, 2, 0], intensity=2.0, color=(1, 1, 1))
```

### Rendering Process

1. **Setup**: Initialize world, camera, and lights
2. **Ray Generation**: For each pixel, generate multiple rays (Monte Carlo sampling)
3. **Intersection Testing**: Find closest object hit by ray
4. **Shading**: Compute direct lighting from point lights with shadow rays
5. **Material Scattering**: Generate reflected/scattered rays based on material
6. **Recursion**: Trace scattered rays up to max depth
7. **Color Accumulation**: Average all samples per pixel
8. **Post-Processing**: Apply gamma correction (square root for sRGB)

### Multiprocessing Strategy

The renderer divides the image into horizontal chunks:
- Each chunk is rendered independently by a worker process
- Progress bar tracks chunk completion
- Fallback to single-threaded if multiprocessing fails (Windows compatibility)

## Performance

### Typical Render Times (4-core CPU)

| Resolution | Samples/Pixel | Render Time | Rays/Second |
|------------|---------------|-------------|-------------|
| 200×112    | 10           | ~2-5s       | 0.5-1.1 M   |
| 400×225    | 50           | ~25-60s     | 0.2-0.4 M   |
| 800×450    | 100          | ~3-5min     | 0.15-0.3 M  |

### Performance Tips
- **Reduce samples** for faster previews (10-20 samples)
- **Increase samples** for final quality (100-200 samples)
- **Lower resolution** during development (200×112)
- **Disable benchmark** by commenting out Cell 14 to save time
- **Close other apps** to maximize CPU availability

### Optimization Opportunities
1. **BVH Implementation**: Reduce O(n) to O(log n) intersection tests
2. **GPU Acceleration**: Port to CUDA/OpenCL for 100x+ speedup
3. **Vectorization**: Batch process multiple rays simultaneously
4. **Adaptive Sampling**: Focus samples on high-variance regions
5. **Denoising**: Use AI denoiser for fewer samples with same quality

## Output Files

Running the notebook generates:
- `raytrace_<width>x<height>_<samples>spp.png`: Rendered images
- `raytracing_benchmark.png`: Performance analysis graphs

All PNG files are saved in the same directory as the notebook.

## Troubleshooting

### Import Errors
```bash
# Reinstall dependencies
pip install --upgrade numpy matplotlib pillow ipywidgets tqdm pandas
```

### Multiprocessing Fails
The renderer automatically falls back to single-threaded mode. If you see:
```
⚠️ Multiprocessing failed, falling back to single-threaded...
```
This is normal on some Windows configurations. Rendering still works but slower.

### Memory Issues
Reduce resolution or samples per pixel:
```python
img = render_scene(nx=200, ny=112, ns=10)  # Small, fast render
```

### Widget Display Issues
If interactive sliders don't appear:
```bash
jupyter nbextension enable --py widgetsnbextension
# Restart Jupyter after enabling
```

### Slow Performance
- Close background applications
- Reduce `chunk_size` parameter if system has fewer CPU cores
- Use test render settings for development

## Extensions and Future Work

### Planned Features
- [ ] **Dielectric Materials**: Glass with refraction (Snell's law)
- [ ] **Texture Mapping**: UV coordinates and image textures
- [ ] **Normal Mapping**: Per-pixel normal perturbation
- [ ] **Triangle Meshes**: Load OBJ models
- [ ] **Area Lights**: Soft shadows
- [ ] **Environment Maps**: IBL (Image-Based Lighting)
- [ ] **Tone Mapping**: HDR to LDR conversion (Reinhard, ACES)

### Academic Extensions
- Implement BVH acceleration structure (provided stub in Cell 6)
- Add refractive materials with total internal reflection
- Implement bidirectional path tracing for caustics
- Add volumetric rendering (participating media)
- Implement photon mapping for caustics

## Technical Specifications

- **Language**: Python 3.7+
- **Rendering**: Software ray tracing (CPU-based)
- **Parallelization**: Multiprocessing with chunk-based division
- **Color Space**: Linear RGB with gamma correction to sRGB
- **Anti-Aliasing**: Stochastic supersampling (Monte Carlo)
- **Acceleration**: Brute-force O(n) with BVH extension point
- **Primitives**: Analytical spheres (triangles not yet implemented)

## References

1. Peter Shirley - *Ray Tracing in One Weekend* series
2. Matt Pharr, Wenzel Jakob, Greg Humphreys - *Physically Based Rendering* (PBR Book)
3. SIGGRAPH Course Notes - *Introduction to Real-Time Ray Tracing*
4. Scratchapixel 2.0 - Ray Tracing tutorials

## License

This project is created for educational purposes as part of the Computer Graphics course at IIITM Gwalior. Feel free to use and modify for learning purposes.

## Author

**Course**: Computer Graphics (Semester V)  
**Institution**: IIITM Gwalior  
**Date**: November 8, 2025

---

## Quick Start Guide

```bash
# 1. Install dependencies
pip install jupyter numpy matplotlib pillow ipywidgets tqdm pandas

# 2. Launch notebook
jupyter notebook ray_tracer.ipynb

# 3. In Jupyter: Kernel → Restart & Run All

# 4. Adjust interactive sliders in Cell 12 for custom renders

# 5. Export: File → Download as → Notebook (.ipynb)
```

For questions or issues, refer to the Technical Analysis section (Cell 15) in the notebook for detailed implementation notes and performance characteristics.

