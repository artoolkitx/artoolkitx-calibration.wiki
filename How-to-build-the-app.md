Project files for each platform:

* macOS: Xcode project `macOS/artoolkitX Camera Calibration Utility.xcodeproj`
* iOS: Xcode project `iOS/artoolkitX Camera Calibration Utility.xcodeproj`
* Android: Android Studio project at path `Android` including CMake project for native portions at `Android/app/src/main/cpp/CMakeLists.txt`. The CMake project is built as part of the Gradle build.
* Linux: CMake project at path `Linux/CMakeLists.txt`
* Windows: TODO

## Prerequisites

Most prerequisites are in the `depends` folder.
* Android: JDK17
* OpenCV: `calib3d`, `core`, `features2d`, `flann`, `imgproc`.
* SDL
* libjpeg
* libcurl
* _Linux-only_ libconfig