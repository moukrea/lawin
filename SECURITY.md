# Security and reporting

Review which device and group an invitation refers to. Compare the verification code with the other person before authorising a new device. An authorised member can keep a local copy of previously shared expenses. Revoking access cannot erase copies already received.

Keep an encrypted backup and its passphrase separately. A readable group export is unsuitable for private backup. A nebul. account cannot replace the last lost copy of a group.

Obtain private trials from the lawin section of your [nebul. account](https://nebul.earth/account). Public editions will appear on the [release page](https://github.com/moukrea/lawin/releases). Entering a payment in lawin does not transfer money. Approve a transfer only in your own payment app after checking its details.

## Checking a private trial

The Android release certificate has SHA-256 fingerprint `262d78208794bd1ca1ef1dd62085f37f6483d3cc23fb100e3a8d5f81a208f369`. For trial packages from version 0.1.1, the signed list is `canary.json`. Under **Verify downloads**, download the list and its matching `canary.sig`. Obtain [the public key](lawin-canary.pub) independently from this repository. Save the raw key file alongside the list and signature. With OpenSSL 3, run

```sh
openssl pkeyutl -verify -pubin -inkey lawin-canary.pub -rawin -in canary.json -sigfile canary.sig
```

Check that verification succeeds. Confirm the channel, version, platform, filename, length and SHA-256 of your download against that signed list. A trial signature identifies the files reviewed together. It does not confer public release status, Apple notarisation or Windows publisher certification. Stop if your operating system rejects a package.

## Reporting an issue

Please send a minimal description, platform and version to [lawin security](mailto:security@lawin.one) with “lawin security” as the subject. Use fictional data for reproduction. Never include sign-in codes, pairing links, personal financial data or passphrases.
