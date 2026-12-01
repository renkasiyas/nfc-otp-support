# NFC Keys

[Privacy policy](PRIVACY.md) · [Support](SUPPORT.md) · [Version 1.0 guide](GUIDE-1.0.md)

This guide covers NFC Keys 1.1 for iPhone and Android. OTP cards work on both platforms; supported passkey import and sign-in are iPhone features.

Your credentials live on an NFC tag. NFC Keys opens the tag temporarily to show an OTP code or sign in with a supported passkey. Card operations work offline; the website or app still needs its usual connection for sign-in.

## Choose a tag

Use a blank, writable NDEF tag. NTAG215 or NTAG216 works for OTP; passkeys need NTAG216. Cards, stickers, key fobs and rings work if they contain a compatible chip. Metal surfaces need an on-metal tag. The app checks space before writing. Do not permanently lock a tag you want to update.

Use an NFC-capable phone. On Android, enable NFC in the phone’s settings. Hold the tag at the phone’s NFC antenna: near the upper back on iPhone; its position varies by Android model.

## Create an OTP card (build 10)

1. Tap **Create card**. Use **Scan QR**, or enter an account name and the long setup key from your account’s two-factor settings or its `otpauth://totp/` link. QR scanning fills the form for review; it does not write a card. A changing login code is not a setup key.
2. Choose **PIN** or the offered biometric option.
3. Tap **Write card**. For PIN, choose six digits and confirm them; NFC writing starts only after confirmation. Hold the tag steady at the phone’s NFC antenna until **Card ready** appears. Replacing contents requires the replacement switch.

Canceling PIN setup keeps the form and does not start a tag write. In build 8, use **Set card PIN** before **Write card**.

Unfinished setup stays in memory across app switches. Leaving setup or restarting the app discards it. Build 9 uses pasted or typed setup details; the QR, custom TOTP and copy actions start in build 10.

## Create custom TOTP

Choose **Create custom TOTP** to generate a new secret for your own codes. **Generate key** mixes brief camera and microphone samples with secure phone randomness. The progress bar fills as both samples are collected. Move the phone gently and make a little noise. Nothing is recorded to a file or sent away. **Use phone randomness only** needs neither permission.

The generated setup uses SHA-256, six digits and a thirty-second period. Review it in the ordinary form, choose encryption and press **Write card**. To share the same codes with someone else, use PIN encryption and write duplicates; biometric copies still need the creating phone.

## Write another card

After **Card ready**, tap **Write another card** and present a blank writable tag. Copies keep the same encrypted contents and PIN or creating-phone dependency. Each write is checked and read back.

Only encrypted contents are kept for this copy session. The ninety-second window renews after each verified copy. **Done**, scanning, leaving the app or expiry ends it.

## Read an OTP code

Tap **Scan card**, hold the tag at the phone’s NFC antenna and unlock it with its PIN or the creating phone’s biometric option. The background drains toward expiry; the number gently blinks during the final five seconds. Reduce Motion keeps the number steady and disables liquid tilt.

Tap **Done** when finished. OTP data also clears when you leave the app or spend two minutes on the code screen.

## Choose encryption

- **PIN:** portable across supported phones. A six-digit PIN can be guessed offline if someone copies the tag. It cannot be reset or recovered by NFC Keys.
- **Face ID / device biometrics:** uses the creating phone’s protected key. The tag needs that phone and has no card-PIN fallback. Losing the phone or its protected key can prevent access. Keep your account provider’s recovery method available.

Biometric enrollment changes alone do not invalidate the protected key. Someone able to enroll new biometrics with the phone’s passcode can then authorize opening the card. NFC Keys does not receive your face, fingerprint or device passcode. Version 1.1 removes the separate app-wide Lock app setting.

Android biometric encryption requires Android 11 or later, enrolled strong biometrics and hardware-backed key storage. If secure biometric encryption is unavailable, choose PIN for a new card.

The iPhone PIN/NFC passkey journey has passed physical testing. Real Face ID encryption testing is still pending; avoid relying on that mode as your only account-access method.

## Put a passkey on a card

Passkeys require an iPhone with iOS 26.4 or later and a password manager that exports compatible passkeys through Apple’s credential exchange. Android passkey sign-in is not supported.

Start the export in your password manager and choose **NFC Keys**. Select a supported passkey, choose its encryption option, and write it to a writable NTAG216. Wait for **Card ready**. Creating a new passkey directly from a website is not supported.

Only compatible portable P-256 passkeys can be imported. Unsupported backup state or extensions such as PRF or large-blob data can prevent import. Test sign-in before depending on the card and retain the account provider’s recovery options.

## Sign in with a passkey card

Enable NFC Keys in **Settings → AutoFill & Passwords** when prompted. Scan and unlock the passkey card. From **Passkey ready**, return to the matching site or app, start passkey sign-in, choose the NFC card suggestion and complete iOS device verification.

The signing session lasts up to twenty seconds across app switches and ends after one use. Expiry, **End session** or locking the phone clears it. If it ends too soon, scan the card again. A different site or credential cannot use that card’s session.

After unlocking a passkey card, NFC Keys and iOS remember its website and opaque credential/account IDs under the generic label **NFC card**. Account names and private keys are not saved. See [Privacy](PRIVACY.md).

## Colors

Open **Settings → Color palette**. Choose Amber, Copper, Olive, Pine, Petrol, Indigo, Aubergine or Graphite. The app remembers the choice and changes its icon. iOS displays its normal icon-change notice.

## Troubleshooting

- **Setup key rejected:** copy the full TOTP setup key or link. HOTP and current login codes are unsupported.
- **QR camera is dark:** uncover the lens, add light or use **Turn light on**. **Cancel** returns to your draft.
- **Sample collection stops:** retry and allow camera/microphone access, or choose **Use phone randomness only**. No key is created from an incomplete collection.
- **Scan did not finish:** check that the phone supports NFC, enable NFC on Android, hold the tag steady at its antenna and remove a thick case if needed.
- **PIN rejected:** enter the tag’s PIN, not the phone’s passcode. Forgotten PINs cannot be recovered.
- **OTP rejected by the account:** enable automatic date/time and use the fresh code before expiry.
- **Passkey unavailable:** check iOS compatibility, enable NFC Keys for AutoFill and start the matching site’s passkey sign-in. Rescan after session expiry.
- **Draft lost after restart:** drafts stay in memory only; enter or import it again.

Never post setup keys, private keys, exported credentials, PINs, recovery codes or current login codes in [support reports](SUPPORT.md).

iPhone and Android guide · NFC Keys 1.1 build 10 · Updated December 1, 2026
