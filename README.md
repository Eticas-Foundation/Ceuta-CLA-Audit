# Community-Led Audit: Hate Speech on X and TikTok

**Eticas Foundation** | Community-led audit
**Community partner:** Institut de les Desigualtats (Barcelona), with research by Miquel Ramos and his team
**Status:** In progress. The full report covering all three cases is in preparation. This repository is its data annex.

---

## Overview

This audit asks how much of online hate is the work of people and how much is the work of platforms. The Institut de les Desigualtats chose the cases, the actors and the vocabulary. Eticas Foundation measured what X and TikTok did with them.

| Case | Platforms | Period | Kind of hate |
|---|---|---|---|
| Southport | X | Summer 2024 | Acute, one event |
| Ceuta | TikTok and X | Summer 2026 | Acute, one event |
| "Gender ideology" | TikTok and X | January to June 2026 | Chronic, no event |

---

## What this repository holds

This repository holds the data a reader needs to check our analysis or build on it. It does not hold the analysis itself. The report is published by Eticas Foundation.

```
.
├── southport/
│   └── codebook.md          # What each code means, and the exact prompts given to the model
│
├── ceuta/
│   ├── codebook.md          # What each code means, and the exact prompts given to the model
│   ├── tables/              # Aggregate tables behind the Ceuta figures
│   └── README.md            # What each table holds, and its license
│
└── gender-ideology/
    └── codebook.md          # What each code means, and the exact prompts given to the model
```

---

## How the coding was done

A language model read every item and gave it one of three codes: clearly hateful, borderline or not hateful. Claude Sonnet 5.5 coded Southport. Claude Haiku 5.5 coded Ceuta and the gender case. Each codebook gives the definitions and the prompts word for word.

Members of the Eticas team then reviewed samples from each case by hand in December 2026, without seeing the model's answer. The full report gives the results of that review beside every headline figure.

---

## What is not here, and why

The row-level files (one row per video, post, comment or account) are **not published**. They are personal data. Each video or post ID leads back to an account, captions and transcripts are their authors' words, and commenters are private people, some of them minors. TikTok's and X's terms also restrict redistributing their content.

Researchers who need row-level data for a specific question can contact Eticas Foundation.

---

## License

The codebooks and tables are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The attribution of the Ceuta tables is in `ceuta/README.md`; for the rest: *Eticas Foundation*.

The codes are a language model's first pass. Do not attribute hate to a named or identifiable account on the strength of these codes alone.
