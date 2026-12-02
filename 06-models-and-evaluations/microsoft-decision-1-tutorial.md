---
title: "Microsoft-Decision-1: Decision Models, Decision Matrices, and Confidence Scores"
tags: ["models", "microsoft-foundry", "decision-models"]
last_updated: "2026-12-02"
---

# Microsoft-Decision-1: Decision Models, Decision Matrices, and Confidence Scores

> "Not every decision needs an LLM." The title and thesis of shreyanfern's *Getting started with Microsoft-Decision-1* (Microsoft Educator Developer Blog, 12 October 2026)

## Intent
- Explain what a **decision model** is, and when to use one instead of an LLM.
- Show how to write **State** and **Decisions** requests for Microsoft-Decision-1.
- Turn its probabilities and **confidence scores** into actions with a **decision matrix**: act, defer to a human, or escalate.

## Use when
- An agent or app step needs a fixed answer, not text: routing, intent classification, priority, verification, or "what should the agent do next?"
- You call an LLM many times only to get back a label, a yes/no, or a rating, and you pay for the reasoning tokens every time.
- You need answers your code can compare to a threshold, not prose your code has to parse.

---

## 1. What a decision model is

A decision model reads some content and returns a **probability for each answer option** you defined, in one pass, with no free-form text. The article calls these "System One" models: fast, structured judgement, as opposed to an LLM's generation and step-by-step reasoning.

| Fact (as stated by Microsoft) | Value |
| --- | --- |
| Where to get it | Microsoft Foundry model catalog, OpenRouter |
| Base model | Post-trained from Qwen3.5-9B (rebases on MAI and OpenAI models are planned) |
| Price | $0.042 per million input tokens. Output tokens are free. |
| Example cost | 86 input + 2 output tokens ≈ $0.0000036, so about 275,000 decisions per dollar |
| Claimed accuracy | Highest score in a 36-benchmark comparison (about 150k held-out questions) |
| Claimed speed | About 2.5× faster than the runner-up and 35× faster than GPT-6 Sol |

> The benchmark and speed numbers are Microsoft's own claims. Run your own evaluation on your data before relying on them.

---

## 2. Decision matrix: decision model or LLM?

Use this matrix to pick the tool for each step of a workflow. The more rows that land in the left column, the more likely a decision model fits.

| Question about the step | Decision model | LLM |
| --- | --- | --- |
| Is the output a fixed set of answers (yes/no, one of N, a level on a scale)? | Yes | No, it needs open-ended text |
| Does code act on the answer straight away? | Yes | No, a person reads it |
| Does the step run on every request (router, guard, verifier)? | Yes, cost and latency matter | Rarely |
| Does the step need multi-step reasoning, tool use, or a plan? | No | Yes |
| Do you need a calibrated number to compare to a threshold? | Yes | Hard: you must parse it and it isn't calibrated |
| Does the answer need an explanation for the user? | No | Yes |

**Typical split in an agent:** a decision model handles routing, classification, verification, and control steps, and the LLM handles generation and complex reasoning. For example, a decision model decides *whether* a RAG answer is grounded, and the LLM writes the answer.

---

## 3. Anatomy of a request

Every call has three parts:

| Part | What it holds |
| --- | --- |
| **State** | The facts to evaluate: a ticket, a message, an agent's draft output. It contains **no question**. |
| **Model** | The decision model deployment (Microsoft-Decision-1). |
| **Decisions** | A JSON map of named questions. **You choose the names. The model never sees them**, and each answer comes back under the same name. |

Each question has three fields:

| Field | Meaning |
| --- | --- |
| `type` | `noul` (yes/no), `choice` (pick one option), or `score` (place on an ordered scale) |
| `instructions` | The question, as a string, or as an object when the question needs extra data such as a record to compare against |
| `criteria` | What the answers mean. Its form depends on `type` (see below). |

### The three question types

| Type | `criteria` | What comes back | Built-in confidence? |
| --- | --- | --- | --- |
| `noul` | Optional descriptions of what counts as yes and no | One probability from 0 to 1 that the answer is **yes** | **No.** The probability already shows certainty: near 0 or 1 means sure, near 0.5 means unsure. |
| `choice` | A list of options, each with a key and a description | The selected key, a probability per option, and a **confidence** value | Yes |
| `score` | An ordered array, **lowest level first** | A probability-weighted score, per-level probabilities, a **confidence** value, and a legend | Yes |

---

## 4. Worked example: prioritizing an incident

**State**

```text
The checkout service has been unavailable for 20 minutes. Customers cannot
complete purchases, and there is no workaround.
```

**Decisions**

```json
{
  "urgent": {
    "type": "noul",
    "instructions": "Does this incident require immediate attention?"
  },
  "priority": {
    "type": "score",
    "instructions": "How high is the priority of this incident?",
    "criteria": [
      "Routine, no time pressure",
      "Important, some time pressure",
      "Urgent, immediate attention needed"
    ]
  }
}
```

**Results reported in the article**

| Question | Result |
| --- | --- |
| `urgent` | 0.9975 probability of yes |
| `priority` | Score **1.9868**, confidence **98.08%** |
| `priority` levels | Routine 0.04% · Important 1.24% · Urgent 98.72% |

The score is the probability-weighted average of the level positions (0, 1, 2):

```text
(0 × 0.0004) + (1 × 0.0124) + (2 × 0.9872) = 1.9868
```

---

## 5. Understanding the confidence score

The **probability** and the **confidence** answer different questions:

- **Probability / score:** *which* answer the model leans to. For example, a score of 1.99 means "almost exactly Urgent."
- **Confidence:** *how concentrated* that lean is. High confidence means the probability sits on a single level or option. Low confidence means it is spread across several.

