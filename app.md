npm install -g cordova ionic
ionic start myApp blank
cd myApp
ionic platform add ios android
ionic browser add crosswalk
ionic plugin add org.apache.cordova.camera org.apache.cordova.file-transfer https://github.com/christocracy/cordova-plugin-background-geolocation.git org.apache.cordova.network-information
cordova plugin add https://github.com/EddyVerbruggen/LaunchMyApp-PhoneGap-Plugin.git --variable URL_SCHEME=rfs