# StowKey Vault Privacy Policy

Version 1.1. Effective: _date of the first store release_.

StowKey Vault ("the App") is made by Donabed C. Kopoian ("we"). This policy says what the App does with your information on Windows, Android, iPhone, iPad and Mac.

## The short version

- The App has **no account, no server, no advertising, no analytics and no tracking**.
- Your vaults stay on your device, encrypted. We cannot see them, recover them, or reset your Guardian Password (the one password that opens a vault).
- The App itself sends us nothing. It connects to another device only when you start a sync, or restore a vault from another device, on your local network.

## What the App stores on your device

- **Your vaults:** everything you type into them (titles, user names, passwords, website addresses, authenticator keys, notes, categories, and crypto wallet addresses, phrases, passphrases and PINs), and what the App keeps with them: the dates of changes, the keys of files you encrypted, your vault's settings and the devices you trust. They are encrypted with a key made from your Guardian Password (and your physical key, a USB drive or a security key, if you set one).
- **The names of your vaults and of their physical keys.** The App shows or uses them before you unlock, so they are encrypted with a key kept in your device's secure storage, not with your Guardian Password.
- **Records beside each vault:** when you last signed in, failed attempts since then, and which secrets lost unsaved edits when the vault locked by itself. They are not part of a backup or a sync.
- **Your choices on this device,** such as theme, text size, lock times and (on Windows) where the window was.
- **This device's identity for sync:** a random identifier and a key pair, so your other devices can recognize it. They are kept in your device's secure storage.
- **Your permission to use a USB drive** you chose as a key (Android, iPhone, iPad, Mac).
- **Temporary files.** While a file is encrypted or decrypted, an unfinished copy, which can hold decrypted content, is kept beside your file or in the App's own storage. The App removes it when the work ends, or at its next start if it was stopped. If the file is on a drive that is not connected then, the App tries again at each start. On Android, iPhone, iPad and Mac an encrypted copy of a backup you made or restored can also stay in the App's own storage until the next backup or the next start.
- **A diagnostic log,** in memory only. It holds no passwords or other secrets, but it can name files and network addresses, and it shows the App's and the system's version. It is gone when the App closes. You can read it and copy it. We see it only if you send it to us.

On Android, iPhone, iPad and Mac the App keeps your vaults and its keys out of the system's own device backups, so a new device does not bring your vaults along. Use the App's backup or sync for that. On Windows, a backup program may copy the App's encrypted files.

## What the App writes elsewhere when you ask

- **A USB drive as a key.** The App writes a key file to the drive. That file is not encrypted: anyone who copies it has that key. They still need your Guardian Password and a copy of your vault.
- **A security key.** The App asks the security key to make a secret for your vault. With some kinds, a key entry stays on the security key after you stop using it. It holds nothing from your vault.
- **Files you encrypt or decrypt.** The App reads the file you choose, writes the new one, and deletes the original only if you ask.
- **Backups and synchronized copies,** described next.

## What leaves your device

- **Sync on your local network.** The App sends an encrypted copy of the whole vault straight to your other device, over a connection protected by TLS 1.3. Nothing from your vault is sent until both devices trust each other, or you have compared a code on both screens and accepted.
- **Sync through a folder.** The App writes an encrypted copy to a folder you pick. If a cloud service keeps that folder in sync, its own privacy policy applies to the file.
- **Backups.** A backup is an encrypted file. You choose where it goes. On Android, iPhone, iPad and Mac you can hand it to another app, whose own privacy policy then applies.
- **Opening a website.** The App hands the address to your default browser, or to the app your device uses for that address. Their own privacy policies then apply.
- **The clipboard.** What you copy is cleared after 30 seconds and when the vault locks, while the App is running. On Windows, iPhone, iPad and Mac the App asks the system to keep the copy on this device. On Android it marks the copy as sensitive. Other apps, such as a keyboard that keeps a clipboard history, may still read it.

**What others can see without your password.** Some details of these files are not encrypted, so a cloud service, or anyone who holds a file, can see them: a random identifier of the vault, in a synchronized copy also one of the device that wrote it, technical settings and, if the vault uses physical keys, their names, their kinds and the dates you added them. A backup is named after your vault, and an encrypted file keeps its original name with ".dckenc" added at the end. None of this opens the vault.

**What your other devices learn.** A device you sync with receives the whole vault. Once it is opened there, that includes the random identifiers of your devices, the times of changes and the names you gave your trusted devices. Any device that connects while the App is waiting for a sync, or that the App connects to, sees this device's network address and the certificate that identifies it, which stays the same from one sync to the next. It sees nothing from your vault.

**The system's web component.** The App draws its screens with a component made by Google, Microsoft or Apple, which may send its maker diagnostics according to your device's settings. The App uses it only to show its own screens and asks Google's not to send usage statistics.

## Permissions

- **Network** (Android) and **local network** (iPhone, iPad, Mac): only to sync with your own device, or to restore a vault from it.
- **Camera** (Android, iPhone, iPad): only when you choose to scan an authenticator's QR code. No picture is kept or sent.
- **Your screen** (Windows, Mac): read only when you choose to read a QR code from it. No picture is kept or sent.
- **NFC and USB:** only for a security key or USB drive that protects a vault.
- **Vibration** (Android): a short tap when you pick up an item to move it.
- **Files and folders:** only those you choose in the system's own file window. On Windows, when a vault uses a USB drive as its key, the App also looks on the connected USB drives for its own key files.

## How long data is kept, and how to delete it

- **A secret:** delete it in the App. A marker without its contents stays in the vault, so your other devices delete it too.
- **A vault:** delete it in the App at any time. It is removed from the App at once. If you backed it up on a phone, a tablet or a Mac, the temporary encrypted copy goes at the next backup or the next start. A random identifier and a version number stay, so an older copy can be recognized later.
- **Copies elsewhere** are yours to delete: other devices, folders you synced through, backups, encrypted files and key files on USB drives. Deleting a vault or removing a trusted device does not remove them.
- **Uninstalling, on Windows, Android, iPhone and iPad,** deletes the App's vaults from that device, so make a backup first.
- **Uninstalling, on a Mac,** can leave the App's encrypted data on the Mac. Delete each vault in the App first if you want it gone.
- **On iPhone, iPad and Mac** the system may keep the App's entries in the keychain (Apple's store for secrets) after an uninstall: the key of its own database, this device's identity for sync, and small records such as failed attempts. They hold no vault contents and no password. If you install the App again, your other devices may still recognize this one.

## If you write to us

If you email us, we receive your address and whatever you send, such as a diagnostic log. We use it only to answer you and to fix the problem, and we delete it when it is no longer needed. Ask us at any time to see it or to delete it.

The store you installed the App from may give us statistics, crash reports and reviews under its own privacy policy and your device's settings.

## Children

The App is a general-purpose tool and is not directed at children under 13. We do not knowingly collect information from them.

## Security

Vaults are encrypted with modern, standard methods (AES-GCM, with Argon2id for your Guardian Password). No system is perfectly secure, and the App cannot protect a device that is already compromised. Keep your Guardian Password safe: we cannot recover it.

## Changes

If we change this policy we publish the new text on the App's privacy policy page and update the version above. The copy in the App is the one that was current when that version of the App was released. If a future version of the App starts to collect or send data, this policy will change first.

## Contact

Donabed C. Kopoian, dckopoian@gmail.com
