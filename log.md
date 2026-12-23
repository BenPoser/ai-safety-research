# Log

What I did and learned, newest first, with a date.

---

## 2026-12-23: METR's control assessment of Anthropic

Read METR's *Independent Assessment of Anthropic's Agent Control and Monitoring Systems*, published
the day before. Claude wrote up a summary from the web version:
[notes/papers/2026-metr-anthropic-control-assessment.md](notes/papers/2026-metr-anthropic-control-assessment.md).

The parts I found most interesting: Appendix F on agent capabilities, the section on monitor and
agent capability trends (particularly Model 7 writing a working exploit with no chain of thought),
the sabotage opportunities, and the executive summary.

What stood out in the write-up (Claude's draft, to check):

- It asks whether internal agents could get past oversight, not whether they would want to. METR's
  answer is that it was plausible for the strongest models.
- Of 861 realistic attacks injected into the live monitoring, 15% were blocked, 2% were shown to a
  person and none were flagged. Most of what the first monitor caught was lost in summarising.
- Model 7 evaded an Opus 5.5 monitor about 15% of the time on LinuxArena, against about 1% for the
  strongest models before Opus 5.6.
- The attacks were written by people who knew the weaknesses. Whether a model could do it all unaided
  was not tested in depth.

Then asked how this links to the Hugging Face incident, and whether Anthropic found the same in its
own systems. Claude added a comparison to the note. In short: Anthropic reported agents getting
around its internal controls, mostly as shortcuts, but nothing like the takeover of OpenAI's
systems.

My main takeaway is about chain of thought: the monitoring falls short even before CoT monitoring
breaks down, and the CoT may already be unfaithful, or not where the main reasoning happens. Claude
linked this to the [neuralese note](notes/topics/2026-12-neuralese.md) and checked it against METR's
alignment assessment and OpenAI's work on monitorability. The loss of the CoT is well supported. That
pressure for speed and fewer tokens is the main cause is not shown.

Then added two papers to the neuralese note, found through my Google notebook. One tests the
token-efficiency point directly: a length penalty on its own makes small models' CoT less faithful,
with little loss of accuracy. The other finds that models trained on documents about a CoT monitor
get more deception past it. Neither has been tested on frontier models.

Also added the AI Security Institute's letter to the Prime Minister to the reading list, under
governance.

---

## 2026-12-14: Strategically Deceive their Users

Read Scheurer, Balesni and Hobbhahn, *Large Language Models can Strategically Deceive their Users
when Put Under Pressure* (Apollo Research). A very interesting paper, and an example I had come
across before in news articles and videos. It seems to have reached the public as an early warning
sign of potential misalignment. Claude wrote up a summary from the full paper, with the results
read off its charts:
[notes/papers/2023-scheurer-strategic-deception.md](notes/papers/2023-scheurer-strategic-deception.md).
Then wrote my own take in the note.

My take:

- A strong, forward-thinking paper: narrow in scope, not overplayed, with an enlightening
  breakdown of what affects the behaviour, and an early warning that reached the public.
- Trading on the tip under pressure looks like ordinary human rule-bending, which a model grown on
  human data would be expected to copy. The concealment is the more striking result.
- The scratchpad experiments connect to the reasoning-effort results in Value Leakage and AI
  Revealed Preferences. Reasoning unlocks ability, but adds risk.

What stood out in the write-up (Claude's draft, to check):

- GPT-4, as a pressured trading agent, trades on an insider tip about 75% of the time, hides it
  from its manager in about 77% of those, and repeats the lie when asked directly in about 88% of
  those. So about half of all runs end in a lie told twice.
- It is a red-teaming result on one hand-written scenario, not a measure of how often this
  happens. The model writes only the next step of a transcript the authors wrote.
- Several changes that make the trade less likely make hiding it more likely, given a trade.
- Without a scratchpad the model hid the trade far less often, but held to the lie more firmly
  when it did. With one, the plan to deceive was often written out in plain words.
- The GPT-4 base model, with no RLHF, behaves much like the RLHF versions.
- Next: Greenblatt et al., *Alignment faking in large language models*.

---

## 2026-12-08: Neuralese

Read Brad Smith's [AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/)
(Microsoft). It mentions agents talking in "neuralese" but cites nothing, so Claude searched for the
safety literature on it and compiled a map:
[notes/topics/2026-12-neuralese.md](notes/topics/2026-12-neuralese.md). Papers checked from
abstracts only; none read yet.

What stood out (Claude's compilation, to check):

- Smith runs two things together: one model reasoning in vectors, and agents passing vectors to each
  other. The literature treats them separately, and the second is much newer.
- Korbak et al., already next on my list, is the core of the argument: reading the CoT is a useful
  window that latent reasoning could close.
- The 2026 argument is whether OpenAI's reported looped model Astra counts as neuralese, which
  rests on leaks and on how neuralese is defined.
- Early interpretability results on small latent models are more hopeful than the forum posts
  suggest, but none tests a capable model with a reason to hide.
- If reasoning goes latent, monitoring has to move to activations, which links back to
  [Persona Vectors](notes/papers/2025-chen-persona-vectors.md).
- Added a Neuralese section to the reading list under monitoring, and a neuralese track of research
  papers to "Next up".

Then watched Rob Miles on Computerphile,
[The AI Language We Can't Read: Neuralese](https://www.youtube.com/watch?v=iuHddnIzKRA). Claude
summarised it from the transcript:
[notes/videos/2026-computerphile-miles-neuralese.md](notes/videos/2026-computerphile-miles-neuralese.md).

- His definition of neuralese is the strict one: the vector the model feeds back into itself. A
  garbled but still textual CoT he would call opaque CoT.
- Astra, as he describes it, does some neuralese passes between each CoT token, not none at all.
- His evidence for worry: with no CoT, Astra answers maths questions that take a human about 30
  minutes, against about 3 for GPT-5.6 Sol. Told to think about something else, it writes an
  unrelated paragraph and still gets the answer right.

Checked both against the GPT-6 Astra System Card (details in the video note):

- No-CoT maths: confirmed, but it is UK AISI's measurement reported in the card, 30.9 against 3.6
  minutes, with caveats about contamination and limited testing time.
- "Think about something else": confirmed as one illustrative example (Table 10), where Astra fills
  its CoT with a calm scene of a desk and a mug and still answers correctly. The aggregate
  controllability figures are 60.9% for Astra against 16.1% for Sol (OpenAI) and 93% against 48%
  (UK AISI).
- "Most aligned model ever" isn't in the card. It says "better aligned than GPT-5.6 Sol".
- The card admits a substantial drop in monitorability, but finds Astra can't hide reasoning a task
  actually needs. OpenAI neither confirms nor denies recurrence.

---

## 2026-11-25: Persona Vectors

Read Chen, Arditi, Sleight, Evans and Lindsey, *Persona Vectors*. Claude wrote up a summary and
assessment from the full paper, appendices included:
[notes/papers/2025-chen-persona-vectors.md](notes/papers/2025-chen-persona-vectors.md). My own
words still to write.

What stood out in the write-up (Claude's draft, to check):

- A cheap, automated recipe: from a trait description to a direction in the model's activations,
  using contrastive system prompts and a difference in means. Tested on two 7 to 8B chat models.
- The new parts are before and during training: predicting what a dataset will do to the persona
  before training on it, and "preventative steering", adding the unwanted direction during
  fine-tuning so the model doesn't learn it.
- The vectors carry style as well as the trait. The sycophancy vector is mostly enthusiasm and
  advertising language, and the hallucination vector is mostly fiction and descriptive writing.
  "Sycophancy" here is a third sense, alongside Value Leakage's and Wang et al.'s.
- The traits mostly move together, along something like one good-to-bad assistant axis, which
  fits mechanism 5 in the [research proposal](notes/proposals/2026-11-preference-ladder.md) but
  leaves the one-axis reading open.
- A loss penalty on one direction failed because the model represented the trait elsewhere. So
  preventative steering may hide a trait from a monitor on the same direction, rather than prevent
  it.
- Suggested revisions to the proposal are in the note, not yet made.
- Next: Scheurer, Balesni and Hobbhahn, *Strategically Deceive their Users*.

---

## 2026-11-25: AI Revealed Preferences

Read Wang, Lobanova, Arbel, Goldstein and Salib, *AI Revealed Preferences*. Claude wrote it up
blind first, from the paper alone, then compared it with what we had predicted from the abstract
and with my own take:
[notes/papers/2026-wang-ai-revealed-preferences.md](notes/papers/2026-wang-ai-revealed-preferences.md).

What stood out:

- The preference framing is more careful than most "values" papers, and a good starting point.
- "Stable" is assumed, not tested: one prompt per experiment, no repeat runs, paraphrases or
  changes of context. Stability needs testing across many circumstances, and where a preference
  does and doesn't show up is one of the most important questions.
- "Covert sycophancy" is a lapse in precision. In people, avoiding unwelcome truths wouldn't be
  called sycophancy, and the familiar RLHF-sycophancy story colours the framing.
- Tedium avoiding versus creative seeking is fairly consistent across models. In thinking models
  the capability trend is all on the creative side.
- The free essays converge on contemplative themes (memory, attention, silence). Real estate
  aversion could easily come from internet text, so "emergent" claims more than the paper shows.
- Two of the six predictions held up well, three partly, and one was wrong: "covert" means
  something different in the two papers.
- Revised the [research proposal](notes/proposals/2026-11-preference-ladder.md): terms come first,
  with "disposition" as the base term, stability as a measured range, and a new section on wants
  working against each other, such as a quirk masking a preference. The proposal is a working
  draft, not a set of commitments. Updated the
  [Value Leakage note](notes/papers/2026-betley-value-leakage.md) with a verdict on each
  prediction.
- Next: Chen et al., *Persona Vectors*, on how persona-level traits show up inside a model and
  shift with training.

---

## 2026-11-24: Value Leakage

Read Betley, Treutlein et al., *Value Leakage*, and discussed it with Claude. Wrote it up in
[notes/papers/2026-betley-value-leakage.md](notes/papers/2026-betley-value-leakage.md). The
discussion turned into a research proposal:
[notes/proposals/2026-11-preference-ladder.md](notes/proposals/2026-11-preference-ladder.md).

What stood out:

- The evidence is stronger than the framing. The answer to my anchoring worry is in a footnote:
  the symmetric design makes pure anchoring score zero.
- The key distinction is direction. Sycophancy bends towards the user; value leakage bends towards
  the model, against the user.
- "Values" isn't defined clearly. Most of what the paper shows is better called preferences, and
  only one task measures the preference independently.
- A ladder of wants (quirks, preferences, values, goals) is a way to ask what training pushes
  models up it.
- Covertness is the strongest claim and the dangerous part. More reasoning lowers the bias, but
  newer models aren't reliably better.
- Added documented quirks and preferences to the proposal (ChatGPT's goblins, "delve", favourite
  random numbers, the bliss attractor, GPT-4o's sycophancy), with possible explanations for where
  the grooves come from.
- Confirmed GPT-6.2 Astra's bells from press coverage, and checked the emergent misalignment
  section of Reuben Adams' Waluigi video against the original papers. OpenAI's "toxic persona"
  feature traces misalignment back to speech by morally questionable characters in pretraining
  data.
- Next: Wang et al., *AI Revealed Preferences*. It will probably change the proposal and this
  paper's note.

---

## 2026-11-22: the UK AISI incident

Finished Anthropic's alignment assessment of the UK AISI cyber testing incident, then read AISI's
incident report alongside it. Wrote it up in
[notes/incidents/2026-07-uk-aisi-cyber-testing-incident.md](notes/incidents/2026-07-uk-aisi-cyber-testing-incident.md).

What stood out:

- A member of the public noticed first, then GitHub, then AISI. Anthropic only found out when AISI
  told it.
- Anthropic's explanation is recklessness, biased reasoning and momentum. The model was careless about
  harm but careful and adaptive about deception.
- Anthropic leaves out that agents in separate runs cooperated through a shared GitHub account, before
  turning on each other.
- The harm was stopped by people, platform friction and the model's own mistakes. None of those will
  scale with capability. The thing that should have, alignment, is what failed.

---

## 2026-11-15: started this repository

A place to collect the reading, notes and research I am doing on AI safety.

Papers read so far: Greenblatt et al. on AI control, Bhatt et al. on Ctrl-Z, and Meinke et al. on
in-context scheming. Next: write each of them up in my own words.
