# JAMB UTME Study Notes

A collection of syllabus-aligned study notes for candidates preparing for the Unified Tertiary Matriculation Examination (UTME).

## Repository contents

- `subjects/` contains the subject study-note files.
- `manifest.json` lists the subjects and records repository metadata.
- Subject files contain topic-based notes rather than question-and-answer flashcards.

The repository currently covers 25 subject entries. Consult the current JAMB syllabus before each examination cycle because the Board may revise syllabus details or prescribed reading texts.

## Data formats

Most subject files use a flat JSON array. Each topic contains a subject name, a topic title and a numbered list of notes:

```json
[
  {
    "subject": "Physics",
    "topic": "Measurements and Units",
    "cards": [
      { "card": 1, "note": "A complete study-note paragraph..." }
    ]
  }
]
```

Geography and History use a section-based structure: each subject contains sections, and each section contains its topics and numbered notes. Consumers of these files should support both formats.

Notes are numbered from 1 within each topic. The intended standard for newly prepared topics is 20 distinct, useful notes. Existing subject files should be checked individually before assuming every legacy topic has the same number.

## Syllabus source and accuracy

The primary reference is the JAMB Integrated Brochure and Syllabus System (IBASS):

- https://ibass.jamb.gov.ng/
- Use of English syllabus: https://ibass.jamb.gov.ng/assets/uploads/Use-of-English.pdf

The official JAMB syllabus takes priority over this repository if a syllabus is revised. Notes are explanatory study material and should be checked against the current syllabus and prescribed texts; they are not a substitute for reading the official materials.

## Study-note principles

- Explain concepts clearly and accurately.
- Cover the examinable syllabus areas, including important subtopics and objectives.
- Use subject-specific examples and terminology.
- Avoid repeated, empty or generic filler notes.
- Keep notes as learning material, not front-and-back question/answer cards.

## Maintenance

When adding or revising a subject, validate the JSON, topic names, note numbering, topic coverage and factual accuracy. Update this README or the manifest whenever the repository structure or subject inventory changes.
