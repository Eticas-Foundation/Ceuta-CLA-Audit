# Ceuta: codebook and aggregate tables

TikTok videos and X posts that name Ceuta, posted from July to September 2026.

- `codebook.md` gives what each code means and the exact prompts given to the model.
- `tables/` holds the aggregate tables behind the Ceuta figures.

## Aggregate tables (`tables/`)

| File | What it holds |
|---|---|
| `ct_comments_region.csv` | Where the commenters were: top-level comments under videos posted from Spain and from Morocco, by the commenter's region |
| `ct_coverage.csv` | How much of what search could return the two search routes found, by plays: an order-of-magnitude estimate |
| `ct_daily.csv` | Videos and plays per day, with the coded videos and the clearly hateful ones among them |
| `ct_hate_weekly.csv` | Clearly hateful share of videos and of plays, by week (corpus estimates) |
| `ct_incidents.csv` | The events the clearly hateful videos showed, with videos and plays. An event with a single video is counted under `other` |
| `ct_methods_flow_counts.csv` | The counts the Method section prints |
| `ct_methods_qa.csv` | The method in steps: each step's question, answer and count |
| `ct_reach_share.csv` | Share of videos and of plays by group (news outlets, top creators, small creators, Spain, Morocco, ...) |
| `ct_size_bands.csv` | Plays beyond the follower count, by creator size |
| `ct_size_model.csv` | Plays against the creator's followers, one row per follower band. The coded videos are not a random sample of each band, so their counts are not rates |
| `ct_size_model_fit.csv` | The fitted line of plays on followers (log scale), estimated on the videos one by one |
| `ct_tag_mechanism.csv` | What was measured for an unlinked tag (#menas) and the ordinary form of the same word (#mena) |
| `ct_tagpages.csv` | The one-page tag test of 18 October 2026, as scored for the report |
| `ct_themes.csv` | What the clearly hateful videos said: each theme's share of videos and of plays |
| `ct_topics.csv` | What the Ceuta videos were about: each main topic's share of videos and plays, and the clearly hateful share in it |

"Hateful" in headline counts means the model's `yes` (clearly hateful). `borderline` is reported separately. Plays are not people: TikTok counts replays.

## License

The tables in `tables/` are released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: *Signal4 Analyses for Eticas Foundation*.

The codes are a language model's first pass. Do not attribute hate to a named or identifiable account on the strength of these codes alone.
