# MatMorph SEM 3D: pseudo-3D surface plots from SEM images (Free edition)

[中文](README.md)

Turn scanning electron microscope (SEM) images into publication-ready pseudo-3D surface plots. Open the page, import an image, select a region, download.

- **Online**: <https://matmorph.com/tools/sem3d/>
- **Offline**: download [`index.html`](index.html) and open it in your browser. Nothing to install.

Everything runs in your browser. **Images are never uploaded to any server.**

| Classic style (after ImageJ 3D Surface Plot) | 3D perspective style |
|---|---|
| ![Classic style](docs/images/example_ij.png) | ![3D perspective style](docs/images/example_3d.png) |

> The figures above use a computer-generated example image ([input](docs/images/example_input.jpg)), not a real sample.

## Features

- **Import** TIF, PNG or JPG; several at once or by drag and drop. The pixel size is read from Zeiss SmartSEM TIFs; for other images, type it in or click both ends of the scale bar.
- **Data bar removed automatically**, so it does not end up in the plot.
- **Region selection**: drag and resize a square on the image, or use the whole image. Each image keeps its own region.
- **Two styles**: classic (ImageJ Fire LUT, orthographic) and 3D perspective (drag to rotate). Relief height, contrast stretch, smoothing and lighting are under "Advanced settings".
- **Export** PNG or TIFF at three resolutions (up to 900 dpi for the classic style, 600 dpi for 3D perspective), with the dpi written into the file.
- **Multi-panel figures**: a/b/c/d layouts at journal widths (8.5 cm single column, 17.5 cm double column, or custom), up to 1200 dpi.
- **Methods text** in Chinese and English, generated from the current images and settings.
- **Saved settings**: remembered automatically; named presets; export to a file.
- **Chinese / English interface**, switch in the top-right corner.

## Note

The z axis of a pseudo-3D plot is **gray level** (secondary-electron signal), not the true height of the sample. Please say so in your paper; the generated methods text already does.

## How to cite

> MatMorph SEM 3D (v1.0.0). https://matmorph.com/tools/sem3d/

See also [`CITATION.cff`](CITATION.cff) ("Cite this repository" on GitHub).

## Need quantitative analysis?

| | Free (this repository) | Pro / MatMorph services |
|---|:-:|:-:|
| Import, scale, region, both styles | ✅ | ✅ |
| PNG / TIFF export, multi-panel figures, presets | ✅ | ✅ |
| Methods text (plotting) | ✅ | ✅ |
| Surface texture: fractal dimension, roughness Sa/Sq/Ssk/Sku, GLCM, sub-region error bars, comparison charts, CSV | | ✅ |
| One-click export of all results | | ✅ |
| Particle size distribution, porosity, grain size and orientation, crack detection | | ✅ |
| Custom analyses, batch processing, on-premise deployment | | ✅ |

See [matmorph.com](https://matmorph.com/).

## Browsers

Recent Chrome, Edge, Firefox or Safari. TIF support is limited to uncompressed 8- or 16-bit images; save compressed TIFs as PNG first.

## License

[GNU AGPL-3.0](LICENSE). For a commercial licence without the AGPL obligations, contact [MatMorph](https://matmorph.com/).
