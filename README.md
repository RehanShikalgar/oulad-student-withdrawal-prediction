## Dataset Terminology

### Module Codes (`code_module`)
Anonymised identifiers representing individual modules.

Examples: `AAA`, `BBB`, `CCC`, `DDD`, `EEE`, `FFF`, `GGG`.

### Presentation Codes (`code_presentation`)
Identify when a module was offered.

| Code | Meaning |
|---|---|
| B | February presentation |
| J | October presentation |

Examples: `2013B`, `2013J`, `2014B`, `2014J`.

### Assessment Types (`assessment_type`)

| Abbreviation | Full Form | Description |
|---|---|---|
| TMA | Tutor-Marked Assessment | Assignment assessed by a tutor |
| CMA | Computer-Marked Assessment | Assessment automatically marked by a computer |
| Exam | Examination | Formal course examination |

### Other Important Columns

| Column | Meaning |
|---|---|
| `id_assessment` | Unique assessment identifier |
| `date` | Scheduled assessment date, measured in days from the start of the presentation |
| `weight` | Percentage contribution of an assessment to the final course grade |

**Note:** A weight of 0 indicates that the assessment does not contribute to the final weighted course grade.