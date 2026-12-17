# Safari Desktop Notes

This repository now has the code changes needed for a personal-use macOS Safari build:

- text-to-speech removed
- popup styling bundled locally
- service worker simplified for better cross-browser behavior

## Prerequisites

- macOS with Xcode installed
- Apple command line tools available
- Xcode first-launch setup completed

If the converter fails with a plugin or first-launch error, run:

```bash
xcodebuild -runFirstLaunch
```

## Convert The Extension

From the repository root, run:

```bash
xcrun safari-web-extension-converter "CRMS Extension" --project-location safari --macos-only --no-open --no-prompt
```

This should generate an Xcode project wrapper for the existing extension.

## Build And Run

1. Open the generated Xcode project in the `safari` directory.
2. Select the macOS app target.
3. Build and run it once.
4. Open Safari and enable the extension in Safari Settings > Extensions.

## First Test Pass

Prioritize these flows:

- popup settings load and save
- Detail View scanning
- audio playback after user interaction
- scraper tab open/close flows
- product refresh and quarantine refresh

## Known Safari-Focused Tradeoffs

- No text-to-speech support
- Desktop Safari only
- Personal-use setup; no App Store packaging included
