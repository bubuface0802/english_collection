---
name: new-concept-lesson-notes
description: Build and maintain a cumulative New Concept English 2 vocabulary notebook in `nce2.md`. Use when the user provides a lesson text and wants knowledge points grouped mainly by part of speech, then by word, then by meaning, with example sentences labeled by lesson such as `(L2)`, plus special top-level sections for near-synonyms or phrases grouped by similar meaning and for typical sentence patterns such as `so...that` or `not only...but also`, while showing the cleaned text with highlighted extractions before writing the result.
---

# New Concept Lesson Notes

## Purpose
Use this skill when the user wants to add one New Concept English 2 lesson into the cumulative project file `nce2.md`.

The target file is both:
- the input knowledge base for existing categories and entries
- the output file to update after the extracted result is generated

Also read `ignore.md` from the project root. Any word or expression listed there should be skipped from collection.

Also read `preferred.md` from the project root. Any word or expression listed there should be treated as a preferred collection target and should be collected with higher priority when it appears in the lesson.

## Required workflow
1. Read the lesson text from the user.
2. Clean and normalize the lesson text before extracting anything.
   - preserve the lesson title if one is provided
   - fix obvious garbled characters when the intended text is clear
   - fix obvious punctuation errors
   - fix obvious spacing or line-break problems
   - normalize the text into a readable title, sentences, and paragraphs
   - preserve the original meaning and do not invent new content
3. Read `nce2.md` from the project root. If it does not exist, create it with the default structure in this skill after user confirmation.
4. Read `ignore.md` from the project root. If it does not exist, treat the ignore list as empty unless the user wants to create it.
5. Read `preferred.md` from the project root. If it does not exist, treat the preferred list as empty unless the user wants to create it.
6. Identify the lesson number and format it as `(Lx)`. If the lesson number is missing, ask before writing.
7. Extract candidate knowledge points from the cleaned lesson text.
8. Remove any candidate word or expression that appears in `ignore.md`.
9. Raise the collection priority of any candidate word or expression that appears in `preferred.md`.
10. Classify the remaining candidates with these hierarchies:
   - default hierarchy:
     - `part of speech`
     - `word`
     - `meaning`
     - `example sentence (Lx)`
   - special hierarchy for `Near-Synonyms Or Phrases`:
     - `meaning`
     - `expression`
     - `example sentence (Lx)`
   - special hierarchy for `Typical Sentence Patterns`:
     - `pattern`
     - `example sentence (Lx)`
11. Compare the candidates against existing content in `nce2.md`.
12. Print the cleaned lesson title and cleaned lesson text in the chat window once, and directly highlight the extracted words, expressions, phrases, and sentence patterns inside that text.
13. Write the collected words, expressions, phrases, and sentence patterns into `nce2.md` immediately after showing the highlighted cleaned text.

## Extraction priorities
Prioritize these parts of speech:
- verbs
- adjectives
- prepositions
- conjunctions when they are not too simple
- adverbs when they carry useful nuance
- nouns only when they are not too basic and are worth learning at CEFR A2 level

Also collect useful entries for the special top-level section `Near-Synonyms Or Phrases` when the lesson contains expressions with similar meanings that are worth learning together.

Also collect useful entries for the special top-level section `Typical Sentence Patterns` when the lesson contains memorable structures such as `so...that`, `not only...but also`, and similar learnable patterns.

Keep simple but high-value verbs such as `go`, `take`, `get`, `come`, `make`, `give`, `put` when the lesson shows a useful meaning or phrase.

Pay special attention to high-frequency verbs such as `get`, `take`, `go`, and `have`. Collect their uses under different meanings when the lesson shows clearly different senses or patterns.

Also pay attention to useful words that appear in the opening question of a lesson. Do not skip them just because they appear in the introductory question rather than the main body text.

If a word or expression appears in `preferred.md`, treat it as a high-priority collection target. Do not overlook it lightly when it appears in the lesson.

