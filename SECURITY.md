# Security and reporting

Review which device and group an invitation refers to. Compare the verification code with the other person before authorising a new device. An authorised member can keep a local copy of previously shared expenses. Revoking access cannot erase copies already received.

Keep an encrypted backup and its passphrase separately. A readable group export is unsuitable for private backup. A nebul. account cannot replace the last lost copy of a group.

Download public previews from the [release page](https://github.com/moukrea/lawin/releases) or [lawin.one](https://lawin.one/#availability). Entering a payment in lawin does not transfer money. Approve a transfer only in your own payment app after checking its details.

## Checking a public preview

The Android release certificate has SHA-256 fingerprint `262d78208794bd1ca1ef1dd62085f37f6483d3cc23fb100e3a8d5f81a208f369`. Use the Android SDK's `apksigner verify --verbose --print-certs` on the APK to check this fingerprint and its signature.

For GitHub previews starting with version 0.1.5, obtain [lawin-update.pub](lawin-update.pub) independently. The SHA-256 of that PEM file with LF line endings is `2bdf3101a4ba5372707b963caeb4119cb0f7d2a801bc70321fd9e34fbc8e5f21`. From the same release download config.json, config.sig, SHA256SUMS, SHA256SUMS.sig and your installer. Use OpenSSL 3 to check the two signed files.

```sh
openssl pkeyutl -verify -pubin -inkey lawin-update.pub -rawin -in config.json -sigfile config.sig
openssl pkeyutl -verify -pubin -inkey lawin-update.pub -rawin -in SHA256SUMS -sigfile SHA256SUMS.sig
sha256sum --ignore-missing --check SHA256SUMS
```

Check for two successful signature verifications and an explicit OK for the installer you downloaded. The signed list must match your device, version, file name, size and digest. The public trial channel is `canary`. The client checks this same signed metadata at [lawin.one](https://lawin.one/ch/canary/config.json). Missing files, outdated versions, tampered packages or an unrecognised publisher must stop the update.

The site receives the IP address and app version on each check. Downloads contact GitHub and its storage network only on request. No invitation, financial record or account credential is needed for either step. The device verifies what it receives. A provider could still delay an announcement.

## Installing an update on Linux

No helper of lawin runs as root, and no shell reads a command of an update. Nothing installs without the password window of your own system. lawin does not see what you type there.

From version 0.1.21 on, **Mettre à jour** can install the package that lawin has checked. lawin puts a copy into a memory file that the kernel seals, checks the signed size and SHA-256 on that copy, then asks the system to run one of two fixed commands on it. The system's window names `/usr/bin/dpkg` or `/usr/bin/rpm`, and lawin says so before it opens. In any doubt, lawin opens the package in your software manager instead, as before.

The seal protects the package that you approve: a program that changes the downloaded file while you type changes nothing. It does not protect you from another program that opens a password window of its own. Only type your password right after you have pressed **Mettre à jour**, in a window that names `dpkg` or `rpm`.

## Android's web view

From version 0.1.19 on, lawin's own web view on Android has no access to the network. Up to 0.1.18, Android's web view asked Google (`content-autofill.googleapis.com`) by itself what kind of fields a form of lawin has. Google saw the IP address, the time and hashes of the form and its fields. What you typed was not part of the request, according to the source code of Chromium. Other apps and Android's own services are not covered.

## Checking the alternative account download

The lawin section of your [nebul. account](https://nebul.earth/account) uses a separate signing identity. For trial packages from version 0.1.1, the signed list is `canary.json`. Under **Verify downloads**, download the list and its matching `canary.sig`. Obtain [the public key](lawin-canary.pub) independently from this repository. Save the raw key file alongside the list and signature. With OpenSSL 3, run

```sh
openssl pkeyutl -verify -pubin -inkey lawin-canary.pub -rawin -in canary.json -sigfile canary.sig
```

Check that verification succeeds. Confirm the channel, version, platform, filename, length and SHA-256 of your download against that signed list. A trial signature identifies the files reviewed together. It does not confer public release status, Apple notarisation or Windows publisher certification. Stop if your operating system rejects a package.

## Reporting an issue

Please send a minimal description, platform and version to [lawin security](mailto:security@lawin.one) with “lawin security” as the subject. Use fictional data for reproduction. Never include sign-in codes, pairing links, personal financial data or passphrases.
