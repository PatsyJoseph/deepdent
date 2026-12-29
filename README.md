# DeepDent - AI-Based Periodontal Disease Detector

DeepDent is a mobile app for preliminary gum health screening. It offers two checks: a gingivitis screening using a photo of the gums, and a periodontitis screening using a dental X-ray. The app sends the selected image to its online analysis service and shows the result returned by that service.

DeepDent is a screening aid. It does not replace an examination or diagnosis by a dental professional.

## Using DeepDent

1. Open DeepDent and tap **Let's go**.
2. Choose **Check for Gingivitis** or **Check for Periodontitis**.
3. Read the image tips and tap **Proceed**.
4. Choose or capture an image:
   - **Gingivitis:** capture a new photo or select one from the gallery. Show the upper and lower gums clearly, with good lighting.
   - **Periodontitis:** select a clear panoramic dental X-ray showing the full jaw and teeth. Avoid blurry, distorted, or reflective images.
5. Review the selected image and tap **Choose Image**.
6. Tap **Run Detection** and wait for the online service to respond.
7. Review the returned annotated image and analysis. For periodontitis, the response may include tooth analysis.

The app may ask for camera or photo access when you capture or select an image. Allow the relevant access for that feature to work. A stable internet connection is needed to run detection. If a request fails or takes too long, check the connection and try again later.

## Demo presentation

Watch the [DeepDent app demo video](https://drive.google.com/file/d/1AcBRbglCE9i4eOTS6fdeX1e24eWUYTYO/view). Google Drive access may be required.

## Installing on Android

The user manual describes installing DeepDent from an APK supplied by the development team:

1. Open the APK download link on your Android device and download the APK.
2. Open the downloaded APK. If Android asks, allow installation from that source.
3. Tap **Install**, then open DeepDent from your app list.

Only install an APK shared by a source you trust. Camera and file access are needed for the corresponding image selection features.

## Running from source

### Requirements

- Flutter SDK and Dart SDK `^3.7.2`
- Android or iOS device or emulator
- Internet access to the DeepDent backend

```bash
flutter pub get
flutter run
```

To build an Android APK:

```bash
flutter build apk --release
```

## Simple technical overview

The app is built with Flutter. It saves the chosen image in the app's documents directory, then uploads it to the DeepDent backend when **Run Detection** is tapped. The backend endpoints configured in the app are:

- Gingivitis: `https://deepdent-backend.onrender.com/predict/gingivitis`
- Periodontitis: `https://deepdent-backend.onrender.com/predict/periodontitis`

The backend returns analysis data and, when available, annotated image data for the result screen. DeepDent depends on this service being online; image selection can work without a connection, but detection cannot.

## Limitations and care

Automated screening can be wrong or incomplete. Do not use the result on its own to decide whether you have gum disease or what treatment to pursue. Ask a licensed dental professional to assess symptoms and interpret dental X-rays. The periodontitis result is an estimate and needs clinical confirmation.
