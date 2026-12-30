# Vault

**Your laptop's files on your phone, wherever you are. No cloud storage, no account, encrypted from end to end.**

Vault is a Windows program and an Android app. You scan one QR code, and your phone can browse, search, open and manage the files on your own
laptop. The files stay on the laptop, and nobody in between can read them.

<p align="center">
  <a href="https://github.com/jaisuryakunchala/vault/raw/main/video/Vault-promo.mp4"><img src="pictures/video.jpg" width="92%" alt="Download the video about Vault, 66 seconds"></a>
</p>
<p align="center"><a href="https://github.com/jaisuryakunchala/vault/raw/main/video/Vault-promo.mp4"><b>Download the video</b></a> (66 seconds, 37 MB)</p>

<p align="center">
  <img src="pictures/phone-home.png" width="30%" alt="Home page of the phone app with icons for Desktop, Downloads, Documents, Pictures, Videos, Music, Screenshots and Recycle Bin">
  <img src="pictures/phone-folder.png" width="30%" alt="A folder in the phone app with folders, a sheet, a video, a PDF, a document and a photo">
  <img src="pictures/phone-bin.png" width="30%" alt="The laptop's Recycle Bin in the phone app, with buttons to put files back">
</p>
<p align="center">
  <img src="pictures/laptop-folders.png" width="92%" alt="The laptop program, page Folders, with the buttons Choose a folder and Share the whole laptop">
</p>

*The real pages of both apps, drawn with made-up files.*

## What it can do

- **Connect with one scan.** No sign-up, no other app, and no change to the home router.
- **Browse the whole laptop**, or only the folders you choose, with quick icons for Desktop, Downloads, Pictures, Videos and more.
- **Search** file names, and the words inside documents.
- **Open** photos, videos, music, PDFs and texts straight away, without downloading them first.
- **Add, rename, move and delete** files from the phone. Each is a separate switch that is off at first. Deleted files go to the Recycle Bin and can be
  put back from the phone.
- **See changes at once.** What changes on the laptop appears in the open page on the phone.
- **Keep folders on the phone** for when the laptop is off, or read an encrypted backup in your own cloud storage.
- **Decide for how long** a device may connect: 3 months, 6 months, or until you remove it.

## What is special

| | Usual cloud storage | Remote desktop | **Vault** |
|---|---|---|---|
| Where your files are | On a company's servers | On your laptop | **On your laptop** |
| Account needed | Yes | Usually | **No** |
| Who can read the files | You, and technically the provider | You | **Only your paired devices** |
| Space | A limited free amount | Your disk | **Your disk** |
| What a stolen login opens | All files | The whole computer | **Nothing: there is no login. A device needs its own key, allowed on the laptop** |
| Works while the laptop is off | Yes | No | **Only folders kept on the phone, and the optional backup** |

## How it is built

```mermaid
flowchart LR
  subgraph Phone["Phone (Android)"]
    A["App: Flutter, Kotlin"] --> B["Core: Rust<br/>own key, encrypted copies"]
  end
  subgraph Laptop["Laptop (Windows)"]
    C["Device check"] --> D["Gate: rules and real path"] --> E["Chosen files"]
    D --> F["Encrypted index and search"]
    G["Window: Flutter, tray: C++"]
  end
  B <== "TLS 1.3, both keys checked.<br/>Direct, or through a relay that cannot read it" ==> C
```

- **Rust** does the real work on both sides: protocol, encryption, index, search, transfers and backup.
- **Flutter** draws both apps, with Kotlin and C++ for what only Android and Windows can do.
- **SQLite with SQLCipher** holds the index, encrypted, with full-text search.
- **iroh** (QUIC) finds a direct way through routers. Vault's own TLS 1.3 runs inside it, so the way is never trusted with the files.

## How it stays safe

- Every device has its own key, joins only by a one-time code **and** a confirmation on the laptop, and can be removed at any moment, which also stops a
  running download.
- The phone never sends paths, only item numbers. The laptop checks the final real path of every file after opening it, which stops tricks with `..\`,
  links, short names and swapped folders.
- Windows folders, browser profiles, password stores, SSH keys and `.env` files are never shown, even inside a shared folder.
- Videos and PDFs are read in a closed helper process without access to the network or to other files.
- The phone app locks itself behind fingerprint, face or PIN, and blocks screenshots.
- No telemetry, no analytics, no ads. The laptop keeps an activity log for its owner only.

## How it was tested

- **234 automatic tests**: 169 for the Rust part and 65 for the apps, and two more that connect over the real internet.
- **Attacks are part of the tests:** path tricks, swapped folders, strangers, removed devices, broken documents, and changed or cut data.
- The finished app was tried on a virtual phone: pairing by camera, browsing, deleting and putting back, losing the connection.

| Measured on one laptop | Result |
|---|---|
| Reading two whole drives into the index | 934,810 files and folders in about 3.5 minutes, 88 MB of memory |
| A change on the laptop appears on the phone's screen | After 0.3 to 0.64 seconds |
| Files over a direct connection, both ends on one computer | 10 to 15 MB/s |
| Files over a free public relay | About 0.05 MB/s |

## Honest limits

- The laptop has to be on, except for copies and the backup.
- Where a network allows no direct connection, a free public relay passes the encrypted data on. It is slow, so videos will not play well there. Tailscale
  can be used as a second way.
- The connection without Tailscale is new in version 2.0. It has not been tried between many different networks yet.
- Windows and Android only. iPhone and Mac are not built yet.
- Nobody outside the project has audited the security.

## The code

The source code is not published here, only this description.

**Employers and reviewers:** I am happy to give a demo, walk through the design, or show the code on request.

**Kunchala Jai Surya** and **Asha Kunchala** · suryakunchala0505@gmail.com · [github.com/jaisuryakunchala](https://github.com/jaisuryakunchala)

Copyright © 2026 Kunchala Jai Surya and Asha Kunchala. All rights reserved. Vault may not be copied, passed on, changed or sold without written permission: see the [licence](LICENSE).
