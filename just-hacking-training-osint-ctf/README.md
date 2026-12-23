**Just Hacking Training — OSINT CTF Writeup**

These are my writeups for a handful of challenges (**27 of 62**) from the Just Hacking Training OSINT CTF on ctf.mishaal.us. This isn't the full challenge set, just the ones I solved or worked through and saved screenshots for.


**API**

**Github (250 pts)**
Question: What's the email address of Vijayasingam in the ProtonMail WebClients GitHub repository?
How I solved it: I ran a **bare, blobless clone** of the repository to pull only the commit history, then used **git shortlog** to list author names and emails:
git clone --bare --filter=blob:none https://github.com/ProtonMail/WebClients
cd WebClients.git
git shortlog -se --all --no-merges
Scrolling down to V showed: 329 Vijayasingam Thanasekaran <vijayasingam.thanasekaran@proton.ch>
Answer: **vijayasingam.thanasekaran@proton.ch**

**Time (213 pts)**
Question: Using this Proton API, what date was this email address issued a certificate, indicating how old this email address is? (example@proton.me, format: January 1, 2026)
How I solved it: I queried the **Proton public key lookup API** at https://api.protonmail.ch/pks/lookup?op=index&search=example@proton.me. The response returned the **Unix timestamp 1795967355** on both the pub: and uid: lines (pub:b6f5ba58eb8d283b648188fbc545c047d94a8444:22::1795967355::). Converting **1795967355** from Unix time gives 2026-11-29 15:49:15 UTC.
Answer: **November 29, 2026**


**DOMAIN**

**Before DC (70 pts)**
Question: Which company owned the domain batman.com before DC?
What I checked: I ran **whois batman.com**. It returned a creation date of 1996-09-23, registrar MarkMonitor Inc., redacted registrant details, and warnerbros.com nameservers. Live WHOIS doesn't show the previous owner, and no follow-up historical lookup screenshot was saved for this one.

**First (50 pts)**
Question: When was the domain wwf.com first registered? (format: January 1, 1999)
How I solved it: I ran **whois wwf.com**. Both the registry and registrar sections showed **Creation Date: 2002-12-01T19:09:24Z**.
Answer: **December 1, 2002**

