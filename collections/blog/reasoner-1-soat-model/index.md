Augmented analytics—where AI helps humans explore, interpret, and act on data—has moved from hype to reality. But not all implementations are equal. Anthrena's Reasoner-1 takes a different approach: we combine a strong base model with **Specification-Oriented Agentic Thinking (SOAT)**—structured domain knowledge that steers the model toward analytically useful outputs. Here's what that means in practice, and how it compares to other reasoning models.

## What is Reasoner-1?

Reasoner-1 is Anthrena's analytics-specific reasoning model. It builds on a capable base LLM (GPT-4o) and augments it with Anthrena product context: how analytics runs in the product, what capabilities exist, and how to structure queries for clarity and actionability. The result is a model that "thinks" in terms of your data schema, your business questions, and your need for precise, interpretable answers.

It is *not* a wholly new foundation model. Anthrena does not train frontier models from scratch. We focus on making existing models more effective for analytics by injecting domain knowledge and reasoning patterns.

## The SOAT Approach: Specification-Oriented Agentic Thinking

SOAT is our framework for steering LLMs toward analytical usefulness. The idea is simple: instead of asking a generic model to "answer a question," we give it explicit specifications about:

- **Execution constraints**: SQL runs in your browser; there is one table, no joins to other schemas.
- **Analytical priorities**—trends over time, comparisons, distributions, rates, ratios, outliers.
- **Reasoning steps**—interpret the business question, identify columns and aggregations, plan the query, then write SQL.
- **Output quality**—summaries should cite specific metrics and explain why they matter, not just describe rows.

This is "agentic" in the sense that the model acts as an analytical agent: it plans, reasons, and executes within a well-defined environment. The specifications reduce hallucination and improve consistency because the model knows exactly what it can and cannot do.

## Innovation in Augmented Analytics

Many augmented analytics tools treat the LLM as a black box: ask a question, get a response. Reasoner-1 is different because:

:::cards
### Domain-aware reasoning
The model understands the in-browser SQL dialect, pivot tables, KPIs, and feature influence, so it suggests queries that actually work in your environment.

### Interpretability
Reasoning steps are exposed. You can see how the model interpreted your question, what columns it chose, and why it structured the query the way it did.

### Steerability
Product specs and industry templates let you tune behavior without fine-tuning. Different industries get different analytical priorities.
:::

## How Reasoner-1 Compares to Other Reasoning Models

We want to set realistic expectations. Reasoner-1 is not a replacement for GPT-4o or Claude for general tasks. It is optimized for one job: turning natural language into accurate, actionable analytics.

| Model | Strengths | Limitations |
| --- | --- | --- |
| **Reasoner-1** | Analytics-specific, schema-aware, interpretable reasoning, tuned for Anthrena | Built on GPT-4o; not a standalone model; best for analytics, not general chat |
| **GPT-4o / GPT-4o Mini** | General-purpose, strong reasoning, widely available | No built-in analytics context; requires more prompting for domain-specific SQL |
| **Claude (Sonnet, Opus)** | Strong instruction following, good at structured output | Same as above—no Anthrena product context out of the box |

In practice, Reasoner-1 often produces more reliable SQL and more useful summaries for analytics workflows because it "knows" the product. For general Q&A, creative writing, or tasks outside analytics, a raw GPT-4o or Claude model may be equally or more capable.

## Setting Realistic Expectations

We avoid overhyping. Reasoner-1 will not solve every analytics problem. It can still make mistakes—wrong column names, edge cases in SQL, or summaries that miss nuance. What we aim for is a higher baseline: better defaults, fewer retries, and more interpretable outputs when you need to debug or refine.

If you're evaluating augmented analytics tools, we recommend trying Reasoner-1 alongside GPT-4o and Claude on your own datasets. Compare SQL correctness, summary quality, and how often you need to correct or rephrase. The best model for you depends on your data, your questions, and your workflow.

## Summary

Reasoner-1 is Anthrena's analytics-tuned reasoning model, built on GPT-4o and steered by SOAT—Specification-Oriented Agentic Thinking. It delivers domain-aware, interpretable analytics that fit our product. It is an innovation in augmented analytics because it combines strong base models with structured product knowledge. It is not magic—it is a practical tool that, when used within its scope, can significantly improve how teams explore and reason about their data.
