# Suggest a sentence

Do you have a good example sentence for a word in the course? Send it to us
and we may add it, with your name if you want.

## How

Mail **tower.of.llm.german@engene.se** with a few lines of text like these. Copy
them into the mail and fill them in:

```toml
name = "Anna Schmidt"     # optional: your name, if you want credit

[[suggestion]]
word = "sein"             # the word, or its number in the course, e.g. 66
sentence = "Sein Hund schläft im Garten."
english = "His dog is sleeping in the garden."   # optional: what you mean
```

- **Required:** `word` and `sentence` (in German). For more sentences, repeat
  the `[[suggestion]]` block, `word` included.
- **Optional:** `english` says what you mean the sentence to say. It helps us
  file the sentence under the right meaning of the word; the English printed
  in the course is always written by us. `name` is how you want to be
  credited. Leave it out to stay anonymous.
- Keep the quotes around each value. If your sentence contains a `"`, put
  the sentence in single quotes instead: `sentence = 'Er sagt "ja".'`.

## What happens next

- We check every suggestion. We may file it under another meaning of the
  word, or add a short note on grammar or usage under it, but we never change
  your sentence. If it uses words the course teaches later, they are listed
  under it.
- We may not add a sentence that only repeats one already in the course, or
  one that uses too many words from later in the course. We will tell you why.
- New sentences are added in a release about once a month, with their audio.
- Everyone credited is listed in [THANKS.md](THANKS.md).

## Licence

By sending a suggestion you agree that it is published under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), like the rest of
the course.
