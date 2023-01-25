**Vibrator**   
A native plugin for Android that handles device vibration.   
It is required to add to the manifest file:
```xml
  <uses-permission android:name="android.permission.VIBRATE" />
```
The package should already have included an AndroidManifest.xml with the permission in `Plugins/Android/AndroidManifest.xml`. The Unity editor should automatically merge this manifest when building for Android.