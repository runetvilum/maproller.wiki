npm install -g cordova ionic
ionic start myApp blank
cd myApp
ionic platform add ios android
ionic browser add crosswalk
ionic plugin add org.apache.cordova.camera org.apache.cordova.file-transfer https://github.com/christocracy/cordova-plugin-background-geolocation.git org.apache.cordova.network-information
cordova plugin add https://github.com/brodysoft/Cordova-SQLitePlugin.git
cordova plugin add https://github.com/EddyVerbruggen/LaunchMyApp-PhoneGap-Plugin.git --variable URL_SCHEME=rfs
#CordovaBridge
```
         else if (defaultValue != null && defaultValue.startsWith("gap_init:")) {
            // Protect against random iframes being able to talk through the bridge.
            // Trust only file URLs and the start URL's domain.
            // The extra origin.startsWith("http") is to protect against iframes with data: having "" as origin.
            if (origin.startsWith("file:") ||
                origin.startsWith(this.appContentUrlPrefix) ||
                (origin.startsWith("http"))){// && loadedUrl.startsWith(origin))) {
                // Enable the bridge
                int bridgeMode = Integer.parseInt(defaultValue.substring(9));
                jsMessageQueue.setBridgeMode(bridgeMode);
                // Tell JS the bridge secret.
                int secret = generateBridgeSecret();
                return ""+secret;
            } else {
                Log.e(LOG_TAG, "gap_init called from restricted origin: " + origin);
            }
            return "";
        }
```
#Build release
##Android
opret en fil platforms/android/ant.properties

    key.store=/Users/runetvilum/Development/addin.dk
    key.alias=addin.dk

Herefter build

    cordova build android --release

https://blog.nraboy.com/2014/09/signing-apache-cordova-android-app-release/