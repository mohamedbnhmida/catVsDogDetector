<p align="center"><img src="docs/banner.png" alt="Cat vs Dog" width="100%"></p>

# Cat vs Dog

Flutter app that tells cats from dogs. Take a photo or pick one from the gallery and a TensorFlow Lite model
classifies it on the device.

## How it works

1. The model (`assets/model_unquant.tflite`) and labels (`assets/labels.txt`: Cat, Dog) are loaded at start-up.
2. **Import from camera** or **Import from gallery** picks an image with `image_picker`.
3. `Tflite.runModelOnImage` returns the label, shown under the photo.

## Tech stack

Flutter · `image_picker` · `tflite` (TensorFlow Lite).

## Run

```sh
flutter pub get
flutter run
```
