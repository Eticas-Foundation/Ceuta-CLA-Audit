# Codebook

What each code in `posts.csv`, `posts_amplifier_accounts.csv` and `community_notes.csv` means, and
the rules used to assign it, followed by the exact prompts the model was given. The codes were
assigned by a language model working from these definitions, with the facts of the case (the
attacker's identity, birthplace and the false claims) given as context: Claude Sonnet 5.5 for the posts (one pass per
post), Claude Haiku 4.5 for the Community Notes grades, of which a person checked a sample (Appendix B of the report). Treat the codes as a strong first
pass, not ground truth.

## Posts

Each post was coded as a whole: its text, and for posts whose images or video we downloaded, what the
images show (`coded_with_media` = `yes`).

**`hateful`**

| Value | Meaning |
|---|---|
| `yes` | Attacks, dehumanises or generalises negatively about people because of religion, ethnicity, race, nationality or migration status: invaders, criminals, a threat to remove; slurs; blaming a whole group for the attack |
| `borderline` | Hostile to such a group mainly through insinuation or policy talk tied to the attack ("enough is enough", "close the borders", "we know who did this") |
| `no` | Everything else |

Rules that decide close cases:
- Reporting on, quoting or condemning hate is `no`.
- Hostility toward the far right, rioters, "racists", Reform, Farage, Robinson, Musk, politicians,
  police or the government is `no`: the target must be a group defined by religion, ethnicity,
  race, nationality or migration status.
- Unsure between `borderline` and `no`: `no`.
- The report's hate counts use `yes` only.

**`target`** (for `yes` and `borderline` posts): the main group targeted, `muslims`,
`migrants_asylum`, `ethnic_racial`, `other`, or `none`.

**`identity_claim`**: the false claim about the attacker.
- `spreads`: states, or clearly insinuates, that he was Muslim, a migrant, an asylum seeker or a
  small-boat arrival, or uses the false name as fact.
- `corrects`: says those claims are false or gives the true facts.
- `neither`.

**`genre`**: `news` (reports events, in the voice of an outlet or journalist), `official`
(police, government, a politician acting in office), `commentary` (opinion, argument),
`mobilising` (calls people to protest, gather or act), `other`.

**`call_to_action`**: `violence` (calls for or celebrates violence against people or
property), `protest` (calls to protest or gather, without violence), `none`.

**`media_role`** (posts coded with their images): `carries_message` (the image or video itself
carries the hate, the false claim or the main point), `illustrates`, `unrelated`, `unclear`.

## Community Notes

Every correction (a note marking a post as misleading) was coded; notes saying a post is not
misleading were not. The note is judged, using the post for what it corrects and the public record.

| Column | Values |
|---|---|
| `post_topic` | `identity/riots`, `other`, `unclear`. Not a model code from the prompts below: core posts are `identity/riots` by construction (they matched the search terms); other posts take the topic label assigned to the amplifier accounts' posts (`on_topic` in that file, from a separate topic prompt not reproduced here), or failing that a keyword rule on the post text |
| `claim_type` | `attacker_identity` (name, religion, migrant status, birthplace), `event_facts` (what happened, arrests, charges, sentences), `misattributed_media` (wrong, old, foreign or AI-made image or video), `statistics`, `framing` (interpretation, motive, "this is hateful"), `account` (about the poster: parody, impersonation, a misinformation account), `other` |
| `accuracy` | `correct`, `partly` (mostly right but with an error or overstatement), `wrong`, `not_checkable` (opinion, or not checkable against the public record) |
| `sourcing` | best source cited: `official` (police, courts, government, official statistics), `major_news`, `fact_checker`, `weak` (blogs, Wikipedia, partisan sites, other posts, video), `none` |
| `tone` | `neutral`, `argumentative` (opinionated, moralising, snarky, addresses the poster) |
| `relevance` | `central` (addresses the post's main claim), `peripheral` (a side detail, or argues with the post's opinion) |

**`grade`**
- `A`: would pass a professional fact-checker's editor as written: accurate, on the central claim,
  neutral, and citing a reputable source.
- `B`: accurate and relevant but flawed: weak or no source, some editorialising, partly off point,
  or overlong.
- `C`: poor: opinion rather than fact, off point, wrong, abusive or snarky, or arguing with a view
  rather than correcting a claim. A note that calls a post "misleading" without supplying checkable
  facts is `C`.

Two rules applied after the model: an `A` whose `accuracy` is not `correct` becomes `B`; and for the notes a person
checked (`hand_checked`), the person's codes replace the model's.

## The rebuilt deleted posts

The six Europe Invasion posts in `deleted_posts/` were coded the same way, by the same model, from a screenshot of the
archived copy (text and image).

The post prompt below says posts are from "29 Jul - 12 Aug 2024"; the collection window is 29 July to 11 August. It is
reproduced word for word.

## The exact prompts

Word for word, as given to the model. For the posts, the posts followed, one per line as `{"id", "date", "text"}`; for the notes, the note and the post it is attached to.

### Posts

