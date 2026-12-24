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

Open lawin, give the device a name and sign in with the address of your **nebul.** account. Enter the six-digit code sent to your email address and, if enabled, your authenticator code. Shared online services are in early access: [ask for lawin](https://nebul.earth/early-access/en?app=lawin). You can continue without an account and sign in later in **Settings → nebul. account**. An existing private space keeps its own unlock method. Joining a group on a new device requires approval by an authorised member.

### Returning on Android

From 0.1.10, if you signed in with nebul. and Android protects your local key, lawin opens your group directly. If you have more than one, choose a group from **My groups**. Use **Settings → Switch accounts** to change accounts. A deliberate lock or a local passphrase still requires unlocking.

Your current screen can be visible in recent apps. You can hide the preview and turn off direct opening in **Settings → Security and backup**.

## Updates

Signed preview updates are available from 0.1.5. Upgrade earlier trials manually once. From 0.1.10, lawin checks when you open your profile, every six hours while it stays open and on return if the last check was at least five minutes ago. You can also check manually or turn automatic checks off in **Settings → Updates**.

Choose **Update** on the banner to download the package. After verifying it, lawin asks the operating system to open it. Android may ask you to allow installations from lawin. Return to the app and choose **Update** again. Confirm the installation in Android.

On Android 9 and 10, the updater refuses every package up to and including 0.1.14. Download the new version from [lawin.one](https://lawin.one/#availability) once and open it over the installed one. The updater of 0.1.15 is corrected.

Up to and including 0.1.14, the updater gives up when the package has not arrived within 120 seconds. On a slow connection, download it from [lawin.one](https://lawin.one/#availability) and open it over the installed version. From 0.1.15, there is no such limit and an interrupted download continues where it stopped.

## Reading receipts

Scan a receipt with the camera, or open a photo, a screenshot or a PDF. For a long receipt, take consecutive photos from top to bottom. Keep about three lines in common. Choose **Done** after the last shot, then check the corners of each section. Always check the names, charges, discounts and final total before posting.

lawin looks for each product on your device. It uses a printed barcode if there is one, or else the words, the pack size and the shop. No receipt is sent to recognise a product. From 0.1.15, it also compares the price, and applies what it learned from public receipts and shelf labels about the way shops shorten names. The line then shows the result.

- A tick marks an identified product and the group sees its name.
- **Likely** marks a probable product on this device only. The group reads the printed label until you choose.
- When several products fit, choose one on the line. The arrow at the end of the line opens the other choices and a search.

**See what the group will receive** shows the names before you post. Any name can be wrong, even with a tick. Choose **This is the wrong product** to return to the printed label. A product can also be missing from the lists. The price always comes from the receipt.

When a product has a page, one tap on the picture of its line opens it in your browser. It is nearly always the page of an open product database. From 0.1.15, it is the page of the shop of the purchase for 289 products at Carrefour, 95 at E.Leclerc and 13 at Intermarché. Contributors to Open Food Facts and its sister databases recorded these addresses. Some pages are only suggestions. The site sees the page, your IP address and any active browser session. You can turn off **Product page links** in settings and still identify products offline. Optional Open Food Facts lookups and image requests are controlled separately.

From 0.1.17, a line can show a photograph of its product. lawin asks first. After a yes, it requests each picture from the image archive of Open Food Facts, hosted by Amazon, which sees your IP address and the products shown. Private lines are never requested. You can change your answer in **Settings**.

From 0.1.18, goods sold loose can show a photograph too. It comes from Wikimedia Commons, which sees your IP address and the goods shown. lawin asks before the first request, even if you already said yes to the photographs above, and **Settings** has a separate switch.

## Distribution and sources

This is the distribution repository for [lawin](https://lawin.one) by [nebul.](https://nebul.earth). The application source remains private during early access. Manually started checks here build a reviewed revision in isolated runners. Their results are encrypted for the release owner. The release signing keys stay outside CI.

The application uses [AGPL-3.0-only](LICENSE). Each public preview includes the third-party notices and the original registry source archives for components under the Mozilla Public License 2.0.

The separate `products.json` database is derived from [Open Food Facts](https://world.openfoodfacts.org/). Starting with 0.1.12 it also includes [Open Beauty Facts](https://world.openbeautyfacts.org/) and [Open Products Facts](https://world.openproductsfacts.org/), and starting with 0.1.15 [Open Pet Food Facts](https://world.openpetfoodfacts.org/). [Open Prices](https://prices.openfoodfacts.org/) helps to select the products. The database is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), with individual records under [DbCL 1.0](https://opendatacommons.org/licenses/dbcl/1-0/). The matching product directory is recorded in the download. Entries tagged `obf` are from Open Beauty Facts, `opf` from Open Products Facts, `opff` from Open Pet Food Facts, and untagged entries from Open Food Facts.

Starting with 0.1.17, `loose.json` lists fruit, vegetables, bread, meat and other goods that shops sell by weight or by the piece, without a barcode. They are categories of [Open Food Facts](https://world.openfoodfacts.org/), chosen with the prices of [Open Prices](https://prices.openfoodfacts.org/) and available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The numbers of their articles come from [Wikidata](https://www.wikidata.org/), under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

Starting with 0.1.15, two more files hold what the app learned from Open Prices, under the same licences. `labels.json` lists the texts and prices that shops print for these products. `recognition.json` holds the abbreviations and the weights that rank the products. Neither names a contributor, a receipt, a shop address or a date.

`chains.json` counts in which shops the numbers of each producer were seen. The app does not read it. `shop-links.txt` lists the products that have a known page at a shop. Contributors to the four databases above recorded these addresses. Both files are available under ODbL 1.0. Starting with 0.1.17, `photos.txt` gives the place of the photograph of each product in the [public image archive](https://registry.opendata.aws/openfoodfacts-images/), under the same licence. The photographs belong to the contributors, under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Starting with 0.1.18, `loose-photos.json` gives the address, the author and the licence of a photograph of [Wikimedia Commons](https://commons.wikimedia.org/) for goods sold without a barcode.

Starting with 0.1.9, the separate `hardware.json` index is derived from [Nudger / open4good](https://nudger.fr/opendata/gtin) and is available under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Starting with 0.1.16, [Open Prices](https://prices.openfoodfacts.org/) and the shop types of [OpenStreetMap](https://www.openstreetmap.org/copyright) help to select its products, under the same licence. Each entry maps a product code to a brand and description. It contains no receipt data.

For help, write to [support@nebul.earth](mailto:support@nebul.earth). For privacy questions, use [privacy@lawin.one](mailto:privacy@lawin.one). Never include a sign-in code, a private invitation or a picture of a real receipt.
