# [Swift](https://www.swift.org/)

## Language

### [Closures](https://docs.swift.org/swift-book/LanguageGuide/Closures.html)

- By default `self` is **strong reference cycle**...

## [SwiftUI](https://developer.apple.com/xcode/swiftui/)

### Structure

- [App](https://developer.apple.com/documentation/swiftui/app)
  - [Scene](https://developer.apple.com/documentation/swiftui/scene)
    - [View](https://developer.apple.com/documentation/swiftui/view)

### Views

- [NavigationStack](https://developer.apple.com/documentation/swiftui/navigationstack)
- [NavigationSplitView](https://developer.apple.com/documentation/swiftui/navigationsplitview)
- [NavigationLink](https://developer.apple.com/documentation/swiftui/navigationlink)

#### [UIViewRepresentable](https://developer.apple.com/documentation/swiftui/uiviewrepresentable)

##### UIDeviceOrientation

```swift
import SwiftUI

struct UIViewContainer: UIViewRepresentable {
    @Binding var orientation: UIDeviceOrientation

    init(orientation: Binding<UIDeviceOrientation>) {
        self._orientation = orientation
    }

    func updateUIView(_ uiView: CameraView, context: Context) {
        // Update device orientation.
    }
}
```

```swift
import SwiftUI

struct ContentView : View {
    var body: some View {
        UIViewContainer(orientation: $orientation)
            .onReceive(NotificationCenter.default.publisher(for: UIDevice.orientationDidChangeNotification)) { _ in
                orientation = UIDevice.current.orientation
        }
    }
}
```

### Sample Code

- [Displaying a Point Cloud Using Scene Depth](https://developer.apple.com/documentation/arkit/environmental_analysis/displaying_a_point_cloud_using_scene_depth)
