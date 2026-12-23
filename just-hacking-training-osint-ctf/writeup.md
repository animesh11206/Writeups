# Just Hacking Training — OSINT CTF Writeup

These are my writeups for a handful of challenges (**27 of 62**) from the Just Hacking Training OSINT CTF on `ctf.mishaal.us`. This isn't the full challenge set, just the ones I solved or worked through and saved screenshots for.

## Challenges

| Category | Challenge | Points |
| --- | --- | ---: |
| API | Github | 250 |
| API | Time | 213 |
| DOMAIN | Before DC | 70 |
| DOMAIN | First | 50 |
| DOMAIN | Host | 100 |
| DOMAIN | Nissan | 70 |
| DOMAIN | No Privacy! | 80 |
| DOMAIN | The internet never forgets | 150 |
| EMAIL | Gatekeeper | 70 |
| EMAIL | Master Key | 200 |
| EMAIL | Provider | 120 |
| EMAIL | Reporting for Duty | 100 |
| EMAIL | Tooth | 220 |
| FINANCE | First! | 250 |
| FINANCE | Mt Gox | 160 |
| GEO | Big Plane | 110 |
| GEO | Billionaires | 180 |
| GEO | Historic | 50 |
| GEO | Smashing! | 200 |
| GEO | Tower | 80 |
| IMAGE | Meta | 200 |
| IMAGE | Viral | 130 |
| MAPS | Yard sign | 50 |
| NETWORK | Encoded | 150 |
| PHONE | Carrier | 50 |
| PHONE | It's them! | 90 |
| VEHICLES | Gone | 120 |

---

## API

### Github (250 pts)

**Question:** What's the email address of Vijayasingam in the ProtonMail WebClients GitHub repository?

![Github challenge prompt](assets/api-github-prompt.png)

I did a bare, blobless clone of the repository to pull only the commit history, then ran `git shortlog` to list author names and emails:

```bash
git clone --bare --filter=blob:none https://github.com/ProtonMail/WebClients
cd WebClients.git
git shortlog -se --all --no-merges
```

![Cloning ProtonMail/WebClients bare and running git shortlog](assets/api-github-clone.png)

Scrolling down to `V` gave the email address:

```text
329  Vijayasingam Thanasekaran <vijayasingam.thanasekaran@proton.ch>
```

