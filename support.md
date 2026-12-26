# WordCard Support

WordCard is an independent iPhone app that turns English words into collectible
cards you can draw, read, hear and review.

**Contact:** [open an issue](https://github.com/sddzlsc/wordcard-legal/issues).
Please include the App version, iOS version, device model and what you were
doing. Never post passwords, payment details, Apple ID information or other
sensitive data in a public issue.

## Getting started

**How do I draw cards?**  
Open WordCard and tap **Open today's pack** on the Draw screen. You get a free
five-card pack each local day. A single draw is also available from the same
area. All five cards in a pack are different words; single draws can repeat a
word you already own.

**What is a duplicate?**  
If you draw a word already in your collection, it becomes a duplicate and adds
shards to your inventory. Duplicates still count in your draw history. Rarity
and odds are shown in Settings → Odds & fairness; no real money buys random
cards.

**Do I need an account?**  
No. There is no account, sign-up, cloud sync or server. Your collection,
favourites, history, review schedule and settings stay on this iPhone. Removing
the App removes that local data unless you made a JSON backup first.

**How do I back up?**  
Settings → Data → Export JSON backup saves a file through the system Files
sheet. Keep it somewhere you control. Import JSON backup replaces local data
after you confirm. Backups are plain JSON and can contain your collection and
review history.

**Will it work offline?**  
A card you have already fetched is cached with its definition, example, audio
and attribution; previously played audio can be reused from the audio cache.
Opening a word that has never been fetched needs a network connection. You can
clear dictionary and audio cache in Settings without deleting your collection.

## Learning

**How does the review schedule work?**  
WordCard uses a simplified local SM-2 algorithm. After a quiz or flashcard you
rate recall: Again, Hard, Good or Easy. “Again” brings the card back tomorrow;
later intervals grow with your ease factor. All scheduling is calculated on your
iPhone and can be viewed on a card's Review sheet.

**Which quiz modes are free?**  
Flashcards, Meaning Quiz, Daily Review and Spaced Repetition are part of the
free core. Listening Quiz and Spelling Quiz are Pro study modes (see the
current build's upgrade sheet for details).

**What is Pro?**  
Pro is a one-time, non-consumable purchase handled by Apple. It is **not** a
subscription. It unlocks unlimited single draws, every theme pack, Listening
Quiz and Spelling Quiz without turning random draws into a paid currency. If you reinstall or change device, use
**Restore Purchases** in Settings → Pro.

**I paid for Pro but it is not showing.**  
Make sure you are signed in to the same Apple ID that bought it, open Settings →
Pro and tap Restore Purchases. If it still fails, open an issue with the date,
territory, App version and the exact message shown. Do not send your receipt or
Apple ID password.

## Content and attribution

**Where do words and audio come from?**  
WordCard's curated starter deck includes a snapshot of dictionary data from
the Open Dictionary API v3 (built from Wiktionary, CC BY-SA 4.0); Free
Dictionary API is a fallback for lookups. Many learner-facing definitions,
Simplified Chinese glosses and example sentences are original editorial
paraphrases or editorial examples by WordCard. Audio files come from Wikimedia
Commons and each has its own licence and author, shown on the card's source
sheet. WordCard does not use the Datamuse API.

**A definition or pronunciation looks wrong.**  
Open an issue with the word, the card's “Source” link and a description of the
problem. Do not include private information. Contributors can correct the
source on Wiktionary; the app refreshes the card when its cache is cleared or
expired.

**Can I use the app for my exam?**  
WordCard is a general vocabulary and collecting tool, not an official IELTS,
TOEFL or GRE course. Version 1 doesn't claim official exam packs; only clearly
labelled editorial pools are included. Always use official exam guidance for
exam preparation.

## Privacy and safety

- We do not collect or sell your personal data. See [Privacy Policy](privacy.md).
- The App has no ads, analytics or tracking.
- Dictionary definitions can contain mature or offensive meanings. The default
  draw pool is curated, but if you encounter a card you do not want, remove it
  from your review list or delete the App data and tell us.
- Payments and receipts are handled only by Apple. We never ask for your Apple
  ID password, one-time code or payment details.

## Reporting a bug or requesting a feature

Open an issue at <https://github.com/sddzlsc/wordcard-legal/issues> with a clear
title (“Bug: audio silent on x”, “Request: Japanese cards”) and the steps you
took. Screenshots help when they do not contain private information. We review
issues in English and Chinese.

Publisher: Beijing Wanwei Suda Technology Co., Ltd.
