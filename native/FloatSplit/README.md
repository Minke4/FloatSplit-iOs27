# FloatSplit 0.5.69 — native iOS 27 port

This directory is the native Theos packaging target for the user's original FloatSplit 0.5.69 source.

## Target
- iPhone 15 Pro (iPhone16,1), arm64e
- iOS 27.0.1
- Jinsb 2.1.1
- SpringBoard, cameracaptured and mediaserverd injection filters

## Source status
The original 7,350-line Objective-C implementation is the source of truth. It must be placed here as `Tweak.m` without reducing its UI, scene hosting, app-launch, dual-window, keyboard, camera, gesture, or orientation behavior. This scaffold intentionally does not contain a replacement implementation and must not be packaged as a working tweak until that file is present.

## Build
The GitHub Actions workflow builds a rootless arm64/arm64e package once the original `Tweak.m` is added. A successful compile/package is not proof of runtime compatibility; the private iOS 27 scene and launch hooks still need device validation.
