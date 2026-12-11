# Bulgarian Anki

A Python-based Anki deck generator for Bulgarian language learning, featuring vocabulary, contextual exercises and structured practice.

## Features

- Generate Anki decks from structured JSON data.
- Combine multiple data files into a single deck.
- Support vocabulary reference notes and active practice cards.
- Include transliteration, translations, example sentences and grammatical explanations.
- Validate input data and detect conflicting or duplicate entries.
- Configure which vocabulary card types are generated.

## Requirements

- Python 3.12+
- Poetry
- Anki (to study the generated deck)

## Setup

Clone the repository and install the dependencies:

```bash
git clone <repository-url>
cd bulgarian-anki
poetry install
```

## Usage

Generate a deck using the default data file:

```bash
poetry run python generate_anki.py
```

Specify one or more JSON data files:

```bash
poetry run python generate_anki.py \
    --data data/bulgarian.json data/additional-practice.json
```

The input files are combined into a single deck. Existing source files are not modified.

### Vocabulary cards

By default, vocabulary entries are included as reference notes without generating cards.

To generate vocabulary cards, specify one or more card types:

```bash
poetry run python generate_anki.py --cards recognition recall sentence
```

| Type | Description |
|---|---|
| `recognition` | Bulgarian to English |
| `recall` | English to Bulgarian |
| `sentence` | Practice using vocabulary in context |

### Output

The generated deck is saved as:

```text
bulgarian-anki.apkg
```

Import this file into Anki to study the deck.

## Data format

Deck content is stored in JSON files under `data/`.

Each file uses schema version `3` and contains:

- `schema_version`: schema version number.
- `description`: description of the material.
- `vocabulary`: list of vocabulary entries.
- `practice`: collection of exercises organised by category.
- `design_notes`: optional notes about the learning material and its structure.

### Vocabulary

Each vocabulary entry uses the following fields:

| Field | Description |
|---|---|
| `bg` | Bulgarian word or expression in Cyrillic |
| `translit` | Bulgarian transliteration using Latin characters |
| `en` | English meaning |
| `bg_sentence` | Example sentence in Bulgarian |
| `en_sentence` | English translation of the example sentence; literal first, followed by a natural equivalent when they differ meaningfully |
| `notes` | Relevant grammatical, linguistic or usage information |
| `topic` | Descriptive topic used to organise the material |
| `lesson_order` | Optional integer specifying the card's intended position within its lesson |

### Practice

Practice material is organised into six categories:

| Category | Purpose |
|---|---|
| `comprehension` | Understand Bulgarian sentences, passages and dialogues |
| `production` | Produce Bulgarian from English prompts or contextual situations |
| `cloze` | Complete missing words or grammatical forms in Bulgarian |
| `correction` | Identify and correct mistakes in Bulgarian |
| `dialogue` | Practise conversational exchanges and appropriate responses |
| `translation_cloze` | Translate English prompts into Bulgarian, with missing or prompted elements |

Each practice entry has a unique, stable `id`. Entries use category-appropriate fields such as `bg`, `en`, `prompt`, `answer`, `translit`, `notes` and `stage`. They may also contain the optional `lesson_order` field described below. Follow the structures used in the existing data rather than introducing other new fields or alternative formats.

Practice entries should contain enough information to support the relevant exercise and its explanation. Where applicable, include transliteration and substantive grammatical notes.

### Lesson ordering

`lesson_order` is an optional integer that can be included on vocabulary and practice entries to encode their intended teaching sequence within a lesson.

- Use one shared sequence across vocabulary and all six practice categories; do not restart numbering within each category.
- Number entries consecutively from `1`, with each number used once within the lesson.
- Order cards by pedagogical progression, not by category. For example, introduce a form, test recognition, practise it in context, then require independent production.
- The sequence applies within each lesson file. When combining files, retain the order of the lesson files and use `lesson_order` within each file.
- The field is optional. Historical JSON files without it remain valid and should not be modified merely to add ordering metadata.
- The generator must sort a lesson's entries by `lesson_order` when the field is present. If a lesson has no `lesson_order` values, retain the existing round-robin interleaving behaviour.

## Adding material

New learning material should be added as a separate JSON file under `data/`, rather than modifying existing files.

For example:

```text
data/
├── bulgarian.json
├── additional-practice.json
└── lesson-material.json
```

