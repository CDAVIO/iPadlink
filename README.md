<p align="center">
  <img src="images/icon.png" width="96" alt="iPadlink icon">
</p>

<h1 align="center">iPadlink</h1>

<p align="center">
  Use your iPhone or iPad as a wireless keyboard and trackpad for your Mac.<br>
  No account, and no app to install on your device.
</p>

<p align="center">
  <a href="#link-a-device">Link a device</a> |
  <a href="#add-to-home-screen">Add to Home Screen</a> |
  <a href="#layouts">Layouts</a> |
  <a href="#security">Security</a> |
  <a href="https://github.com/CDAVIO/iPadlink/issues">Support</a>
</p>

<p align="center">
  <img src="images/how-it-works.gif" width="860" alt="An iPhone scans the QR code on a Mac, the Mac allows it, and the iPhone then moves the pointer and types on the Mac">
</p>

iPadlink lets you control a MacBook, iMac, Mac mini or Mac Studio from the iPhone or iPad you already own. It works over your own Wi-Fi network and opens in Safari. Use it when your mouse runs out of battery, during a presentation, or with a Mac connected to a TV.

## Link a device

1. **Scan.** Open the Camera app on your iPhone or iPad, point it at the QR code on your Mac and tap the link.
2. **Allow.** The same 6-digit code appears on both screens. If it matches, click **Allow** on your Mac. To refuse the device, click **Don't Allow**.
3. **Use it.** The keyboard and trackpad are ready.

<p align="center">
  <img src="images/allow-device.png" width="760" alt="The Mac page asking whether to allow an iPhone, with the list of linked devices below">
</p>

You do this once for each device. Your Mac then lists it under **Linked devices**, and it can connect again without a QR code. To delete a device, click **Remove**. It is disconnected immediately and has to be linked again before it can be used.

## Add to Home Screen

iPadlink can open full screen from its own icon, like an app. Link your device first, then add it from **Safari**.

<p align="center">
  <img src="images/home-screen.gif" width="760" alt="The seven steps that add iPadlink to the Home Screen of an iPhone in Safari">
</p>

| Step | iPhone with iOS 27 |
| :---: | --- |
| 1 | Open the page menu next to the address. |
| 2 | Tap **Share**. |
| 3 | Tap **View More**, or scroll down the list. |
| 4 | Tap **Add to Home Screen**. |
| 5 | Keep **Open as Web App** on, then tap **Add**. |
| 6 | Open iPadlink from its icon. It connects without scanning. |

- **iOS 26:** tap the More button (three dots) in step 1.
- **iPad, and iOS 18 or earlier:** tap Share in the Safari toolbar, then continue from step 3.

The icon contains the key of that device. If you remove the device on your Mac, delete the icon and add it again after linking.

## Layouts

<p align="center">
  <img src="images/layouts.png" width="860" alt="The Keyboard, Mixed and Trackpad layouts on an iPhone">
</p>

<p align="center">
  <img src="images/landscape.png" width="760" alt="The Mixed layout in landscape, with the trackpad on the left and the keyboard on the right">
</p>

- **Three layouts.** A full keyboard, a full trackpad, or both on one screen, in portrait and landscape.
- **Mac keys and shortcuts.** Esc, Tab, arrow keys and Command, including shortcuts such as Command-C and Command-V.
- **Settings.** Pointer speed, keyboard side, click behavior, haptic feedback and a light or dark appearance.

| Gesture | Action |
| --- | --- |
| Slide one finger | Move the pointer |
| Double-tap | Click |
| Touch and hold, then release | Right-click |
| Slide two fingers | Scroll |
| Tap with two fingers | Right-click |
| Tap, then tap again and slide | Drag |

## Connection status

Your device always shows what is happening and what to do next.

<p align="center">
  <img src="images/states.png" width="640" alt="The four status messages: starting, waiting to be allowed, linked, and Mac not found">
</p>

| Status | Meaning |
| --- | --- |
| **Loading** | The device is connecting, or your Mac is starting the keyboard and trackpad. |
| **Security** | The device is waiting for you to compare the code and click Allow on your Mac. |
| **Complete** | The device is linked and the connection is encrypted. |
| **Error** | The message explains the problem, such as a different Wi-Fi network, a missing permission or an expired code. |

If the connection is interrupted, iPadlink tries to connect again on its own.

## Security

A linked device can do what a person at the keyboard can do, so you decide which devices are linked.

- **No account and no tracking.** iPadlink does not collect data. Input is not stored, logged or sent to a server outside your network.
- **Allowed by you.** Nothing a new device sends reaches macOS until you click Allow. Each QR code links one device.
- **A key for each device.** Every linked device has its own random 256-bit key. Removing one does not affect the others.
- **Encrypted.** Every message is encrypted and authenticated with keys created for that connection. Altered, forged or replayed messages are rejected.
- **Local only.** Devices outside your local network are refused, and the page with the QR code opens only on the Mac itself.
- **No third-party code.** The project has no dependencies, and its pages load nothing from the internet.

**What to know before you use it.** No software is completely secure. Safari shows "Not Secure" because the page comes from your Mac without an HTTPS certificate. Your input is still encrypted, but a person who controls the network could alter the page before it loads. Use iPadlink only on a Wi-Fi network you trust. The encryption scheme is based on X25519 and HMAC-SHA256, was written for this project and has not been independently audited.

## Requirements

- A MacBook, iMac, Mac mini or Mac Studio
- An iPhone or iPad with Safari
- Both devices on the same Wi-Fi network

## Availability

This page presents iPadlink. The source code is private, and there is no public download at this time. If you would like to use iPadlink or have a question, open an issue on [GitHub Issues](https://github.com/CDAVIO/iPadlink/issues). Issues are public, so please do not include personal information.

## License

iPadlink and the images on this page belong to CDAV.IO. See the [License](LICENSE).

iPhone, iPad, Mac, macOS and Safari are trademarks of Apple Inc. iPadlink is an independent product and is not affiliated with or endorsed by Apple Inc.

Copyright © 2026 CDAV.IO. All rights reserved.
