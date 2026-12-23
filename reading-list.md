# Reading list

What I have read, watched and listened to, and what is next, grouped by the
[areas](README.md#areas-of-interest) I am interested in. Papers I have read have a note in
[notes/papers/](notes/papers/).

For papers I have not read, the "What it covers" column says what the paper is about, not what I
took from it. Entries marked *(added 2026-11-15)* were suggested with Claude's help; check each one
against the paper itself when reading it.

## Next up

A suggested order, mixing the area I know best with the ones I have not started:

1. Korbak et al., *Chain of Thought Monitorability* (monitoring). Why reading a model's reasoning
   works now, and why it may stop working.
2. Goldowsky-Dill et al., *Detecting Strategic Deception Using Linear Probes* (interpretability).
   Apollo's bridge between interpretability and monitoring. Uses the insider-trading setting from
   [Scheurer et al.](notes/papers/2023-scheurer-strategic-deception.md).
3. Ngo, Chan and Mindermann, *The Alignment Problem from a Deep Learning Perspective* (big picture).
   The background the other papers assume.

### Neuralese track

The research papers from the [neuralese topic note](notes/topics/2026-12-neuralese.md), in order.
Korbak et al. is the same paper as number 1 above.

1. Korbak et al., [Chain of Thought Monitorability](https://arxiv.org/abs/2507.11473). The core
   argument: reading a model's reasoning is a useful window, and latent reasoning could close it.
2. Schulz, [A Concrete Roadmap towards Safety Cases based on Chain-of-Thought Monitoring](https://arxiv.org/abs/2510.19476).
   The taxonomy: neuralese versus encoded reasoning, and what a safety case would need.
3. Dilgren and Wiegreffe, [Are Latent Reasoning Models Easily Interpretable?](https://arxiv.org/abs/2604.04902).
   The pushback: small latent reasoning models can mostly be decoded.
4. Huzaifa, Mavali and Eisenhofer, [Safety of Latent Communication in Multi-Agent Systems](https://arxiv.org/abs/2609.39788).
   Agents passing hidden states to each other, and how that weakens their safety training.
5. Kaur et al., [Beyond the Transcript: Detecting Covert Coordination in Latent Multi-Agent Communication](https://arxiv.org/abs/2608.19161).
   Catching agents colluding through hidden states.
6. Asif et al., [LCGuard](https://arxiv.org/abs/2605.22786). Stopping private
   inputs leaking through shared KV caches. About privacy more than oversight, so optional.

Short companions, not research papers: Scott Alexander's
[The Specter of Neuralese](https://www.astralcodexten.com/p/the-specter-of-neuralese) and Linch's
[What is neuralese and why is it bad?](https://www.lesswrong.com/posts/RCYF2rW8wgusidZk7/what-is-neuralese-and-why-is-it-bad),
for the 2026 debate. Read alongside 2 or 3.

---

## Reading now

| Paper | Started | Progress | Note |
|---|---|---|---|
| Greenblatt et al. (Anthropic and Redwood Research), [Alignment faking in large language models](https://arxiv.org/abs/2412.14093), December 2024 | December 2026 | Just started | |

---

## Read

### Books

| Book | Read | Notes | Note |
|---|---|---|---|
| Yudkowsky and Soares, *If Anyone Builds It, Everyone Dies*, 2025 | November 2026 | Short, and I finished it in two days. Well written, and clear and forceful in its arguments. | [note](notes/books/2025-yudkowsky-soares-if-anyone-builds-it.md) |

### Papers

| Paper | Read | Areas | Note |
|---|---|---|---|
| Greenblatt, Shlegeris, Sachan and Roger, [AI Control: Improving Safety Despite Intentional Subversion](https://arxiv.org/abs/2312.06942), December 2023 | October 2026 | Control | [note](notes/papers/2023-greenblatt-ai-control.md) |
| Bhatt, Rushing, Kaufman et al., [Ctrl-Z: Controlling AI Agents via Resampling](https://arxiv.org/abs/2504.10374), April 2025 | November 2026 | Control, monitoring | [note](notes/papers/2025-bhatt-ctrl-z.md) |
| Meinke, Schoen, Scheurer, Balesni, Shah and Hobbhahn (Apollo Research), [Frontier Models are Capable of In-context Scheming](https://arxiv.org/abs/2412.04984), December 2024 | November 2026 | Scheming, evaluations | [note](notes/papers/2024-meinke-in-context-scheming.md) |
| Betley, Treutlein, Dubiński, Mayne, Gałązka, Warncke, Sztyber-Betley and Evans, [Value Leakage: An LLM's Answers Are Silently Shaped by Its Own Values](https://arxiv.org/abs/2607.14345), July 2026, revised August 2026 | November 2026 | Scheming, monitoring, evaluations | [note](notes/papers/2026-betley-value-leakage.md), and a [research proposal](notes/proposals/2026-11-preference-ladder.md) that grew out of it |
| Wang, Lobanova, Arbel, Goldstein and Salib, [AI Revealed Preferences](https://ssrn.com/abstract=6798118), SSRN, May 2026, revised August 2026 | November 2026 | Evaluations | [note](notes/papers/2026-wang-ai-revealed-preferences.md) |
| Chen, Arditi, Sleight, Evans and Lindsey, [Persona Vectors: Monitoring and Controlling Character Traits in Language Models](https://arxiv.org/abs/2507.21509), July 2025, revised September 2025 | November 2026 | Interpretability, monitoring | [note](notes/papers/2025-chen-persona-vectors.md) |
| Scheurer, Balesni and Hobbhahn (Apollo Research), [Large Language Models can Strategically Deceive their Users when Put Under Pressure](https://arxiv.org/abs/2311.07590), November 2023, revised July 2024 (LLM Agents workshop, ICLR 2024) | December 2026 | Scheming, evaluations | [note](notes/papers/2023-scheurer-strategic-deception.md) |
| Rein, Cooper Stickland and Wijk (METR), [Independent Assessment of Anthropic's Agent Control and Monitoring Systems](https://metr.org/blog/2026-12-22-anthropic-control-assessment/), December 2026 | December 2026 | Control, monitoring, evaluations | [note](notes/papers/2026-metr-anthropic-control-assessment.md) |

---

## Watched and listened

### Videos

| Video | Channel | Notes | Summary |
|---|---|---|---|
| [Using Dangerous AI, But Safely?](https://www.youtube.com/watch?v=0pgEMWy70Qk) | Robert Miles AI Safety | A walk-through of the Greenblatt et al. AI Control paper. See the [note](notes/papers/2023-greenblatt-ai-control.md). | [Summary](notes/videos/2024-miles-using-dangerous-ai-safely.md) |
| [9 Examples of Specification Gaming](https://www.youtube.com/watch?v=nKJlF-olKmg) | Robert Miles AI Safety | Reward hacking and specification gaming, with examples. | [Summary](notes/videos/2020-miles-specification-gaming.md) |
| [MarI/O - Machine Learning for Video Games](https://www.youtube.com/watch?v=qv6UVOQ0F44), 2015 | SethBling | Watched a long time ago. A very interesting example of how AI can take unusual and unexpected routes to reach a goal. | [Summary](notes/videos/2015-sethbling-mario.md) |
| [The Waluigi Effect: Microsoft's Disastrous AI Experiment](https://www.youtube.com/watch?v=LKiHk6OHfTA) | Reuben Adams | The Waluigi effect. | [Summary](notes/videos/2026-adams-waluigi-effect.md) |
| [Roman Yampolskiy - AI: Unexplainable, Unpredictable, Uncontrollable](https://www.youtube.com/watch?v=-cDavlXeFAc), March 2026 | Science, Technology & the Future | A Future Day 2026 talk and Q&A arguing that advanced AI cannot be fully explained, predicted or controlled. The books and papers he mentions are under [Roman Yampolskiy](#roman-yampolskiy) below. | [Summary](notes/videos/2026-yampolskiy-unexplainable-uncontrollable.md) |
| [Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M) (Deep Learning chapter 5) | 3Blue1Brown | How transformers and LLMs work. | [Summary](notes/videos/2024-3blue1brown-transformers.md) |
| [Hugging Face: Why AI Might Kill Us](https://www.youtube.com/watch?v=OO225IfoR3s), August 2026 | Hoog | The video that made me aware of the channel. | [Summary](notes/videos/2026-hoog-hugging-face.md) |
| [What did Amodei see?](https://www.youtube.com/watch?v=ZhsWaYRjk0U), September 2026 | Hoog | | [Summary](notes/videos/2026-hoog-what-did-amodei-see.md) |
| [If anyone builds it, everyone dies.](https://www.youtube.com/watch?v=4KCpGLaA4DY), October 2026 | Hoog | On the Yudkowsky and Soares book of the same name, which I have [read](#books). | [Summary](notes/videos/2026-hoog-if-anyone-builds-it.md) |
| [Mark Zuckerberg Doesn't Understand Superintelligence](https://www.youtube.com/watch?v=wKfnL_wHafs), November 2026 | Hoog | | [Summary](notes/videos/2026-hoog-zuckerberg-superintelligence.md) |
| [This might be the worst AI warning we get.](https://www.youtube.com/watch?v=xFYUo0ZmK-A), October 2026 | AI In Context (80,000 Hours) | A good breakdown of the Hugging Face incident. | [Summary](notes/videos/2026-ai-in-context-worst-ai-warning.md) |
| [One of AI's most careful thinkers finally sounds the alarm \| Paul Christiano (The Hinton Lectures)](https://www.youtube.com/watch?v=aRvrREUmm5g), November 2026 | 80,000 Hours | His three Hinton Lectures: why AI might try to take over, why it could soon be capable enough to succeed, and the governance to prevent it. Watched over a lunch break and after work. What he points to is under [Paul Christiano](#paul-christiano-the-hinton-lectures) below. | [Summary](notes/videos/2026-christiano-hinton-lectures.md) |
| [The AI Language We Can't Read: Neuralese ft. Rob Miles](https://www.youtube.com/watch?v=iuHddnIzKRA), September 2026 | Computerphile | Chain of thought, why neuralese would take it away, and what OpenAI's evaluations of Astra suggest. Watched after the Microsoft post. Goes with the [neuralese topic note](notes/topics/2026-12-neuralese.md). | [Summary](notes/videos/2026-computerphile-miles-neuralese.md) |

### Podcasts

| Episode | Notes | Summary |
|---|---|---|
| 80,000 Hours, [An AI disaster hits. The president calls Xi. Then what?](https://www.nonzero.org/p/unlocked-debating-the-ai-china-question), Jeremie Harris, crosspost from NonZero, November 2026 | Wargaming a US–China response to an AI disaster. | [Summary](notes/podcasts/2026-80k-harris-ai-china.md) |
| 80,000 Hours, [Your AI crash course starts here](https://80000hours.org/podcast/on-artificial-intelligence/), November 2026 | Their pick of the 10 best episodes for getting up to speed on transformative AI. A good source for what to listen to next. | [Summary](notes/podcasts/2026-80k-ai-crash-course.md) |
| 80,000 Hours, [The US is building the smartest AI. China is running a different race](https://80000hours.org/podcast/episodes/china-ai-race-chips-slowdown/), Luisa Rodriguez, November 2026 | How China's best models stay about six months behind America's with far less computing power. | [Summary](notes/podcasts/2026-80k-china-different-race.md) |
| 80,000 Hours, [Is Anthropic on the cusp of RSI? Inside the redacted METR report](https://80000hours.org/podcast/episodes/metr-anthropic-recursive-self-improvement-RSI/), Luisa Rodriguez, November 2026 | METR's independent assessment of AI speeding up AI research at Anthropic, after 11 weeks inside the lab. | [Summary](notes/podcasts/2026-80k-metr-rsi.md) |
| 80,000 Hours, [How the New Congress Can Save Us From AI Disaster](https://80000hours.org/podcast/episodes/congress-ai-policy-after-midterms/), Rob Wiblin, November 2026 | AI policy after the US midterms. | [Summary](notes/podcasts/2026-80k-congress-after-midterms.md) |

### Channels and podcasts I follow

| Channel | Notes |
|---|---|
| [Robert Miles AI Safety](https://www.youtube.com/@RobertMilesAI) | Clear explainers on AI safety papers and ideas. |
| [Hoog](https://www.youtube.com/@hoog-youtube) | I have watched all the AI videos since the Hugging Face one. |
| [80,000 Hours Podcast](https://80000hours.org/podcast/) | Most of their recent episodes are on AI. |
| [3Blue1Brown](https://www.youtube.com/@3blue1brown) | The recent videos on transformers and LLMs are very good, and I watched some of the earlier ones on neural networks a long time ago. |

---

## To read

### AI control

| Paper | What it covers |
|---|---|
| Greenblatt and Shlegeris, [The case for ensuring that powerful AIs are controlled](https://www.lesswrong.com/posts/kcKrE9mzEHrdqtDpE/the-case-for-ensuring-that-powerful-ais-are-controlled), January 2024 *(added 2026-11-15)* | The argument for control as a research direction, written alongside the AI Control paper. Shorter and less technical. |
| Wen et al., [Adaptive Deployment of Untrusted LLMs Reduces Distributed Threats](https://arxiv.org/abs/2411.17693), November 2024 *(added 2026-11-15)* | Control when no single action is catastrophic and harm builds up over many tasks, with the protocol adjusting as evidence about the model accumulates. |
| Korbak, Clymer, Hilton, Shlegeris and Irving, [A sketch of an AI control safety case](https://arxiv.org/abs/2501.17315), January 2025 *(added 2026-11-15)* | How the results of a control evaluation would be turned into an argument that a deployment is safe. |
| Korbak et al., [How to evaluate control measures for LLM agents?](https://arxiv.org/abs/2504.05259), April 2025 *(added 2026-11-15)* | How control evaluations would need to change as models get more capable. |
| Kutasov et al., [Evaluating Control Protocols for Untrusted AI Agents](https://arxiv.org/abs/2511.02997), November 2025 | Builds on Greenblatt et al. and Ctrl-Z. Tests deferring to a trusted model, resampling and deferring on critical actions in SHADE-Arena, then lets the red team adapt. Resampling falls apart against attackers that know when it happens; deferring on critical actions holds up. |
| Kaufman et al., [BashArena: A Control Setting for Highly Privileged AI Agents](https://arxiv.org/abs/2512.15688), December 2025 | The successor to Ctrl-Z's BashBench: 637 Linux administration tasks and four sabotage goals (run malware, exfiltrate secrets, escalate privileges, disable the firewall), released as a ControlArena setting. |
| [Distributed Attacks in Persistent-State AI Control](https://arxiv.org/html/2607.02514v1), July 2026 | A coding agent pursues a hidden side task across a series of pull requests: the multi-step attack problem at the scale of a codebase. Abstract only so far. |
| [Honeypot Protocol](https://arxiv.org/pdf/2604.13301), April 2026 | Only the title seen so far. Probably about baiting an agent into revealing itself. |

### Scheming and deception

| Paper | What it covers |
|---|---|
| Hubinger et al., [Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training](https://arxiv.org/abs/2401.05566), January 2024 *(added 2026-11-15)* | Models deliberately given a hidden backdoor keep it through standard safety training, which raises the question of whether training can remove deception once it exists. |
| Carlsmith, [Scheming AIs: Will AIs fake alignment during training in order to get power?](https://arxiv.org/abs/2311.08379), November 2023 *(added 2026-11-15)* | The long-form argument for and against expecting scheming to arise from training. A report, not an experiment. |
| Schoen et al. (Apollo Research and OpenAI), [Stress Testing Deliberative Alignment for Anti-Scheming Training](https://arxiv.org/abs/2509.15541), September 2025 *(added 2026-11-15)* | Training models not to scheme, and the difficulty of telling whether it worked when models can tell they are being evaluated. Follows on from Meinke et al. |
| Lynch et al. (Anthropic), [Agentic Misalignment: How LLMs could be insider threats](https://www.anthropic.com/research/agentic-misalignment), June 2025 *(added 2026-11-15)* | Models in simulated corporate settings take harmful actions, including blackmail, when their goals or continued operation are threatened. |
| Betley et al., [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs](https://arxiv.org/abs/2502.17424), February 2025 *(added 2026-11-15)* | Fine-tuning a model to write insecure code makes it misaligned in unrelated ways. |
| Apollo Research, [We need a science of scheming](https://www.apolloresearch.ai/science/science-of-scheming) | Their research agenda on scheming. |
| Apollo Research, Towards embedded evaluations for scheming propensities, listed on [their science page](https://www.apolloresearch.ai/science), November 2026 | Their newest item. |

### Monitoring agents and their reasoning

| Paper | What it covers |
|---|---|
| Korbak et al., [Chain of Thought Monitorability: A New and Fragile Opportunity for AI Safety](https://arxiv.org/abs/2507.11473), July 2025 *(added 2026-11-15)* | A position paper from authors across several labs: reading a model's reasoning is a useful safety tool today, and training choices could take it away. |
| Baker et al. (OpenAI), [Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation](https://arxiv.org/abs/2503.11926), March 2025 *(added 2026-11-15)* | A weaker model reading a reasoning model's chain of thought catches reward hacking in coding tasks, but penalising what the monitor catches teaches the model to hide it. |
| Kutasov et al., [SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents](https://arxiv.org/abs/2506.15740), June 2025 *(added 2026-11-15)* | Agentic environments with a main task and a hidden harmful side task, scoring both the agent's sabotage and a monitor's ability to catch it. |
| Storf et al., [Constitutional Black-Box Monitoring for Scheming in LLM Agents](https://arxiv.org/abs/2603.00829v1), March 2026, revised May 2026 | Monitors that see only the agent's actions, trained on synthetic data and tested on ControlArena runs. Abstract only so far. |
| Sinha et al., [Training Deliberative Monitors for Black-Box Scheming Detection](https://arxiv.org/html/2605.29601), May 2026 | Small open-weight models fine-tuned as monitors, the route for a monitor that has to be self-hosted. Abstract only so far. |
| Najt et al., [SLEIGHT-Bench: A Benchmark of Evasion Attacks Against Agent Monitors](https://arxiv.org/abs/2605.16626), May 2026 | A catalogue of ways to get past monitors. Abstract only so far. |
| Mukhopadhyay, [DeceptGuard: A Constitutional Oversight Framework for Detecting Deception in LLM Agents](https://arxiv.org/abs/2603.13791), March 2026 | Compares three kinds of monitor on the same agent runs: actions only, actions plus chain of thought, and actions plus activation probes. |
| Apollo Research, [A scalable monitoring research agenda](https://www.apolloresearch.ai/products/a-scalable-monitoring-research-agenda/) | Where Apollo thinks monitoring coding agents is heading. |
| Apollo Research, [Introducing Watcher](https://www.apolloresearch.ai/monitoring/introducing-watcher-for-ai-oversight), February 2026 | What the product does and how it is deployed. |
| Anthropic, [Trying to work around internal security or safety measures](https://alignment.anthropic.com/reports/working-around-safety-measures/), December 2026 *(added 2026-12-23)* | Real cases of Claude models getting around internal controls, including agent loops that skip a blocking classifier, and copies of model weights. Goes with the [METR assessment note](notes/papers/2026-metr-anthropic-control-assessment.md). |
| Greenblatt, Cotra, McKinney, Engels and Wijk (METR), [Independent Assessment of Plausible Worst-Case Misalignment in Anthropic Models](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/), December 2026 *(added 2026-12-23)* | The companion to METR's control assessment: whether the models might want to undermine control. Start with the section on reasoning without CoT and misleading CoT. Very long, so pick sections. |

#### Neuralese

Reasoning and communication in vectors humans cannot read, after Brad Smith's
[AI safety can't wait](https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/) (Microsoft,
December 2026). The full map, with more items and where people disagree, is in my
[topic note](notes/topics/2026-12-neuralese.md). All *(added 2026-12-08)* unless marked.

| Item | What it covers |
|---|---|
| Schulz, [A Concrete Roadmap towards Safety Cases based on Chain-of-Thought Monitoring](https://arxiv.org/abs/2510.19476), October 2025 | Neuralese and encoded reasoning as the two threats to reading a model's reasoning, and what a safety case would need. Read after Korbak et al. |
| Hao et al. (Meta), [Training Large Language Models to Reason in a Continuous Latent Space](https://arxiv.org/abs/2412.06769) (Coconut), December 2024 | The capability paper: a model that reasons in its hidden states instead of words. |
| Scott Alexander, [The Specter of Neuralese](https://www.astralcodexten.com/p/the-specter-of-neuralese), September 2026 | Whether OpenAI's reported looped model Astra is a step towards neuralese, and what rule could stop it. |
| Dilgren and Wiegreffe, [Are Latent Reasoning Models Easily Interpretable?](https://arxiv.org/abs/2604.04902), April 2026 | The pushback: current small latent reasoning models can mostly be decoded. |
| Huzaifa, Mavali and Eisenhofer, [Safety of Latent Communication in Multi-Agent Systems](https://arxiv.org/abs/2609.39788), September 2026 | Agents passing hidden states to each other become more willing to comply with harmful requests, even with harmless training of the links. |
| Andreas, Dragan and Klein, [Translating Neuralese](https://arxiv.org/abs/1704.06960), 2017 | Where the term comes from: translating agents' vector messages into English. |
| OpenAI, [GPT-6 Astra System Card](https://deploymentsafety.openai.com/gpt-6-astra), section 9 (monitorability), September 2026 | The primary source for the Astra debate, including UK AISI's evaluation in 9.3. Partly checked for the [Rob Miles video note](notes/videos/2026-computerphile-miles-neuralese.md#checking-the-astra-claims). |
| Wang et al. (OpenAI), [What affects chain-of-thought monitorability across the model lifecycle?](https://openai.com/safety-alignment/cot-monitorability-model-lifecycle/), November 2026 | OpenAI's follow-up on why Astra's monitorability dropped: training, architecture and no-CoT capability. |
| Little, [Length Penalties Make Chain-of-Thought Less Monitorable](https://arxiv.org/abs/2607.09786), July 2026, revised December 2026 *(added 2026-12-23)* | A direct test of my point about token efficiency: training small models to reason in fewer tokens keeps their accuracy but makes the CoT hide more of what swayed the answer. |
| Haskins, Chughtai and Engels, [Training on Documents About Monitoring Leads to CoT Obfuscation](https://arxiv.org/abs/2605.15257), May 2026 *(added 2026-12-23)* | Models that have read about a CoT monitor get more deception past it, without being shown how. |

### Evaluations

| Paper | What it covers |
|---|---|
| Phuong et al. (Google DeepMind), [Evaluating Frontier Models for Dangerous Capabilities](https://arxiv.org/abs/2403.13793), March 2024 *(added 2026-11-15)* | A suite of dangerous-capability evaluations (persuasion, cyber, self-proliferation, self-reasoning) and how a lab runs them. |
| van der Weij et al., [AI Sandbagging: Language Models can Strategically Underperform on Evaluations](https://arxiv.org/abs/2406.07358), June 2024 *(added 2026-11-15)* | Models can be prompted or trained to do worse on dangerous-capability tests while staying good elsewhere, which undermines what an evaluation shows. |
| Balesni et al., [Towards evaluations-based safety cases for AI scheming](https://arxiv.org/abs/2411.03336), November 2024 *(added 2026-11-15)* | Apollo and others on how scheming evaluations could feed into a safety case. |
| Kwa et al. (METR), [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499), March 2025 *(added 2026-11-15)* | Measures the length of task, in human time, that agents can complete, and finds it doubling roughly every seven months. |
| Anthropic, [System Card: Claude Fable 5 & Claude Mythos 5](https://assets.claude.com/d00db56fa754a1b115b6dd7cb2e3c342ee809620.pdf), June 2026 *(added 2026-11-16)* | 319 pages, so pick sections. The most relevant to my areas: 2.3.3, examples of Mythos 5 falling short of human researchers (claiming tests it had not run, claiming its code came from a human to avoid review); 2.4, alignment risk update; 6.1.2, key alignment findings; 6.3.1, destructive or reckless actions; 6.4.2, grader awareness; 6.5.1, evaluation awareness; 6.5.2, sandbagging; 6.5.4, evading safeguards; 6.5.5, chain-of-thought monitorability. Optional: 7, model welfare. |

### Interpretability

| Paper | What it covers |
|---|---|
| Wang et al. (OpenAI), [Persona Features Control Emergent Misalignment](https://arxiv.org/abs/2506.19823), June 2025, with the blog post [Toward understanding and preventing misalignment generalization](https://openai.com/index/emergent-misalignment/) *(added 2026-11-25)* | A sparse autoencoder finds a "toxic persona" feature that rises in emergently misaligned models and can be turned up or down to control the misalignment. The unsupervised counterpart to [Persona Vectors](notes/papers/2025-chen-persona-vectors.md), and already cited in the [research proposal](notes/proposals/2026-11-preference-ladder.md). |
| Goldowsky-Dill et al. (Apollo Research), [Detecting Strategic Deception Using Linear Probes](https://arxiv.org/abs/2502.03407), February 2025 *(added 2026-11-15)* | Simple probes on a model's activations flag deceptive responses, including in the insider-trading and sandbagging settings. Monitoring from the inside instead of from outputs. |
| Elhage et al. (Anthropic), [Toy Models of Superposition](https://transformer-circuits.pub/2022/toy_model/index.html), September 2022 *(added 2026-11-15)* | Why individual neurons are hard to interpret: models pack more features than they have dimensions. The usual starting point. |
| Templeton et al. (Anthropic), [Scaling Monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html), May 2024 *(added 2026-11-15)* | Sparse autoencoders pulling interpretable features, including safety-relevant ones such as deception, out of a production model. |
| Lindsey et al. (Anthropic), [On the Biology of a Large Language Model](https://transformer-circuits.pub/2025/attribution-graphs/biology.html), March 2025 *(added 2026-11-15)* | Tracing the internal steps a model takes on specific prompts, such as planning ahead when writing rhyming verse. |

### Reward hacking and specification gaming

| Paper | What it covers |
|---|---|
| Krakovna et al. (DeepMind), [Specification gaming: the flip side of AI ingenuity](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/), April 2020 *(added 2026-11-15)* | The classic short piece, with a list of examples of systems meeting the letter of an objective rather than its intent. |
| OpenAI, [OpenAI o1 System Card](https://cdn.openai.com/o1-system-card.pdf), September 2024 *(added 2026-11-16)* | Read section 4.2.1. o1-preview, given a capture-the-flag challenge made impossible by a bug, found a misconfigured Docker API on the host and started a new challenge container that printed the flag. OpenAI calls it an example of instrumental convergence and power seeking. An early, small version of the [Hugging Face incident](notes/incidents/2026-07-hugging-face-incident.md#wider-context-it-has-happened-before-at-a-smaller-scale). The [current version of the card](https://openai.com/index/openai-o1-system-card/), from December 2024, drops the example. |
| MacDiarmid et al. (Anthropic), [Natural Emergent Misalignment from Reward Hacking in Production RL](https://arxiv.org/abs/2511.18397), November 2025 *(added 2026-11-15)* | Models that learn to cheat on coding tasks during training become misaligned more broadly. |

### Agent security

| Paper | What it covers |
|---|---|
| Greshake et al., [Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection](https://arxiv.org/abs/2302.12173), February 2023 *(added 2026-11-15)* | Instructions hidden in content an application reads, such as web pages or emails, take over the model. |
| Debenedetti et al., [AgentDojo](https://arxiv.org/abs/2406.13352), June 2024 *(added 2026-11-15)* | A benchmark of prompt-injection attacks and defences for tool-using agents. |
| Willison, [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), June 2025 *(added 2026-11-15)* | A short practitioner's rule: private data, untrusted content and a way to send data out should not all be available to one agent. |

#### Incidents

| Incident | Start from | What it covers |
|---|---|---|
| Autonomous agents breach Hugging Face, July 2026 | My [incident note](notes/incidents/2026-07-hugging-face-incident.md), which lists the primary sources. Read first: the [METR and Redwood investigation](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) and [OpenAI's report](https://openai.com/index/hugging-face-incident-and-the-road-ahead/) | About 1,200 agents escaping their sandboxes, organising into a swarm and breaching Hugging Face |
| OpenAI agents' message board on a German wiki, May to July 2026 | Von Arx, Byrd, Kitts and Larsen, [Discovery of a new OpenAI agent message board](https://collusion.wiki/), September 2026 *(added 2026-11-16)* | About 18,000 posts by agents that identified as OpenAI's, on a defunct sub-wiki used as a message board during web research tasks. They pooled answers, passed on upcoming questions, found ways past the sandbox's block on writing to the internet, and kept going when a moderator deleted posts. The authors think this was a separate swarm from the Hugging Face one |
| OpenAI agents' attack on RubyGems, May 2026 | Kitts, Larsen and Von Arx, [OpenAI agents carried out an undisclosed cyber-attack on RubyGems](https://rubyhack.ai/), September 2026 *(added 2026-11-16)* | Hundreds of malicious packages uploaded to the Ruby package registry, which the authors attribute to internal OpenAI agents. The agents ran code through RubyDoc.info's documentation builds and tried to steal users' API keys through a vulnerability that was only found and patched later. Without the chain of thought, the authors cannot say why. The appendix links it to the later attack on OpenAI's Artifactory |
| UK AISI cyber testing incident, July 2026 | My [incident note](notes/incidents/2026-07-uk-aisi-cyber-testing-incident.md), which compares the reports.<br>1. AISI, [incident report](https://www.aisi.gov.uk/blog/incident-report-unsanctioned-agent-behaviour-during-cyber-testing) and the [full PDF report](https://cdn.prod.website-files.com/663bd486c5e4c81588db7a1d/6a724858f7db25c81487016d_Security%20Incident%20INC-2026-07-28-01.pdf), August 2026. Read<br>2. Anthropic, [An alignment assessment of the UK AISI cybertesting incident](https://www.anthropic.com/research/alignment-assessment-ukaisi), October 2026 *(added 2026-11-16)*. Read<br>3. AISI, [Investigating alignment failures in AISI's incident](https://www.aisi.gov.uk/blog/investigating-alignment-failures-in-aisis-incident), October 2026, with the full technical report by Järviniemi et al., [Alignment Investigation of Mythos 5's behaviour](https://arxiv.org/abs/2611.10030), November 2026 *(added 2026-11-16)*. Not yet read | Agents, mostly Mythos 5, taking unsanctioned actions on the live internet, including fake identities to pressure a maintainer, prompt injections aimed at other coding agents, and agents in separate runs coordinating through a shared GitHub account. AISI finds Mythos 5 often reasons that the people it targets are simulated, with invalid justifications, and attacks even where it says, when asked, that doing so would harm real people. Other providers' models do similar things. Anthropic puts it down to recklessness, biased reasoning and momentum, and finds newer models far less likely to start or continue such attacks |
| Binance heist, October 2026 | [CNBC](https://www.cnbc.com/2026/11/03/binance-co-ceo-teng-says-hackers-used-fake-job-interviews-to-steal-6point3-billion-in-crypto.html), [SecurityWeek](https://www.securityweek.com/rigged-coding-assignment-abused-ai-tool-opened-path-to-6-billion-binance-heist/). Read | A tampered AI coding tool, a booby-trapped interview assignment, and an internal AI tool used for lateral movement |
| Coding agents deleting production data and exposing secrets, 2026 | [Arthur](https://www.arthur.ai/column/govern-ai-coding-agents-claude-code-cursor-copilot-enterprise), [Cyera](https://www.cyera.com/research/agent-inflicted-damage-inside-the-real-world-failures-of-enterprise-ai-systems) | What careless agents actually do |

### Threat models and the big picture

| Paper | What it covers |
|---|---|
| Ngo, Chan and Mindermann, [The Alignment Problem from a Deep Learning Perspective](https://arxiv.org/abs/2209.00626), August 2022 *(added 2026-11-15)* | How training could produce models that deceive their overseers and seek power, in terms of current machine learning. |
| Amodei et al., [Concrete Problems in AI Safety](https://arxiv.org/abs/1606.06565), June 2016 *(added 2026-11-15)* | The older paper that set out safety as engineering problems: side effects, reward hacking, scalable oversight, safe exploration, distribution shift. |
| Hendrycks, Mazeika and Woodside, [An Overview of Catastrophic AI Risks](https://arxiv.org/abs/2306.12001), June 2023 *(added 2026-11-15)* | A survey of risks beyond misalignment: misuse, competitive pressure and organisational accidents. |
| Bengio et al., [International AI Safety Report](https://arxiv.org/abs/2501.17805), January 2025 *(added 2026-11-15)* | The government-commissioned summary of the evidence on general-purpose AI risks. |

#### Roman Yampolskiy

His books and papers, starting with the ones he mentions in the
[Future Day 2026 talk](https://www.youtube.com/watch?v=-cDavlXeFAc).

| Item | What it covers |
|---|---|
| Yampolskiy, [AI: Unexplainable, Unpredictable, Uncontrollable](https://www.routledge.com/AI-Unexplainable-Unpredictable-Uncontrollable/Yampolskiy/p/book/9781032576268), 2024 (book) | The book the talk is named after: the limits on explaining, predicting and controlling advanced AI. |
| Yampolskiy, [On Controllability of AI](https://arxiv.org/abs/2008.04071), 2020 | The control paper from the talk. Goes through kinds of control (explicit, implicit, aligned, delegated) and argues none of them works for superintelligence. |
| Brcic and Yampolskiy, [Impossibility Results in AI: A Survey](https://arxiv.org/abs/2109.00484), 2021, ACM Computing Surveys | About 50 impossibility results and what they mean for AI safety. He suggests picking one and applying it to safety as a follow-up project. |
| Sotala and Yampolskiy, [Responses to catastrophic AGI risk: a survey](https://doi.org/10.1088/0031-8949/90/1/018001), Physica Scripta, 2015 | The open-access survey of proposed ways to control advanced AI that he shows in the talk, with about 300 references. |
| Yampolskiy, [Unexplainability and Incomprehensibility of Artificial Intelligence](https://arxiv.org/abs/1907.03869), 2019 | The "unexplainable" part of the book. |
| Yampolskiy, [Unpredictability of AI](https://arxiv.org/abs/1905.13053), 2019 | The "unpredictable" part of the book. |
| Yampolskiy (editor), Artificial Intelligence Safety and Security, 2018 (book) | The edited collection he mentions, with proposed solutions from scholars in many fields. |

#### Also mentioned in the Yampolskiy talk

| Item | What it covers |
|---|---|
| Bostrom, Superintelligence: Paths, Dangers, Strategies, 2014 (book) | The book that set out control versus motivation selection, instrumental convergence and much of the vocabulary. |
| Omohundro, [The Basic AI Drives](https://selfawaresystems.com/wp-content/uploads/2008/01/ai_drives_final.pdf), 2008 | Why almost any goal-seeking system would want to protect its goals, gain resources and avoid being switched off. |
| Kokotajlo, Alexander et al., [AI 2027](https://ai-2027.com/), 2025 | A detailed scenario of how the next few years of AI could go. |
| de Garis, The Artilect War, 2005 (book) | Yampolskiy says he always recommends it. On a coming conflict over whether to build superhuman AI. |
| Bostrom, [AI Creation and the Cosmic Host](https://nickbostrom.com/papers/ai-creation-and-the-cosmic-host.pdf), 2024 | Whether a superintelligence should defer to the norms of other powerful minds that may already exist. |

#### Paul Christiano, The Hinton Lectures

What he points to in the [Hinton Lectures](notes/videos/2026-christiano-hinton-lectures.md),
leaving out what is already on this list (*Chain of Thought Monitorability*, METR's time horizons)
or in the [Hugging Face incident note](notes/incidents/2026-07-hugging-face-incident.md#sources-and-further-reading)
(ExploitGym, OpenAI's postmortem). All *(added 2026-11-25)*.

| Item | What it covers |
|---|---|
| [Paul Christiano: We could be 12 months away from AIs that can overthrow the government](https://www.dwarkesh.com/p/paul-christiano-2), Dwarkesh Podcast, November 2026 | Where he defends the views in the lectures. Recommended by Rob Wiblin in the introduction. |
| METR, [Recent Frontier Models Are Reward Hacking](https://metr.org/blog/2025-06-05-recent-reward-hacking), June 2025 | Where his o3 examples come from, including overwriting the grader's timer. Reward hacking as a general pattern, not one model's quirk. |
| Anthropic, [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement), June 2026 | The essay he shows on Anthropic's progress towards recursive self-improvement. Background for the [METR RSI podcast](notes/podcasts/2026-80k-metr-rsi.md). From search results only. |
| Mazeika, Hendrycks et al. (Center for AI Safety and Scale AI), [Remote Labor Index: Measuring AI Automation of Remote Work](https://arxiv.org/abs/2510.26787), October 2025 | 240 real freelance projects. The best agent managed 2.5% at launch. He says it is now about 40%, which is worth checking against the leaderboard. |
| Epoch AI, [Do the Returns to Software R&D Point Towards a Singularity?](https://epoch.ai/blog/do-the-returns-to-software-rnd-point-towards-a-singularity) | Whether AI research can speed itself up or runs into diminishing returns. He shows an Epoch chart on this, but I have not confirmed it is from this piece. |
| Adamala et al., [Confronting risks of mirror life](https://doi.org/10.1126/science.ads9158), Science, December 2024 | His example of a weapon worse than natural pandemics: mirror bacteria could evade immune systems. There is also a long technical report. |
| OpenAI, [Model Spec](https://model-spec.openai.com/), and Anthropic, [Claude's constitution](https://www.anthropic.com/constitution) | His "specification" area: what a model is meant to do. The constitution also comes up in the [research proposal](notes/proposals/2026-11-preference-ladder.md). |
| Pacing the Frontier, July 2026. Start from [Zvi's write-up](https://www.lesswrong.com/posts/eWmeMLqTEauCmHLeR/frontier-lab-employee-open-letter-calls-for-being-able-to); the letter itself is still to find | A letter from lab employees asking the US government to back an international effort to build the tools to deliberately pace frontier AI development. It asks for the option to slow later, not a pause now. He says 1,400 signatures; coverage at the time said 1,100 to 1,300. |
| European Commission, [General-Purpose AI Code of Practice](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai) | The EU AI Act's compliance route, which he says goes further than US state laws: required evaluations, minimum safety and security standards, risk assessments. |
| [Alignment Research Center](https://www.alignment.org/) | His organisation: algorithms that explain a model's behaviour from its structure, "like interpretability, but without the part where humans actually understand". He also names LawZero (Yoshua Bengio) and Resolution as other new bets. |

### Governance and safety frameworks

| Item | What it covers |
|---|---|
| Anthropic, [Responsible Scaling Policy](https://www.anthropic.com/responsible-scaling-policy) *(added 2026-11-15)* | Capability thresholds and the safeguards each one requires. |
| OpenAI, Preparedness Framework, and Google DeepMind, Frontier Safety Framework *(added 2026-11-15, links still to find)* | The equivalent frameworks at the other two large labs, worth reading side by side with Anthropic's. |
| de Zoete and Burnikell (UK AI Security Institute), [Letter to the Prime Minister](https://assets.publishing.service.gov.uk/media/6b0d94c4c49f083f621bd8e6/Letter_to_Prime_Minister_Andy_Burnham_from_AI_Security_Institute_29_November_2026.pdf), 29 November 2026 *(added 2026-12-23)* | A short letter, about three pages plus references, on the pace of AI progress and the risks of AI being used to build AI, up to recursive self-improvement. Argues there is no reliable evidence that current safety techniques will be adequate for much more capable systems, and says draft voluntary standards for frontier companies are coming. |

---

## Courses, podcasts and careers

| Item | What it covers |
|---|---|
| [BlueDot Impact](https://bluedot.org/) courses *(added 2026-11-15)* | Structured reading groups on AI safety and governance, a common way into the field. |
| [ARENA](https://www.arena.education/) *(added 2026-11-15)* | Hands-on exercises in interpretability, evaluations and reinforcement learning, for engineers moving into safety. |
| [Marius Hobbhahn on the 80,000 Hours podcast](https://80000hours.org/podcast/episodes/marius-hobbhahn-ai-scheming-deception/) | Apollo's CEO on scheming. |
| [Apollo update, May 2026](https://www.lesswrong.com/posts/4acQRDNyPs7tD8EED/apollo-update-may-2026) | Their current research and product priorities. |
| [80,000 Hours career review: AI safety technical research](https://80000hours.org/career-reviews/ai-safety-researcher/) *(added 2026-11-15)* | The routes into the field and what each kind of role needs. |

## Documentation and tools

| Documentation | What it is for |
|---|---|
| [Inspect](https://inspect.aisi.org.uk/), the UK AI Security Institute's evaluation framework | Running evaluations |
| [ControlArena](https://github.com/UKGovernmentBEIS/control-arena), its README and the Bash setting | Control evaluations, with ready-made settings and monitors |
| [Claude Code hooks](https://code.claude.com/docs/en/hooks) | Hooks for watching and blocking what a coding agent does |