**Host (100 pts)**
Question: Who was the website hosting provider of MishaalKhan.com in 2020? (one word)
How I solved it: I checked historical IP and hosting records on **ViewDNS.info** (https://viewdns.info/iphistory/). All four entries from 2020 (2020-11-13: 216.239.32.21, 34.21, 36.21, 38.21) were listed under **GOOGLE**, between UNIFIEDLAYER-AS-1 / CONFLUENCE-NETWORK-INC in 2019 and Cloudflare, Inc in 2024.
Answer: **Google**

**Nissan (70 pts)**
Question: What was the name of the original owner of the domain name nissan.com?
How I solved it: I checked http://www.nissan.com/ on the **Wayback Machine** (https://web.archive.org/) and opened the earliest capture from November 12, 1996. The archived site belonged to **NISSAN COMPUTER CORP.**, selling computer parts like motherboards and modems.
Answer: **Nissan Computer Corp.**

**No Privacy! (80 pts)**
Question: Who currently owns mishaal.us? (format: First Last)
How I solved it: Since .us domains don't allow standard WHOIS privacy protection, I ran **whois mishaal.us**. The Registrant, Admin, and Tech entries all listed **Tony Stark**.
Answer: **Tony Stark**

**The internet never forgets (150 pts)**
Question: What was the version number listed on the footer of the infamous data broker website radaris.com?
How I solved it: I checked the **Wayback Machine** for https://radaris.com/ and opened the September 9, 2026 capture at https://web.archive.org/web/20260909152343/https://radaris.com/. In the footer under Follow Radaris, it showed **Version 14126090**.
Answer: **14126090**


**EMAIL**

**Gatekeeper (70 pts)**
Question: Emails sent to Nike don't go straight to Nike. Which email security company screens it first?
How I solved it: I ran **dig nike.com MX +short**. Both records (10 mxb-001b6002.gslb.pphosted.com. and 10 mxa-001b6002.gslb.pphosted.com.) pointed to **pphosted.com**, which belongs to **Proofpoint**.
Answer: **Proofpoint**

**Master Key (200 pts)**
Question: Using only what Google itself publishes for security researchers, find the PGP key for the Google Security Team. On what date was that primary key created? (format: November 1, 2026)
How I solved it: I opened **Google's published PGP key** file at https://services.google.com/corporate/publickey.txt. Under Google Security Team <security@google.com>, the primary key line showed pub rsa4096 **2015-10-17** [C] with fingerprint E3317DB04D3958FD5F662C37B8E4105CC9DEDC77.
Answer: **October 17, 2015**

**Provider (120 pts)**
Question: What is the name of the email provider of mishaalkhan.com?
How I solved it: I checked the MX and NS records with **dig @1.1.1.1 mishaalkhan.com MX +short**, **dig @8.8.8.8 mishaalkhan.com MX +short**, and **dig mishaalkhan.com NS +short**. Both resolvers returned 10 mail.protonmail.ch. and 20 mailsec.protonmail.ch.
Answer: **ProtonMail** (or **Proton**)

**Reporting for Duty (100 pts)**
Question: whitehouse.gov's email authentication policy sends its aggregate reports to two addresses. One belongs to a federal department. What's that email address?
How I solved it: I looked up whitehouse.gov's **DMARC** record with an **online DMARC checker**: v=DMARC1; p=reject; rua=mailto:b1fabe8b7f3f41a181ecd1253a794edf@dmarc-reports.cloudflare.net,mailto:reports@dmarc.cyber.dhs.gov. The second address belongs to the Department of Homeland Security (dhs.gov).
Answer: **reports@dmarc.cyber.dhs.gov**

**Tooth (220 pts)**
Question: What is the address of the Dentist that ironman@gmail.com left a Google Review at recently? (address number only)
Hint used: Find a tool that takes a gmail address and turns it into a Google Reviews URL.
How I solved it: I searched ironman@gmail.com on **Epieos** (https://epieos.com/?r=1), which returned the **Gaia ID 102232823151990150110** and its **Google Maps** contributor link at https://www.google.com/maps/contrib/102232823151990150110. From that profile, the dentist listing was Petaluma Dentistry at **515** Hayes Ln, Petaluma, CA 94952, United States.
Answer: **515**


**FINANCE**

**First! (250 pts)**
Question: What date was the first transaction made on this Bitcoin address 34xp4vRoCGJym3xR7yCVPFHoCNxv4Twseo? (format: 2001-03-15)
How I solved it: I looked up the wallet cluster on **WalletExplorer** and jumped to the last page (Page 61 / 61, 6,025 transactions total) at https://www.walletexplorer.com/wallet/011cf39664426f5d?page=61. The oldest transaction at the bottom was +0.1 BTC from Binance.com-old on **2018-10-18** 12:59:18.
Answer: **2018-10-18**

**Mt Gox (160 pts)**
Question: How much bitcoin balance does this address have 1FeexV6bAHb8ybZjqQMjJrcCrHGW9sb6uF? Round it off to just 5 digits.
How I solved it: I looked up the address on **Blockchain.com Explorer** (https://www.blockchain.com/explorer), where it's labeled Mt Gox Hacker. Across 699 transactions with nothing sent out, the balance was **79957.26874324 BTC**.
Answer: **79957**


**GEO**

**Big Plane (110 pts)**
Question: Which city was this plane flying from on Dec 16, 2026? (https://www.youtube.com/watch?v=MEHzbDOY7n8)
How I solved it: The plane in the video is Emirates Airbus A380-842 **A6-EVQ**. I checked its flight history on **Flightradar24** at https://www.flightradar24.com/data/aircraft/a6-evq. On 16 Dec 2026, flight **EK317** flew from **Osaka** (KIX / RJBB) to Dubai (DXB / OMDB).
Answer: **Osaka**

**Billionaires (180 pts)**
Question: What is the name of the house next to this one: https://www.youtube.com/watch?v=9xkxT2hY634 (2 words)
Hint used: Google Maps.
How I solved it: I found the property on **Google Maps** (https://www.google.com/maps) along Frond G, Palm Jumeirah, Dubai (44HG+CW - Nakhlat Jumeira). The screenshot shows **Framed Allure** in search, VILLA 17B by Black Oak selected to its south, and Serene Versante (marked Recently viewed) directly to its north.
Answer: **Framed Allure**

**Historic (50 pts)**
Question: What country was this picture likely taken in? (https://ibb.co/YTJHTVVr)
Hint used: real, official name (3 words).
How I solved it: I reverse image searched the photo on **Yandex Images** (https://yandex.com/images/). Upon inspecting the similar images, I noticed their descriptions were written in **Turkish**.
Answer: **Republic of Türkiye**

**Smashing! (200 pts)**
Question: Which famous person owns this house? 18106 Wakecrest Dr Malibu, CA 90265 (3 names, popular spelling rather than the name on file)
How I solved it: I looked up the address on **PropertyShark** (https://www.propertyshark.com/, Parcel ID 4443009007). The owner was listed as **Von Holzhausen, Franz C Co. TR** / Von Holzhausen Trust.
Answer: **Franz von Holzhausen**

**Tower (80 pts)**
Question: What tower was I standing next to in the webinar? (format: something tower)
Hint used: watch the webinar.
How I solved it: In the YouTube webinar OSINT Capture the Flag! (https://www.youtube.com/watch?v=bjT93NoS_ZA), there's a selfie (IMG_20261021_122939_812.jpg) taken at the base of a rough-stone cylindrical tower. Around 46:40, the webinar runs that photo through **Google Search AI Mode**, which identifies it as the **Galata Tower** (Galata Kulesi) in Istanbul, Turkey.
Answer: **Galata Tower**


**IMAGE**

**Meta (200 pts)**
Question: Which camera (make and model) took the 3rd image from the top (long blue bicycle) on https://www.jclindbikes.com/blogs/jc-lind-blog/amsterdam-diaries-part-5-onderwater-visit/?
How I solved it: I uploaded the photo to **TinEye** (https://tineye.com/), which returned 4 matches (first indexed October 7, 2016) and traced it back to **Flickr** at https://www.flickr.com/photos/philocycler/29376503084/. Clicking the first image revealed the camera make and model.
Answer: **Apple Iphone 5s**

**Viral (130 pts)**
Question: What car make/model is this? https://imgur.com/a/bVHWM2B (2 words: make model, no year or trim)
How I solved it: I ran a reverse image search on **Yandex Images** (https://yandex.com/images/) for the car (white sedan with Russian plate M 146 YB 22). The match on **drive2.ru** (https://www.drive2.ru/) listed it as **Toyota Corona** (T190), 1.8 l, 1994.
Answer: **Toyota Corona**


**MAPS**

**Yard sign (50 pts)**
Question: What 4-letter word is on the front-yard sign at 1099 Fowler Ave, Evanston, IL 60202?
Hint used: Apple Maps Look Around.
How I solved it: I checked the address in **Apple Maps Look Around**. The small white yard sign left of the front steps reads **SAFE**.
Answer: **SAFE**


**NETWORK**

**Encoded (150 pts)**
Question: One of the DNS records on lacity.org isn't a normal verification token: it's encoded. Decode it. What does it say?
Hint used: base64.
How I solved it: I dumped the DNS records for lacity.org with **dig** (A, AAAA, MX, TXT, NS, CNAME, SOA, ANY via @1.1.1.1, and _dmarc.lacity.org TXT). One standalone TXT record stood out: **bGFzYW5pdGF0aW9u**. **Base64**-decoding it gives **lasanitation**.
Answer: **lasanitation**


**PHONE**

**Carrier (50 pts)**
Question: What is the carrier of +1 (919) 867-5309?
How I solved it: I looked up the number on **FreeCarrierLookup** (https://freecarrierlookup.com/) with country code 1. It returned Carrier: **Bandwidth** (Is Wireless: n).
Answer: **Bandwidth**

**It's them! (90 pts)**
Question: Who owns the phone number (630) 867-5309?
Hint used: thatsthem.
How I solved it: I checked the number on **ThatsThem** at https://thatsthem.com/phone/630-867-5309. The listing showed the owner as **John Doe** (Roselle, IL, USA Mobility).
Answer: **John Doe**


**VEHICLES**

**Gone (120 pts)**
Question: What was the last registered plate number of this vehicle in IL? (https://www.cars.com/vehicledetail/89239aa1-9bf6-4b84-a8ab-a446cf8bb20e/)
Hint used: Pull the VIN from the listing, then check IL SOS registration status. Find the page, even if it's gone.
How I solved it: The live cars.com listing was already removed, so I checked the URL on the **Wayback Machine** (https://web.archive.org/) and found 1 capture from September 21, 2022 for a 2022 Tesla Model X Plaid. Scrolling down to Basics gave the **VIN 7SAXCBE64NF345039**. Checking that VIN on the **Illinois Secretary of State** registration status portal (https://apps.ilsos.gov/regstatus/StatusCheck) returned license plate **53707EL** (expiring 06/2027, last payment received 07/20/2026).
Answer: **53707EL**
