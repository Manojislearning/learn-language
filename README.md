# Akshara — learn Indian scripts

A Duolingo-style app for learning and comparing the letters of eight languages, plus a Persian course:
**Tamil, Malayalam, Kannada, Telugu, Hindi, Marathi, Sanskrit and Urdu**.
Hindi, Marathi and Sanskrit share the Devanagari script; Urdu uses the Perso-Arabic script (right to left).

Live app: https://manojislearning.github.io/learn-language/

## What's inside

- **Urdu: Start here**: right to left, letters by shape family (same body, different dots), short vowel marks (zabar, zer, pesh), long vowels, how letters join, then first words (hello, thank you, I, you) and first phrases — before the writing and poetry units.

- **Duolingo-style**: first pick *what you want to learn* and *which language you know*; lessons sit on one path, grouped into units, each short lesson with new-word cards, quick questions, tap-the-pairs and building lines. Change course any time from the language button in the header.
- **Sanskrit in stages (ಹಂತ 0–7)**: letters → first sentences → to / of → by / from / in → verbs → word families → plural, feminine and sandhi → reading alone. Each stage uses only what came before (`PLAN` in `index.html`), ends with a test that includes never-seen words and lines, and then opens a shloka readable with that grammar (Gurur Brahma, Udyamena, Sarve bhavantu, Vidya dadati, Gita 2.47). Passing a stage's test unlocks the next one; a locked level can still be opened. Meanings in Kannada.

- **Sanskrit for children** (ಮಕ್ಕಳಿಗೆ button): 28 picture words in 7 two-minute games plus a mixed game; tap the picture you hear, no hearts. A parent can record each word. Words are in `KID`.
- **Sanskrit vibhakti practice, through Kannada**: tables for राम (one), बालक / वृक्ष (many) and सीता / विद्या (feminine), sentences built from Kannada (any word order is accepted), अहम् / त्वम् / सः verb endings, past -वान् / -वती, me / you forms (त्वम्, त्वाम्, तुभ्यम्), -तुम् इच्छामि (I want to …), and a Guide button with every table.
- **Sanskrit word families**: कदा / यदा / तदा (time), कुत्र (place), कथम् (manner), कुतः (from where), कः (who), then fill-in sentences with यथा … तथा pairs.
- **Daily review** (ಇವತ್ತಿನ ಪುನರಾವರ್ತನೆ): Sanskrit forms, words and sentences you have answered come back after 1, 3, 7, 14, 30 and 60 days; a mistake starts that card again.

- **Persian, and writing Urdu** (through English, with the Kannada meaning beside it): each level starts from easy words and teaches only the letters they need (rare letters last), revising older letters every time; letters with their four shapes, finger tracing, joining letters into words, then words and first sentences. Data is in `AL`, `AG`, `AW`, `AS`. Urdu also teaches the words of seven famous shers (Ghalib, Mir, Momin), each sher opening once its words are done, plus a quiz on all their words (`SHERS`; add only poets in the public domain).
- **Levels**: pick a script you know and one you're learning. Levels go from vowels → consonant groups (k, c, ṭ, t, p, y r l v, ś ṣ s h) → vowel signs → 20 picture words per language (4 levels). Each word is shown with a picture, then taught one letter at a time, with a "See in chart" button for every letter.
- **Kindergarten**: numbers 1–10, colours, body parts, fruits and family (the usual LKG/UKG themes), in every language, with pictures and letter-by-letter teaching.
- **Kannada → Tamil bridge** (when learning Tamil): sound rules (ಹ→ப, ಬ→வ, -e→-ai, dropping -u), same-root words, Kannada-letter → Tamil-letter, and everyday spoken sentences side by side.
- **Texting in Tamil**: sweet, flirty and spicy (not graphic) phrases in spoken Tamil, with word-by-word meanings.
- **Mixed review**: *All words mixed* (10 random words from every level of the language you're learning) and *Same sound, different meaning* (look-alike words across languages, like Hindi आम mango vs Tamil ஆம் yes).
- **Read original Sanskrit** (when learning Sanskrit): texts shown in Devanagari, with Kannada script, meanings and endings under a Help button; Devanagari letters learned from Kannada; the 4-step method and endings (vibhakti) with Kannada matches, 5 shlokas word by word (Gita 2.47, Sarve bhavantu, Vidya dadati, Gurur Brahma, Udyamena), sandhi, an endings drill, and new lines to read on your own.
- **Chart**: every letter lined up by sound across six scripts (Devanagari letters used by only some of Hindi / Marathi / Sanskrit are tagged H, M, S), plus extra sounds like q, x, ġ, z, f. Tap a consonant to see all its vowel forms.
- **Combos**: the full table of every consonant with every vowel sign, for any script.
- **Mixed**: look-alike letters, sound-alike letters, Kannada–Telugu twins and Hindi–Urdu sound pairs, plus a mixed quiz.
- Hearts, XP and a daily streak, saved on your device.
- Works offline and installs as an app (Chrome → ⋮ → Add to Home screen / Install app).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app (HTML, CSS, JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons for installing |
| `sw.js` | Offline cache. Bump `VERSION` after changing any file |
| `icon.svg`, `icon-192.png`, `icon-512.png` | App icons |

## Hosting on GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save.
The app appears at `https://manojislearning.github.io/learn-language/` within a minute or two.

## Adding words

Words live in the `W` object near the top of the script in `index.html`, as `[word, how it is said, meaning, picture emoji]` (Urdu adds a Devanagari spelling used by the voice, and an optional list marking letters that act as vowels).
Keep them short (about three letters) with no joined consonants so each letter can be taught on its own. Five words make one level; add a level in `LV` for each new set of five.

## Sound

**Real voices:** Info → Record real voices. A native speaker taps the mic beside each word or letter and says it; the app then plays that recording instead of the phone voice. Recordings stay on the device; Export / Import moves them between phones (a `.json` file).


Uses the phone's built-in text-to-speech. Install voices on Android at Settings → Text-to-speech → Google → install voice data (Tamil, Malayalam, Kannada, Telugu, Hindi, Marathi, Urdu). Missing voices fall back to the Hindi voice.
