Project files for each platform:

* macOS: Xcode project `macOS/artoolkitX Camera Calibration Utility.xcodeproj`
* iOS: Xcode project `iOS/artoolkitX Camera Calibration Utility.xcodeproj`
* Android: Android Studio project at path `Android` with CMake project for native portions at `Android/app/src/main/cpp/CMakeLists.txt`
* Linux: CMake project at path `Linux/CMakeLists.txt`
* Windows: TODO

## Prerequisites

Most prerequisites are in the `depends` folder.
* OpenCV: `calib3d`, `core`, `features2d`, `flann`, `imgproc`.
* SDL
* libjpeg
* libcurl
* _Linux_ libconfig