Filter out items that are too basic for this learner level, especially:
- pronouns like `I`, `you`, `he`, `she`, `it`
- very basic nouns like `sun`, `cat`, `dog`
- very basic adjectives like `nice`
- very simple conjunctions like `and`, `but`

Treat these as examples, not as a closed list. Filter other words of a similar simplicity level when they add little learning value. When unsure, prefer usefulness over frequency. A simple word with multiple lesson-specific uses is still worth keeping.

## Meaning and phrase rules
For each selected word:
- create separate subentries for different meanings
- attach one typical example sentence from the lesson to each meaning
- always append the lesson label at the end of the example, such as `(L2)`

Apply these special rules:
- if the same verb has the same meaning across different tenses, keep them under one meaning instead of splitting by tense
- if a verb phrase appears, do not make it a separate class or a separate top-level subentry under the verb just because it is a phrase
- instead, place that example under the verb meaning it supports
- for high-frequency verbs such as `get`, `take`, `go`, and `have`, actively look for distinct meanings and record them separately when the lesson supports that distinction
- if a word or expression appears in `preferred.md`, give it a higher collection priority than ordinary candidates at the same difficulty level
- if the same noun appears in singular and plural forms, treat them as one noun entry
- if the same adjective appears in base, comparative, and superlative forms, treat them as one adjective entry
- still collect `more` and `most` separately when they have useful independent usage in the lesson
- if an adverb is a regular `-ly` form of an adjective, do not place it in `Adverbs` by default; keep it with the related adjective entry
- if the related adjective entry does not exist yet, create a new adjective entry by removing the `-ly` suffix when that base form is clear
- pay special attention to interrogative adverb usage at the start of a sentence, such as `when`, `how`, and `what`, when they are useful for learning
- collect more complex conjunctions such as `when`, `while`, `as`, and `since`
- include useful words from the lesson's opening question in the extraction scope

## Near-synonyms or phrases rules
Use the special top-level category `Near-Synonyms Or Phrases` for expressions such as `lots of` and `a great many of` when their meanings are close enough to study together.

Expressions in this section may come from different lessons. If a new lesson introduces a word or phrase whose meaning is already recorded, or close enough to an existing near-synonym group in `nce2.md`, add it to that existing group instead of creating a separate one.

In that section:
- group entries by similar meaning first
- list each expression under that meaning
- attach one typical lesson sentence to each expression
- always append the lesson label at the end of the example

Do not use this section for ordinary verb phrases that should stay under a verb meaning.

Do not create duplicate meaning groups if the same or a very similar idea already exists in `nce2.md`.

## Typical sentence patterns rules
Use the special top-level category `Typical Sentence Patterns` for sentence structures such as `so...that`, `not only...but also`, and similar reusable patterns.

In that section:
- group entries by the pattern itself
- attach one typical lesson sentence to each pattern
- always append the lesson label at the end of the example

If a pattern already exists in `nce2.md`, add the new lesson sentence under that existing pattern instead of creating a duplicate pattern entry.

## Confirmation rules
Before writing, print the cleaned lesson title and cleaned lesson text once in the chat window.

Do not print one plain copy and then a second highlighted copy. Show only one cleaned version, with the extracted items already highlighted inside it.

Do not show ignored items in the display step. They should be silently skipped because `ignore.md` already acts as a manual exclusion list.

If highlighted items come from `preferred.md`, be especially careful not to omit them from the highlighted display or the written result.

After showing the cleaned lesson text with the extracted items directly highlighted inside it, write those collected items into `nce2.md` immediately.

Use this interaction style:
- print the cleaned lesson title and cleaned lesson text once, with the extracted words, expressions, phrases, and sentence patterns already highlighted inside that same text
- prefer actual colored inline highlighting with strong contrast
- if the chat renderer supports it, prefer explicit inline HTML highlighting such as `<span style="background-color:#ffcc80;color:#111;padding:0 2px;">word</span>`
- if colored inline highlighting does not render reliably, fall back to a clearly visible non-color marker style inside the text
- prefer a highlighting style that remains readable on a dark theme
- then write the collected result into `nce2.md` immediately after showing that highlighted text

