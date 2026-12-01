# ProHexa65 3D Assets

A collection of GLB 3D models intended for testing real-time 3D scenes and audio-reactive visualizers in the ProHexa65 media-player project.

## Models in the source archive

| File | Size |
|---|---:|
| `asset_of_low-poly_cars_part_2.glb` | 7,638,636 bytes |
| `bmw_e92_gtr_free__low_poly.glb` | 738,308 bytes |
| `bmw_m3__low-poly_stylized.glb` | 767,832 bytes |
| `free_minecraft_wallpaper.glb` | 4,192,520 bytes |
| `low_poly_bmw_g80_m3.glb` | 353,124 bytes |

## Suggested project layout

```
assets/
  cars/
    asset_of_low-poly_cars_part_2.glb
    bmw_e92_gtr_free__low_poly.glb
    bmw_m3__low-poly_stylized.glb
    low_poly_bmw_g80_m3.glb
  misc/
    free_minecraft_wallpaper.glb
```

## Android integration

- Bundle models in the app's assets for reliable offline access, or download them from a hosted asset location and cache them locally.
- Use a GLB-capable renderer such as Filament (directly or through an Android integration) to display models.
- Keep rendering on the GPU and provide a low-detail / reduced-resolution mode for lower-end phones.
- Check each model's original license and attribution requirements before distributing it in an app.

## Upload status

This repository currently contains the project index only. The GitHub connection available in this session can create text files and Git objects, but it does not provide a binary-file upload route for the attached GLB files. The five model files still need to be added to the repository using GitHub's web upload or Git LFS if needed.
