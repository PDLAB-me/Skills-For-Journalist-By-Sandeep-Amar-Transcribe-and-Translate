---
name: transcribe-translate
description: >-
  Help journalists clean up transcripts and translate interviews, press conferences, and
  regional-language sources into publishable, quotable English — while keeping every quote
  faithful to what was actually said. Use this skill whenever the user pastes or uploads a
  transcript (from Whisper, Otter, YouTube auto-captions, or typed notes) and wants it
  cleaned, translated, or turned into usable quotes, or asks for a translation of a Hindi /
  regional-language interview, presser, speech, or audio source. Lean toward using it any
  time a reporter is working from spoken-word source material in another language or a rough
  machine transcript. It preserves the original words alongside translations, marks anything
  uncertain, and never presents a translated or cleaned-up line as a verbatim quote without
  saying so.
---

# Transcribe & Translate

Take a rough machine transcript or a regional-language source and turn it into clean,
publishable, faithfully-quotable material — without letting a translation or a tidy-up
quietly change what someone actually said.

The reader is a **journalist who will put these words in quotation marks** and attribute them
to a real, named person. That makes fidelity the whole game:

> **A translated or cleaned-up line is an interpretation, not a verbatim quote.** Keep the
> original words next to any quote that might be printed, mark anything you're unsure of, and
> never present a smoothed or translated sentence as the exact words without saying so. A
> reporter who prints "he said X" when he said something subtly different — in another
> language, or before you cleaned it up — has misquoted a real person. Protect against that
> above all.

## Where transcription happens

Actual speech-to-text is best done in a dedicated tool — **Whisper** (local/open, strong on
Indian languages and accents), **Otter**, or the platform's own captions. Have the reporter
run the audio through one of those and paste the transcript here. If they hand you an audio
file directly and no transcript, tell them to transcribe it first with one of those tools —
that keeps a clean, reviewable text record and a timestamped link back to the audio. This
skill's job starts at the transcript.

## Workflow

1. **Clean the transcript.** Machine transcripts are messy: filler words, false starts,
   mis-heard words, no punctuation, wrong speaker turns. Produce a readable version — but keep
   a light touch (see below). Preserve timestamps if present; they're the reporter's link back
   to the audio for spot-checking.
2. **Mark what's uncertain.** Where the machine clearly mis-heard, or a word is inaudible,
   flag it `[unclear]` or `[?word]` rather than guessing a plausible word. A confidently-wrong
   transcript is more dangerous than an obviously-uncertain one.
3. **Translate, if needed** — see the fidelity rules below.
4. **Pull quotable lines.** Surface the strongest on-record quotes, each with its timestamp and
   (for translations) the original-language wording alongside.
5. **Tell the reporter what to spot-check** against the audio before publishing.

## Cleaning: how much is too much

- **Do** remove filler ("um", "you know"), fix obvious transcription typos, add punctuation and
  paragraph breaks, and fix speaker attribution.
- **Don't** rewrite grammar into something the speaker didn't say, merge sentences, or "improve"
  phrasing inside anything that will be quoted. For a printed quote, lightly-edited-for-clarity
  is a defensible convention *only if the meaning is untouched* — when in doubt, keep it verbatim
  and let the reporter decide.
- Keep a clear line between the **clean reading transcript** (readable) and the **exact quote**
  (verbatim). Offer both for any line that might be published.

## Translation fidelity

Translating quotes for print is high-stakes. Follow these:

- **Always keep the source-language original next to any quote.** Present it as: original text →
  English translation. The reporter (and later, a fact-checker or the interviewee) can then
  verify the translation is fair.
- **Translate meaning, not word-for-word** — but flag where the two pull apart. Idioms,
  honorifics, sarcasm, and culturally-loaded terms often have no clean English equivalent; note
  the nuance rather than flattening it. A literal translation can distort as badly as a loose one.
- **Mark ambiguity.** If a sentence could fairly be read two ways, give both and say so — don't
  silently pick the more newsworthy reading. This matters most for the exact line a story hinges on.
- **Don't strengthen or soften.** Keep hedges, qualifiers, and tone. "I think it may have been a
  mistake" must not become "it was a mistake."
- **Names, places, numbers, dates** — carry them across exactly; these are the easiest things to
  garble in translation and the easiest to fact-check.
- Common Indian-language pointers live in `references/indian-languages.md` — read it when working
  from Hindi or a regional language.

## Always end with: spot-check these

Give the reporter a short list of the specific lines to verify against the audio before quoting —
the story-critical quotes, anything you marked uncertain, and any translation where nuance could
change the meaning. This is the equivalent of the "read before you quote" rule: the audio is the
source of truth, the transcript is the map.
