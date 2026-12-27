# AstroHog Mosaic Pipeline
PixInsight public beta 15 (0.9.14). Builds mono and Bayer mosaics from light frames and optional calibration data. Back up your project before beta testing.

## Install or update
Remove earlier manually installed AstroHog script copies from PixInsight script search paths to avoid duplicate menu entries. Keep project folders.
In Resources > Updates > Manage Repositories add:

    https://raw.githubusercontent.com/Gonhog-Creator/AstroHog/main/

Check for updates, review the package, install and restart PixInsight. This is an unsigned third-party beta. If your installation requires signing, use the manual script instead: download AstroHogMosaicPipeline.js and use Script > Execute Script File.
Menu: Script > AstroHog > Mosaic Pipeline.

## Testing
Select your project directory, add frames, Preview & Build Plan, then Run Pipeline. Blink fits each image. If catalog matching fails, approving partial completion can reduce the common crop. Retry the same plan to attempt omitted panels again.

Send logs/AstroHog-plan.log for planning issues or logs/AstroHog-latest.log for pipeline failures privately. Logs may include local paths and machine details.
