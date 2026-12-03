# PROPHET content engine

The pipeline behind PROPHET, a dog mascot brand that posts stills and videos every day.

![PROPHET character turnaround](assets/key-art-character-turnaround.jpg)

Public: [prophetthedog.xyz](https://prophetthedog.xyz), [X](https://x.com/prophetthedog), [Telegram](https://t.me/ProphetTheDog).
The source code is private. This repo shows what it does and how it works.

## The problem

A one-account mascot brand posts several pieces a day on X and Telegram.
Without a system, the same asset gets posted twice and nobody knows what is still in the bank.
Image models also redraw logos and official art slightly wrong, and that cannot ship.

## How it works

Stills come from an image model through a headless render step that saves every result.
Each run becomes a review sheet, and approved picks are delivered into a Drive library.
Any real logo or official art in a frame must be the real file, composited over the model's drawing.
Delivery refuses a file until that check is stamped.
A watcher reads the public X and Telegram accounts four times a day.
It matches each post's media to a library file by perceptual hash, then writes it to a posted ledger.
A posted asset is retired from the bank, and the phone albums and Drive folders follow the ledger.
A mirror copies media posts from X to the Telegram channel exactly once.

```mermaid
flowchart LR
  A["Brief"] --> B["Headless render"]
  B --> C["Marks check and stamp"]
  C --> D["Drive library"]
  D --> E["Content calendar"]
  F["X and Telegram posts"] --> G["Perceptual hash match"]
  G --> H["Posted ledger"]
  H --> D
```

## Screens

Posted stills from the library:

![Halloween still](assets/posted-still-halloween.jpg)

![Thanksgiving still](assets/posted-still-thanksgiving.jpg)

The public site the content points to:

![prophetthedog.xyz home](assets/site-home-1280.jpg)

## Stack

Python, Playwright, Pillow, Google Drive and Sheets APIs, Swift scripts for the photo albums, Remotion for templated video, launchd, pytest.

## Scale

Counted on 2026-12-03.

| | |
| --- | --- |
| Posts recorded | 382 (193 on X, 188 on Telegram, 1 on the site) since 2026-09-22 |
| Distinct assets posted | 142 |
| Library | 516 mapped files, 1,852 in the local bank |
| Calendar | 100 planned rows |
| Code | about 4,300 lines across the content modules, 140 tests |
| Cadence | post watch 4 times a day, Telegram mirror every 10 minutes |

## What was hard

**Knowing what was posted without a posting API per asset.**
The watcher reads the public accounts and hashes each post's media into a 64-bit difference hash.
Video is matched on two frames because X thumbnails vary, and each match records its method so a bad one is easy to audit.

**Keeping logos and key art from drifting.**
The model redraws marks subtly wrong, so the rule is to composite the real file, never accept a redraw.
A stamp is required before upload, and the delivery step checks it again on the machine that ships.

**Never posting twice, never deleting.**
A posted entry retires the asset by moving it between folders and albums, with no deletes anywhere.
The Telegram mirror can adopt a post that landed before the ledger write, so it is not sent again.

## Status

Running daily. The ledger was last extended on 2026-12-03.
