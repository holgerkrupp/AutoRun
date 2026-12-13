# AutoRun: Validation guide

## First checks

Test with a harmless fixture, foreground/background timing and an unavailable target; use signed builds for Watch and sync.

- Discover schemes with `xcodebuild -list -project 'AutoRun.xcodeproj'` on macOS, then build/test the actual affected scheme and destination. Treat a generic compile as different from a device test.
- Checked-in schemes: [AutoRun](../AutoRun.xcodeproj/xcshareddata/xcschemes/AutoRun.xcscheme), [AutoRunTests](../AutoRun.xcodeproj/xcshareddata/xcschemes/AutoRunTests.xcscheme).

## Record results

For app or host changes, record the commit, toolchain, scheme/configuration, OS/device, the path tested and whether it passed. Test a representative permission/denial or offline path when the change crosses that boundary. Consider compact width, resizing, VoiceOver, keyboard and localization as appropriate to the surface. Mark simulator-only, unsigned and synthetic checks separately; do not report real hardware, paid transactions or production services as verified unless tested.
