# Read a code from your card

[Privacy policy](PRIVACY-1.0.md) · [Support](SUPPORT.md)


NFC Keys turns an NFC card into a temporary view of your account’s two-factor code. Your account name and setup key live on the card. Reading and creating cards work offline.

## Before you start


Use an iPhone with NFC tag reading and a writable NDEF tag. NTAG215 and NTAG216 are the intended card sizes; the app checks the available space before writing. A card is not included.


You need the long setup key from your account’s two-factor setup, or its `otpauth://totp/` link. A changing six-digit login code is not a setup key. NFC Keys supports time-based codes, not counter-based HOTP or passkey sign-in.

## Create a card



- In NFC Keys, tap **Create card**.
- Enter an **Account name** and paste your **Setup key**.
- Tap **Set card passcode**. Enter six digits, then enter them again to confirm.
- Tap **Write card**. Hold the card against the upper back of your iPhone and keep it still until the app finishes writing and checking the result.

Use a blank card for setup. Read an existing card before deciding to replace its contents. Unfinished setup stays in memory while you switch apps. Leaving Create card or restarting NFC Keys clears that draft.


Encrypted cards use AES-256-GCM with an Argon2id-derived key. A six-digit passcode has one million possible values: someone who copies a card can try guesses offline. Keep your card and passcode private, and keep your account provider’s recovery codes somewhere safe. NFC Keys cannot recover a forgotten card passcode.

## Read a code



- Open NFC Keys. It starts a scan after any required device unlock. You can also tap **Scan card**.
- Hold the card against the upper back of your iPhone.
- Enter the card’s six-digit passcode when asked.
- Read the current code. The countdown fills the screen behind your code and drains as it approaches expiry; the code and timer renew together.
- Tap **Done** when finished.

Scanned card data clears on Done, when you leave the app, or after two minutes on the code screen. Scan the card again when you need another code.

## Choose colors

Open **Settings → Color palette**. Choose Amber, Copper, Olive, Pine, Petrol, Indigo, Aubergine or Graphite. Petrol is the default. The app remembers your selection and changes its icon to match; iOS displays its normal icon-change notice. Light and dark appearance follow your device.

## Lock the app


Open **Settings** and enable **Lock app**. Complete the iPhone’s authentication prompt. NFC Keys will then require Face ID, Touch ID, or your device passcode when you return. This protects access to the app; the card passcode still protects the encrypted card.

## Troubleshooting



- **“That looks like a login code”:** return to the account’s two-factor setup and copy the long setup key.
- **Setup key rejected:** copy the complete key. Its alphabet uses A–Z and 2–7. Spaces and lowercase letters are accepted.
- **Scan did not finish:** retry with the card near the iPhone’s upper back. Keep it still and remove a thick case if needed.
- **Card is too small or read-only:** use a larger writable NDEF card. Do not permanently lock a card you want to update.
- **A service rejects the code:** check that iPhone date and time are set automatically. Confirm you used that account’s current setup key.
- **Draft disappeared after restarting:** drafts are held in memory only. Paste the setup key again; NFC Keys has no saved copy.

For other problems, [contact support](SUPPORT.md). Never include your setup key, card passcode, recovery codes or current login code.


iPhone guide · NFC Keys 1.0.0 · Updated November 30, 2026
