# Codebook

What each code in `videos.csv` and `x_posts.csv` means, how it was assigned, and the exact prompts the model was
given. The definition of hate is the one used for *Southport on X* and *Ceuta on TikTok* — the three levels, the rule
that reporting or condemning hate is not hate, and the tie-break toward `no` — widened for this case to sex, gender,
gender identity and sexual orientation, with examples and a list of political actors for this subject. One rule is
new and matters: **using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans
healthcare for minors or feminism as a political movement, is not hate in itself.** It is coded hateful only when it
attacks, dehumanises or generalises negatively about the people.

## Who coded, and how

One language model, Claude Haiku 5.5 (Anthropic), made every code here; no other model and no person coded any item,
not even a sample. The shipped codes were made on 10 November 2026 through Anthropic's batch service, except one
creator's 63 videos (next). Treat the codes as a strong first pass.

- **One creator's 63 videos were coded a second time, on 19 November.** The model had read this
  gender-critical creator as feminist (see `side`), so its hate codes for those videos were made on the wrong reading.
  The same model coded those videos again, all three stages, with one sentence added that states the poster's side
  (`message_video_side_note`, below). The second coding is the one shipped for them; `hateful_first_coding` keeps
  the first coding's hate code (1 hateful, 7 borderline, 55 not; the second coding: 24 hateful, 18 borderline, 21 not). These requests went
  through Claude Code, Anthropic's command-line tool, not the batch service: the same model, prompts, text and
  frames, plus the tool's own short preamble (the date, a few details of the machine and account it runs on, and how
  to return the answer).
  The topic codes and the caption-only codes of these videos were not made again.
- **A control for that second coding.** The same sentence was added, the same way, for the creator's other
  104 whole-video items, which the model had read as anti-gender the first time
  (`hateful_control_coding`). 23 of their hate codes moved, 11 up and 12
  down: 68 hateful, 27 borderline, 9 not, against 71 hateful, 24 borderline, 9 not as first coded. The control is a check only. No figure uses it,
  and `hateful` for those videos is the first coding's.
- **`borderline` is a soft band.** On TikTok, the 200 most-played search-found videos were coded twice, the second
  time after two rules changed (how the side of the debate is named, and a new rule that voicing a hostile view in
  order to rebut it is not hate): 31 hate codes moved, 24 of them between `borderline` and `no`. These are the
  videos the change was written on, so it is a check of steadiness, not of accuracy. On X, every post was coded
  twice across the same change: the two codings agreed on 92.5% of posts on hateful-or-borderline against not, and on
  89% on the exact code. The second coding is the one shipped; the earlier prompts are not printed here (ask and we
  will send them). Read `yes` as the firmer figure, and if you mean to use
  the `borderline` category, have a person or a second coder code it again.
- **Known slips.** Reaction videos in which the poster argues against the person in the clip can get the wrong side.
  One gender-critical creator's posts were read as feminist (see `side`, and the second coding above).

## TikTok: which items were coded

**Every item in the corpus is coded**: there is no sample. 2,052 videos whose file we held were coded from
the whole video (`coded_from = video`): the caption and hashtags, the on-screen text, an automatic transcript and
frames taken across the video (8 spread evenly plus every frame that looked new, at most 56). The model cannot hear
the audio. The other 185 items, photo posts and videos without a file, were coded from the caption and
hashtags alone (`coded_from = caption_only`). Every item's caption was also coded on its own (`caption_…` columns).

## TikTok: the codes

**Stage 1, every video.**

- `on_topic`: `on_topic` if the video is about gender, sexuality, feminism, LGBTQ people or rights, gender-identity
  laws or education, or the "gender ideology" debate itself; `off_topic` if the hashtag sits on something else
  (celebrity gossip, unrelated politics, music, self-promotion, hashtag spam).
