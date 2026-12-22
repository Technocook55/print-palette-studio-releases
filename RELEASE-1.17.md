# Print Palette Studio 1.17

Print Palette Studio applies photos and logos to flat faces of 3MF models and
exports color-mapped projects for slicing in Bambu Studio.

## What's new

Version 1.17 adds **Use solid filament where colors match** to photo mode.
Regions that closely match one loaded spool and remain locally uniform are
printed with that filament directly. Other tones continue to use the existing
error-diffused filament mixtures. This reduces visible grain in areas that do
not need dithering while preserving gradients and fine edges.

The setting is included in portable `.ppsdesign` files. Existing saved designs
open with the earlier full-dither behavior so their output does not change
unexpectedly.

## Windows download

Download `Print-Palette-Studio-1.17-Windows-x64.zip`, extract the complete
folder, and run `Print Palette Studio.exe`. Do not separate the executable from
its `_internal` folder. Read `START-HERE.txt` before the first export.

SHA-256 is published beside the ZIP on the GitHub release.

## Verification

- 30 automated unit and export regression tests pass.
- The source files compile under Python 3.12.
- The release workflow builds the Windows package from the tagged source.
