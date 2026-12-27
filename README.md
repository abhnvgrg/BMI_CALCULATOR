# BMI Calculator for Android

A one-screen Android app in Kotlin. Set your weight and height with two sliders, and it shows your BMI, the category it falls in, and a coloured bar.

- Switch between kilograms and pounds, and between centimetres and inches
- Animated sliders with the value shown as you drag
- Five categories: underweight, normal, overweight, obesity, extreme obesity
- Share the result through any app on the phone

## Build it

Open the folder in Android Studio and press Run, or build from a terminal:

```bash
./gradlew assembleDebug
```

It needs Android 7.0 (API 24) or newer. The app is one activity, `MainActivity.kt`, with XML layouts and Material sliders and switches.

BMI is a rough screening number. It does not tell muscle from fat, so it is not a diagnosis.
