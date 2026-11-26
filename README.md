# gsj-weekly

Data feed for a personal iPhone app that shows a weekly review of new
Global Spine Journal articles.

- `feed.json` holds every reviewed week. A scheduled task adds the new week each Sunday.
- The app reads it from
  `https://raw.githubusercontent.com/JanG135219/gsj-weekly/main/feed.json`

The summaries and quality ratings are written by Claude as a personal reading aid.
They are not affiliated with Global Spine Journal, AO Spine or Sage, and they do not
replace the original articles. Figures are linked from their open-access source and
remain under the licence stated in each credit line.

## Format

```json
{
  "weeks": [
    { "id": "2026-11-22", "from": "2026-11-15", "to": "2026-11-22", "note": "" }
  ],
  "articles": [
    {
      "id": "10.1177-21925682261509583",
      "week": "2026-11-22",
      "title": "Original article title",
      "url": "https://…",
      "firstAuthor": "Kawabata A",
      "studyType": "Retrospective cohort",
      "topic": "deformity",
      "published": "2026-11-17",
      "basis": "fulltext",
      "pick": true,
      "pickReason": "One sentence.",
      "summary": "Question, method and key result in two to three sentences.",
      "keyNumber": "16.8%",
      "keyNumberCaption": "what the number means",
      "evidenceLevel": "III",
      "quality": "B",
      "qualityNotes": [
        { "label": "Confounding", "value": "Moderate", "tone": "warn" }
      ],
      "strengths": ["…"],
      "weaknesses": ["…"],
      "figure": { "url": "https://…", "caption": "…", "credit": "Authors, journal, year, licence." }
    }
  ]
}
```

- `id`: the DOI with `/` replaced by `-`
- `week`: the `id` of the week the article was reviewed in
- `topic`: `deformity`, `degenerative`, `trauma`, `tumor`, `infection`, `technique`, `basic` or `other`
- `basis`: `fulltext`, `abstract`, `pending` or `listed` (title only, not read)
- `tone`: `good`, `warn` or `bad`
- Only `id`, `week` and `title` are required for an article.
