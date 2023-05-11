# Creating images for the generator

There are two types of images used by the generator:
- Azure service images
- Author images

Read on to learn how to create these images.

## Azure Service Icons

The [Azure architecture icons](https://learn.microsoft.com/en-us/azure/architecture/icons/) link provides an excellent source of high quality Azure icons in SVG format.

You will need to convert the SVG to PNG format with a height of 130px. I use the [Inkscape](https://inkscape.org/) application to convert the SVG to PNG format. It's available for Windows, macOS, and Linux. It's a free, open-source, and an excellent app for batch converting SVG to PNG format.

### Converting SVG to PNG format

From a terminal window, navigate to the folder containing the .svg files, start `bash`, then run the following command to convert the SVG to PNG format. This command will convert all the SVG files in the current folder to PNG format with a uniform height of 130 pixels.

```bash
for f in *.svg; do inkscape "$f" -d 300 -h 130 -o "${f%.*}.png"; done
```

## Author Images

The author images are stored in the `assets/authors` folder. The author images are used to generate the daily blog post banners. Ideally the author images should be at least 300x300 pixels. The images are downscaled to 240x240 pixels by the generator.py script.

### Removing the background from author images

On macOS, use the built in image background remover. The easiest way to remove the images from a batch of images is to use `Quick Actions`.

1. Select all the images in the folder from Finder.
2. Right click on the images, select `Quick Actions` and then `Remove Background`.
