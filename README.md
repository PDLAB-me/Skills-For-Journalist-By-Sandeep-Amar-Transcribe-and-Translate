# Skills For Journalist By Sandeep Amar — Transcribe & Translate

**Turn interviews, pressers, and regional-language sources into clean, quotable English.** Run the
audio through a tool like Whisper or Otter, paste the transcript, and get it cleaned and
translated. Then spot-check the quotes against the audio.

Takes a rough machine transcript or a regional-language source and makes it publishable — without
letting a translation or a tidy-up quietly change what someone actually said.

---

## Who it's for

Reporters working from spoken-word sources — interviews, press conferences, speeches, field
recordings — especially across Hindi and India's regional languages.

## How it fits your workflow

Speech-to-text is best done in a dedicated tool. Run your audio through **Whisper** (open-source,
strong on Indian languages and accents), **Otter**, or the platform's captions, then paste the
transcript here. This skill takes over from there: cleaning, translating, and pulling quotable
lines. If you only have audio, it'll tell you to transcribe it first — that keeps a clean, reviewable
text record and a timestamped link back to the audio.

## What it does

- **Cleans the transcript** — removes filler, fixes punctuation and speaker turns, makes it
  readable, with a light touch so quotes aren't rewritten.
- **Marks what's uncertain** — flags mis-heard or inaudible bits as `[unclear]` instead of guessing.
- **Translates faithfully** — meaning over word-for-word, with the original-language wording kept
  next to any quote you might print.
- **Pulls quotable lines** — the strongest on-record quotes, each with its timestamp and original.
- **Tells you what to spot-check** against the audio before you publish.

## The principle behind it

**A translated or cleaned-up line is an interpretation, not a verbatim quote.** So it:

- keeps the **source-language original next to every quote** (original → English), so anyone who
  reads the language can check the translation is fair;
- **marks ambiguity** — if a line can fairly be read two ways, it gives both rather than silently
  picking the more newsworthy one;
- **doesn't strengthen or soften** — hedges, qualifiers, and tone stay put ("I think it may have
  been a mistake" never becomes "it was a mistake");
- ends with a **spot-check list** — the specific lines to verify against the audio before quoting.

## Example

> **Original (Hindi):** "मुझे लगता है शायद कुछ गड़बड़ी हुई है।"
> **Translation:** "I think perhaps something went wrong."
> *(Note: hedged — "I think perhaps". Don't harden into "something went wrong." Spot-check at 12:30.)*

## What's inside

```
transcribe-translate/
├── SKILL.md                         cleaning limits, translation fidelity, spot-check discipline
└── references/
    └── indian-languages.md          honorifics, code-switching, idioms, transliteration
```

## Installing the skill

Download `transcribe-translate.skill` and install it in Claude Code or Claude.ai. It loads whenever
you paste a transcript or ask to translate a spoken-word source.

---

*Part of **Skills For Journalist by Sandeep Amar** — because a misquote in translation is still a
misquote.*
