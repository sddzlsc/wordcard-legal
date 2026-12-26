# WordCard — content, attribution and open-source notices

Last updated: 26 December 2026

WordCard is not affiliated with, sponsored by or endorsed by the Wikimedia
Foundation, Datamuse, Apple or any dictionary publisher. Names and marks belong
to their respective owners and are used only to identify the source of content
or the platform.

## Dictionary content — Open Dictionary API / Wiktionary

Definitions, parts of speech, phonetics, examples, relations, etymologies and
translation data are retrieved from the **Open Dictionary API v3**
(<https://opendictionary.dev/>; <https://api.opendictionary.dev>). The API is
built from **Wiktionary** (<https://en.wiktionary.org/>) using Wiktextract and
kaikki.org. Its dictionary content is licensed under
**Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**:
<https://creativecommons.org/licenses/by-sa/4.0/>.

Each dictionary response carries its licence and source URLs. WordCard stores and
shows the word's Wiktionary source URL and credits “Wiktionary via Open
Dictionary API” on each card's source sheet and in Settings → Data & licences.
If WordCard adapts or redistributes dictionary content, that adapted dictionary
content is offered under CC BY-SA 4.0. The App's original interface, code,
mascots and editorial examples are not derived from Wiktionary and remain the
publisher's work. “Wiktionary” and “Wikimedia” are trademarks of the Wikimedia
Foundation; their use here is descriptive only.

WordCard does not call the API when the user is not opening or drawing a word.
Dictionary responses are cached on device so that previously fetched cards and
attribution remain available offline. Users can open the source URL for full
context, attribution, page history and the current licence.

## Audio — Wikimedia Commons

Audio URLs are returned together with the dictionary entry. Each clip has its
own licence, author and source page. WordCard retains these fields with the
cached audio and shows them in the card's source sheet. Licences vary; do not
assume a single licence for all clips. A missing licence means the clip is not
used or is not redistributed beyond direct streaming from its source host.

## Free Dictionary API (fallback)

When Open Dictionary cannot answer, WordCard may request a word from
**Free Dictionary API**, <https://dictionaryapi.dev/> (endpoint
`https://api.dictionaryapi.dev/api/v2/entries/en/{word}`). It is a keyless,
free dictionary service built from Wiktionary, CC BY-SA 4.0. The same
attribution and source-link principles apply. Free Dictionary API is not used
for every draw and is never the only source for etymology or translation.

## Datamuse (optional, on demand)

The optional “related words” lookup uses the **Datamuse API**
(<https://www.datamuse.com/api/>). Datamuse requests acknowledgment in
documentation. It is not on the core data path and the App degrades gracefully
when it is unavailable. Datamuse's published terms say the API is free for up to
100,000 requests/day and that an API key will be required for all requests from
1 February 2027; WordCard embeds no key and makes no guarantee about Datamuse
availability after that date.

## Editorial word pool and examples

The candidate word list (themes, local difficulty, local frequency rank) and
short learner examples marked “Editorial example” are original editorial work
by the publisher. They are not copied from a proprietary exam list and should
not be treated as official IELTS/TOEFL/GRE membership. Chinese glosses may come
from the dictionary's translation data or be original editorial glosses; the
card source sheet identifies the source.

## Fonts

Bundled typefaces are distributed under the **SIL Open Font License 1.1**
(<https://openfontlicense.org/>):

- **Bricolage Grotesque** — Mathieu Triay / The Bricolage Grotesque Project Authors
- **Fraunces** — Undercase Type / The Fraunces Project Authors
- **Instrument Serif** — Instrument / The Instrument Serif Project Authors
- **DM Sans** — Colophon Foundry / The DM Sans Project Authors
- **IBM Plex Mono** — IBM Corp. / The IBM Plex Project Authors

The full OFL text is available at <https://openfontlicense.org/open-font-license-official-text/>
and will be bundled with the App's font files. Font names are used only to
identify the typefaces.

## Apple frameworks and platform

WordCard is built with Apple's SwiftUI, SwiftData, StoreKit 2, AVPlayer,
URLSession and Translation/Foundation frameworks under Apple's SDK agreements.
Apple, iPhone, App Store and StoreKit are trademarks of Apple Inc.

## Reporting a problem

If you believe content is misattributed or should not be shown, open an issue at
<https://github.com/sddzlsc/wordcard-legal/issues> with the word, card source
link and reason. We will review and update or remove the entry where
appropriate.
