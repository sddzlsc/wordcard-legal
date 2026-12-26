# WordCard Privacy Policy

Last updated: 26 December 2026

WordCard (“the App”, “we”, “us”) is published by Beijing Wanwei Suda Technology
Co., Ltd. This policy explains what information the App processes and how.

## The short version

- **No account. No registration. No developer-operated server.**
- **We do not collect, sell, rent or share personal information.**
- Your collection, favourites, shards, draw history, review schedule, achievements
  and settings are stored only on your device.
- The App contains no advertising, analytics, crash-reporting or cross-app
  tracking SDKs.
- When you draw or open a card, the App asks a public dictionary service directly
  for public word data. Those requests do not pass through us. The App sends only
  the requested word and standard HTTP request information.
- Purchases are processed by Apple under Apple’s terms and privacy policy. We
  never receive your payment card details.

## Information stored on your device

The App stores the following locally so that it can work offline and remember
your progress:

- collected words, duplicates, favourites, mastered and review-list states;
- draw history, daily-pack status, streak and duplicate-shard balance;
- spaced-repetition schedule and quiz results;
- achievements and settings (for example language, accent preference and
  automatic pronunciation);
- cached dictionary entries, cached audio files and their attribution;
- the on-device StoreKit entitlement state for the one-time Pro purchase and a
  non-sensitive local record that Pro is active.

This information is kept in the App’s private container. It is not uploaded to
us. You can clear cached dictionary entries and audio in Settings, export a JSON
backup to a file you choose, or remove everything by deleting the App. A backup
or a device backup made by you is under your control; we never receive it.

## Network requests and third-party services

The App works without a developer backend and sends requests directly from your
device:

| Purpose | Service / host | Data sent | Notes |
|---|---|---|---|
| Dictionary entries, phonetics, audio URLs and some definitions | Open Dictionary API `api.opendictionary.dev`, built from Wiktionary | the English word; standard HTTP request data such as IP address and user agent | No account or API key. Dictionary content is CC BY-SA 4.0; audio is served from Wikimedia Commons. |
| Fallback dictionary lookup | Free Dictionary API `api.dictionaryapi.dev` | the English word; standard request data | Used only if the primary lookup fails. |
| Audio playback | Wikimedia Commons hosts such as `upload.wikimedia.org` | standard request data | Audio files and their licence/author are returned by the dictionary response. |
| Purchase processing and restoration | Apple’s App Store / StoreKit | handled by Apple | We do not receive card numbers, billing details, Apple ID or your name. Apple may provide us aggregate sales reports that do not identify you. |

Those providers may process standard server-log information (for example IP
address, time, user agent and requested word) under their own policies. We do
not receive those logs and do not combine them with any other data. The App
sends no contacts, photos, location, advertising identifiers, analytics events or
device fingerprints.

The bundled starter deck contains a snapshot of dictionary data. Many learner-facing definitions, Chinese glosses and example sentences are original editorial paraphrases or editorial examples by WordCard; these are stored on the device and do not cause additional network requests. WordCard does not call the Datamuse API.

Please do not use the App if you do not want your device to make these direct
network requests. Once a card is cached, its content can be read offline.

## Purchases

The one-time Pro unlock is sold through Apple’s In-App Purchase system and is
verified on device with StoreKit 2. Apple processes the payment and keeps the
transaction record. We do not receive your payment details. Restore Purchases
asks Apple to check your Apple ID entitlement on this device. We do not operate
an account system that could link purchases across people.

## What we do not do

- We do not require or offer accounts, email sign-in, cloud sync or social
  features.
- We do not use advertising identifiers, advertising networks or tracking across
  apps or websites.
- We do not collect analytics, crash logs or diagnostics through a third-party
  SDK. If an iOS platform diagnostic is sent to Apple, that is governed by
  Apple’s settings and privacy policy.
- We do not sell or rent personal information.
- We do not knowingly collect personal information from children. The App has
  no accounts and no developer-side data collection.

## Your choices and rights

You can view, edit or remove your local data directly in the App: clear cache,
remove favourites/review entries, or delete the App. A JSON backup is written
only to a file or location you choose; you can delete or replace it at any time.
There is no developer copy of your collection to request or erase. For privacy
questions, contact us through the support link below. Depending on where you
live, you may also have statutory privacy rights against companies that process
your data; we do not hold personal data about you on a server, so there is no
server-side profile to access or delete.

## International use and changes

WordCard is available globally. Local data stays on your device; direct requests
to the public services listed above may be routed to servers outside your
country. By using the App you understand those requests are necessary to fetch
dictionary content and audio.

We may update this policy when the App changes. A new version will be posted at
this URL with a new “Last updated” date. Material changes will be noted in the
App Store release notes or in the App where appropriate.

## Contact

Publisher: Beijing Wanwei Suda Technology Co., Ltd.
Public support and privacy questions:
<https://github.com/sddzlsc/wordcard-legal/issues>
(please do not include sensitive personal information in a public issue).
