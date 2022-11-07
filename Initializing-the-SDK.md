# Repository structure

This repository contains 3 folders:
1. `Artifacts` folder contains everything necessary to integrate with Optimove Unity SDK. This includes `Optimove.unitypackage` and `xcframeworks` required if integrating with iOS.
2. `unity-sdk` folder contains a Unity project used to create `Optimove.unitypackage`.
3. `ExampleApp` folder contains an example project with imported `Optimove.unitypackage`. All you need to do to run it is adding credentials.

# Initialization

Depending on which features were enabled for your app you will be able to retreive the following credentials from your Mobile Marketing UI:

- **YOUR_OPTIMOVE_CREDENTIALS** – Your unique SDK token in order to identify your Optimove tenant
- **YOUR_OPTIMOVE_MOBILE_CREDENTIALS** – The mobile config used to identify your app bundle

Optimove Unity SDK is distributed as a Unity package for importing into your projects. For integration:

1. Import `Optimove.unitypackage` into your Unity project
2. Importing the package will add `OptimoveInit.cs` script to the `Assets` folder. Add it to `MainCamera`.
3. Create `Assets/OptimoveConfigFiles/optimove.json` file  with the following:

```json
{
  "optimoveCredentials": "YOUR_OPTIMOVE_CREDENTIALS",
  "optimobileCredentials": "YOUR_OPTIMOVE_MOBILE_CREDENTIALS",
}
```

## Android
In Player Settings verify (it should be set automatically):
- Custom gradle main template set to `Plugins/Android/mainTemplate.gradle`,
- Custom gradle launcher template set to `Plugins/Android/launcherTemplate.gradle`
- Custom gradle base template set to `Plugins/Android/baseProjectTemplate.gradle`
- Custom main manifest set to `Plugins/Android/AndroidManifest.xml`.
- For 2020.3+ make sure custom gradle properties template set to `Plugins/Android/gradleTemplate.properties`

## iOS

TODO

## C#

In your Unity code, you can now import & use Optimove features:

```C#
using OptimoveSdk;
```