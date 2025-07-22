`gif_builder.py` is a simple Python utility for resizing and masking animated GIFs, tailored for generating card-style images (e.g., for mods in _Slay the Spire_).  
It enables:  
- Resizing GIFs while maintaining animation.
- Applying an alpha mask to create transparency.
- Building standardized card-sized GIFs with transparent backgrounds in two resolutions (250×190 and 500×380).

# Requirements
- Python (I use 3.11.)
- Pillow (I use 9.5.0)
- [pillow_gif_fix.py](https://github.com/sleepyHolo/SpireMod_GifSpireCard/blob/main/tool/pillow_gif_fix.py) (in the tool kit)  

You can install Pillow via pip.  
```bash
pip install pillow
```

# Download
You can download the Python tool kit in Release (not yet). It contains:
- `gif_builder.py` and `pillow_gif_fix.py`.
- three PNGs, my masks for attack, skill and power cards.

If you have cloned this repository, the tool kit is under `./tool/` relative to your local repository.  

# Usage
## Command-Line
```bash
python gif_builder.py <gif_file> <mask_file> [-o output_name]
```
**Arguments:**
- `gif_file` – path to the original GIF.
- `mask_file` – path to an image file used as the alpha mask (should have an alpha channel).
- `-o, --output` – (optional) base name for the output files (without extension). Defaults to the input filename.

**Example:**
```bash
python gif_builder.py strike.gif attack_mask.png -o strike_r
```

Creates:
- `strike_r.gif` (250×190)
- `strike_r_p.gif` (500×380)

In the tool kit, you can find `attack_mask.png`, `skill_mask.png` and `power_mask.png`.  
## Python Script
You can import functions in `gif_builder.py`. For example, to build all GIFs under `./attack` with attack mask, you can use:  
```python
import os
from PIL import Image
from gif_builder import resize_gif

mask = Image.open('./attack_mask.png')
for filepath, _, filenames in os.walk('./attack/'):
    for filename in filenames:
        build_card_gif(filename, filename, mask) # use your own output naming logic
mask.close()
```

# Notes
- if the GIF’s internal duration is 0, it is reset to `100ms` per frame.
- the script assumes the alpha mask has an appropriate structure (i.e., includes transparency in the A channel).
- when the function `build_card_gif` creates the 250×190 file, abnormal pixel burrs will appear. In game, the card frame will hide them so there is no problem.

---

# Function Reference
### `resize_helper(width: int, height: int) -> None`
Prints recommended target sizes to fit a GIF within a 250×190 or 500×380 card frame, based on a height/width ratio of \~0.76.

---
### `resize_gif(filename: str, output: str, target_size: Tuple[int, int]) -> None`
Resizes all frames of a GIF to the given `target_size`.
- `filename`: path to input GIF.
- `output`: output file path.
- `target_size`: tuple of target width and height.

---
### `add_transparent_mask(filename: str, output: str, mask: Image) -> None`
Overlays an alpha mask onto each frame of a GIF to make parts of it transparent.
- `filename`: path to the original GIF.
- `output`: output filename.
- `mask`: `PIL.Image` object used for alpha channel, assuming the correct size.

Note: the alpha channel of the mask is blindly applied, without size validation.

---
### `build_card_gif(filename: str, output: str, mask: Union[str, Image]) -> None`
Creates two transparent GIFs sized specifically for *Slay the Spire*-style cards:
- `output.gif` – resized to 250×190
- `output_p.gif` – resized to 500×380
- `filename`: path to input GIF.
- `output`: base output filename.
- `mask`: either an image path or a preloaded `PIL.Image` object with an alpha channel.

Automatically handles resizing of the mask and alpha merging.