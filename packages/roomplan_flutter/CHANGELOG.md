## 0.3.0+5

- **Fix**: Fix crash when a scan ends with an error (UI dismissed off the main thread).

## 0.3.0+4

- **Chore**: Minimum raised to Flutter 3.50.0 / Dart 3.13.7; all dependencies updated to latest; example apps and tests moved to `package:material_ui`. No API changes.

## 0.3.0+3

- **Chore**: Releases are now tagged and published automatically when the version changes on master. No code changes.

## 0.3.0+2

- **Chore**: First release published through the automated GitHub Actions workflow. No code changes.

## 0.3.0+1

- **Docs**: Fix the stale installation snippet in the README (was ^0.1.1, now ^0.3.0). No code changes.

## 0.3.0

- **BREAKING**: minimum iOS raised from 16 to 17 (podspec, Swift Package, example app). Required for `Surface.parentIdentifier`.
- **BREAKING(Dart)**: Removed `UnsupportedVersionException` (and the native `unsupported_version` error code); it can no longer be thrown now that iOS 17 is the minimum.
- **BREAKING(Dart)**: Removed `ScanConfiguration` (all fields and the `fast`/`accurate`/`minimal` presets), `ScanQuality` and the `configuration` parameter of `RoomPlanScanner.startScanning`; none of it reached the native side, which always uses the default `RoomCaptureSession.Configuration`.
- **BREAKING(Dart)**: Removed `ScanConfidence.dimensionAccuracy` (was only the average object confidence), `ScanConfidence.warnings` (never filled), `ScanMetadata.scanDate` (always the parse time) and `unknownConfidence`.
- **Feature**: Final result is now built with `RoomBuilder` (`.beautifyObjects`) from the captured data, instead of using the raw session result.
- **Feature**: Wall openings nested: native nests each door/window/opening under its wall via `Surface.parentIdentifier` (top-level arrays unchanged), so `WallData.openings` is filled, now including `OpeningType.opening`.
- **Feature**: New public `PaintableAreaHelper`: gross wall area, per-type opening area, built-in storage area per wall, paintable area clamped at 0.
- **Feature**: Added iPhone 17 Pro/Pro Max, iPhone 18 Pro/Pro Max, and iPad Pro M4/M5 (11" and 13") to LiDAR device detection.
- **Fix(Dart)**: Walls, doors and windows now map `dimensions` as Apple surfaces (x = width, y = height, z = thickness) instead of the room convention, which made surface `width` read the ~0 thickness and broke wall/opening areas. Room, floor, ceiling and object mapping unchanged.
- **Fix**: Room and floor/ceiling length/width are measured from the wall endpoints in the room's own axes (longest-wall frame) instead of the ARKit world-axis bounding box, which overestimated rotated rooms.
- **Fix**: Synthetic floor/ceiling now send width in `z` (was `y`, so floor width and floor area read 0).
- **Fix(iOS)**: Camera permission is requested on first use (`AVCaptureDevice.requestAccess`); before, the status stayed `notDetermined` and the scan never started.
- **Chore(iOS)**: Removed now-redundant `@available(iOS 16.0, *)` annotations and iOS 16 runtime guards; podspec version 0.3.0. Debug builds log the raw native JSON and per-wall dimensions under `RoomPlanScan`.
- **Chore(Dart)**: Removed internal `lib/src/mapper.dart` (including the legacy parser `parseScanResultLegacy`); `OptimizedMapper` is the only parser.
- **Chore(example)**: iOS 17 target and UIScene lifecycle migration; advanced scanning page split into view model, helpers and widgets, with paintable area breakdown, openings list and tappable scan results.

## 0.2.1

- **Fix(iOS)**: Handle swipe-to-dismiss on RoomPlan UI via `UIAdaptivePresentationControllerDelegate` — the Dart `Future` from `startScanning()` now always completes instead of hanging forever.
- **Fix(iOS)**: Replace deprecated `UIApplication.shared.windows` with `UIWindowScene.windows` via `connectedScenes` for root view controller access.
- **Fix(Dart)**: Add missing `ObjectCategory` values (`television`, `fireplace`, `stairs`, `bathtub`, `dishwasher`) to match the Swift-side enum — previously these objects would return `unknown`.
- **Fix(Dart)**: Replace 3 duplicate `_listEquals` implementations with `listEquals` from `package:flutter/foundation.dart`.
- **Docs(Dart)**: Document `ScanConfiguration` limitations — only `quality` is effective on iOS 16; other fields are reserved for iOS 17+.
- **Refactor(Dart)**: Remove unused `lib/src/models/` dead code (5 files, ~250 lines) with legacy Portuguese strings.
- **Chore(iOS)**: Bump podspec version to 0.2.1 and replace deprecated `s.swift_version` with `s.swift_versions`.

