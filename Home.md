# Krzysiu Gimp Plugin Pack
## Plugin list
+ [Highlight selection](../wiki/Highlight-selection) <sub>`select-highlight.py`</sub> - fill selection with color and border it
+ [Render cloudy background](../wiki/Render-cloudy-background) <sub>`cloudy-background.py`</sub> - renders random clouds/gradients in chosen color, very nice for backgrounds
+ [Dreamy picture](../wiki/Dreamy-picture) <sub>`dreamy-picture.py`</sub> - variation of Orton effect - creates dream alike pictures - glowing objects with intense colors
+ [Add number layers](../wiki/Add-number-layers) <sub>`add-number-layers.py`</sub> - generates layers with numbers - possible aligning, formatting (like *001*), applying background for generated layers and a lot more
+ [Animate hue](../wiki/Animate-hue) <sub>`animate-hue.py`</sub> - generates colorized layers, which are ready to use for GIF animation
+ [Watermark file with SVG](../wiki/Watermark-file-with-SVG) <sub>`watermark-image.py`</sub> - adds SVG watermark to image with relative size and margins
+ [SVG to multisize icon](../wiki/SVG-to-multisize-icon) <sub>`svg-to-multisize-icon.py`</sub> - imports SVG file to create multisize icon. It utilizes the vector imaging power by importing different sizes - not just resizing in Gimp
+ [Bounce animation](../wiki/Bounce-animation) <sub>`bonuce-animation.py`</sub> - converts animation to infinite loop (e.g. `1 2 3 4 <sub>1 2 3 4 1 2...</sub>` to `1 2 3 4 <sub>3 2 1 2 3 4 3...</sub>`
+ [Multiply canvas size](../wiki/Multiply-canvas-size) <sub>`multiply-canvas-size.py`</sub> - multiplies canvas size (e.g. width x2, height x3) and optionally adds guide lines

## Installation
1. Download selected plugin (.py file) or whole pack
2. Copy it directly to the plugin directory.<br><sup>If you are unsure where's your plugin directory, choose from menu item `Edit`>`Preferences` and select in the tree on the left `Folders`>`Plug-Ins`.</sup>

### Requiments
+ GIMP 2.8 (earlier versions aren't tested)
+ Python module for GIMP<br><sup>If you don't have it, reinstall GIMP and choose Python. It's worth it and you won't loose your settings.</sup>