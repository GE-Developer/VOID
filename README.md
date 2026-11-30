<h1 align="center">[ ᴠ ᴏ ɪ ᴅ ]</h1>

<p align="center">
  <b>Offline encryption for messages and files, plus emoji encoding and QR codes.</b><br>
  Everything happens on your iPhone. No accounts, no servers.
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/void-offline-encryption/id6754666074"><img alt="Download on the App Store" src="https://img.shields.io/badge/App%20Store-Download-0D96F6?style=for-the-badge&logo=appstore&logoColor=white"></a>
</p>

<p align="center">
  <img alt="iOS 18+" src="https://img.shields.io/badge/iOS-18%2B-000000?logo=apple&logoColor=white">
  <img alt="iPhone" src="https://img.shields.io/badge/iPhone-native-6E6E73">
  <img alt="Swift 5" src="https://img.shields.io/badge/Swift-5-F05138?logo=swift&logoColor=white">
  <img alt="SwiftUI" src="https://img.shields.io/badge/SwiftUI-MVVM-0A84FF">
  <img alt="48 languages" src="https://img.shields.io/badge/languages-48-B25F1B">
  <img alt="Works offline" src="https://img.shields.io/badge/works-offline-2E7D32">
  <img alt="Data not collected" src="https://img.shields.io/badge/privacy-data%20not%20collected-2E7D32">
</p>

## Why VOID

- **Private by design.** No account, no analytics and no network requests of its own. Passwords and messages are kept only in memory and are reset when you leave the screen.
- **Serious cryptography.** AES-256-GCM with keys derived by Argon2id, in up to seven layers.
- **Text, files and more.** Encrypt a message or any file, turn text into emoji, design a QR code.

## Features

### Message encryption: AES-256 + Argon2id
- Type a message and a password, pick a VOID number, and send the ciphertext through any messenger.
- The key is derived with Argon2id (RFC 9106) from your password, the VOID number and a random salt.
- **VOID number.** Pick a number from 0 to 999, and a value derived from it is mixed into the password before Argon2id runs (0 adds nothing). The number is not stored in the ciphertext, so decryption needs the same password and the same number. It is not a secret key: the derivation is part of this open source code and there are only 1,000 numbers, so your password is what protects the data.
- Tune Argon2id: salt from 8 to 256 bytes, up to 500 iterations, 1 MiB to 1 GiB of memory, up to one thread per CPU core, and a master key of 32 to 224 bytes.
- Up to 7 layers of AES-256-GCM. Each layer gets its own 256-bit subkey, derived from the master key with HKDF, so every 32 bytes of master key allow one more layer.
- Set an expiry of up to 23 h 59 min, and VOID refuses to decrypt the message once it has passed.
- All parameters travel inside the ciphertext: to decrypt, enter the same password and choose the same VOID number.

### File encryption
- Encrypt any file from Files: documents, photos, videos, archives.
- The same AES-256 + Argon2id scheme, with the same settings, layers and expiry.
- Files are encrypted as a stream in 256 KB chunks, so even large files never have to fit in memory.
- Each chunk is bound to its position and the last one is marked as the end. A SHA-512 checksum covers the whole file, so a reordered, truncated or altered file is rejected.
- The original file name and type are encrypted too, in a separate header with its own key. What you share is a `.void` file with a random name.
- Decryption restores the file under its original name, ready to save or share. Temporary files are deleted.

### QR codes
- Eight kinds of content: plain text, links, Wi-Fi networks, contact cards, email, phone numbers, SMS and map locations.
- Four error-correction levels: Low, Medium, Quartile and High.
- Dozens of pixel, eye and pupil shapes. Solid colors or linear and radial gradients for the code, the empty pixels and the background, separate colors for the eyes, corner radius, quiet zone, inverted pixels and your own logo from Photos in the center.
- A live scan check: VOID reads the code back with Apple's Vision framework, also shrunk and blurred, and tells you whether it looks scannable, may fail or will not scan.
- Export as PNG, PDF or SVG.
- A QR code is not encryption: anyone who scans it sees what is inside. To share a secret on paper, put encrypted text in it.

### Emoji encoding
- Turns any text into a string of emoji: UTF-8, then Base64, then one emoji per character. Any language works.
- Eight emoji palettes.
- Encoding, not encryption. For secrets, encrypt first and convert the ciphertext to emoji.

### And more
- Protection against screenshots, screen recording and the app switcher preview.
- Light and dark themes, 8 accent colors and 6 app icons.
- Sounds and haptics.
- 48 languages, right-to-left included.

## Free and Premium

| | Free | Premium |
|---|:---:|:---:|
| Message encryption with AES-256 + Argon2id | ✓ | ✓ |
| VOID number and salt length | ✓ | ✓ |
| Argon2id iterations, memory, threads and key length | Default | Adjustable |
| Up to 7 encryption layers | | ✓ |
| Expiry timer | | ✓ |
| File encryption and decryption | | ✓ |
| QR codes: generation, styling and export | | ✓ |
| Emoji palettes | 1 | 8 |
| Screenshot and screen recording protection | | ✓ |
| Accent colors | 1 | 8 |
| Alternate app icons | | 5 |

Premium comes as a monthly or annual subscription, or as a one-time lifetime purchase.

## Privacy

VOID collects no data and makes no network requests of its own: no accounts, ads, analytics or crash reporters. Messages, files, passwords and keys are processed on the device and kept only while you work with them; only your preferences, such as theme, language and sounds, are saved. Text you copy goes to the system clipboard like any other text. Purchases are handled by Apple through the App Store.

Read the [privacy policy](https://ge-developer.github.io/VOID/privacy.html). The app is provided under Apple's [standard license agreement](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

## Under the hood

- SwiftUI and MVVM, Swift 5, Swift concurrency for the heavy work.
- CryptoKit: AES-256-GCM, HKDF-SHA256 subkeys, SHA-512 checksums.
- Argon2id from the reference C implementation through [Argon2Swift](https://github.com/tmthecoder/Argon2Swift).
- QR codes rendered with [QRCode](https://github.com/dagronf/QRCode) and checked with Vision.
- StoreKit 2 for the subscriptions and the lifetime purchase.
- One String Catalog with 48 languages.

```
iOS/       Xcode project: the app
docs/      the privacy policy page, published with GitHub Pages
Scripts/   encryption.command, which locks and unlocks Notes/
Notes/     project notes, encrypted
```

To build, clone the repository, open `iOS/VOID.xcodeproj` in Xcode 16 or later and run the VOID scheme. Swift Package Manager fetches the dependencies on the first build. The app needs iOS 18 or later.

## Developer

Made by [GE-Developer](https://ge-developer.tilda.ws). Ideas and feedback are always welcome.
