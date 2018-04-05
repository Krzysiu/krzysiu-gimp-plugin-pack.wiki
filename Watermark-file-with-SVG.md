This plugin watermarks image with SVG file. The size of watermark and margins depends on the image size. This way you can watermark many different images without changing the settings. The plugin adds watermark as separate layer, so the opacity and/or blending mode can be tuned later.

## Result
Bottom-right corner, 30% of image size, 1% margin, 60% opacity<br>
![Example #1](http://download.krzysiu.net/gimp-plugin-pack/watermark-file-black.jpg)

Inverted colors, top-left corner, 8% of image size, 3% margin, 22% opacity<br>
![Example #2](http://download.krzysiu.net/gimp-plugin-pack/watermark-file-white.jpg)


## The watermark file
The watermark file have to be an SVG file which Gimp can open. Such file can be created using open source editor with native SVG support - [Inkscape](https://inkscape.org/). The watermark file needs to fit certain requirements:
* transparent background
* no margins (Inkscape: File>Document Properties...>Resize page to content...>Resize page to drawing or selection)
* for "invert colors" option: solid black or white color
* the size of the watermark should be minimally as large as the largest rendered watermark<br><sup>Example: if the biggest image we watermark is 10&nbsp;000 px wide and the biggest watermark we use is 20%, the vector drawing width have to be at least 2000 px wide</sup>
* preferably opaque, as plugin handles opacity by itself

## Setting the default watermark file
There are a few ways to choose the watermark file.
1. By default the plugin excepts file named `watermark-image.svg` located in the same directory, as the plugin file (`watermark-image.py`). Rename your watermark file to fit the default path.
2. Run plugin, choose the proper file and select option "Set this file as default". After restarting Gimp, the plugin will use this file by default.<br><sup>The alternative, manual way: create file `watermark-image.ini` in the plugin directory. The only content of the file should be a path to the watermark file.</sup>

# Options
* **Watermark file** - path to SVG file with watermark
* **Set this file as default** - if set, the chosen watermark file path will be set as default. To apply it, restart Gimp. Remember to unset this option if you are going to repeat filter.
* **Watermark width (% of image)** - size of the watermark relative to watermarked image
* **Margin (% of image)** - margin from the border relative to watermarked image
* **Position** - the corner where the watermark will be placed
* **Opacity (%)** - opacity of the watermark
* **Invert colors** - inverts colors - can be used to quickly switch color - if the watermark is black and image is dark, you can turn it on to get white watermark

# Known issues
To check if the problem is with watermark file itself, just open it in Gimp. For compatibility reasons it's a good practice to convert text to path.

The plugin will crash if:
* file `watermark-image.ini` exists, but it cannot be read
* "Set this file as default" is on, but `watermark-image.ini` can't be written
