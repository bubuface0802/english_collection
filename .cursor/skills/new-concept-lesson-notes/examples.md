# Examples

## Example prompt

```text
Use the new-concept-lesson-notes skill.

Lesson: 2
Text:
It was Sunday. I never get up early on Sundays. I sometimes stay in bed until lunchtime...
```

## Example ignore list

Project root `ignore.md`:

```md
# Ignore list

nice
dog
lots of trouble
```

## Example batch preview

```md
Pending updates for `nce2.md`

- new word in `Verbs`: `get`
  - new meaning: rise from bed
    - Example: I never get up early on Sundays. (L2)
    - Supporting verb-phrase example: I never get up early on Sundays. (L2)

- new word in `Adjectives`: `early`
  - new meaning: before the usual time
    - Example: I never get up early on Sundays. (L2)

- new word in `Conjunctions`: `while`
  - new meaning: during the time that
    - Example: He listened to the radio while he drove home. (L4)

- new near-synonym group in `Near-Synonyms Or Phrases`: `a large quantity`
  - new expression: `lots of`
    - Example: There were lots of people in the street. (L5)
  - new expression: `a great many of`
    - Example: A great many of them were waiting outside. (L6)

- new sentence pattern in `Typical Sentence Patterns`: `so...that`
  - Example: He was so tired that he fell asleep at once. (L7)

- new sentence pattern in `Typical Sentence Patterns`: `not only...but also`
  - Example: She is not only clever but also hardworking. (L8)

- new interrogative adverb usage: `when`
  - new meaning: asking about time at the start of a question
    - Example: When did you arrive here? (L9)
```

Items already listed in `ignore.md` should not appear in this preview.

## Example rejection flow

If the user says the `while` item should not stay in `Conjunctions`, ask a follow-up like this:

```text
How should `while` be handled?
1. discard
2. new-category
3. existing-category
```

If the user chooses `existing-category`, ask for the target `Category name`, for example:

```text
Please provide the target Category name.
Existing options in `nce2.md`:
- Verbs
- Adjectives
- Prepositions
- Adverbs
- Conjunctions
- Nouns
- Near-Synonyms Or Phrases
- Typical Sentence Patterns
```

## Example merged result

```md
# New Concept English 2 Notes

## Verbs
- **get**
  - Meaning: rise from bed
    - Example: I never get up early on Sundays. (L2)
    - Supporting verb-phrase example: I never get up early on Sundays. (L2)

## Adjectives
- **early**
  - Meaning: before the usual time
    - Example: I never get up early on Sundays. (L2)

## Conjunctions
- **while**
  - Meaning: during the time that
    - Example: He listened to the radio while he drove home. (L4)

## Near-Synonyms Or Phrases
- Meaning: a large quantity
  - Expression: lots of
    - Example: There were lots of people in the street. (L5)
  - Expression: a great many of
    - Example: A great many of them were waiting outside. (L6)

## Typical Sentence Patterns
- **so...that**
  - Example: He was so tired that he fell asleep at once. (L7)
- **not only...but also**
  - Example: She is not only clever but also hardworking. (L8)

## Nouns
- **child**
  - Meaning: a young person
    - Example: The child was waiting outside. (L8)
    - Example: The children were waiting outside. (L9)

- **small**
  - Meaning: not large
    - Example: This room is small. (L10)
    - Example: That room is smaller. (L11)
    - Example: It is the smallest room in the house. (L12)
```
