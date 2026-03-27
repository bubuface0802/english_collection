# Examples

## Example prompt

```text
Use the new-concept-lesson-notes skill.

Lesson: 2
Text:
It was Sunday. I never get up early on Sundays. I sometimes stay in bed until lunchtime...
```

## Example extraction reminders

- Pay special attention to high-frequency verbs such as `get`, `take`, `go`, and `have`, especially when the lesson shows different meanings.
- Also extract useful words that appear in the lesson's opening question.
- If a word or expression appears in `preferred.md`, treat it as a higher-priority collection target.

## Example ignore list

Project root `ignore.md`:

```md
# Ignore list

nice
dog
lots of trouble
```

## Example preferred list

Project root `preferred.md`:

```md
# Preferred list

get
have
private conversation
```

## Example display and write flow

```md
Cleaned lesson text with highlighted items:

Lesson title: A Private Conversation

Last week I went to the theatre. I had a very good seat. The play was very interesting. I did not enjoy it. A young man and a young woman were sitting behind me. They were talking loudly. I <span style="background-color:#ffcc80;color:#111;padding:0 2px;">got</span> very <span style="background-color:#80cbc4;color:#111;padding:0 2px;">angry</span>. I could not hear the actors. I turned round. I looked at the man and the woman <span style="background-color:#80cbc4;color:#111;padding:0 2px;">angrily</span>. They did not pay any attention. In the end, I could not bear it. I turned round again. '<span style="background-color:#b39ddb;color:#111;padding:0 2px;">Could you please stop talking?</span>' I said <span style="background-color:#80cbc4;color:#111;padding:0 2px;">angrily</span>. '<span style="background-color:#ef9a9a;color:#111;padding:0 2px;">It's none of your business</span>,' the young man said <span style="background-color:#80cbc4;color:#111;padding:0 2px;">rudely</span>. '<span style="background-color:#ef9a9a;color:#111;padding:0 2px;">This is a private conversation</span>!'
```

Candidate items are highlighted directly inside the cleaned lesson text with high-contrast color blocks.

If the chat window does not render colored inline HTML reliably, use a fallback inline marker style in the same single printed text instead of printing a second copy.

Items already listed in `ignore.md` should not appear in this display step.

After showing the cleaned lesson text, write the collected result into `nce2.md` immediately, for example:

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