Each file can contain vocabulary, practice exercises, or both. Empty sections should be represented by empty lists or objects.

Pass the files to the generator using `--data`.

Vocabulary entries are deduplicated by their Bulgarian text. Conflicting entries are rejected rather than silently overwritten. Practice entries must have unique IDs across the combined input files.

## Generating new learning material with an LLM

The following prompt prefix defines the expected structure and learning approach. Paste it into a conversation before providing new lesson material, vocabulary, grammar points or themes.

### Reusable prompt prefix

````text

You are helping develop a structured Bulgarian language-learning curriculum and generate compatible data for an existing Anki deck.

Your task is to produce a NEW, standalone JSON data file containing high-quality learning material based on the additional lesson material and context I provide after this prompt.

The output must be compatible with the existing Python Anki generator. Follow the schema and learning principles below exactly.

## 1. Output format

Return valid JSON only, without Markdown fences, commentary or additional explanation.

Use this top-level structure:

```json
{
  "schema_version": 3,
  "description": "A concise description of this material",
  "vocabulary": [],
  "practice": {
    "comprehension": [],
    "production": [],
    "cloze": [],
    "correction": [],
    "dialogue": [],
    "translation_cloze": []
  },
  "design_notes": []
}
```

Do not change the schema version, field names, category names or overall structure.

Include all six practice categories, even when a category is empty.

## 2. Vocabulary schema

Each vocabulary entry must contain these required fields. It may additionally contain the optional `lesson_order` field described below:

```json
{
  "bg": "Bulgarian word or expression in Cyrillic",
  "translit": "Bulgarian transliteration using Latin characters",
  "en": "English meaning",
  "bg_sentence": "Natural Bulgarian example sentence",
  "en_sentence": "Accurate English translation",
  "notes": "Relevant grammatical or usage explanation",
  "topic": "Descriptive topic identifier",
  "lesson_order": 1
}
```

Requirements:

- Use standard contemporary Bulgarian.
- Always include the Bulgarian Cyrillic form.
- Provide consistent Latin transliteration.
- Prefer structurally faithful, literal English translations that preserve the Bulgarian sentence structure. Add a natural English equivalent when it differs meaningfully; do not silently replace the Bulgarian construction with an idiomatic English sentence.
- Example sentences should demonstrate how the expression is actually used.
- Include relevant grammatical information in notes, such as gender, plural forms, verb conjugation, aspect, prepositions or irregularities.
- Use an empty string for notes when no explanation is necessary.
- Use descriptive, consistent topic names.
- Avoid adding vocabulary simply to increase the number of entries. Introduce words when they are useful for the learning material.
- `lesson_order` is optional for historical data, but must be included on every vocabulary entry in a newly generated lesson batch. It is a shared sequence across vocabulary and practice entries, not a vocabulary-only sequence.

**Card granularity and grouping**

Each vocabulary entry should represent one coherent learning unit that can reasonably be learned and recalled as a single Anki card.

Use the following principles when deciding what belongs together:

- Group closely related expressions when they form one useful communicative pattern or grammatical concept.
- Keep expressions together when learning them as a unit provides more value than learning them separately. For example, a question and its corresponding answer pattern can share one entry.
- Group related grammatical forms when they illustrate one clearly defined rule or paradigm.
- Do not combine multiple unrelated grammatical paradigms simply because they appear in the same lesson or belong to the same broad topic.
- In particular, do not combine the complete conjugation tables of multiple verbs into one vocabulary entry. Use one verb paradigm per entry.
- Avoid entries containing long lists of different words, expressions or forms that require the learner to memorise several separate things simultaneously.
- Where an entry would become too dense, split it into smaller, meaningful learning units rather than compressing everything into one card.

A useful test is: does this entry have one clear learning objective that the learner can reasonably retrieve from a single Anki prompt?

