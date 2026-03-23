# Reference

## Selection boundary
This skill is designed for a learner around CEFR A2.

## Ignore list
Read `ignore.md` from the project root before collecting candidates.

Rules:
- if a word appears in `ignore.md`, skip it
- if an expression appears in `ignore.md`, skip that full expression
- ignored items do not appear in the pending preview
- `ignore.md` takes precedence over the normal value judgment rules below

Default behavior:
- keep high-value verbs, even if the base word is simple
- keep adjectives and prepositions that carry useful lesson meaning
- keep more complex conjunctions when they add real sentence logic
- keep adverbs when they noticeably change meaning or tone
- keep nouns only when they are not too elementary or when they are important to understanding the lesson
- keep useful near-synonym or phrase groups when two or more expressions share a learnable or closely related meaning
- keep useful sentence patterns such as `so...that` or `not only...but also`

Default exclusions:
- personal pronouns and other very basic pronouns
- extremely basic everyday nouns with little learning value in context
- extremely basic adjectives unless the lesson uses them in a special way
- very simple conjunctions such as `and` and `but`

## Good candidates
- `go` with different destination patterns or meanings
- `take` with object patterns and useful phrases
- `during` when it signals a useful time relation
- `late` when it appears in a memorable context
- `while` when it functions as a meaningful conjunction
- `lots of` and `a great many of` when they can be grouped by similar meaning
- `so...that` and `not only...but also` when they appear as reusable sentence patterns

## Weak candidates
- `I`
- `you`
- `he`
- `she`
- `it`
- `sun`
- `cat`
- `dog`
- `nice`

These are examples, not a closed blacklist. Filter other items at a similar simplicity level unless the lesson gives them clear learning value.

## Category naming
Prefer these category names in the file:
- `Verbs`
- `Adjectives`
- `Prepositions`
- `Adverbs`
- `Conjunctions`
- `Nouns`
- `Near-Synonyms Or Phrases`
- `Typical Sentence Patterns`

Only create another category when the user explicitly approves it or when an existing file already uses it.

## Comparison rules against existing file
Treat an item as existing when:
- the same word already exists under the same category
- the same meaning already exists under that word
- the same or a very similar meaning group already exists under `Near-Synonyms Or Phrases`
- the same expression already exists under that near-synonym group
- the same sentence pattern already exists under `Typical Sentence Patterns`

Treat an item as new when:
- the category does not yet exist
- the word does not yet exist under that category
- the word exists but the lesson shows a distinct meaning
- the lesson introduces a new near-synonym meaning group
- the near-synonym meaning group exists but the lesson adds a new expression under it
- the lesson introduces a new sentence pattern

Treat an item as a new example when:
- the meaning already exists
- the near-synonym expression already exists
- the sentence pattern already exists
- the lesson provides a non-duplicate sentence worth preserving

## Verb handling
For verbs:
- merge different tenses into one entry when the meaning is the same
- do not split entries just because the lesson uses `go`, `went`, or `has gone`
- if a verb phrase appears, attach the example to the relevant verb meaning instead of creating a separate phrase branch

## Noun handling
For nouns:
- merge singular and plural forms into one noun entry when they are the same core word
- do not split entries just because the lesson uses `book` and `books`
- irregular plural forms such as `child` and `children` should still be treated as one noun when they clearly belong to the same word

## Adjective handling
For adjectives:
- merge base, comparative, and superlative forms into one adjective entry when they represent the same core adjective
- do not split entries just because the lesson uses `small`, `smaller`, or `smallest`
- if the lesson uses `more` or `most` with useful independent value, collect `more` or `most` separately

## Adverb handling
For adverbs:
- if the adverb is clearly formed from an adjective with `-ly`, keep it with the adjective by default
- only keep it in `Adverbs` when the user explicitly wants it there or the context strongly requires independent treatment
- pay special attention to interrogative adverb usage at sentence openings, especially `when` and `how`

`what` is not an adverb in every context. Only treat it as a special target when the lesson uses it in a way the user wants collected.

## Conjunction handling
Prefer collecting conjunctions such as:
- `when`
- `while`
- `as`
- `since`

Usually skip:
- `and`
- `but`

## Near-synonyms or phrases handling
Use `Near-Synonyms Or Phrases` for expressions grouped by the same or a similar meaning.

Recommended structure:
- `Meaning: [shared meaning]`
  - `Expression: [expression 1]`
  - `Expression: [expression 2]`

Expressions in this section may come from different lessons. If a new lesson introduces an expression whose meaning matches or is close enough to an existing group, add it to that existing group instead of creating a duplicate one.

Do not move ordinary verb phrases into this section if they belong under a verb meaning.

## Typical sentence patterns handling
Use `Typical Sentence Patterns` for reusable structures such as:
- `so...that`
- `not only...but also`

Recommended structure:
- `**pattern**`
  - `Example: ... (Lx)`

If the pattern already exists, append the new lesson sentence under that existing pattern.

## Reassignment behavior
If the user rejects the proposed category for a word:
- `discard`: drop it from the pending update entirely
- `new-category`: create the requested category and place the word there
- `existing-category`: move the pending word into another category already present in `nce2.md`

This reassignment changes only the current pending update. Do not move older entries unless the user explicitly asks for file cleanup.

If the user chooses `existing-category`, ask for the target `Category name` and add the pending content into that category's matching location.

## Example selection
Choose one typical sentence per meaning or expression by default.

A good example sentence should be:
- complete
- easy to understand
- representative of the meaning or expression
- taken directly from the lesson text when possible

Always append the lesson label, for example:
- `Example: He went back to the hotel. (L2)`

## Merge style
When adding to `nce2.md`:
- keep existing entries
- prefer appending over rewriting
- avoid duplicate bullets
- keep indentation and list style consistent
- preserve lesson labels exactly in `(Lx)` format
- keep `Near-Synonyms Or Phrases` as a top-level section rather than mixing it into a part-of-speech category
- keep `Typical Sentence Patterns` as a top-level section rather than mixing it into a part-of-speech category
- do not add anything that appears in `ignore.md`
