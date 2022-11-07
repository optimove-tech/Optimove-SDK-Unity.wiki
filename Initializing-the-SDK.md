
# Initialization
To add the Optimove Unity plugin to your project download optimove.unitypackage from the artifacts folder on this repository and import it to your Unity project. 
Depending on which features were enabled for your app you will be able to retreive the following credentials from your Mobile Marketing UI:

- **YOUR_OPTIMOVE_CREDENTIALS** – Your unique SDK token in order to identify your Optimove tenant
- **YOUR_OPTIMOVE_MOBILE_CREDENTIALS** – The mobile config used to identify your app bundle

Create a `optimove.json` file  with the following:

```json
{
  "optimoveCredentials": "YOUR_OPTIMOVE_CREDENTIALS",
  "optimobileCredentials": "YOUR_OPTIMOVE_MOBILE_CREDENTIALS",
  "inAppConsentStrategy": "in-app-disabled|auto-enroll|explicit-by-user",
  "enableDeferredDeepLinking": false
}
```
and place it in Assets/OptimoveConfigFiles/ folder in your Unity project


In your Unity code, you can now import & use Optimove features:
```C#
using OptimoveSdk;
```



