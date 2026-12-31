# FloatSplit iOS 27 native port status

- [x] Original FloatSplit 0.5.69 ZIP inspected (7,350-line Objective-C source).
- [x] Jinsb 2.1.1 native tweak build model inspected: its MilkyWay component is a Theos/Logos Objective-C tweak, not a JavaScript source package.
- [x] Created a dedicated native-port branch and Theos rootless build scaffold.
- [ ] Stage the complete original `Tweak.m` into `native/FloatSplit/Tweak.m`.
- [ ] Resolve iOS 27 private selector and scene-host compatibility against the actual device runtime.
- [ ] Build and inspect arm64e package.
- [ ] Integrate through the Jinsb native injection path and validate all original FloatSplit features.

Do not describe the current scaffold as an installable or working build. The full source and runtime integration are still required.
