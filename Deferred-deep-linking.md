
## Project setup

To enable deferred deep linking add your subdomain to the defferedDeepLinkingHost  in your `optimove.json`:
```json
{
  ...
  "deferredDeepLinkingHost": "<YOUR_SUBDOMAIN>.lnk.click"
```

## ************** Android **************

Next, modify `/Assets/Plugins/Android/AndroidManifest.xml` to uncomment the following:

```xml
<!-- <intent-filter android:label="deepLabel" android:autoVerify="true">
				<action android:name="android.intent.action.VIEW" />
				<category android:name="android.intent.category.DEFAULT" />
				<category android:name="android.intent.category.BROWSABLE" />
				<data android:scheme="https" android:host="unity-example-optimove.lnk.click"/>
			</intent-filter> -->
```
and replace unity-example-optimove with your subdomain

> Note that the subdomain you specify above should match the one you specified on the deep link configuration page on the Mobile Marketing UI.

> Note that setting `android:autoVerify="true"` will verify ownership of the domain, so, instead of offering a list of apps to select from your app will open automatically. No further actions are needed to enable this.



## ************** iOS **************



## ************** Typescript / Javascript **************

Finally, configure a deep link handler:
```C#
Optimove.Shared.SetDeepLinkResolvedHandler ( (DeepLink ddl) =>{
   //
});
```