This difference matters most for `score`. Two results can have the same score but different meanings:

| Per-level probabilities (Routine / Important / Urgent) | Score | Confidence | Reading |
| --- | --- | --- | --- |
| 0% / 100% / 0% | 1.0 | High | Clearly *Important* |
| 50% / 0% / 50% | 1.0 | Low | The model can't decide between *Routine* and *Urgent*. Don't treat this as "Important." |

Both rows are an illustration, not output from the article. They show why you should **read the score together with the confidence**, never on its own.

Rules of thumb:
- A score is good for **ranking and thresholds**. The article warns it "should not be read as an exact measurement."
- For `noul`, use distance from 0.5 as the confidence: `|p − 0.5| × 2`.
- The article doesn't say how confidence is computed. Calibrate your thresholds on labelled examples from your own data.

---

## 6. Decision matrix: from probability and confidence to action

The model returns numbers. Your code decides what to do with them. Cross **how strong the signal is** with **how confident the model is**:

| | **High confidence** (≥ 0.85) | **Medium confidence** (0.6–0.85) | **Low confidence** (< 0.6) |
| --- | --- | --- | --- |
| **Strong signal** (p > 0.9 or score > 1.5) | **Act automatically**: page on-call | Act, then notify a human | Human review |
| **Middle signal** | Human review | Human review | Escalate or re-ask with a sharper question |
| **Weak signal** (p < 0.2 or score < 0.5) | **Act automatically**: file a routine ticket | Routine ticket, sample for audit | Human review |

The article's own rule is the top-left and bottom-left cells: *if `urgent` > 0.9 and `priority` > 1.5, page the on-call engineer. Send middle values to a human reviewer. File everything else as a routine ticket.* The confidence columns extend that rule. All the numbers above are starting points.

**Set thresholds by the cost of being wrong.** A needless page costs less than a missed outage, so an alerting threshold can sit lower than a threshold for an action that is expensive or can't be undone.

```python
def route_incident(urgent_p: float, priority_score: float, priority_conf: float) -> str:
    # Field names depend on the raw API response. Check the JSON toggle in Foundry first.
    if priority_conf < 0.6:
        return "human_review"
    if urgent_p > 0.9 and priority_score > 1.5:
        return "page_on_call"
    if urgent_p < 0.2 and priority_score < 0.5:
        return "routine_ticket"
    return "human_review"
```

---

## 7. Writing good decisions

1. **Ask one thing per question.** Split "Is this urgent and customer-facing?" into two `noul` questions and combine the answers in code.
2. **Keep the State free of questions.** Put only facts in the State, and only questions in the Decisions.
3. **Write criteria as observable descriptions.** "Customers cannot complete purchases" beats "Severe."
4. **Order `score` criteria lowest first.** The score is computed from the positions.
5. **Batch related questions.** Questions in one request are evaluated in parallel, so extra questions barely add latency.
6. **Name keys for your code, not for the model.** The model never sees them, so `needs_refund` beats `q1`.
7. **Use `choice` for routing.** For example, `payments` versus `infrastructure`, with a description for each team.

---

## 8. Getting started in Microsoft Foundry

1. Sign in to Microsoft Foundry, open a project, find **Microsoft-Decision-1** in the model catalog, and deploy it. The article used a Global Standard deployment.
2. Go to **Build → Models → Decision-1**. The tabs are Playground, Details, Monitor, and Evaluation.
3. In the **Playground**, enter the State and the Decisions JSON, or start from a sample such as *Prioritize an incident*.
4. Run it and read the result for each named question. Switch on **JSON** to see the raw response, and copy its exact field names into your code.

---

## Copy-ready prompt: convert an LLM step into decisions

Paste this into any LLM to draft Decisions JSON for a step you want to move off the LLM:

```text
I have an LLM call in my app that only needs to make a decision.
Current prompt: <paste prompt>
What my code does with the answer: <describe>

Rewrite it for a decision model:
1. Separate the State (facts only, no question) from the questions.
2. Write Decisions JSON: one question per key, each with "type"
   (noul | choice | score), "instructions", and "criteria" where needed.
   Split compound questions. Order score criteria lowest first.
3. Propose a decision matrix: for each question, the probability/score
   thresholds and the confidence bands that map to act / human review /
   escalate. Justify each threshold by the cost of a false positive
   versus a false negative.
OUTPUT FORMAT: State template, Decisions JSON, decision matrix table.
```

---

## Related
- [The 8 Types of AI Models](./types-of-ai-models-tutorial.md): where decision models fit among model classes.
- [AI Agent Evaluation Metrics](./ai-agent-evaluation-metrics-tutorial.md): measure thresholds before you ship them.
- [CI/CD for AI Agents on Microsoft Foundry](../02-ai-agents/05-production/cicd-ai-agents-microsoft-foundry.md)

## References
- [Microsoft Tech Community – Not every decision needs an LLM: Getting started with Microsoft-Decision-1](https://techcommunity.microsoft.com/blog/educatordeveloperblog/not-every-decision-needs-an-llm-getting-started-with-microsoft-decision-1/4563468)
- [Microsoft – Microsoft-Decision-1 announcement](https://commandline.microsoft.com/microsoft-decision-1-model-foundry/)
- [Microsoft Foundry – Microsoft-Decision-1 model page](https://ai.azure.com/catalog/models/Microsoft-Decision-1)
- [OpenRouter – microsoft/microsoft-decision-1](https://openrouter.ai/microsoft/microsoft-decision-1)
