# Privacy policy


NFC Keys, published by WEM Creative Studio, reads and writes OTP credentials on NFC tags on iPhone and Android. Supported passkey import and sign-in are iPhone features. This policy covers version 1.1; the [version 1.0 policy](PRIVACY-1.0.md) remains available. You do not create an NFC Keys account. We do not receive your account names, OTP setup keys, card passcodes, card contents, passkey private keys, or generated login codes.

## Card credentials


Card reading, encryption, decryption, OTP generation and passkey signing happen on your phone. The tag holds the encrypted account label and OTP key or supported passkey. These credentials are not sent to an NFC Keys server. Passkey sign-in returns the public credential response and signature to the requesting site or app, never the private key.


Scanned OTP credentials are held temporarily in memory. NFC Keys clears its active OTP data when you tap Done, leave the app, or spend two minutes on the code screen. An unlocked passkey stays in memory for one signing attempt for up to twenty seconds across app switches; signing, expiry, End session or device lock clears it. Unfinished OTP and passkey-import drafts remain in memory across app switches; leaving setup or restarting the app discards them.

Starting in build 10, **Write another card** retains only the verified encrypted card payload in memory for up to ninety seconds after a write. Each verified copy renews that window. Done, scanning, leaving the app or expiry clears it. This copy session retains neither a PIN nor a decrypted credential.

## Camera and microphone

Starting in build 10, **Scan QR** uses the camera to decode a TOTP setup locally and fill the creation form. QR data is not sent to a scanner service or opened as a web link.

**Create custom TOTP → Generate key** uses brief camera and microphone streams as additional input alongside mandatory secure phone randomness. Samples are hashed in memory; images, audio recordings and raw samples are not saved or transmitted. A visible progress bar reports collection completion, not a measured number of unpredictable bits. Canceling or leaving the app stops collection and discards the working data. Permission denial or incomplete collection offers retry or the explicit **Use phone randomness only** option, which needs neither camera nor microphone access.

The generated setup key remains only in the unfinished creation draft until it is written or discarded. Camera and microphone access is requested by these actions, not at ordinary app launch.

## On your phone


NFC Keys remembers app settings and device-protected encryption keys. Biometric authentication authorizes use of the creating phone’s protected key: Secure Enclave on supported iPhones, or hardware-backed Android Keystore on supported Android phones. These keys stay on that phone and are not exported with the card. The operating system handles authentication; NFC Keys never receives your biometric data or device passcode. Version 1.1 has no separate app-wide biometric lock.

After you unlock a passkey card, NFC Keys keeps its website and opaque credential/account IDs for iOS AutoFill under the generic label NFC card. The app’s metadata catalog uses complete file protection and is excluded from backups. iOS manages its own credential suggestions. Account names, OTP keys, passkey private keys, PINs and card bodies are not saved in app storage or an NFC Keys cloud account.

Each passkey sign-in requires native device verification. NFC is used for the card operation you start. Software-update files and update state are stored separately from credentials.

## Software updates

While the countdown is visible, NFC Keys uses the phone's accelerometer to gently tilt its liquid edge. Motion readings stay in memory and are never saved or shared. Sensor reads stop when the screen is hidden or the app leaves the foreground; Reduce Motion keeps the edge still.


The distributed app uses Shorebird to check for and deliver code updates. OTP card operations still work without an internet connection. Update requests include the NFC Keys app identifier, installed release and patch, platform, processor architecture and a random identifier for this installation. Update download, installation and failure events may also be sent. The service receives network information such as your IP address while handling those requests.


The install identifier is not based on your device hardware or your OTP accounts. Uninstalling the app removes its local update state. Update requests do not include card names, keys, passcodes, contents, login codes or your actions on the app’s screens. NFC Keys has no advertising or cross-app tracking.


Shorebird’s service is described in its [privacy policy](https://shorebird.dev/privacy/) and [technical data explanation](https://docs.shorebird.dev/system/what-shorebird-collects/). Its policy governs its service retention and processing, including processing outside your country. Apple separately handles App Store and TestFlight distribution; Google handles Google Play distribution. Each store applies its own privacy terms to its distribution services.

## Support and questions


If you choose to send a support report, we receive what you include. The public GitHub support tracker is hosted by GitHub, and reports there are public. Never post setup keys, passcodes, recovery codes or screenshots containing live account details. See [Support](SUPPORT.md) for the reporting route.


Use that same route for questions about this policy. We may update the policy when the app’s practices change and will publish the revised date here.


Effective December 1, 2026 · NFC Keys 1.1.0 for iPhone and Android