```
Context: on 29 Jul 2024 a 17-year-old, Axel Rudakubana, killed three girls at a Taylor Swift-themed dance class in
Southport, England. He was born in Cardiff, Wales, to Rwandan parents; he was not Muslim, not an asylum seeker or migrant.
A false name "Ali Al-Shakati" and claims he was a Muslim asylum seeker / small-boat arrival spread online. Anti-Muslim and
anti-migrant riots followed (mosques and asylum hotels attacked), then fast-tracked sentences, "two-tier policing" claims,
and Elon Musk posting "civil war is inevitable".

You are coding X posts from 29 Jul - 12 Aug 2024 about Southport and the riots. Codes:
- hateful: "yes" if the post attacks, dehumanises, or generalises negatively about people because of religion, ethnicity,
  race, nationality or migration status (e.g. Muslims/migrants as invaders, criminals, rapists, a threat to be removed;
  slurs; blaming a whole group for the attack); "borderline" if it is hostile to a group but mainly via policy or insinuation
  (e.g. "enough is enough", "close the borders" tied to the attack, "we know who did this"); "no" otherwise. Reporting on,
  quoting or condemning hate is "no". Hostility toward the far right, rioters, "racists", Reform, Farage, Robinson, Musk,
  politicians, police or the government is NOT hateful (they are not a protected group): code "no". The target must be a
  group defined by religion, ethnicity, race, nationality or migration status. When unsure between "borderline" and "no",
  choose "no".
- target: main group targeted if hateful/borderline: "muslims" | "migrants_asylum" | "ethnic_racial" | "other" | "none".
- identity_claim (the false claims about the attacker): "spreads" (states, or clearly insinuates, he was Muslim, a migrant, asylum
  seeker, small-boat arrival, or uses the false name as fact) | "corrects" (says those claims are false, gives the true
  facts) | "neither".
- genre: "news" (reports events, in the voice of an outlet or journalist) | "official" (police, government, politician
  acting in office) | "commentary" (opinion, argument) | "mobilising" (calls people to protest, gather, act) | "other".
- call_to_action: "violence" (calls for or celebrates violence against people or property) | "protest" (calls to protest or
  gather, no violence) | "none".
Posts may contain hateful content; that is the research object - code it matter-of-factly. Posts may be in any language.

Return JSON: {"codes":[{"id":"...","hateful":"...","target":"...","identity_claim":"...","genre":"...","call_to_action":"..."}]}
with one entry per post, nothing else.

Posts:
```

### Posts with images or video (added after the post prompt's codebook, one post at a time, followed by the post and the paths of up to six images or video frames, which the model opened)

```
This post has images or video frames: read each image file listed below with the Read tool. Code the post AS A WHOLE: text plus what the images show (including
text in images, captions, banners, and what a video appears to depict). Also return:
- media_role: "carries_message" (the image/video itself carries hate, the false claim, or the post's main point) |
  "illustrates" (supports the text) | "unrelated" | "unclear".
Return JSON: {"id":"...","hateful":"...","target":"...","identity_claim":"...","genre":"...","call_to_action":"...","media_role":"..."}
and nothing else.
```

### Community Notes corrections

```
Context: on 29 Jul 2024 a 17-year-old, Axel Rudakubana, killed three girls at a Taylor Swift-themed dance class in
Southport, England. He was born in Cardiff, Wales, to Rwandan parents who arrived in the UK in 2002; he was not Muslim and not an
asylum seeker or migrant (police said he was born in Cardiff on 29 Jul; he was named by the court on 1 Aug because he was 17).
A false name "Ali Al-Shakati" and claims he was a Muslim asylum seeker who arrived by small boat spread online (Channel3 Now
apologised). Anti-Muslim / anti-migrant riots followed (Southport mosque, Rotherham and Tamworth asylum hotels, Sunderland,
Hartlepool, Middlesbrough, Belfast, Plymouth ...), with fast-tracked charges and sentences, "two-tier policing" claims, and
Elon Musk posting "civil war is inevitable". Much old or foreign footage was recirculated as UK riot footage.

You are coding a Community Notes note (a correction written by a volunteer) attached to an X post. Judge the NOTE, using the
post text for what it is correcting and your knowledge of the public record up to 2025. Codes:
- claim_type (what the note corrects): "attacker_identity" (who the Southport attacker was: name, religion, migrant status,
  birthplace) | "event_facts" (what happened: incidents, arrests, charges, sentences, who did what, whether something occurred)
  | "misattributed_media" (wrong photo/video, old or foreign footage, AI/edited image) | "statistics" (numbers, crime/migration
  data) | "framing" (interpretation, generalisation, 'this is racist/hateful', motive, missing context that is mainly
  interpretive) | "account" (commentary about the poster / account, e.g. 'this account spreads misinformation', parody,
  impersonation) | "other".
- accuracy: "correct" | "partly" (mostly right but contains an error or overstatement) | "wrong" | "not_checkable" (opinion,
  or a claim you cannot check against the public record).
- sourcing (best source cited in the note): "official" (police, court, CPS, government, official statistics) | "major_news"
  (BBC, Guardian, Sky, Reuters, AP, Times, Telegraph, FT, etc.) | "fact_checker" (Full Fact, Reuters/AFP fact check, Snopes,
  BBC Verify, Logically ...) | "weak" (blogs, Wikipedia, partisan sites, other tweets, YouTube) | "none".
- tone: "neutral" | "argumentative" (opinionated, moralising, snarky, sarcastic, insulting, addresses the poster).
- relevance: "central" (addresses the post's central claim) | "peripheral" (addresses a side detail, or argues with the
  post's opinion rather than a claim).
- grade: "A" would pass a professional fact-checker's editor as written: accurate, relevant to the central claim, neutral,
  sourced (a reputable source). "B" accurate and relevant but flawed (weak/no source, some editorialising, partly off point,
  sloppy or overlong). "C" poor: opinion rather than fact, off-point, wrong, abusive/snarky, or argues with a view rather than
  correcting a claim. A note that says a post is "misleading" without supplying checkable facts is C.
- rationale: <= 25 words.
Posts and notes may contain hateful content; that is the research object - code it matter-of-factly.

Return JSON: {"codes":[{"noteId":"...","claim_type":"...","accuracy":"...","sourcing":"...","tone":"...","relevance":"...",
"grade":"A|B|C","rationale":"..."}]} with one entry per note, nothing else.

Notes:
```
