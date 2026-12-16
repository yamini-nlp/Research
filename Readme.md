<h1 align="center">Research</h1>

<p align="center">Intent modeling research, from formal frameworks to working prototypes.</p>

### Preprints

| Paper | Type | Venue | PDF |
|---|---|---|---|
| [Beyond Surface Affect](#1-beyond-surface-affect) | Theory and framework | TechRxiv, 2026 | [Read](papers/beyond-surface-affect.pdf) |
| [Sentiment-Aware Reflective Writing Systems](#2-sentiment-aware-reflective-writing-systems) | Decision-theoretic framework | TechRxiv, 2026 | [Read](papers/sentiment-aware-reflective-writing.pdf) |
| [YouTube Transcripts vs. Comments](#3-youtube-transcripts-vs-comments) | Exploratory system study | SSRN, 2026 | [Read](papers/youtube-transcript-comment-sentiment.pdf) |

These are preprints and have not been peer reviewed.

---

### 1. Beyond Surface Affect

**Why Sentiment Detection Alone is Insufficient for Intent Interpretation in Human–AI Communication**

*"I think I understand now"* can be a real confirmation or a face-saving way to end an explanation. The words and their sentiment are identical; the context, goals and history are not.

- Contrasts a sentiment classifier `S(x)` with an intent function `I(x, C, G, H)` over context, user goals and interaction history
- Argues by counterexample that `S(x)` does not determine intent
- Defines four failure modes: affective masking, pragmatic inversion, temporal goal drift and communicative role ambiguity
- Proposes **MLIM (Multi-Layer Intent Modeling)**: affective signal, pragmatic encoding, goal-state tracking and intent fusion with entropy-based uncertainty

**Implementation:** I built a prototype of the four MLIM layers into [InterviewIQ](https://interview-iq-umber.vercel.app/) ([code](https://github.com/yamini-nlp/InterviewIQ)), an AI interview coach. Each answer passes through affective, pragmatic, goal-state and intent-fusion layers, built from LLM calls combined with a sentiment lexicon, a Bayesian goal-belief update and entropy-based clarification flags.

**Scope:** The prototype shows the architecture can run end to end. MLIM's accuracy has not yet been evaluated against human-labelled data. The MindNook case observations are qualitative.

[DOI: 10.36227/techrxiv.177274129.99249714/v1](https://www.techrxiv.org/doi/full/10.36227/techrxiv.177274129.99249714/v1)

---

### 2. Sentiment-Aware Reflective Writing Systems

**Modeling Temporal Emotional Patterns with Interpretability and Ethical Safety**

A companion to paper 1 that moves from *what does the user mean?* to *what should the system do?*

- Treats response selection as expected-utility maximization over an uncertain user state
- Models the unequal costs of unnecessary intervention and missed support, with intervention threshold `τ* = C_fp / (C_fp + C_fn)`
- Expresses safety rules as restrictions on the action space
- Proposes a five-layer architecture: sentiment, pragmatics, temporal patterns, goal alignment and utility-based action selection
- Outlines a randomized study to test it against a sentiment-only baseline

**Implementation:** The five-layer framework is implemented as [MindNook](https://mindnook-hcj.vercel.app/) ([code](https://github.com/yamini-nlp/MindNook-HCJ)), a reflective journaling application with user-adjustable intervention costs, per-layer opt-outs and crisis screening.

**Scope:** The utility values are worked examples, and the temporal layer's LSTM uses untrained, seeded weights. The framework has not yet been validated in a controlled study.

[DOI: 10.36227/techrxiv.177274130.07417144/v1](https://www.techrxiv.org/doi/full/10.36227/techrxiv.177274130.07417144/v1)

---

### 3. YouTube Transcripts vs. Comments

**Comparative Sentiment Analysis: Failure Modes and Interpretability in Public Discourse**

Does what a creator says carry the same sentiment as what viewers write back?

- Web application built with Flask and MySQL, using the YouTube Data API
- Token-level VADER for transcripts and an LSTM for comments, trained on VADER-derived labels
- Pilot on 12 videos across five domains
- Failure-mode taxonomy covering transcription errors, domain vocabulary, sarcasm and very short comments

**Pilot status:** Under revision. The application's label mapping for the comment classifier appears inconsistent with its training notebook, which affects the reported comment figures. They should not be relied on until the analysis is re-run.

[DOI: 10.2139/ssrn.6344859](https://doi.org/10.2139/ssrn.6344859) · [Code](https://github.com/yamini-nlp/youtube-sentiment-analysis-ai)

---

## Citation

```bibtex
@misc{devi2026beyond,
  author = {Devi, Gabu Sai Yamini},
  title  = {Beyond Surface Affect: Why Sentiment Detection Alone is Insufficient for Intent Interpretation in Human--AI Communication},
  year   = {2026},
  note   = {TechRxiv preprint},
  doi    = {10.36227/techrxiv.177274129.99249714/v1}
}

@misc{devi2026reflective,
  author = {Devi, Gabu Sai Yamini},
  title  = {A System-Level Framework for Sentiment-Aware Reflective Writing Systems: Modeling Temporal Emotional Patterns with Interpretability and Ethical Safety},
  year   = {2026},
  note   = {TechRxiv preprint},
  doi    = {10.36227/techrxiv.177274130.07417144/v1}
}

@misc{devi2026youtube,
  author = {Devi, Gabu Sai Yamini},
  title  = {Comparative Sentiment Analysis of YouTube Transcripts and User Comments: Failure Modes and Interpretability in Public Discourse},
  year   = {2026},
  note   = {SSRN preprint},
  doi    = {10.2139/ssrn.6344859}
}
```
