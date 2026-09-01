# CHIN 212 生詞複習 (Vocabulary Review)

A self-contained vocabulary review page for CHIN 212, lessons **L11–L20** (L17 skipped) — **478 words**.
No server, no build step, no dependencies. Just static files that run on GitHub Pages (or any web host).

## Modes
- **Flashcards** — 中→英 or 英→中, shuffle, mark words as "known".
- **Word list** — searchable table (character / pinyin / part of speech / English).
- **Dictation (聽打)** — the page reads a word aloud; the student types it back. **Characters *or* pinyin are both accepted** (pinyin can be typed with or without tone marks, e.g. `shengxiao`).
- **Quiz** — multiple-choice self-test.

Each student's progress ("known" marks) is saved in *their own browser* (localStorage). Nothing is sent to a server, so it does not sync across devices and is not visible to the teacher — it's for self-study.

## Files
```
chin-vocab/
├── index.html   ← the app (HTML + CSS + JS)
├── data.js      ← the vocabulary (window.VOCAB = [...])
└── README.md
```
To edit or add words, change `data.js`. Each entry is:
```js
{ "id": "L11", "title": "生肖",
  "cards": [ { "t": "生肖", "p": "shēngxiào", "pos": "N", "g": "any of the twelve animals..." }, ... ] }
```
`t` = characters, `p` = pinyin, `pos` = part of speech (optional), `g` = English gloss.

## View it locally
Because `index.html` loads `data.js` with a normal `<script>` tag, you can just **double-click `index.html`** to open it in your browser — no local server needed.

## Put it on your GitHub Pages site
Drop the whole `chin-vocab/` folder into your existing repo (the one that serves your CHIN 203/212 site). After you push, it will be live at:
```
https://<your-username>.github.io/<your-repo>/chin-vocab/
```
Link to it from your course homepage. That's it — nothing else to configure.

## Audio note (Dictation mode)
Audio uses the browser's built-in text-to-speech (Web Speech API) with a Chinese (`zh-CN`) voice.
Most computers and phones have one; if a device has no Chinese voice installed, the other three modes still work and dictation simply won't speak. No audio files are stored in the repo.
