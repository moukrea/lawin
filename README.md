# lawin

Split a receipt, share household expenses and see who owes what. The app reads receipts on your device. Review a purchase and choose what the group can see before sharing it.

## Install the preview

Get the [Android APK](https://lawin.one/android), [choose another installer](https://lawin.one/#availability) or open the [GitHub releases](https://github.com/moukrea/lawin/releases). Downloads are public. You can try the €45 receipt, scan purchases and work on a local network without an account.

| Device | Package | Before installing |
| --- | --- | --- |
| Android ARM64 | Signed APK | Android 7.0 or later. Open the APK over the installed version to keep your data. |
| Linux x64 | DEB or RPM | Choose the package for your distribution. The packages are unsigned. |
| Windows x64 | EXE | The installer has no Windows publisher signature. |
| Mac with Apple silicon | DMG | Local ad hoc signature, without Apple notarisation. |

These are early-access builds. Make an encrypted backup before upgrading. Check the [file and the publisher](SECURITY.md) and respect system warnings. No iPhone installer is distributed here.

## Connect a device

Open lawin, give the device a name and sign in with the address of your **nebul.** account. Enter the six-digit code sent to your email address and, if enabled, your authenticator code. Shared online services require an invitation for lawin. You can continue without an account and sign in later in **Settings → nebul. account**. An existing private space keeps its own unlock method. Joining a group on a new device requires approval by an authorised member.

### Returning on Android

From 0.1.10, if you signed in with nebul. and Android protects your local key, lawin opens your group directly. If you have more than one, choose a group from **My groups**. Use **Settings → Switch accounts** to change accounts. A deliberate lock or a local passphrase still requires unlocking.

Your current screen can be visible in recent apps. You can hide the preview and turn off direct opening in **Settings → Security and backup**.

## Updates

Signed preview updates are available from 0.1.5. Upgrade earlier trials manually once. From 0.1.10, lawin checks when you open your profile, every six hours while it stays open and on return if the last check was at least five minutes ago. You can also check manually or turn automatic checks off in **Settings → Updates**.

Choose **Update** on the banner to download the package. After verifying it, lawin asks the operating system to open it. Android may ask you to allow installations from lawin. Return to the app and choose **Update** again. Confirm the installation in Android.

## Reading receipts

For a long receipt, take consecutive photos from top to bottom. Keep about three lines in common. Choose **Done** after the last shot, then check the corners of each section. Always check the names, charges, discounts and final total before posting.

lawin checks the shop, barcode, words and pack size automatically on your device. A suggested product stays open for correction. If several variants fit, tap **Compare products** to compare them. The price comes from the receipt.

When a direct product or manufacturer link appears, one tap opens it in your browser. The site sees the page, your IP address and any active browser session. You can turn off product links in settings and still identify products offline. Optional Open Food Facts lookups and image requests are controlled separately.

## Distribution and sources

This is the distribution repository for [lawin](https://lawin.one) by [nebul.](https://nebul.earth). The application source remains private during early access. Manually started checks here build a reviewed revision in isolated runners. Their results are encrypted for the release owner. The release signing keys stay outside CI.

The application uses [AGPL-3.0-only](LICENSE). Each public preview includes the third-party notices and the original registry source archives for components under the Mozilla Public License 2.0.

The separate `products.json` database is derived from [Open Food Facts](https://world.openfoodfacts.org/). Starting with 0.1.12 it also includes [Open Beauty Facts](https://world.openbeautyfacts.org/) and [Open Products Facts](https://world.openproductsfacts.org/). The database is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), with individual records under [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The matching product directory is recorded in the download. Entries tagged `obf` are from Open Beauty Facts, `opf` from Open Products Facts, and untagged entries from Open Food Facts.

Starting with 0.1.9, the separate `hardware.json` index is derived from [Nudger / open4good](https://nudger.fr/opendata/gtin) and is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Each entry maps a product code to a brand and description. It contains no receipt data.

For help, write to [support@lawin.one](mailto:support@lawin.one). For privacy questions, use [privacy@lawin.one](mailto:privacy@lawin.one). Never include a sign-in code, a private invitation or a picture of a real receipt.