## 0.2.0

- **Feature(iOS)**: Added Swift Package Manager (SPM) support alongside CocoaPods. Plugin now includes `ios/roomplan_flutter/Package.swift` with FlutterFramework dependency, iOS 16.0 minimum. Sources moved from `ios/Classes/` to `ios/roomplan_flutter/Sources/roomplan_flutter/`. CocoaPods `.podspec` updated to reference new paths.
- **Chore**: Added `.build/` and `.swiftpm/` to `.gitignore` for SPM artifacts.

## 0.1.4

- **Feature**: Added automatic room dimensions calculation from floor to ceiling height in `RoomPlanJSONConverter`. The room now includes complete dimensions (length, width, height) derived from wall geometry.
- **Enhancement**: Improved example app code formatting and readability in advanced scanning page for better maintainability.
- **Chore**: Updated devtools configuration in example app.

## 0.1.3

- **Fix**: 🚨 **Critical Dimension Mapping Fix** - Corrected coordinate system mapping in both `mapper.dart` and `optimized_mapper.dart` to properly match Swift's simd_float3 convention (x=length, y=height, z=width). This fixes incorrect room dimension calculations that were previously swapping width and height values.
- **Enhancement**: Improved code formatting and readability across mapper classes for better maintainability.
- **Performance**: Enhanced optimized mapper with better code organization and formatting while maintaining performance benefits.

## 0.1.2

- **Feature(iOS)**: Added floor and ceiling detection. Derives horizontal extents from walls, computes floor (min Y) and ceiling (max Y), and emits `floor`/`ceiling` surfaces with full dimensions and transforms.
- **Enhancement(iOS)**: Added `SerializableSurface` convenience initializer to construct synthetic surfaces (used for floor/ceiling).
- **Feature(example)**: Room details show floor/ceiling length, width, area, and confidence. Added `floor_ceiling_details_view.dart`. Advanced scanning page displays real-time floor/ceiling area.
- **Documentation**: Updated README with floor/ceiling usage examples and notes.
- **Testing**: Added `test/floor_ceiling_test.dart` covering presence/absence scenarios and area calculation.

## 0.1.1

- **Documentation**: Comprehensive README update with new features, performance details, and expanded API reference.
- **Documentation**: Added detailed performance monitoring guide and unit conversion examples.
- **Documentation**: Enhanced troubleshooting section with 25+ specific exception types and their solutions.
- **Testing**: Added comprehensive performance test suite with 12 test categories covering memory, JSON parsing, and UI optimization.
- **Testing**: Added regression prevention tests for memory stability and parsing performance benchmarks.

## 0.1.0

- **Performance**: 🚀 **Major Performance Overhaul** - 3x faster JSON parsing and 30-40% memory reduction.
- **Performance**: Implemented object pooling for Matrix4 and Vector3 objects to reduce garbage collection pressure.
- **Performance**: Added stream caching and automatic cleanup to prevent memory leaks.
- **Performance**: Optimized confidence calculations from O(n²) to O(n) complexity using single-pass algorithms.
- **Performance**: Added throttled UI updates (500ms timer) to maintain 60fps during real-time scanning.
- **Performance**: Implemented comprehensive performance monitoring system with operation timing and memory pressure detection.
- **Fix**: Enhanced stream subscription management with proper disposal order and automatic maintenance cleanup.
- **Fix**: Added automatic cache clearing when memory usage exceeds thresholds.
- **Enhancement**: Created `PerformanceMonitor` class for real-time performance tracking and debugging.
- **Enhancement**: Added `ObjectPool` system for efficient resource reuse.
- **Enhancement**: Implemented lazy evaluation and pre-computed lookup maps for enum conversions.

## 0.0.9

