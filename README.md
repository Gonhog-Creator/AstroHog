# AstroHog Mosaic Pipeline
PixInsight public beta 18 (0.9.17). Builds mono and Bayer mosaics from light frames and optional calibration data. Back up your project before beta testing.

## Install or update
Remove earlier manually installed AstroHog script copies from PixInsight script search paths to avoid duplicate menu entries. Keep project folders.
In Resources > Updates > Manage Repositories add:

    https://raw.githubusercontent.com/Gonhog-Creator/AstroHog/main/

Check for updates, review the package, install and restart PixInsight. This is an unsigned third-party beta. If your installation requires signing, use the manual script instead: download AstroHogMosaicPipeline.js and use Script > Execute Script File.
Menu: Script > AstroHog > Mosaic Pipeline.

## What's new in 0.9.17
If the FITS header produces unexpected sky coordinates during canvas validation or an axis-aligned crop, AstroHog retries using the native canvas solution. All four corners and the center must agree within 0.05 arcseconds. If you encountered a cropped astrometry mismatch, load your saved project and rerun the same plan. Keep your cached files.

## Testing
Select your project directory, add frames, Preview & Build Plan, then Run Pipeline. Blink fits each image. If catalog matching fails, approving partial completion can reduce the common crop. Retry the same plan to attempt omitted panels again.

Send logs/AstroHog-plan.log for planning issues or logs/AstroHog-latest.log for pipeline failures privately. Logs may include local paths and machine details.

## Sub Review
In Advanced troubleshooting, select **Review FITS folder / collect bad subs**. No saved plan is needed. Choose a source and destination. The scanner reviews monochrome FITS lights recursively and displays only flagged candidates. Unflagged does not guarantee clean data. Bayer, color and unreadable files are not scored.

**Move is the default.** Marking Tree, Blur or Other bad moves that original immediately. Choose Copy before scanning to preserve saved project paths. Clean leaves the original alone. Scanning itself never moves files. Measurements and decisions are saved under the destination's logs folder.

Manual downloads: [Pipeline 0.9.17](AstroHog-v0.9.17.zip) · [Standalone Sub Review 1.1](AstroHogSubReview-v1.1.zip).
