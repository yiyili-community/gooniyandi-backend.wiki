The mobile project can produce apps for iOS and Android platforms. it was originally built using PhoneGap which is a custom fork of Cordova. Essentially this App is a web wrapper around a javascript web site. Fairly simple. 
PhoneGap is no longer being supported [see here](https://blog.phonegap.com/update-for-customers-using-phonegap-and-phonegap-build-cc701c77502c).

The original repository was created about 6 years ago. Since then there has been many improvements in this space. Specifically the creation of [React native](https://reactnative.dev/). 

# Recommendation
1. Rewrite the App in React Native.  
This would be useful to have a UX designer to create apps icons and assets as that can be hard for devs to source freely off the internet.

## Considerations
When the rewrite happens it needs to ensure that it is fully functional offline. Eg, download the app online, download the assets (or db?) and ensure that of there is no subsequent internet connection it can function with what it has downloaded.

## How long will this take
I'm unsure as I am not a react developer but given all the screen mockups and assets ready to go. I'd get some one with more knowledge in that area to see the current app functionality and do some estimates.