# Akshara — learn Indian scripts

A Duolingo-style app for learning and comparing the letters of five scripts:
**Tamil, Malayalam, Kannada, Telugu and Devanagari (Hindi / Sanskrit)**.

Live app: https://manojislearning.github.io/learn-language/

## What's inside

- **Levels**: pick a script you know and one you're learning. Levels go from vowels → consonant groups (k, c, ṭ, t, p, y r l v, ś ṣ s h) → vowel signs → three-letter words, each word taught one letter at a time.
- **Chart**: every letter lined up by sound across all five scripts. Tap a consonant to see all its vowel forms.
- **Combos**: the full table of every consonant with every vowel sign, for any script.
- **Mixed**: look-alike letters, sound-alike letters and the Kannada–Telugu twins, plus a mixed quiz.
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

Words live in the `W` object near the top of the script in `index.html`, as `[word, how it is said, meaning]`.
Keep them to three letters (aksharas) with no joined consonants so each letter can be taught on its own.

## Sound

Uses the phone's built-in text-to-speech. Install voices on Android at Settings → Text-to-speech → Google → install voice data (Tamil, Malayalam, Kannada, Telugu, Hindi). Missing voices fall back to the Hindi voice.
