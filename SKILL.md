---
name: MCQ Generator from Text Passages
description: |
  Generate multiple-choice questions from any English text passage using
  NLP keyword extraction, sentence mapping, and WordNet-based distractor
  generation. Based on the Kunal-Varma/MCQ-generator-using-AI pipeline.
original_repo: Kunal-Varma/MCQ-generator-using-AI
original_author: Kunal Varma
original_url: https://github.com/Kunal-Varma/MCQ-generator-using-AI
conformed_by: socialistic.ai
conformed_at: 2026-06-18
---

# MCQ Generator from Text Passages

Source: https://github.com/Kunal-Varma/MCQ-generator-using-AI
Discovered via: https://www.geeksforgeeks.org/artificial-intelligence/best-artificial-intelligence-project-ideas/

Automatically generate fill-in-the-blank multiple-choice questions from
English prose. Designed for educators and students who need to create
self-assessment quizzes from textbook passages, lecture notes, or study
material without writing questions by hand.

## What It Does

Given an English text passage, this skill:

1. **Extracts keywords** — identifies proper nouns and important terms from
   the passage using NLP tokenization and part-of-speech tagging.
2. **Maps keywords to sentences** — finds the most relevant sentence for
   each keyword to use as the question stem.
3. **Generates question stems** — replaces the target keyword with a blank
   to form a fill-in-the-blank question.
4. **Creates distractors** — uses WordNet hypernym/hyponym hierarchies and
   ConceptNet relationships to generate three plausible but incorrect answer
   options for each question.
5. **Returns MCQs** — outputs numbered questions with four choices (A-D),
   one correct answer and three distractors.

## Inputs

| Input | Required | Description |
|---|---|---|
| `source_text` | yes | English text passage to generate MCQs from. Can be a paragraph, article excerpt, textbook section, or study notes. |
| `num_questions` | no | How many MCQs to generate (default: all extractable keywords). |

## Workflow

1. **Paste or upload** the study text you want to generate questions from.
2. **Optionally specify** how many questions you want.
3. **Receive** a set of fill-in-the-blank MCQs with four options each.

### Example Prompts

- "Generate MCQs from this biology chapter about cell division"
- "Create 10 fill-in-the-blank questions from these history notes"
- "Make a quiz from this paragraph about machine learning algorithms"

## Output Contract

Return numbered MCQs in this format:

```
Q1. The _______ is the powerhouse of the cell.
    A) Ribosome
    B) Mitochondria  ✓
    C) Nucleus
    D) Golgi apparatus

Q2. ...
```

Each question includes:
- A sentence from the source with one keyword blanked out
- Four options (A-D) with one correct answer marked
- Distractors sourced from WordNet/ConceptNet semantic relationships

## Technique Details

- **Keyword extraction**: spaCy/NLTK POS tagging to identify NNP (proper
  nouns) and salient NN (common nouns)
- **Sentence selection**: TF-IDF or positional heuristics to pick the best
  sentence per keyword
- **Distractor generation**: WordNet hypernym tree traversal to find sibling
  concepts; ConceptNet RelatedTo/IsA edges as fallback
- **Summarization**: Optional transformer-based summarization to condense
  long passages before extraction

## Limitations

- English text only
- Works best on factual, declarative prose (textbooks, encyclopedias,
  lecture notes)
- Distractor quality depends on WordNet/ConceptNet coverage of the domain
- Very short passages may yield few or no extractable keywords

## References

- [Kunal-Varma/MCQ-generator-using-AI](https://github.com/Kunal-Varma/MCQ-generator-using-AI)
- [WordNet](https://wordnet.princeton.edu/)
- [ConceptNet](https://conceptnet.io/)