- **Feature**: 🌍 **Full Dual Unit System Support** - Added comprehensive imperial measurements alongside metric.
- **Feature**: Added `MeasurementUnit` enum with `metric` and `imperial` options.
- **Feature**: Enhanced `RoomDimensions` with imperial getters: `lengthInFeet`, `widthInFeet`, `heightInFeet`, `floorAreaInSqFeet`, `volumeInCuFeet`.
- **Feature**: Added formatted display methods: `getFormattedLength()`, `getFormattedArea()`, `getFormattedVolume()` with unit selection.
- **Feature**: Created `UnitConverter` class with precise conversion methods and formatting utilities.
- **Feature**: Updated advanced example with unit toggle button for seamless switching between metric and imperial displays.
- **Fix**: ✅ **Complete JSON Serialization Support** - Added missing `fromJson`/`toJson` methods to all model classes.
- **Fix**: Implemented JSON serialization for `RoomData`, `WallData`, `ObjectData`, `OpeningData`, `Position`, and `Confidence`.
- **Fix**: Added Matrix4 serialization helpers for 3D transformation data.
- **Fix**: Enhanced enum serialization for `ObjectCategory`, `OpeningType`, and `Confidence` with proper string conversion.
- **Enhancement**: Added comprehensive unit conversion test suite with 15+ test scenarios.
- **Enhancement**: Updated example UI to display both metric and imperial measurements with real-time unit switching.

## 0.0.8

- **Refactor(example)**: Reorganized example code structure for better pub.dev display and maintainability.
- **Improvement(example)**: Simplified main.dart and moved comprehensive example to scanner_page.dart with detailed documentation.
- **Enhancement(example)**: Added better UI organization, extensive code comments, and improved user experience with real-time scan data display.

## 0.0.7

- **Feature(example)**: Enhanced main.dart with comprehensive RoomPlanScanner example demonstrating proper initialization, real-time updates, and result handling.
- **Improvement(example)**: Added complete working code example that shows practical usage of all major features including error handling and resource disposal.

## 0.0.6

- **Feature**: Enhanced LiDAR detection with multi-method approach for better accuracy across different iOS devices and development environments.
- **Feature**: Added support for iPhone 16 Pro and Pro Max models in LiDAR device detection.
- **Fix**: Added missing `CapturedRoom.Surface.Category` extension mapping for proper surface categorization (doors, windows, openings, walls).
- **Fix**: Corrected height mapping for doors and windows - now uses the correct Y component instead of Z component for opening height calculations.
- **Fix**: Resolved Swift compilation errors related to device identifier parsing using proper `String(cString:)` method.
- **Chore**: Removed debug logging from both native iOS and Flutter code for cleaner production builds.

## 0.0.5

- **Feature**: Added `floor` and `ceiling` properties to `RoomData` to provide direct access to these surfaces when available.
- **Feature**: Added `transform` (Matrix4) and `dimensions` (RoomDimensions) properties to `WallData`, `ObjectData`, and `OpeningData`. This provides more precise positioning and sizing data aligned with the latest native APIs.
- **Fix**: The example app now includes a `PaintAreaDetailsView` to demonstrate calculating the paintable area of walls, subtracting openings.

## 0.0.4

- **Feature**: Added support for detecting `openings`. The `RoomData` model now includes a list of `OpeningData`.
- **Fix**: Implemented full data parsing for `WallData` and `OpeningData`, which now correctly deserialize `dimensions` and `confidence` from the native payload.
- **Fix**: Resolved a critical threading issue in the native iOS code that caused crashes when sending updates to Flutter. Work is now correctly dispatched between background and main threads.
- **Fix**: Corrected a native serialization error by implementing a custom `RoomPlanJSONConverter` to handle the `CapturedRoom` object, which is not directly `Encodable`.
- **Chore(example)**: Refactored the example app's UI for better clarity and organization, separating views into individual widgets.
- **Chore(example)**: Added visual feedback in the example app to show the `confidence` level of scanned items using colors.

## 0.0.3

- **Docs**: Improved package description for better clarity on pub.dev.
- **Fix**: Corrected exception handling for scan cancellation.
- **Refactor**: Simplified the internal JSON mapper for robustness.
- **Chore(example)**: Updated the example application and its dependencies.
- **Test**: Overhauled the test suite, adding isolated tests for the mapper and simplifying plugin-level tests.

## 0.0.2

- **BREAKING**: Refactored `RoomPlanScanner` API for clarity and correctness.
  - `finishScanning()` has been removed.
  - `startScanning()` now returns a `Future<ScanResult?>` which completes with the final scan result.
  - A new `stopScanning()` method was added to programmatically stop the session.
  - The `onScanResult` stream now correctly emits `ScanResult` objects during the scan.
- Fixed a bug where the internal data model was incorrectly exposed.

## 0.0.1

- Initial release of the `roomplan_flutter` package.
- Support for starting and stopping a RoomPlan scan on iOS 16+.
- Provides real-time updates on room structure during a scan (`onRoomUpdate`, `onWallDetected`, etc.).
- Returns a detailed `ScanResult` with structured data for walls, doors, windows, and overall dimensions.