Do not rely on plain `**bold**` text alone as the first-choice highlighting method. Use it only as part of a fallback style if color rendering is unavailable.

Do not wait for user confirmation before writing the extracted result into `nce2.md`. If the user wants to fine-tune a specific item later, they can edit `nce2.md` directly after the generated content is written.

## Merge rules
When updating `nce2.md`:
- preserve the existing collection structure and wording style where possible
- append new categories only when approved
- add new words under the correct category
- add new meanings under the existing word instead of duplicating the word
- add verb phrase examples under the relevant verb meaning instead of creating a phrase-only branch
- merge singular and plural noun forms into one noun entry
- merge adjective base, comparative, and superlative forms into one adjective entry
- allow `more` and `most` to appear as separate entries when they carry useful independent usage
- add regular `-ly` adverbs to the related adjective entry when that rule applies
- if the related adjective entry is missing, create a new adjective entry using the base form without `-ly` when that base form is clear
- add useful near-synonym expressions to `Near-Synonyms Or Phrases` under the correct similar-meaning group
- add useful structures to `Typical Sentence Patterns` under the correct pattern heading
- add a new example only if it is not a duplicate of an existing one
- keep lesson labels in the format `(Lx)`

If the current lesson adds a better example to an existing meaning, append it rather than overwriting earlier lessons unless the user explicitly asks for cleanup.

Write only collected vocabulary, phrase, and pattern content into `nce2.md`. Do not write collection rules, file-purpose notes, merge rules, or other instructional text into that file.

## Markdown format
Use this hierarchy in `nce2.md`:

```md
# New Concept English 2 Notes

## Verbs
- **go**
  - Meaning: leave for a place
    - Example: I went to the station early in the morning. (L1)
  - Meaning: return
    - Example: He went back to the hotel. (L2)

## Adjectives
- **late**
  - Meaning: not on time
    - Example: We were late for the train. (L2)

## Conjunctions
- **while**
  - Meaning: during the time that
    - Example: He listened to the radio while he drove home. (L4)

## Near-Synonyms Or Phrases
- Meaning: a large quantity
  - Expression: **lots of**
    - Example: There were lots of people in the street. (L5)
  - Expression: **a great many of**
    - Example: A great many of them were waiting outside. (L6)

## Typical Sentence Patterns
- **so...that**
  - Example: He was so tired that he fell asleep at once. (L7)
- **not only...but also**
  - Example: She is not only clever but also hardworking. (L8)
```

Preferred category order:
1. `Verbs`
2. `Adjectives`
3. `Prepositions`
4. `Adverbs`
5. `Conjunctions`
6. `Nouns`
7. `Near-Synonyms Or Phrases`
8. `Typical Sentence Patterns`
9. other approved categories

## Writing behavior
- Edit the project root file `nce2.md`.
- Read the project root file `ignore.md` before proposing updates.
- Read the project root file `preferred.md` before proposing updates.
- Do not create a second vocabulary file unless the user explicitly asks.
- Keep the file readable for repeated long-term accumulation.
- Use concise labels like `Meaning:` and `Expression:`.
- Keep `nce2.md` as a pure results file. Do not add explanatory notes or collection rules there.

## When information is missing
Ask the user before writing if any of these are missing:
- the lesson number
- the lesson text
- the intended target file when the project uses something other than `nce2.md`

If `ignore.md` is missing, you may proceed with an empty ignore list unless the user wants to create or edit it first.

If `preferred.md` is missing, you may proceed with an empty preferred list unless the user wants to create or edit it first.

## Additional resources
- For edge cases and filtering rules, see [reference.md](reference.md)
- For preview and merge examples, see [examples.md](examples.md)
