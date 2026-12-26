# Kids Learning App

A Flutter app that helps children, especially children with autism, learn the names of objects around them. A child takes a photo, the app recognizes the object, and then says its name out loud.

This was my graduation project at Ain Shams University (2022).

## Features

- Take a photo or pick one from the gallery
- Recognize the object on the device with a TensorFlow Lite model (MobileNet V1)
- Hear the word spoken with text-to-speech
- See more images of the same object
- Keep a history of recognized images
- Register, log in, and reset the password with Firebase

## Tech stack

- Flutter and Dart
- TensorFlow Lite (MobileNet V1)
- Firebase Authentication, Cloud Firestore, and Storage
- flutter_tts, image_picker, Lottie

## How it works

1. The user captures or selects an image.
2. MobileNet V1 classifies it and returns the best label.
3. The image is uploaded to Firebase Storage, and its label and date are saved in Firestore.
4. The app shows the result and can pronounce the word.

## Run it locally

This project was built in 2022 and uses a Flutter version from before Dart 3.

1. Create a Firebase project with Authentication, Firestore, and Storage enabled.
2. Replace `android/app/google-services.json` with your own file.
3. Install the packages and run the app:
   ```bash
   flutter pub get
   flutter run
   ```
