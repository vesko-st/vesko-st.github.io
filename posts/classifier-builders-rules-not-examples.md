---
title: The Role of Jev-Style Classifiers in Modern Agentic Systems
subtitle: An agent can build and maintain the fast classifiers that do its repetitive work. Given labels, its natural-language classifiers rival fine-tuning; without them, it can interview the user instead.
byline: Veselin Stoyanov
og_desc: Agents can build natural-language classifiers that rival fine-tuned models, and build good ones from a small budget of the user's time when no labels exist.
twitter_desc: Agents can build their own fast classifiers, rivalling fine-tuning with labels and interviewing the user without them.
---

When [TypeSafe](https://typesafe.ai) released [Jev](https://docs.typesafe.ai/models) last month, it caught the imagination of those of us building with AI. Classifiers are not new, but in a world of highly capable language models we forgot that classifiers can be fast, cheap and useful. There is a good reason we were so quick to forget them: traditional classifiers are a pain to train, monitor, update and keep in sync with the rest of the system. But what if we could get the best of both worlds: an intelligent system that works in natural language, learns and adapts, and still performs its tasks quickly and cheaply? In other words, can an agent take over the painful part, and build and maintain the classifiers that do its high-volume, repetitive work?

TypeSafe calls Jev its [first System One model](https://docs.typesafe.ai/concepts/system-one), after the fast, intuitive mode of thinking in Daniel Kahneman's *[Thinking, Fast and Slow](https://en.wikipedia.org/wiki/Thinking,_Fast_and_Slow)*. In Kahneman's account, a task first takes the slow, deliberate effort of System 2; with practice, System 1 learns to do it quickly and automatically, while System 2 keeps watch and steps in when it errs. Most agentic systems today never make that hand-off: one frontier model plans, calls tools, and also makes every repetitive judgement, such as routing a message or deciding whether an email needs a reply, one item at a time. That is expensive, slow, and not always consistent. We would rather have the agent act as System 2: it works out how a task should be done, then builds, checks and updates a fast classifier that takes the task over as its System 1. A traditional classifier, trained by tuning its parameters, could play that role, but its decision rule lives in its weights, so changing it means relabelling and retraining. A *natural-language* (NL) classifier is a set of instructions and option descriptions that Jev answers, so the agent (and the user) can read and edit it like a document.

Can agents build and use NL classifiers effectively? We set out to answer this question empirically. We find that given the same labelled data, capable models build NL classifiers that rival and outperform strong fine-tuned baselines. And when no labelled data is available, agents can still build effective classifiers by spending a small budget of the user's time on labels and questions. We devise and test several active-learning strategies for spending that budget, deciding which records to label and what to ask the user, and the best of them produce classifiers close in accuracy to their supervised counterparts.

This post covers the main results. The [paper](https://github.com/vesko-st/classifier-builder/blob/main/paper/acl/paper.pdf) has a lot more detail: per-run results and ranges, comparisons between Opus, Sonnet and Haiku as builders, the same classifiers run on other System 1 models, how the simulated user works, significance tests, and the cost and time of building.

# The setup

The agent (Claude Opus) plays a classifier builder working for a user who needs a classifier. It gets a short task description, the list of classes, and about 1,000 unlabelled records. In the main setting it has a budget of 100 points of the user's time: a label costs 2 points, and a question about the definition costs 2, 5 or 10 points depending on how much it asks. A run that spends everything on labels gets about 50 of them. The user is simulated by another Claude Opus, which holds the gold labels and a private note, written beforehand from all of them, on how the labels apply the annotation policy. To establish a ceiling, we also give the builder every available training label and no budget. In both settings, we then use Jev to classify a hidden test set and measure the results.

We used six classical ML tasks, chosen so that what the builder has to learn sits in different places:

- **Banking77 intents**: 77 intents of customer messages to a bank. The definition is mostly in the text.
- **Banking77 routing**: the same messages, routed to 6 teams by a private mapping the builder has to discover.
- **Hate speech** ([HatEval](https://aclanthology.org/S19-2007/)): tweets labelled under an annotation policy nobody wrote down for the builder.
- **Persuasion strategy** ([Persuasion for Good](https://aclanthology.org/P19-1566/)): which of 18 strategies a persuader's message uses.
- **Donation outcome**: from the same dialogues, whether the persuadee ended up giving.
- **Deal reached** ([CraigslistBargain](https://aclanthology.org/D18-1256/)): whether a negotiation ended in a deal, with the closing offer removed.

The builder can shape the classifier however it wants. In practice it almost always ends up with a multiple-choice question whose options are finer than the classes and mapped back onto them, often three differently worded copies averaged together as an ensemble.

# With labels: as good as fine-tuning

First, the supervised case. We gave the Opus builder every training label and compared its NL classifier with RoBERTa fine-tuned on the same labels.


| Task                | Training labels | RoBERTa, fine-tuned | Opus NL classifier |
| ------------------- | --------------- | ------------------- | ------------------ |
| Banking77 intents   | 9,792           | 91.1                | **91.9**           |
| Banking77 routing   | 9,792           | 96.8                | **97.5**           |
| Hate speech         | 1,000           | 78.0                | **82.3**           |
| Persuasion strategy | 1,002           | 58.2                | **61.6**           |
| Donation outcome    | 500             | 67.5                | **68.0**           |
| Deal reached        | 4,947           | 88.9                | **89.6**           |


*Test scores: accuracy for the Banking77 tasks, macro-F1 for the rest, both on a 0–100 scale. One run per cell.*

The NL classifier matches or beats the fine-tuned encoder on all six tasks, by 3.4 to 4.3 points on hate speech and persuasion and by less than a point elsewhere, which we read as parity. It is not the state of the art: published full fine-tuning on Banking77 intents reaches 94.1. But it is competitive with specialized classifiers. Donation outcome is the odd one out: neither system beats a zero-shot classifier (73.3), because whether someone ends up donating is barely predictable from the conversation.

# Without labels: active learning with the user

The more common case for an agent is that no labelled data exists. Here the builder starts from the description and the unlabelled pool and spends its 100 points.


| Task                | Zero-shot | Opus, 100 points | Opus, all labels |
| ------------------- | --------- | ---------------- | ---------------- |
| Banking77 intents   | 80.2      | 86.3             | **91.9**         |
| Banking77 routing   | 73.7      | 94.0             | **97.5**         |
| Hate speech         | 74.1      | 81.8             | **82.3**         |
| Persuasion strategy | 45.5      | 61.3             | **61.6**         |
| Donation outcome    | **73.3**  | 72.5             | 68.0             |
| Deal reached        | 88.9      | 88.6             | **89.6**         |


*Zero-shot is a Jev classifier built from the class names and description alone. The 100-point column averages three runs of the strategy that scored best on a held-out validation set for that task (next section).*

Wherever the user has something to teach, about 50 labels' worth of their time beats zero-shot by a wide margin: 6.1 points on intents, 20.3 on routing, 7.7 on hate speech and 15.8 on persuasion. On hate speech and persuasion, every budgeted run even beats RoBERTa fine-tuned on twenty times as many labels (81.8 against 78.0, and 61.3 against 58.2 on average). On donation and deal, zero-shot is already at the ceiling and there is nothing to learn.

## Active-learning strategies

How the agent spends the budget matters, so we devised a set of strategies, each a one-page instruction that tells the builder which records to label, when to ask the user, and when to keep a revision:

- **Free**: the builder decides for itself.
- **Uncertainty**: label the records the classifier is least sure about, in small batches, revising after each.
- **Uncertainty + rules**: the same, but turn errors into general rules, and check any rule that moves many records with a label on one of them before trusting it.
- **Policy first**: ask the user about the main policy decisions, build a classifier that mirrors the answers, then calibrate it with labels.
- **Policy, labels first**: check the draft against random labels before asking about edge cases, so that labels can overrule the user's answers.
- **Interview, lean**: read the pool, which is free, ask only about what the text cannot settle, and spend the rest on whatever labels the builder needs.

| Strategy             | Intents  | Routing  | Hate speech | Persuasion | *Donation* | *Deal*     | Gap closed |
| -------------------- | -------- | -------- | ----------- | ---------- | ---------- | ---------- | ---------- |
| Free                 | 86.3     | 92.8     | 79.9        | 60.2       | *69.5*     | *85.7*     | 74%        |
| Uncertainty          | **86.9** | 87.4     | 81.6        | **61.3**   | **_72.5_** | **_89.0_** | 76%        |
| Uncertainty + rules  | 86.7     | 88.9     | **81.8**    | **61.3**   | *71.2*     | *88.6*     | 78%        |
| Policy first         | 85.9     | 93.4     | 78.9        | 60.3       | *70.5*     | *87.1*     | 70%        |
| Policy, labels first | 86.6     | **94.0** | 80.1        | 59.3       | *71.9*     | *84.6*     | 75%        |
| Interview, lean      | 86.3     | 93.2     | 80.0        | 60.0       | *72.0*     | *85.3*     | 74%        |
| Chosen on validation | 86.3     | 94.0     | 81.8        | 61.3       | *72.5*     | *88.6*     | **82%**    |

*Opus builders, 100 points, test set, three runs per cell. The last row takes, for each task, the strategy with the best mean score on a held-out validation set: free on intents, policy with labels first on routing, uncertainty on donation, and uncertainty + rules on the other three. Gap closed is the share of the distance from zero-shot to the all-labels classifier that a strategy covers, averaged over the four tasks with a gap to close: intents, routing, hate speech and persuasion. Donation and deal (in italics) do not count towards it: on donation, zero-shot (73.3) beats the all-labels classifier (68.0), and on deal it is within 0.7 points of it (88.9 against 89.6), less than repeat runs of one strategy differ.*

In our tasks, the best strategy depends on the nature of the task. Some tasks rest on knowledge the builder already shares with the user: on Banking77 intents and persuasion, all six strategies end within about a point or two of one another. Others follow a principle the user can state, and there it is better to ask. On routing, which follows a private mapping of intents to teams, uncertainty sampling is the worst choice: a counter-intuitive assignment sends a whole intent to the wrong team with confidence, so its records never look uncertain. Every run that asked about the routing rules, or bought a label for each intent it could not place, scored 92–95, against 85–90 for every uncertainty run; one round of questions about the routing rules took a first draft from about 80 to 92–94. Others turn on preferences, which we expect to be easier to show than to state, and there it is better to label. Hate speech depends on judgement calls, such as when an insult becomes hate: uncertainty sampling and uncertainty + rules reached 81.6 and 81.8 almost entirely from labels (one question across their six runs), ahead of every other strategy. Finally, some labels are outcomes, with no principle or preference behind them, and there questions can hurt: on deal reached, every lean-interview classifier saved right after the user's answers about borderline negotiations scored lower than the draft before it. We named these kinds of task after seeing the results, and principles and preferences have one task each, so treat the pattern as a hypothesis. No strategy is best everywhere, but the choice can be made without the test set: picking each task's strategy on a small validation set closes 82% of the gap, more than any single strategy.

What the simulated user knows matters too. Our first version answered from the written policy and a small labelled sample, and its answers about edge cases were stricter than its own labels, as annotation guidelines often are stricter than annotators. Builders that took its answers at face value lost accuracy. So we gave it a note on how its labels actually apply the policy, and reran every run that had asked it a question.

# What the classifiers learn

The finished classifiers are compact, readable definitions. Counting the rules in each (the sentences and list items of its instructions and option descriptions) gives a picture of what the builder wrote:

| Task                | Classes | Options | Rules     | Exclusion rules | Words         |
| ------------------- | ------- | ------- | --------- | --------------- | ------------- |
| Banking77 intents   | 77      | 77 (77) | 118 (181) | 27 (51)         | 1,534 (2,413) |
| Banking77 routing   | 6       | 78 (93) | 90 (117)  | 19 (15)         | 926 (969)     |
| Hate speech         | 2       | 8 (13)  | 33 (26)   | 7 (8)           | 615 (505)     |
| Persuasion strategy | 18      | 23 (18) | 46 (24)   | 7 (1)           | 1,005 (553)   |
| Donation outcome    | 2       | 9 (10)  | 22 (18)   | 5 (6)           | 398 (293)     |
| Deal reached        | 2       | 7 (5)   | 22 (9)    | 4 (4)           | 479 (161)     |

*Medians over the final classifiers of all 100-point Opus runs (every strategy, 18 to 19 runs per task); in brackets, the single classifier Opus built from all labels. Counts are for one member of the ensemble, as members are rewordings of each other. Exclusion rules are those that say what does not belong ("not", "rather than", "unless", "except").*

Three things stand out. The builders almost always ask for finer distinctions than the task does: binary tasks get 7 to 9 options, and routing's 6 teams are reached through about one option per intent, each mapped to its team. A good share of the rules, 15% to 23% depending on the task, are exclusions that mark a boundary with a neighbouring option, which is where the classifier's errors are. And the definitions stay short: a few hundred words for a binary task, under 2,000 for 77 intents, so that a person can read the whole classifier in a few minutes. Ten to two hundred times as many labels do not make a classifier much bigger: from all labels, Opus wrote more rules on the Banking77 tasks and fewer on the others, most of all on the conversation tasks, where budgeted builders padded their definitions with the records they had bought (more on that below). Building them is visible too: the builders that logged their reasoning wrote 346 hypotheses across 28 runs (a median of 8 per run), and dropped about one in thirteen of them after testing them on the pool.

# A smaller finding: rules, not examples

Comparing the budgeted classifiers with the ones built from every label, we expected the extra labels to buy a different kind of classifier. They did not: the shapes are the same. But some of the budgeted definitions are full of examples. Our uncertainty-sampling instructions told builders to add the records they labelled as examples, and they did: one persuasion classifier has a field on every option called "labelled examples of messages tagged this way", filled with real lines from the data, typos included ("So would you like to throw these wonderful kills a buck ?"). The builders with every label had been told not to copy training examples. An example only describes itself, and the classifier will never see that record again at test time.

So we gave budgeted builders the opposite instruction: labels are evidence for rules and never part of the classifier. They had to state what a mislabelled record shares with its class as a rule about meaning, test the rule on other records, and keep it only if it holds beyond the record that prompted it. Across five runs matched to uncertainty-sampling runs, the rules-only classifiers contained no pool text, against up to 50 records per run in the baselines, and every one scored at or above the mean of three unconstrained runs: deal reached rose from 89.0 to 90.4, and the other four tasks by 0.2 to 0.6 points. The rules-only runs are single runs, so we read them as "examples are not needed" rather than "rules are reliably better".

The resulting definitions read like an annotation guide. The persuasion builder, for instance, found that questions about the partner's own giving count as personal inquiries, the opposite of what its baseline had decided, and it dropped a hypothesis that moved 13 records on the strength of a single label.

# What we take away

The main answer to the question we started with is yes: an agent can build accurate classifiers on its own. Given the same labels, an Opus builder matches or beats RoBERTa fine-tuned on them on all six tasks. With no labelled data and a budget of about 50 labels' worth of the user's time, it beats zero-shot wherever the user has something to teach, and on two tasks it beats an encoder fine-tuned on twenty times as many labels. And because the classifier is written in plain language, it can be read, audited and changed in one place when the policy changes.

We are releasing the recipes we use: the builder skill, the labelling and questioning strategies, and the tools that go with them, at [github.com/vesko-st/classifier-builder](https://github.com/vesko-st/classifier-builder), along with the [paper](https://github.com/vesko-st/classifier-builder/blob/main/paper/acl/paper.pdf) that has the full results. This is also how we are bringing Jev into [Lightfield](https://lightfield.app): rather than hand-building classifiers, our agent builds and maintains them from a description and a few answers from the user, and Jev runs them over many items quickly and cheaply.