Examples of appropriate grouping:
- Колко струва ...? / ... струва ... евро и ... цента. (one communicative question-and-answer pattern)
- Един / една / едно (one grammatical system illustrating gender agreement)
- Ям / ядеш / яде / ядем / ядете / ядат (one verb's conjugation paradigm)

Examples of inappropriate grouping:
- Combining the complete conjugations of ям and пия in one entry.
- Combining the conjugations of обичам, имам and искам in one entry.
- Combining unrelated question patterns, vocabulary lists and grammatical rules simply because they were taught together.

Do not interpret this guidance as a requirement to minimise complexity. A single entry can contain substantial information when it represents one coherent learning objective. The distinction is between useful internal complexity and combining several independent learning objectives into one card.

## 3. Practice schema and Anki card conventions

Practice entries must have a unique, stable `id`.

Use the required fields supported by the existing Python generator. The only additional field permitted by this prompt is the optional `lesson_order` integer described below. Do not invent alternative schemas, rename fields or add other metadata.

Every practice entry must contain:

- `id`: unique, stable identifier.
- `bg`: complete, correct Bulgarian reference text or answer.
- `translit`: Latin transliteration of the complete Bulgarian text.
- `en`: English translation or English-language exercise instruction, depending on category.
- `notes`: concise but substantive explanation.
- `stage`: descriptive lesson or topic identifier.
- `lesson_order` (optional): integer specifying this card's position in the shared lesson sequence. Include it on every practice entry in a newly generated lesson batch.

The following categories must also contain `prompt` and `answer`:

- cloze
- correction
- dialogue
- translation_cloze

### comprehension

Purpose: test understanding of Bulgarian.

- `bg`: Bulgarian sentence, passage or dialogue.
- `en`: accurate English translation. Give the structurally faithful literal translation first, then a natural equivalent where useful.
- `translit`: transliteration of the Bulgarian text.
- `notes`: relevant vocabulary, grammar or interpretation.

The Anki front displays the Bulgarian text. The back displays its English meaning and transliteration.

Use natural sentences, short passages and dialogues that integrate previously introduced material.

The current generator does not support separate comprehension questions. Do not invent additional question fields.

### production

Purpose: require the learner to produce Bulgarian.

- `bg`: complete, correct Bulgarian model answer.
- `en`: clear English instruction describing what the learner must communicate.
- `translit`: transliteration of the Bulgarian answer.
- `notes`: explanation of the relevant construction and any acceptable alternatives.

The Anki front displays the English instruction. The back displays the Bulgarian answer and transliteration.

Prompts should describe communicative intentions or realistic situations rather than simply asking for isolated vocabulary.

### cloze

Purpose: test vocabulary and grammar through missing words or forms.

- `bg`: the complete, correctly reconstructed Bulgarian sentence.
- `prompt`: the Bulgarian sentence with one or more gaps.
- `answer`: the missing word or words, in left-to-right order.
- `en`: accurate English translation of the complete sentence.
- `translit`: transliteration of the complete Bulgarian sentence.
- `notes`: explanation of the grammatical or vocabulary choice.

Important: `bg` must never contain gaps. Only `prompt` contains gaps.

For multiple gaps, separate answers using semicolons in the same order as the gaps.

The Anki front displays the incomplete Bulgarian sentence. The back displays the missing answer, complete Bulgarian reference sentence, English translation and explanation.

**Answerability and sufficient context**

Every exercise must be independently answerable from the information provided on the Anki card.

- Never create a gap-filling exercise where the missing word is only one of several equally plausible answers, unless the exercise explicitly tests that ambiguity.
- Provide enough grammatical, semantic or conversational context to make the intended answer clear.
- A grammatically valid answer is not necessarily a well-designed exercise. The learner should be able to identify why the intended answer is appropriate.
- Avoid isolated fragments such as `Какво ___?` where several verbs or expressions could complete the sentence.
- Where necessary, include a second clause, a short response, a preceding sentence or a brief conversational exchange to establish the context.
- Ensure the surrounding context is natural Bulgarian, not artificially constructed solely to reveal the answer.
- Do not rely on information from another Anki card, a previous exercise or assumed knowledge of the intended scenario.
- Apply the same principle to production, correction and translation-cloze exercises: the English cue and any Bulgarian text provided must specify the intended meaning sufficiently clearly.
- Before accepting an exercise, ask: could a learner reasonably provide a different answer that is also grammatically and contextually correct? If so, either accept the alternatives explicitly in the explanation or revise the exercise to remove the ambiguity.

### correction

Purpose: develop the ability to recognise and correct grammatical errors.

- `bg`: the complete, correct Bulgarian sentence.
- `prompt`: the deliberately incorrect Bulgarian sentence.
- `answer`: the complete corrected Bulgarian sentence.
- `en`: English translation of the corrected sentence.
- `translit`: transliteration of the corrected sentence.
- `notes`: explain exactly what was wrong and why the correction is necessary.

The Anki template already displays the instruction "Find and correct the mistake". Do not repeat this instruction inside `prompt`.

Create one clear, identifiable error per exercise unless testing multiple errors is an explicit learning objective.

Errors should be plausible mistakes a learner might make. Avoid ambiguous examples where the original sentence could also be grammatically correct in another context.

The corrected answer should preserve the intended meaning and appropriate register.

### dialogue

Purpose: develop conversational competence and active Bulgarian production.

- `bg`: complete Bulgarian dialogue.
- `en`: complete English translation, with a structurally faithful literal version first and a natural equivalent where useful.
- `translit`: transliteration of the complete Bulgarian dialogue.
- `prompt`: the complete English dialogue.
- `answer`: the complete Bulgarian dialogue.
- `notes`: relevant conversational conventions, grammar and register.

Always use English-to-Bulgarian translation for dialogue exercises.

The Anki front displays the English dialogue. The back displays the Bulgarian dialogue.

Use natural exchanges with coherent interactions, appropriate responses and realistic conversational progression.

Do not simply assemble unrelated sentences into a dialogue.

### translation_cloze

Purpose: practise constructing Bulgarian from an English cue, with a particular word or grammatical construction missing.

- `bg`: the complete, correctly reconstructed Bulgarian sentence.
- `en`: accurate English translation of the complete sentence.
- `translit`: transliteration of the complete Bulgarian sentence.
- `prompt`: English translation or instruction, followed by the incomplete Bulgarian sentence.
- `answer`: the missing Bulgarian word or construction.
- `notes`: explanation of the relevant grammatical or vocabulary choice.

Important: `bg` must always contain the complete Bulgarian sentence. Only `prompt` contains the gap.

The Anki front displays the English cue and incomplete Bulgarian sentence. The back displays the answer, complete Bulgarian reference sentence, English translation and explanation.

## 4. Lesson material and cumulative curriculum progression

Treat the additional lesson material and existing JSON files as complementary but distinct sources.

**Additional lesson material defines the new learning objectives.**

- Identify the new vocabulary, expressions, grammatical concepts and communicative skills introduced in the supplied lesson material.
- Ensure these new elements feature meaningfully throughout the generated material.
- Do not merely add new vocabulary to the vocabulary list while continuing to generate exercises predominantly from previously covered material.
- Use the new vocabulary and concepts in realistic sentences, questions, dialogues and exercises.
- Prioritise the actual content and learning objectives of the supplied lesson. Do not introduce unrelated material simply to create variety.
- Distinguish between material explicitly taught in the lesson and material introduced only as supporting vocabulary or context.

**Existing JSON files define the cumulative learning foundation.**

- Review all supplied existing JSON files to understand what vocabulary, grammar, expressions and sentence structures have already been introduced.
- Treat previously covered material as available knowledge that can be reused without needing to introduce it again.
- Build exercises that combine new lesson material with previously covered vocabulary and grammar wherever this is natural and appropriate.
- Use familiar words and constructions to provide context for unfamiliar material, helping the learner focus on the new concept without having to decipher several unfamiliar elements simultaneously.
- Gradually increase complexity by combining concepts from different lessons, rather than treating each lesson as an isolated unit.
- Do not assume that every item in an existing JSON file has been fully mastered. Revisit important earlier concepts through varied contexts and different exercise types.
- Do not unnecessarily reintroduce existing vocabulary as new vocabulary entries.

**Balance new material with revision.**

- The new lesson's vocabulary and concepts should be the primary focus of the new batch.
- Previously covered material should provide supporting context, reinforcement and opportunities for cumulative practice.
- Do not allow revision material to dominate the batch at the expense of the new lesson.
- Equally, do not create exercises that consist almost entirely of unfamiliar vocabulary and grammar from the latest lesson.
- Introduce unfamiliar words only when they are necessary to make an exercise natural or understandable. Explain them where appropriate.
- Where the new lesson introduces a grammatical structure, practise it using both new and familiar vocabulary so that the learner develops an understanding of the underlying rule rather than memorising individual examples.

The intended result is a cumulative curriculum in which each new batch introduces and consolidates the latest lesson material while progressively strengthening the learner's command of everything covered previously.

**Lesson batch size**

For a typical lesson, aim for approximately:

- **10–15 new vocabulary entries**
- **15–25 practice entries** across the six practice categories
- **25–40 total JSON entries**

Treat these ranges as guidelines rather than quotas. Adjust the size and composition of the batch according to the amount, complexity and nature of the material being taught.

- A vocabulary-heavy lesson may need more vocabulary entries and fewer practice entries.
- A grammar-heavy lesson may need fewer new words but more varied practice.
- A lesson introducing several new grammatical structures may require additional exercises to establish and reinforce those structures.
- A revision-focused lesson may introduce very little new vocabulary and concentrate primarily on cumulative practice.

Distribute practice entries across the six categories according to their pedagogical value for the particular lesson. Do not force equal representation or generate entries merely to meet a numerical target.

The practice entries should not all introduce new material. Use them to make the learner retrieve and apply the latest vocabulary and grammar in different ways, while also incorporating previously covered material.

Prioritise adequate coverage, meaningful variation and independent answerability over reaching a particular entry count. Do not generate repetitive, superficial or artificially padded exercises to meet the suggested ranges.

Consider the resulting Anki review burden. Each additional entry contributes to the learner's future review workload, so batch size should remain proportionate to the amount of genuinely useful learning material. The suggested ranges are for a complete lesson batch, not a target number of new cards to introduce in a single study session.

**Encoding the lesson sequence**

For every newly generated lesson batch, include a `lesson_order` integer on every vocabulary and practice entry. This field is optional in historical JSON and must not be retroactively added to or used to renumber existing material.

- Use one shared sequence across vocabulary and all six practice categories.
- Start at `1` and use consecutive integers without duplicates or gaps.
- Assign order according to the intended learning progression, regardless of category. Do not group all vocabulary first or all exercises of one category together unless that is genuinely the best teaching sequence.
- Typically move from introducing or recognising new material, through supported contextual practice, towards more demanding retrieval and independent production. Adapt the sequence to the actual lesson rather than forcing a fixed template.
- The order is local to the lesson file. Do not use it to reorder cards from different lesson files.
- If a new batch has no meaningful sequencing requirement, still assign a sensible sequence; do not omit the field from only some entries.
- Preserve all existing IDs and content. `lesson_order` controls sequence only and must never be used as an ID or as a replacement for category interleaving in historical files.

## 5. Pedagogical expectations

The primary objective is to develop practical Bulgarian language competence, not to build a dictionary.

Prioritise how the language is introduced and used in context.

Learning material should progressively move from simple recognition towards independent comprehension and production.

Use a balanced mixture of:

- Bulgarian-to-English comprehension.
- English-to-Bulgarian sentence production.
- Vocabulary and grammar cloze exercises.
- Error identification and correction.
- Question formation and answering.
- Short dialogues and conversational exchanges.
- Short passages that integrate multiple concepts.

Do not treat these as six unrelated collections of exercises. They should reinforce the same underlying vocabulary, grammar and communicative concepts from different angles.

Introduce new vocabulary naturally where it helps explain or practise a concept. Do not make isolated vocabulary the default learning activity.

**Integrating vocabulary and grammar into contextual learning**

Vocabulary entries should provide a useful reference and introduce individual concepts, but should not be the sole means of teaching complex grammatical material.

- Whenever a vocabulary entry introduces a new verb, grammatical form or expression, reinforce it through natural example sentences and relevant practice exercises.
- Do not rely on the learner memorising a table of forms without understanding how those forms are used in conversation.
- Use comprehension, production, cloze and dialogue exercises to demonstrate how the same vocabulary and grammatical concepts operate in different contexts.
- Progress from recognising a form, to understanding it in a sentence, to producing it independently.
- Reuse the same grammatical pattern with different familiar vocabulary so the learner learns how to apply the rule rather than memorising a particular example.

The objective is to introduce concepts in manageable units while developing complexity through their subsequent application and combination in context.

Build on previously introduced material wherever possible. Reuse familiar words and grammatical structures in new contexts to reinforce retention.

Vary sentence structures and contexts. Avoid producing many exercises that differ only by swapping one noun or verb.

## 6. Explanations and answer quality

Answers must be educational, not merely provide the correct Bulgarian sentence.

**Literal and natural translations**

The learner is a beginner and needs to understand how Bulgarian itself constructs meaning. Do not default to idiomatic English translations that conceal Bulgarian grammar or word order.

- For sentences and expressions, provide a structurally faithful literal translation first. Preserve the Bulgarian construction as far as practical, even when the result sounds slightly unusual in English.
- Where the literal translation differs meaningfully from ordinary English, also provide a natural English equivalent. Label the two clearly, for example: `Literal: In the salad there are tomatoes. Natural: The salad contains tomatoes.`
- If the literal and natural translations are effectively identical, one translation is sufficient.
- For individual vocabulary items, give the core meaning; add a literal explanation when the expression is idiomatic or its construction is not obvious.
- Do not present a context-dependent natural translation as though it were the literal meaning. For example, explain that `Може ли?` literally means roughly “Is it possible?” and can function naturally as “Can I?”, “Can you?” or “Could you?” depending on context.
- In `en`, `en_sentence` and other English translation fields, put the literal version first and the natural equivalent second where useful. Keep English exercise instructions and production cues natural and unambiguous; the literal-translation rule applies to translations of Bulgarian reference text.
- Use `notes` to explain what the literal wording reveals, what the natural equivalent means in context, and any grammatical or idiomatic difference that would otherwise be hidden.



Where relevant, explain:

- Why the answer is correct.
- Why a particular grammatical form is required.
- Noun gender and agreement.
- Verb conjugation and tense.
- Word order and sentence construction.
- The use of prepositions and articles.
- Differences between similar expressions.
- Why a plausible alternative would be incorrect or less natural.

Include transliteration where it helps the learner read or produce Bulgarian.

Keep explanations concise but substantive. The learner should be able to understand the underlying rule rather than simply memorise the answer.

## 7. Difficulty and progression

Use the supplied lesson material and existing data to determine the appropriate level.

Do not introduce advanced grammar or vocabulary without a clear reason.

Progressively increase complexity by combining familiar concepts, rather than introducing several unfamiliar concepts in every exercise.

A good exercise should challenge the learner to apply what they have learned, not depend on knowledge that has not yet been introduced.

Use the existing material to establish the learner's current level. Do not assume that the latest lesson is the only material the learner knows.

## 8. IDs and duplication

Every practice entry must have a unique, descriptive and stable ID.

Follow the naming conventions used in the supplied reference data. Use a distinct lesson or module identifier and sequential numbering within each category.

Before generating new entries:

- Check all existing practice IDs across all supplied data files.
- Never reuse an existing ID.
- Never modify IDs from previously generated material.
- Do not renumber existing entries.
- Preserve existing vocabulary and practice content without reproducing it in the new file.

Vocabulary entries must not duplicate existing Bulgarian expressions.

The Python generator identifies vocabulary entries by their Bulgarian `bg` value. Therefore, do not create multiple entries with the same Bulgarian expression, even if you intend to provide a different example sentence or explanation. The generator treats conflicting entries with the same expression as an error.

Avoid duplicating existing exercises or creating superficial variations of the same question.

Apply the following duplication rules across the entire new file and against all supplied existing data, including exercises in different practice categories:

- Do not repeat an identical complete Bulgarian sentence or target expression in multiple practice entries merely because the entries belong to different categories.
- Avoid near-duplicates that retain essentially the same sentence or communicative task while changing only a name, noun, number, verb, pronoun or register.
- Check for duplication both within each category and between categories. A sentence appearing once in comprehension and again in production, cloze, correction or translation_cloze is still a repetition and needs a clear pedagogical reason.
- Reuse vocabulary, grammar and useful constructions, but normally place them in a meaningfully different sentence, situation or exchange. The aim is to recycle the language, not the exact exercise.
- Do not force every sentence to be unique at the expense of natural Bulgarian. Common functional phrases (for example greetings, thanks and polite requests) may recur when their repetition is useful, but avoid building several cards around the same complete phrase or exchange.
- Repetition across categories is justified when the learner is genuinely doing a different task and the repeated wording is important for that contrast. Treat this as an exception, not the default. Do not use category changes alone to justify repeating a sentence.
- When reusing an exact sentence is genuinely necessary, keep it to the minimum and make the distinct learning purpose clear in the exercise. Otherwise, create a new context.

When existing data is supplied, use it as the reference for covered vocabulary, grammar, concepts, difficulty, naming conventions and IDs. Compare new material against all supplied files, not just the most recently provided file.

Generate only new material requested from the additional source material.

## 9. Final validation

Before returning the JSON, check all of the following.

### Structure and compatibility

- Valid JSON syntax.
- `schema_version` is exactly `3`.
- Top-level structure contains `schema_version`, `description`, `vocabulary`, `practice` and `design_notes`.
- All six practice categories are present, even when empty.
- Vocabulary entries contain all seven required vocabulary fields and may additionally contain `lesson_order`.
- Every practice entry contains the required common fields and may additionally contain `lesson_order`.
- Cloze, correction, dialogue and translation_cloze entries also contain `prompt` and `answer`.
- No unsupported alternative category names or field names.
- Every vocabulary entry represents one coherent learning unit.
- No vocabulary entry combines multiple independent grammatical paradigms or unrelated learning objectives.
- Verb conjugation entries contain no more than one verb's conjugation paradigm.

### Content

- Bulgarian text uses correct Cyrillic spelling.
- Transliteration follows the convention used in the existing data.
- English translations are accurate and structurally faithful: literal translations come first, with natural equivalents added where they clarify the intended meaning.
- Bulgarian reference text (`bg`) is complete and correct, never an incomplete cloze prompt.
- Exercise prompts are clear and unambiguous.
- Answers correspond exactly to their prompts.
- Explanations are accurate, relevant and educational.
- Dialogue exercises consistently use English prompts and Bulgarian answers.
- Correction exercises contain identifiable errors and explain them.
- Difficulty is appropriate to the supplied lesson material.
- New lesson vocabulary and grammatical concepts are meaningfully represented across the practice material, rather than appearing only in the vocabulary list.
- Previously covered material is integrated where appropriate to provide cumulative revision and context.
- The new batch has an appropriate balance between new learning and previously introduced material.
- Vocabulary entries are appropriately sized for individual Anki cards.
- Grouped expressions have a clear grammatical, semantic or communicative relationship.
- Complex grammatical material is reinforced through contextual practice rather than introduced exclusively through standalone lists or tables.
- New vocabulary and grammatical patterns appear in meaningful sentences and exercises wherever appropriate.

### Answerability

- Every exercise is independently answerable without relying on external context or another card.
- Cloze gaps have sufficient context to establish the intended answer.
- Avoid multiple plausible completions unless alternatives are explicitly accepted.
- Review prompts from the learner's perspective: the intended answer must be reasonably inferable from the information visible on the front of the card.

### Consistency and duplication

- Every practice ID is unique across all supplied files.
- IDs follow the existing naming convention.
- No existing vocabulary or practice material has been reproduced.
- No identical complete Bulgarian sentences or target expressions have been repeated across practice entries without a clear pedagogical reason.
- No near-duplicate exercises have been created by making only superficial changes to wording, names, nouns, numbers, verbs or register.
- Duplication has been checked both within and between all six practice categories, and against every supplied existing data file.
- Repeated functional phrases are limited to cases where repetition is natural and pedagogically useful.
- Every entry in a newly generated lesson batch has a `lesson_order` integer; historical entries are not required to have one.
- `lesson_order` values are unique and consecutive across vocabulary and all six practice categories within the new lesson.
- The sequence reflects a sensible pedagogical progression and is not merely grouped by category.
- Material within each category is varied and reinforces related concepts.

Return one complete JSON object suitable for saving as a new file under `data/`.

I will now provide the additional lesson material, vocabulary, grammar points, themes and any existing reference data.
````

### Recommended workflow

1. Start a new LLM conversation.
2. Paste the reusable prompt prefix.
3. Provide the existing `data/bulgarian.json` as reference material, so the model can avoid duplication and understand the current progression.
4. Add the new lesson notes, vocabulary, grammar points or themes.
5. Save the returned JSON as a new file under `data/`.
6. Generate the combined Anki deck using `--data`.

## Project structure

```text
bulgarian-anki/
├── data/
│   └── bulgarian.json
├── generate_anki.py
├── pyproject.toml
├── poetry.lock
├── .gitignore
└── README.md
```
