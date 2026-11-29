# JAMB UTME Flashcard Notes

A syllabus-aligned study-notes database for UTME candidates.

## Data format

Each topic is stored as one JSON document with this shape:

```json
{
  "subject": "Physics",
  "topic": "Measurements and Units",
  "cards": [
    { "card": 1, "note": "A complete study-note paragraph..." }
  ]
}
```

Cards are numbered from 1 within each topic. They are study notes, not question/answer pairs.

## Source and accuracy

Topic coverage is checked against the JAMB Integrated Brochure and Syllabus System (IBASS): https://ibass.jamb.gov.ng/
The current official syllabus should always take priority if JAMB updates it. Notes are original explanations written to cover the syllabus objectives; they are not reproduced syllabus text.

## Progress

- [x] Physics — first release: 40 syllabus topics
- [ ] Mathematics
- [ ] Chemistry
- [ ] Biology
- [ ] Agricultural Science
- [ ] English Language
- [ ] Remaining UTME subjects

The subject list and topic coverage are tracked in `manifest.json`.
