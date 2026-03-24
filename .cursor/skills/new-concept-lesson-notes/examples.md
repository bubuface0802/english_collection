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

## Example confirmation flow

```md
Cleaned lesson text:

Lesson title: A Private Conversation

Last week I went to the theatre. I had a very good seat. The play was very interesting. I did not enjoy it. A young man and a young woman were sitting behind me. They were talking loudly. I got very angry. I could not hear the actors. I turned round. I looked at the man and the woman angrily. They did not pay any attention. In the end, I could not bear it. I turned round again. '**Could you please stop talking?**' I said **angrily**. '**It's none of your business**,' the young man said **rudely**. '**This is a private conversation**!'
```

Candidate items are highlighted directly inside the cleaned lesson text.

Items already listed in `ignore.md` should not appear in this confirmation flow.

After showing the cleaned lesson text, ask for additions like this:

```text
Do you want me to extract any additional items besides the highlighted ones?
```

If the user adds extra items, include them together with the highlighted items before writing `nce2.md`.

## Example final write

After the user confirms the highlighted items and any added items, write the combined result into `nce2.md`, for example:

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

## Nouns
- **child**
  - Meaning: a young person
    - Example: The child was waiting outside. (L8)
    - Example: The children were waiting outside. (L9)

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
```
