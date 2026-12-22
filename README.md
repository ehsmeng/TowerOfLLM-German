# TowerOfLLM — German

This is an experiment by Marcus Engene to solve his own problem: learning
languages efficiently.

The 1,000 most common German word forms, taught one at a time in frequency
order, each with short example sentences, English translations, grammar notes
and an audio file. Every sentence uses only words you have already met (an
"n+1" course), so you can read and listen from the first page.

- **Books:** the course as four printable PDFs of 250 words each, all with a
  verb appendix: [words 1–250](first%20250%20german%20words.pdf),
  [words 251–500](german%20words%20251-500.pdf),
  [words 501–750](german%20words%20501-750.pdf),
  [words 751–1,000](german%20words%20751-1000.pdf).
- **Audio:** [`audio/`](audio) — one mp3 per word: the word, then each example
  sentence in German followed by its English translation.
- **Data:** [`json/`](json) — the same content as structured JSON, for apps,
  flashcard decks or your own tools.

This repo holds only the finished course. The tools that build it live in the
hub repo, [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).

## How the course works

- **Each inflected form is its own word.** `bin`, `bist` and `ist` (all forms
  of *sein*, "to be") are separate entries, because that is how you meet them
  in real text.
- **Frequency order, lightly adjusted.** Words come in the order of how often
  they appear in German text, with small moves (at most 50 places) so that
  useful sentences are possible early: `ich` and `bin` come first, so entry 2
  can already say *Ich bin.*
- **Known words only.** A sentence in entry N uses only words 1 to N. The rare
  exceptions are marked in the data (`"ahead": true`).
- **Grammar when it first appears.** When a sentence first uses a new grammar
  point, a short note explains it.

## Files

Every word has a five-digit learning-order number and keeps it everywhere:

```
first 250 german words.pdf    book 1, words 1–250
german words 251-500.pdf      book 2, words 251–500
german words 501-750.pdf      book 3, words 501–750
german words 751-1000.pdf     book 4, words 751–1,000
audio/00001 ich.mp3           word 1, audio
json/entries/00001 ich.json   word 1, text: meanings, sentences, translations, notes
json/timings/00001 ich.json   word 1, when each line of its mp3 starts and ends (for apps)
audio/00002 bin.mp3
json/entries/00002 bin.json
...
json/words.json               the word list in learning order (with frequency data)
json/grammar.json             the grammar notes, each tied to the entry that introduces it
json/verbs.json               the most common verbs, fully conjugated (the book's appendix)
```

- The number sorts the files into learning order, so `00001` is the first word
  to learn and `01000` the last.
- An mp3 and its JSON always share the same name (`00001 ich`).
- Filenames keep umlauts and ß (`00062 für.mp3`, `00085 weiß.mp3`) and are UTF-8, NFC.
- The JSON field names are documented in the hub's
  [`docs/format.md`](https://github.com/ehsmeng/TowerOfLLM/blob/main/docs/format.md).

## How it was made

The sentences, translations and notes were written by an LLM (Claude) and
checked by script against the known-words rule. The audio is synthetic speech
(Chatterbox Multilingual TTS); every line was transcribed back with Whisper and
re-recorded until it matched the text. Mistakes can still slip through:
corrections are welcome as issues on the
[hub repo](https://github.com/ehsmeng/TowerOfLLM/issues).

## Suggest a sentence

Have a good example sentence for a word? See [CONTRIBUTING.md](CONTRIBUTING.md)
for how to send it. Readers who sent sentences are listed in
[THANKS.md](THANKS.md).

## Licence and credits

- **Course content** (the PDFs, audio and JSON in this repo) is licensed under
  [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/);
  full text in [LICENSE](LICENSE).
  You may share and adapt it, also commercially, as long as you give credit,
  e.g. "TowerOfLLM German course, https://github.com/ehsmeng/TowerOfLLM-German,
  CC BY 4.0".
- **Word frequencies** are derived from German sentences in the
  [Tatoeba](https://tatoeba.org) collection, licensed under
  [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/). Only word
  counts were used.
  The course sentences were written by an LLM (Claude). Some, especially short
  ones, may coincide with sentences that already exist, in Tatoeba or
  elsewhere.
- **Audio voice:** synthetic speech made with
  [Chatterbox Multilingual](https://github.com/resemble-ai/chatterbox); the
  German voice is based on a clip made with the
  [Piper](https://github.com/rhasspy/piper) voice `de_DE-thorsten-high`, from the
  [Thorsten-Voice](https://github.com/thorstenMueller/Thorsten-Voice) recordings
  by Thorsten Müller, released under
  [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
- **The audio is synthetic.** No person recorded this course: the German voice
  was made by imitating a short reference clip, itself made with a synthetic
  voice trained on recordings of a real speaker (credited above), and the
  English lines use Chatterbox's built-in voice. No speaker endorses this
  project or is affiliated with it.
- The tools that generate the course are MIT-licensed, in
  [TowerOfLLM](https://github.com/ehsmeng/TowerOfLLM).