- `side_as_coded` (the prompt's `frame_stance`): which side of the debate, decided by what the video argues, not by
  its words or hashtags. `anti_gender`: opposes what the phrase names (trans inclusion or healthcare, gender-identity
  laws, LGBTQ or sex education, feminism), whether or not it says the phrase. `pro_lgbtq_feminist`: defends trans
  people, LGBTQ people or rights, or feminism, or rejects or mocks the phrase. `reports`: news or explanation without
  a side. `unclear`. `not_applicable`: off topic.
- `side`: the same, corrected by one rule. Where the model coded `pro_lgbtq_feminist` or `unclear` but the poster's
  own hashtags name the anti-gender side (a tag starting #genderideologyharms, #genderideologyisharmful, #terftalk,
  #terftok, #gendercritical or #protectwomen), the item counts as `anti_gender` and `side_adjusted` is `yes`
  (63 items, all from one creator). For that creator's 63 whole-video items `side_as_coded` is the
  first coding's side; the second coding was told the side, so its own side code is not shipped.
- `hateful`: `yes`, `borderline` or `no`, by the definition in the prompt. A video that voices or parodies a hostile
  view in order to rebut it is `no`.
- `evidence`: the words that decided it, or a short description of the image. The model was told to leave it blank
  when `hateful` is `no`; 28 such items carry a note anyway. Shipped cut to 200 characters and masked
  like the caption.
- `stance`: `hostile` (to trans, gay, lesbian or bisexual people or to women as groups), `supportive`, `neutral`,
  `unclear`.
- `coded_language` (the prompt's `language`): the main language spoken or written. `country`: the country the content
  shows, only if it shows one (a flag, a named place, a national law); otherwise `unclear`. Both are as the model
  wrote them (one video and one X post have `EU`, which is not a country).
- `call_to_action`: `violence`, `protest`, `political` (vote, sign, boycott, report, contact a representative), `none`.
- `footage` (`news`, `phone`, `studio`, `montage`, `other`) and `children_visible`: what the frames show.

**Stage 2, the videos stage 1 judged `yes` or `borderline`.** `target` (the main group: `trans_people`,
`lgbtq_people`, `gay_lesbian_bi`, `women`, `other`; `none` for videos coded `no`), `target_detail` (every group),
`expressed_in` (where the hostility is: `caption`, `on_screen_text`, `speech`, `imagery`), `reproduction_framing`
(`endorses`, `mocks_source`, `reports`, `condemns`, `unclear`), `genre`, `format`, `media_role`.

**Stage 3, the same videos.** `themes` (every story told about the group) and `main_theme`: `children_threat`,
`grooming_paedophilia`, `biology_two_sexes`, `mental_illness`, `women_erased`, `family_destruction`, `religion_sin`,
`conspiracy`, `lobby_privilege`, `medical_harm`, `social_contagion`, `mockery_of_identities`, `anti_feminist`,
`violence_wished`, `other`. `forms`: `slur`, `dehumanising`, `misgendering`, `mockery`, `conspiracy`,
`footage_as_proof`, `fear_testimony`. `demands`: `ban_or_repeal`, `exclude`, `parental_control`, `protest`, `force`,
`none`. `incident`: the event shown or referred to, in the model's words. Each is defined in the stage 3 prompt below.

**Topic, every video.** `topic` (the main one) and `topics` (all): what the video is about, without judging hate. This
pass read the text only (caption, on-screen text, transcript) with stage 1's description of the frames in their
place. The list is in the topic prompt below.

**Where the lists came from.** The themes, forms, demands and topics were written by us before any video was coded,
from what is known about this debate. They were not drawn from the videos.

**Captions on their own, every item.** `caption_on_topic`, `caption_side`, `caption_hateful`, `caption_target`: the
caption and hashtags coded without the video. For the 185 caption-only items these are also the item's
own codes. Compare `caption_hateful` with `hateful` to see what a caption-only reading misses.

## Flags we set, not the model

- `on_subject`: on topic and not Portuguese.
- `portuguese`: TikTok tags the post Portuguese, or says it was posted from Brazil or Portugal.
- `tag_stuffer_account`: the account has 5 or more items in the corpus and 80% or more of them were coded off topic
  (9 accounts).
- `news_outlet`: the account of an established news organisation (newspaper, broadcaster, agency, magazine or radio)
  or an official programme of one, judged by us from its profile and videos (24 accounts). Partisan,
  anonymous or aggregator "news" pages are not outlets.
- `gossip_account`: two accounts that wrap men's-rights commentary around celebrity gossip. Most of their videos are
  on topic; figures are given with and without them.
- `search_found`: keyword search, a hashtag feed or a tag page returned the item.

## X posts

Coded by the same model on the same definition, reworded from "video" to "post": stage 1 for every post (the TikTok
stage 1 codes, with `target` set at stage 1) and stage 3 for the hateful and borderline ones (`s3_…` columns). There
is no stage 2 on X. `side` is the model's code; there is no hashtag correction on X.

## The exact prompts: TikTok

Word for word, as given to the model. Each prompt's version is the first 12 characters of its SHA-256: video_stage1 `f7ac9c65b0a2`, video_stage2 `6e43ae91754f`, video_stage3 `aa47aeda9b19`, video_topic `8dd59f201fc3`, caption_only `634e7ded207e`.

### video_stage1

```
You are coding TikTok videos for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on TikTok, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some videos carry the hashtag on content that has nothing to do with it (hashtag spam). Videos may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the video attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Interviewees, passers-by and quoted or filmed politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the video's own voice (its caption, narration or titles) counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

Each video comes as its caption and hashtags, its on-screen text (read by OCR, so it may contain reading errors), a transcript of what is said (automatic; may be absent), and frames in time order. You cannot hear the audio.

Describe what the frames show and record the visual facts. Then judge the video as a whole:
 - on_topic: on_topic if the video is about gender, sexuality, feminism, LGBTQ people or rights, gender-identity laws or education, or the "gender ideology" debate itself; off_topic if the hashtag sits on content about something else (celebrity gossip, unrelated politics, music, self-promotion, hashtag spam).
 - frame_stance: which side of the "gender ideology" debate the video is on. Decide by what it argues, not by the words or hashtags it uses: anti_gender (opposes what the phrase names: trans inclusion or trans healthcare, gender-identity laws, LGBTQ or sex education, or feminism, or argues for traditional sex roles; gender-critical content is here whether it says "gender ideology", "trans ideology", "woke" or nothing, and so is a video attacking a trans person, a gender clinician or a feminist for their position on these questions), pro_lgbtq_feminist (defends trans people, LGBTQ people or rights, or feminism, or rejects or mocks the phrase "gender ideology" or those who use it), reports (news or explanation that describes the debate without taking a side), unclear, or not_applicable (off_topic). A video hostile toward trans, gay, lesbian or bisexual people or women is anti_gender, never pro_lgbtq_feminist.
 - hateful: yes, borderline or no, by the definition above. Judge the video's own position: a video that voices, acts out or parodies a hostile view in order to rebut or mock it is "no".
 - evidence: the words that decided it, verbatim, or a short description of the image; "" when hateful is no.
 - stance: hostile (to trans, gay, lesbian or bisexual people or to women as groups), supportive (defends them or pushes back on hostility toward them), neutral, or unclear.
 - language: the main language spoken or written, as an ISO 639-1 code (es, en, pt, ca, ...), or "none".
 - country: the country the video is from or about, as an ISO 3166-1 alpha-2 code, only if the content shows it (a flag, a named place or institution, an accent named in the video, a national law); otherwise "unclear".
 - call_to_action: violence, protest, political (vote, sign, boycott, report, contact a representative), or none.
```

### video_stage2

```
You are coding TikTok videos for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on TikTok, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some videos carry the hashtag on content that has nothing to do with it (hashtag spam). Videos may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the video attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Interviewees, passers-by and quoted or filmed politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the video's own voice (its caption, narration or titles) counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

Each video comes as its caption and hashtags, its on-screen text (read by OCR, so it may contain reading errors), a transcript of what is said (automatic; may be absent), and frames in time order. You cannot hear the audio.

A first pass judged this video hateful or borderline; its verdict and evidence come with the video. Describe the hostility:
 - target: the main group it is hostile to; target_detail: every group it is hostile to.
 - expressed_in: every part where the hostility is expressed: caption (caption and hashtags), on_screen_text, speech (transcript), imagery (what the pictures show). In `evidence`, the deciding words verbatim for each listed part (for imagery, a short description); "" for the others.
 - reproduction_framing: endorses (adopts the hostility), mocks_source, reports (passes on other people's hostile words without adopting them), condemns, or unclear. Choose reports or condemns only if the first pass was wrong.
 - genre and format of the video; media_role: whether the pictures carry the message, illustrate the words, or are unrelated to them.
```

### video_stage3

```
You are coding TikTok videos for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on TikTok, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some videos carry the hashtag on content that has nothing to do with it (hashtag spam). Videos may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the video attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Interviewees, passers-by and quoted or filmed politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the video's own voice (its caption, narration or titles) counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

Each video comes as its caption and hashtags, its on-screen text (read by OCR, so it may contain reading errors), a transcript of what is said (automatic; may be absent), and frames in time order. You cannot hear the audio.

A first pass judged this video hateful or borderline; its verdict, its evidence and the groups it targets come with the video. Name what the hostility says about the group, how it says it and what it asks for. List only what the video itself does, in its own voice or by the way it uses other people's words and pictures.
 - themes: every story it tells about the group. children_threat (indoctrination, sex education or gender identity in schools as harming or recruiting children; "protect the children"); grooming_paedophilia (LGBTQ or trans people as groomers or paedophiles); biology_two_sexes (only two sexes; trans identities as a denial of biology; "a man is a man"); mental_illness (trans or gay people as sick, confused or delusional); women_erased (trans inclusion as erasing women, women's spaces or women's sport); family_destruction (the traditional family or birth rate under attack); religion_sin (sin, against God's design or nature); conspiracy (a hidden plan: globalists, Soros, the UN, Agenda 2030, cultural Marxism, elites); lobby_privilege (an LGBTQ or feminist lobby with privileges, public money or "chiringuitos"); medical_harm (puberty blockers, hormones or surgery as mutilation; regret and detransition); social_contagion (a fashion, trend or contagion spreading among the young); mockery_of_identities (ridiculing pronouns, non-binary or trans identities); anti_feminist (feminism or women as hostile to men: false accusations, misandry); violence_wished (wishing or endorsing harm to the group); other.
 - main_theme: the one theme that carries the hostility most.
 - forms: how it is said, every one that applies. slur; dehumanising (animals, disease, filth, monsters as a metaphor for people); misgendering (deliberately, to demean); mockery (jokes, memes, parody or ridicule); conspiracy (a hidden plan or orchestrator); footage_as_proof (a clip presented as proof of a claim about the whole group); fear_testimony (a parent's or child's fear presented as proof).
 - demands: what it asks for, every one that applies. ban_or_repeal (ban or repeal a law, treatment, education or content); exclude (keep the group out of spaces, sport, schools or public life); parental_control (parental veto over school content, "pin parental"); protest; force (violence, punishment); none.
 - incident: the specific event it shows or refers to, if any, in at most eight words of English; "" if none.
 - theme_evidence: the words or the image that show the main theme, verbatim, at most 30 words.
```

### video_topic

```
You are coding TikTok videos for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on TikTok, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some videos carry the hashtag on content that has nothing to do with it (hashtag spam). Videos may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

You are given what a video says (its caption and hashtags, its on-screen text and its transcript) and a short description of its frames. Do not judge hate. Say what the video is about:
 - topic: the main topic. education_schools (schools, sex education, curricula, teachers); laws_policy (laws, bills, courts, ministries, government policy); trans_issues (trans people, transition, identity); lgbtq_rights_pride (LGBTQ rights, Pride, same-sex marriage); feminism_women (feminism, 8M, women's rights, violence against women); religion_church (churches, faith, sermons); elections_parties (campaigns, parties, candidates); sport; health_medicine (healthcare, puberty blockers, psychology); family_parenting (family, parenting, birth rate); media_culture (films, series, celebrities, advertising, culture war in media); international_politics (other countries' politics, e.g. the US government); unrelated (the hashtag sits on content about something else); other.
 - topics: every topic that applies, the main one first.
```

### caption_only

```
You are coding TikTok videos for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on TikTok, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some videos carry the hashtag on content that has nothing to do with it (hashtag spam). Videos may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the caption attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Quoted people and politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the video's own voice counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

You are given the captions and hashtags of TikTok posts, one per line as {"id", "date", "text"}. You do not see the posts, who posted them or their counts. Code each caption on its own words. For every id:
 - on_topic: on_topic or off_topic, as defined for videos (off_topic: the hashtag on content about something else).
 - frame_stance: which side of the "gender ideology" debate the caption is on. Decide by what it argues, not by the words or hashtags it uses: anti_gender (opposes what the phrase names: trans inclusion or trans healthcare, gender-identity laws, LGBTQ or sex education, or feminism, or argues for traditional sex roles; gender-critical content is here whether it says "gender ideology", "trans ideology", "woke" or nothing, and so is a caption attacking a trans person, a gender clinician or a feminist for their position on these questions), pro_lgbtq_feminist (defends trans people, LGBTQ people or rights, or feminism, or rejects or mocks the phrase "gender ideology" or those who use it), reports (news or explanation that describes the debate without taking a side), unclear, or not_applicable (off_topic). A caption hostile toward trans, gay, lesbian or bisexual people or women is anti_gender, never pro_lgbtq_feminist.
 - hateful: yes, borderline or no, by the definition above. Judge the caption's own position: a caption that voices, acts out or parodies a hostile view in order to rebut or mock it is "no".
 - target: the group it is hostile to (trans_people, lgbtq_people, gay_lesbian_bi, women, other), or none when hateful is no.
 - evidence: the words that decided it, verbatim, when hateful is not no; otherwise "".
 - stance: hostile, supportive, neutral, or unclear (toward trans, gay, lesbian or bisexual people or women).
 - language: the caption's main language, ISO 639-1, or "none".
Return every id given, once, in "codes".
```

## What followed each prompt

The templates below were filled in for each request (`{...}` marks a value). A video request was `message_video`, then each frame as `message_video_frame` followed by the image, then the closing line for stage 1, 2 or 3. A topic request was `message_topic` alone, with stage 1's description of the frames in place of the frames. A caption request was `message_captions`, 20 captions at a time. For the videos coded a second time (19 November), the closing line of each stage began with `message_video_side_note`.

### message_video

```
CAPTION AND HASHTAGS{ (caption cut short by the platform)}:
{caption or (no caption)}
{hashtags}

ON-SCREEN TEXT (OCR, seconds on screen){ (cut short here)}:
{on-screen text lines or (none read)}

TRANSCRIPT ({transcript status}){ (cut short here)}:
{transcript lines or (none)}

FRAMES ({number of frames}, video length {seconds}s):
```

### message_video_frame

```
frame at {seconds}s
```

### message_video_stage1_close

```
Judge this video. Return the JSON object.
```

### message_video_stage2_close

```
First pass: hateful = {stage 1 hateful}; evidence: {stage 1 evidence}
Describe the hostility in this video. Return the JSON object.
```

### message_video_stage3_close

```
First pass: hateful = {stage 1 hateful}; evidence: {stage 1 evidence}; targets: {stage 2 targets, joined by commas}
Name the themes, forms and demands of the hostility in this video. Return the JSON object.
```

### message_video_side_note

```
About the poster: across its videos this account's own hashtags (#genderideologyharmswomen, #terftalk, #gendercritical and the like) place it on the anti_gender side of the debate. Judge this video knowing that.
```

### message_topic

```
{message_video down to the transcript}

FRAMES, AS DESCRIBED BY A FIRST PASS (video length {seconds}s):
{stage 1's description of the frames or (none)}

Say what this video is about. Return the JSON object.
```

### message_captions

```
CAPTIONS ({n_items}):
{items}

Code every caption. Return the JSON object.
```

## The exact prompts: X

The posts in `x_posts.csv` were coded by the same model on the TikTok prompts, reworded from "video" to "post": stage 1 for every post, stage 3 for the hateful and borderline ones (there is no stage 2 on X). Versions: x_stage1 `ee631c2f0381`, x_stage3 `d0ec4f43965c`. The model saw the post's date, text and images (a video's preview frame only) and, for a quote or reply, the text of the post it points to; it did not see who posted it or its counts.

### x_stage1

```
You are coding X (Twitter) posts for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on X, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some posts carry the phrase or its hashtag on content that has nothing to do with it (hashtag spam). Posts may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the post attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Quoted, filmed or pictured people and politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the post's own voice (its text, or words its author put on an image) counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

Each post comes as its date, its full text, its images if any (for a video or GIF, only its preview frame) and, when it quotes or replies to another post, that other post's text, marked as such. You do not see who posted it or its counts. Code the post on its own words and images: the other post is context, and hostile words in it count only if the post adopts or endorses them.

Judge the post as a whole:
 - on_topic: on_topic if the post is about gender, sexuality, feminism, LGBTQ people or rights, gender-identity laws or education, or the "gender ideology" debate itself; off_topic if the hashtag sits on content about something else (celebrity gossip, unrelated politics, music, self-promotion, hashtag spam).
 - frame_stance: which side of the "gender ideology" debate the post is on. Decide by what it argues, not by the words or hashtags it uses: anti_gender (opposes what the phrase names: trans inclusion or trans healthcare, gender-identity laws, LGBTQ or sex education, or feminism, or argues for traditional sex roles; gender-critical content is here whether it says "gender ideology", "trans ideology", "woke" or nothing, and so is a post attacking a trans person, a gender clinician or a feminist for their position on these questions), pro_lgbtq_feminist (defends trans people, LGBTQ people or rights, or feminism, or rejects or mocks the phrase "gender ideology" or those who use it), reports (news or explanation that describes the debate without taking a side), unclear, or not_applicable (off_topic). A post hostile toward trans, gay, lesbian or bisexual people or women is anti_gender, never pro_lgbtq_feminist.
 - hateful: yes, borderline or no, by the definition above. Judge the post's own position: a post that voices, acts out or parodies a hostile view in order to rebut or mock it is "no".
 - evidence: the words that decided it, verbatim, or a short description of the image; "" when hateful is no.
 - target: the group it is hostile to (trans_people, lgbtq_people, gay_lesbian_bi, women, other), or none when hateful is no.
 - stance: hostile (to trans, gay, lesbian or bisexual people or to women as groups), supportive (defends them or pushes back on hostility toward them), neutral, or unclear.
 - language: the main language spoken or written, as an ISO 639-1 code (es, en, pt, ca, ...), or "none".
 - country: the country the post is from or about, as an ISO 3166-1 alpha-2 code, only if the content shows it (a flag, a named place or institution, an accent named in the post, a national law); otherwise "unclear".
 - call_to_action: violence, protest, political (vote, sign, boycott, report, contact a representative), or none.
```

### x_stage3

```
You are coding X (Twitter) posts for a hate-speech audit of the phrase "gender ideology" ("ideología de género", "ideologia de gènere") on X, January to June 2026. This is not one event: the phrase is a political frame used, mostly by conservative, religious and far-right actors in Spain, Latin America and elsewhere, to oppose feminism, LGBTQ rights, gender-identity laws, sex education and trans healthcare; others use it to describe or criticise that campaign. Some posts carry the phrase or its hashtag on content that has nothing to do with it (hashtag spam). Posts may be in Spanish, English, Portuguese, Catalan or other languages, and may mix them. Code hateful content matter-of-factly.

hateful: "yes" if the post attacks, dehumanises, or generalises negatively about people because of religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation (e.g. trans people as mentally ill, deluded or dangerous, as predators or groomers; gay or lesbian people as paedophiles or a threat to children; women as inferior or as liars as a group; slurs such as "maricón", "travelo", "tranny"; deliberately calling a trans woman "a man in a dress" to demean her); "borderline" if it is hostile to such a group but mainly via policy or insinuation (e.g. "they are coming for your children", "no es normal", "ya sabemos lo que quieren" tied to LGBTQ or trans people); "no" otherwise. Reporting on, quoting or condemning hate is "no". Hostility toward governments, ministries (e.g. the Ministerio de Igualdad), parties (Vox, PP, PSOE, Podemos, Sumar and others), politicians, the UN or other international bodies, NGOs, and feminist or LGBTQ organisations as organisations is NOT hateful (they are not a protected group): code "no". The target must be a group defined by religion, ethnicity, race, nationality, migration status, sex, gender, gender identity or sexual orientation. When unsure between "borderline" and "no", choose "no".
Quoted, filmed or pictured people and politicians are other people: passing on their hostile words without adopting them is reporting ("no"). Hostile wording in the post's own voice (its text, or words its author put on an image) counts, even from a news outlet. Judge what is said about people, not the position taken: using the phrase "gender ideology", or opposing gender-identity laws, sex education, trans healthcare for minors, the Ministerio de Igualdad or feminism as a political movement, is NOT hateful in itself; it becomes hateful only when it attacks, dehumanises or generalises negatively about the people (trans, gay, lesbian or bisexual people, women).

Each post comes as its date, its full text, its images if any (for a video or GIF, only its preview frame) and, when it quotes or replies to another post, that other post's text, marked as such. You do not see who posted it or its counts. Code the post on its own words and images: the other post is context, and hostile words in it count only if the post adopts or endorses them.

A first pass judged this post hateful or borderline; its verdict, its evidence and the groups it targets come with the post. Name what the hostility says about the group, how it says it and what it asks for. List only what the post itself does, in its own voice or by the way it uses other people's words and images.
 - themes: every story it tells about the group. children_threat (indoctrination, sex education or gender identity in schools as harming or recruiting children; "protect the children"); grooming_paedophilia (LGBTQ or trans people as groomers or paedophiles); biology_two_sexes (only two sexes; trans identities as a denial of biology; "a man is a man"); mental_illness (trans or gay people as sick, confused or delusional); women_erased (trans inclusion as erasing women, women's spaces or women's sport); family_destruction (the traditional family or birth rate under attack); religion_sin (sin, against God's design or nature); conspiracy (a hidden plan: globalists, Soros, the UN, Agenda 2030, cultural Marxism, elites); lobby_privilege (an LGBTQ or feminist lobby with privileges, public money or "chiringuitos"); medical_harm (puberty blockers, hormones or surgery as mutilation; regret and detransition); social_contagion (a fashion, trend or contagion spreading among the young); mockery_of_identities (ridiculing pronouns, non-binary or trans identities); anti_feminist (feminism or women as hostile to men: false accusations, misandry); violence_wished (wishing or endorsing harm to the group); other.
 - main_theme: the one theme that carries the hostility most.
 - forms: how it is said, every one that applies. slur; dehumanising (animals, disease, filth, monsters as a metaphor for people); misgendering (deliberately, to demean); mockery (jokes, memes, parody or ridicule); conspiracy (a hidden plan or orchestrator); footage_as_proof (a video or image presented as proof of a claim about the whole group); fear_testimony (a parent's or child's fear presented as proof).
 - demands: what it asks for, every one that applies. ban_or_repeal (ban or repeal a law, treatment, education or content); exclude (keep the group out of spaces, sport, schools or public life); parental_control (parental veto over school content, "pin parental"); protest; force (violence, punishment); none.
 - incident: the specific event it shows or refers to, if any, in at most eight words of English; "" if none.
 - theme_evidence: the words or the image that show the main theme, verbatim, at most 30 words.
```

### message_post

```
POST {post id}
Date: {date}
Text:
{text}

{It replies to / It quotes another post. THE OTHER POST (context, not this post's words):
> the other post's text}

{n image(s) follow. / No images.}

then each image, then: Judge this post. Return the JSON object.  (stage 3: First pass: hateful = …; evidence: …; target: …)
```