![git shortlog output showing Vijayasingam Thanasekaran's email](assets/api-github-author.png)

**Answer:** `vijayasingam.thanasekaran@proton.ch`

---

### Time (213 pts)

**Question:** Using this Proton API, what date was this email address issued a certificate, indicating how old this email address is? (`example@proton.me`, format: `January 1, 2026`)

![Time challenge prompt](assets/api-time-prompt.png)

I queried the Proton public key lookup endpoint for `example@proton.me`:

```text
https://api.protonmail.ch/pks/lookup?op=index&search=example@proton.me
```

The response returned the Unix creation timestamp `1795967355` on both the `pub:` and `uid:` lines:

```text
info:1:1
pub:b6f5ba58eb8d283b648188fbc545c047d94a8444:22::1795967355::
uid:example@proton.me <example@proton.me>:1795967355::
```

![Proton PKS API lookup returning creation timestamp 1795967355](assets/api-time-response.png)

Converting `1795967355` from Unix time gives `2026-11-29 15:49:15 UTC`.

**Answer:** `November 29, 2026`

---

## DOMAIN

### Before DC (70 pts)

**Question:** Which company owned the domain `batman.com` before DC?

![Before DC challenge prompt](assets/domain-before-dc-prompt.png)

I ran a WHOIS lookup on `batman.com`:

```bash
whois batman.com
```

It returned a creation date of `1996-09-23`, registrar `MarkMonitor Inc.`, redacted registrant details, and `warnerbros.com` nameservers.

![Live WHOIS output for batman.com](assets/domain-before-dc-whois.png)

*Note: Live WHOIS doesn't show the previous owner, and no follow-up historical lookup screenshot was saved for this one.*

---

### First (50 pts)

**Question:** When was the domain `wwf.com` first registered? (format: `January 1, 1999`)

![First challenge prompt](assets/domain-first-prompt.png)

I checked `wwf.com` with `whois`:

```bash
whois wwf.com
```

Both the registry and registrar sections showed `Creation Date: 2002-12-01T19:09:24Z`.

![WHOIS output for wwf.com showing Creation Date 2002-12-01](assets/domain-first-whois.png)

**Answer:** `December 1, 2002`

---

### Host (100 pts)

**Question:** Who was the website hosting provider of `MishaalKhan.com` in 2020? (one word)

![Host challenge prompt](assets/domain-host-prompt.png)

I checked the domain's historical IP/hosting records on ViewDNS.info (`https://viewdns.info/iphistory/`). All four entries from 2020 (`2020-11-13`: `216.239.32.21`, `34.21`, `36.21`, `38.21`) were listed under `GOOGLE`, between `UNIFIEDLAYER-AS-1` / `CONFLUENCE-NETWORK-INC` in 2019 and `Cloudflare, Inc` in 2024.

![Historical IP and hosting table showing GOOGLE in 2020](assets/domain-host-history.png)

**Answer:** `Google`

---

### Nissan (70 pts)

**Question:** What was the name of the original owner of the domain name `nissan.com`?

![Nissan challenge prompt](assets/domain-nissan-prompt.png)

I checked `http://www.nissan.com/` on the Wayback Machine (`https://web.archive.org/`) and opened the earliest capture from November 12, 1996. The archived site belonged to `NISSAN COMPUTER CORP.`, selling computer parts like motherboards and modems.

![Wayback Machine snapshot of nissan.com from November 12, 1996](assets/domain-nissan-wayback.png)

**Answer:** `Nissan Computer Corp.`

---

### No Privacy! (80 pts)

**Question:** Who currently owns `mishaal.us`? (format: `First Last`)

![No Privacy! challenge prompt](assets/domain-no-privacy-prompt.png)

Since `.us` domains don't allow standard WHOIS privacy protection, I ran:

```bash
whois mishaal.us
```

The Registrant, Admin, and Tech entries all listed `Tony Stark`.

![WHOIS output for mishaal.us showing Tony Stark](assets/domain-no-privacy-whois.png)

**Answer:** `Tony Stark`

---

### The internet never forgets (150 pts)

**Question:** What was the version number listed on the footer of the infamous data broker website `radaris.com`?

![The internet never forgets challenge prompt](assets/domain-never-forgets-prompt.png)

I checked the Wayback Machine for `https://radaris.com/` and opened the September 9, 2026 capture:

```text
https://web.archive.org/web/20260909152343/https://radaris.com/
```

In the footer under `Follow Radaris`, it showed `Version 14126090`.

![Wayback Machine snapshot of radaris.com footer showing Version 14126090](assets/domain-never-forgets-wayback.png)

**Answer:** `14126090`

---

## EMAIL

### Gatekeeper (70 pts)

**Question:** Emails sent to Nike don't go straight to Nike. Which email security company screens it first?

![Gatekeeper challenge prompt](assets/email-gatekeeper-prompt.png)

I queried Nike's MX records:

```bash
dig nike.com MX +short
```

Both records pointed to `pphosted.com`, which belongs to Proofpoint:

```text
10 mxb-001b6002.gslb.pphosted.com.
10 mxa-001b6002.gslb.pphosted.com.
```

![dig nike.com MX +short returning pphosted.com](assets/email-gatekeeper-dig.png)

**Answer:** `Proofpoint`

---

### Master Key (200 pts)

**Question:** Using only what Google itself publishes for security researchers, find the PGP key for the Google Security Team. On what date was that primary key created? (format: `November 1, 2026`)

![Master Key challenge prompt](assets/email-master-key-prompt.png)

I opened Google's published PGP key file at `https://services.google.com/corporate/publickey.txt`. Under `Google Security Team <security@google.com>`, the primary key creation date was `2015-10-17`:

```text
pub   rsa4096 2015-10-17 [C]
      E3317DB04D3958FD5F662C37B8E4105CC9DEDC77
```

![Google published PGP keys showing Google Security Team created 2015-10-17](assets/email-master-key-pgp.png)

**Answer:** `October 17, 2015`

---

### Provider (120 pts)

**Question:** What is the name of the email provider of `mishaalkhan.com`?

![Provider challenge prompt](assets/email-provider-prompt.png)

I checked the MX records against Cloudflare and Google DNS, along with the NS records:

```bash
dig @1.1.1.1 mishaalkhan.com MX +short
dig @8.8.8.8 mishaalkhan.com MX +short
dig mishaalkhan.com NS +short
```

Both resolvers returned `10 mail.protonmail.ch.` and `20 mailsec.protonmail.ch.`.

![dig MX and NS queries for mishaalkhan.com returning ProtonMail](assets/email-provider-dig.png)

**Answer:** `ProtonMail` (or `Proton`)

---

### Reporting for Duty (100 pts)

**Question:** `whitehouse.gov`'s email authentication policy sends its aggregate reports to two addresses. One belongs to a federal department. What's that email address?

![Reporting for Duty challenge prompt](assets/email-reporting-prompt.png)

I looked up `whitehouse.gov`'s DMARC record with an online DMARC checker:

```text
v=DMARC1; p=reject; rua=mailto:b1fabe8b7f3f41a181ecd1253a794edf@dmarc-reports.cloudflare.net,mailto:reports@dmarc.cyber.dhs.gov
```

The second address belongs to the Department of Homeland Security (`dhs.gov`).

![DMARC record for whitehouse.gov showing reports@dmarc.cyber.dhs.gov](assets/email-reporting-dmarc.png)

**Answer:** `reports@dmarc.cyber.dhs.gov`

---

### Tooth (220 pts)

**Question:** What is the address of the Dentist that `ironman@gmail.com` left a Google Review at recently? (address number only)

**Hint used:** Find a tool that takes a gmail address and turns it into a Google Reviews URL

![Tooth challenge prompt](assets/email-tooth-prompt.png)

I searched `ironman@gmail.com` on Epieos (`https://epieos.com/?r=1`), which returned the Gaia ID `102232823151990150110` and its Google Maps contributor link:

```text
https://www.google.com/maps/contrib/102232823151990150110
```

![Epieos lookup for ironman@gmail.com showing Gaia ID and Google Maps link](assets/email-tooth-epieos.png)

From that profile, the dentist listing on Google Maps was Petaluma Dentistry at `515 Hayes Ln, Petaluma, CA 94952, United States`.

![Google Maps listing for Petaluma Dentistry at 515 Hayes Ln](assets/email-tooth-maps.png)

**Answer:** `515`

---

## FINANCE

### First! (250 pts)

**Question:** What date was the first transaction made on this Bitcoin address `34xp4vRoCGJym3xR7yCVPFHoCNxv4Twseo`? (format: `2001-03-15`)

![First! challenge prompt](assets/finance-first-prompt.png)

I looked up the wallet cluster on WalletExplorer and jumped to the last page (`Page 61 / 61`, 6,025 transactions total):

```text
https://www.walletexplorer.com/wallet/011cf39664426f5d?page=61
```

The oldest transaction at the bottom was `+0.1 BTC` from `Binance.com-old` on `2018-10-18 12:59:18`.

![WalletExplorer page 61 showing earliest transaction on 2018-10-18](assets/finance-first-walletexplorer.png)

**Answer:** `2018-10-18`

---

### Mt Gox (160 pts)

**Question:** How much bitcoin balance does this address have `1FeexV6bAHb8ybZjqQMjJrcCrHGW9sb6uF`? Round it off to just 5 digits.

![Mt Gox challenge prompt](assets/finance-mt-gox-prompt.png)

I looked up the address on Blockchain.com Explorer (`https://www.blockchain.com/explorer`), where it's labeled `Mt Gox Hacker`. Across 699 transactions with nothing sent out, the balance was `79957.26874324 BTC`.

![Blockchain.com explorer showing Mt Gox Hacker balance of 79957.26874324 BTC](assets/finance-mt-gox-explorer.png)

**Answer:** `79957`

---

## GEO

### Big Plane (110 pts)

**Question:** Which city was this plane flying from on Dec 16, 2026? (`https://www.youtube.com/watch?v=MEHzbDOY7n8`)

![Big Plane challenge prompt](assets/geo-big-plane-prompt.png)

The plane in the video is Emirates Airbus A380-842 `A6-EVQ`. I checked its flight history on Flightradar24:

```text
https://www.flightradar24.com/data/aircraft/a6-evq
```

On `16 Dec 2026`, flight `EK317` flew from Osaka (`KIX` / `RJBB`) to Dubai (`DXB` / `OMDB`).

![Flightradar24 history for Emirates A6-EVQ showing EK317 from Osaka on 16 Dec 2026](assets/geo-big-plane-flightradar.png)

**Answer:** `Osaka`

---

### Billionaires (180 pts)

**Question:** What is the name of the house next to this one: `https://www.youtube.com/watch?v=9xkxT2hY634` (2 words)

**Hint used:** Google Maps

![Billionaires challenge prompt](assets/geo-billionaires-prompt.png)

I found the property on Google Maps (`https://www.google.com/maps`) along Frond G, Palm Jumeirah, Dubai (`44HG+CW - Nakhlat Jumeira`). The screenshot shows `Framed Allure` in search, `VILLA 17B by Black Oak` selected to its south, and `Serene Versante` (marked *Recently viewed*) directly to its north.

![Google Maps view of Frond G, Palm Jumeirah showing Framed Allure and Serene Versante](assets/geo-billionaires-maps.png)

*Note: Both `Framed Allure` and `Serene Versante` are 2-word names right next to each other; the screenshot wasn't marked with which one was in the video.*

---

### Historic (50 pts)

**Question:** What country was this picture likely taken in? (`https://ibb.co/YTJHTVVr`)

**Hint used:** real, official name (3 words)

![Historic challenge prompt](assets/geo-historic-prompt.png)

I reverse image searched the photo on Yandex Images (`https://yandex.com/images/`). It shows an Ottoman-style brass/bronze wall faucet with a *tughra* emblem, matching similar Ottoman/Turkish faucets in the results.

![Yandex Images reverse search showing Ottoman-style brass faucets](assets/geo-historic-yandex.png)

*Note: Only the `Similar images` grid was captured, not the `Sites` tab or final submission. Based on the 3-word official name hint, that points to Republic of Türkiye / Republic of Turkey.*

---

### Smashing! (200 pts)

**Question:** Which famous person owns this house? `18106 Wakecrest Dr Malibu, CA 90265` (3 names, popular spelling rather than the name on file)

![Smashing! challenge prompt](assets/geo-smashing-prompt.png)

I looked up the address on PropertyShark (`https://www.propertyshark.com/`, Parcel ID `4443009007`). The owner was listed as `Von Holzhausen, Franz C Co. TR` / `Von Holzhausen Trust`.

![PropertyShark owner details for 18106 Wakecrest Dr, Malibu](assets/geo-smashing-propertyshark.png)

**Answer:** `Franz von Holzhausen`

---

### Tower (80 pts)

**Question:** What tower was I standing next to in the webinar? (format: `something tower`)

**Hint used:** watch the webinar

![Tower challenge prompt](assets/geo-tower-prompt.png)

In the YouTube webinar (`OSINT Capture the Flag!`, `https://www.youtube.com/watch?v=bjT93NoS_ZA`), there's a selfie (`IMG_20261021_122939_812.jpg`) taken at the base of a rough-stone cylindrical tower.

![Selfie next to the stone tower from the OSINT CTF webinar](assets/geo-tower-selfie.png)

Around `46:40`, the webinar runs that photo through Google Search AI Mode, which identifies it as the Galata Tower (*Galata Kulesi*) in Istanbul, Turkey.

![Webinar playback showing Google Search AI Mode identifying Galata Tower](assets/geo-tower-webinar.png)

**Answer:** `Galata Tower`

---

## IMAGE

### Meta (200 pts)

**Question:** Which camera (make and model) took the 3rd image from the top (long blue bicycle) on `https://www.jclindbikes.com/blogs/jc-lind-blog/amsterdam-diaries-part-5-onderwater-visit/`?

![Meta challenge prompt](assets/image-meta-prompt.png)

I uploaded the photo to TinEye (`https://tineye.com/`), which returned 4 matches (first indexed October 7, 2016) and traced it back to Flickr:

```text
https://www.flickr.com/photos/philocycler/29376503084/
```

![TinEye results tracing the bicycle image back to Flickr](assets/image-meta-tineye.png)

*Note: My screenshots stop here before opening the Flickr page to check its camera EXIF data.*

---

### Viral (130 pts)

**Question:** What car make/model is this? `https://imgur.com/a/bVHWM2B` (2 words: make model, no year or trim)

![Viral challenge prompt](assets/image-viral-prompt.png)

I ran a reverse image search on Yandex Images (`https://yandex.com/images/`) for the car (white sedan with Russian plate `M 146 YB 22`). The match on `drive2.ru` (`https://www.drive2.ru/`) listed it as `Toyota Corona (T190), 1.8 l, 1994`.

![Reverse image search match identifying Toyota Corona on drive2.ru](assets/image-viral-match.png)

**Answer:** `Toyota Corona`

---

## MAPS

### Yard sign (50 pts)

**Question:** What 4-letter word is on the front-yard sign at `1099 Fowler Ave, Evanston, IL 60202`?

**Hint used:** Apple Maps Look Around

![Yard sign challenge prompt](assets/maps-yard-sign-prompt.png)

I checked the address in Apple Maps Look Around. The small white yard sign left of the front steps reads `SAFE`.

![Street-level view of 1099 Fowler Ave showing SAFE yard sign](assets/maps-yard-sign-lookaround.png)

**Answer:** `SAFE`

---

## NETWORK

### Encoded (150 pts)

**Question:** One of the DNS records on `lacity.org` isn't a normal verification token: it's encoded. Decode it. What does it say?

**Hint used:** base64

![Encoded challenge prompt](assets/network-encoded-prompt.png)

I dumped the DNS records for `lacity.org` with `dig` (`A`, `AAAA`, `MX`, `TXT`, `NS`, `CNAME`, `SOA`, `ANY` via `@1.1.1.1`, and `_dmarc.lacity.org TXT`). One standalone TXT record stood out: `bGFzYW5pdGF0aW9u`.

![dig output for lacity.org highlighting Base64 TXT record bGFzYW5pdGF0aW9u](assets/network-encoded-dig.png)

Base64-decoding `bGFzYW5pdGF0aW9u` gives `lasanitation`.

**Answer:** `lasanitation`

---

## PHONE

### Carrier (50 pts)

**Question:** What is the carrier of `+1 (919) 867-5309`?

![Carrier challenge prompt](assets/phone-carrier-prompt.png)

I looked up the number on FreeCarrierLookup (`https://freecarrierlookup.com/`) with country code `1`. It returned `Carrier: Bandwidth` (`Is Wireless: n`).

![FreeCarrierLookup result showing Bandwidth carrier](assets/phone-carrier-lookup.png)

**Answer:** `Bandwidth`

---

### It's them! (90 pts)

**Question:** Who owns the phone number `(630) 867-5309`?

**Hint used:** thatsthem

![It's them! challenge prompt](assets/phone-its-them-prompt.png)

I checked the number on ThatsThem:

```text
https://thatsthem.com/phone/630-867-5309
```

The listing showed the owner as `John Doe` (Roselle, IL, `USA Mobility`).

![ThatsThem lookup showing John Doe for 630-867-5309](assets/phone-its-them-thatsthem.png)

**Answer:** `John Doe`

---

## VEHICLES

### Gone (120 pts)

**Question:** What was the last registered plate number of this vehicle in IL? (`https://www.cars.com/vehicledetail/89239aa1-9bf6-4b84-a8ab-a446cf8bb20e/`)

**Hint used:** Pull the VIN from the listing, then check IL SOS registration status. Find the page, even if it's gone.

![Gone challenge prompt](assets/vehicles-gone-prompt.png)

The live `cars.com` listing was already removed.

![Live cars.com page showing vehicle is no longer listed](assets/vehicles-gone-delisted.png)

I checked the URL on the Wayback Machine (`https://web.archive.org/`) and found 1 capture from September 21, 2022 for a 2022 Tesla Model X Plaid.

![Wayback Machine capture of the 2022 Tesla Model X Plaid listing](assets/vehicles-gone-wayback.png)

Scrolling down to the `Basics` section gave the VIN: `7SAXCBE64NF345039`.

![Archived Basics section showing VIN 7SAXCBE64NF345039](assets/vehicles-gone-vin.png)

Checking that VIN on the Illinois Secretary of State registration status portal (`https://apps.ilsos.gov/regstatus/StatusCheck`) returned license plate `53707EL` (expiring `06/2027`, last payment received `07/20/2026`).

![Illinois Secretary of State registration status showing plate 53707EL](assets/vehicles-gone-ilsos.png)

**Answer:** `53707EL`
