# BHSeven privacy notice

Effective 23 December 2026

BHSeven is maintained as a project by BHSeven Mohamed Amine. This source tree includes original BHSeven work as well as inherited and third-party components. This notice describes the current source tree and should be reviewed again before any public release.

This notice applies to the GitHub application ID `com.bhseven.app` and the Play-flavor application ID `com.bhseven.app.play`. Internal Kotlin namespace names do not change those installed application IDs.

## Summary

The inspected source tree does not declare a user account or advertising SDK. The current Gradle dependencies do not declare an analytics or crash-reporting SDK. Most operational data is processed locally or exchanged directly with the connected car. This statement describes the source inspected for this development build and is not an independent security certification.

## Data used on the phone and with the car

- **Bluetooth and nearby Wi-Fi devices:** used to discover and connect to the selected car. Device names and connection details may appear in local diagnostic logs.
- **Location:** Android permissions may be required for Wi-Fi Direct on some Android versions. The weather widget can send a rounded location to Open-Meteo when used.
- **Microphone and audio:** used to pass voice input and audio to the connected car or Android Auto session. Audio is not intended to be recorded or uploaded by the app.
- **Media and installed-app information:** used for media playback and the car launcher; processed on the phone and sent to the connected car as needed.
- **Calendar:** used only for the optional next-event widget.
- **Screen projection:** Android's MediaProjection permission is requested when screen/audio sharing is started; the stream is sent to the selected car.
- **Car profiles, settings, and logs:** stored in the app's private storage. ICCOA pairing credentials are stored using Android's protected key storage as implemented by the source.

## Android Auto connection security

The current Android Auto implementation uses a TLS 1.2 session and bundles a head-unit certificate/private key pair as app assets, which `AaCrypto` loads at runtime (see `ANDROID_AUTO_IDENTITY.md`). The current source includes a certificate identity used by the inherited implementation. The private key is included in the resulting APK and may be extracted by anyone who obtains it because the implementation loads it directly as a plain asset.

The current TLS trust manager accepts the peer certificate without validating its identity. This is a known security limitation: the connection is encrypted, but the peer is not authenticated by the current trust manager. Do not treat this implementation as secure against an active man-in-the-middle attack on a network where an attacker can intercept the connection. A protocol-compatible peer-authentication design remains to be established and tested.

## Information sent over the internet

- **Weather:** when the weather widget is used, the app requests forecast data from Open-Meteo. The GitHub flavor sends coordinates rounded to four decimal places; the Play flavor rounds them to two decimal places (about one kilometre).
- **Diagnostic report:** a diagnostic archive stays on the phone unless the user chooses to share it. The user controls the recipient and sharing method.
- **Activation:** when a "first phone" key is activated, the app sends the activation key and a hashed device identifier to the BHSeven claim service (hosted on Cloudflare), which stores the device identifier so the key cannot be claimed by a second phone. The app also downloads a signed key-control list from GitHub.
- **Maps and navigation:** map, search and routing features request data from third-party services such as OpenStreetMap, Nominatim and OSRM. The requested map area, search text or route coordinates are sent to them.
- **External links:** links opened from the app are handled by the device browser.

## Retention and deletion

App settings, car profiles, and logs are stored in the app's private storage. They can be cleared using the app's available controls or by clearing app storage/uninstalling BHSeven. Any diagnostic archive deliberately shared by the user is subject to the recipient's handling.

## Accessibility services

The source includes optional accessibility helpers for car touch control and Android Auto head-unit server startup. They can inspect the active window or interact with Android Auto settings for the described functions. Enable them only if you understand and want those functions; they can be disabled in Android Accessibility settings.

## Children and trademarks

BHSeven is a driving utility and is not directed at children under 13. BHSeven is independent and is not affiliated with or endorsed by Google, Baidu, Huawei, or vehicle manufacturers. Android Auto is a trademark of Google LLC; CarLife is a trademark of Baidu.

## Contact

Project owner and maintainer: BHSeven Mohamed Amine

For questions or data deletion requests: https://github.com/bellounes1-prog/BHSeven-app/issues.
