---
name: nine-level-prompting-ladder
description: Use the nine-level prompting ladder to improve an AI request from a simple question into a structured, context-rich, tool-aware or multi-agent workflow. Treat the ladder as a practical framework, not an official Microsoft standard.
cowork:
  category: prompt-engineering
  icon: TrendingUp
---

# Nine-Level Prompting Ladder

Use this framework to choose the simplest prompting level that gives reliable output. The ladder is adapted from Jonathan Parsons' LinkedIn post and is a practical model, not an official Microsoft or OpenAI standard.

## The nine levels

### 1. Zero-shot
Ask directly without extra context or examples.

Use for quick, low-risk tasks. Add context when the answer needs to be accurate, specific or repeatable.

### 2. Role prompting
Give the AI a relevant role, such as senior project manager, financial controller or technical editor.

Use a role to set perspective and vocabulary. Do not use a role as a substitute for facts or source material.

### 3. Structured prompting
Define the role, context, task and desired output format.

Minimum template:

- **Role:** who the AI should act as
- **Context:** the facts, files or audience
- **Task:** the exact work to perform
- **Output:** format, length and quality criteria

### 4. Few-shot prompting
Provide two to five representative examples of the desired result.

Use examples to show tone, level of detail, formatting and good/bad boundaries. Keep examples relevant; irrelevant examples can reduce quality.

### 5. Reasoning and verification
Ask the AI to work through the problem methodically and verify the result before answering.

Do not request hidden chain-of-thought. Ask instead for a concise rationale, assumptions, calculations, checks and unresolved uncertainties.

Useful instruction: “List the assumptions, perform the calculation, check the result, and show only the concise reasoning needed to audit it.”

### 6. System-level instructions
Set persistent rules that govern an entire conversation, project or workflow.

Use this for stable tone, privacy rules, output constraints, source requirements and refusal boundaries. Keep standing instructions short and testable.

### 7. Tool use and agentic prompting
Allow the AI to take defined actions such as researching, summarising, creating a file or flagging missing information.

Specify which tools may be used, what requires approval, what must never happen automatically, and how success is verified.

### 8. Context engineering
Provide the right knowledge, not merely better wording.

Select the relevant documents, structured data, examples, prior decisions and constraints. Remove irrelevant context. This is the practical foundation of retrieval-augmented generation (RAG).

### 9. Multi-agent prompting
Split complex work between specialised roles, for example researcher, critic and synthesiser.

Use this only when the task benefits from independent perspectives. Define hand-offs, source requirements, disagreement handling and the final decision owner.

## How to choose a level

1. Start at the lowest level that can reliably solve the task.
2. Move one level upward when output is vague, inconsistent, ungrounded or difficult to audit.
3. Prefer better context over increasingly elaborate wording.
4. Use tools and agents only when the task needs actions or independent checks.
5. Keep a human approval gate for external publication, financial decisions, destructive actions and factual claims that matter.

## Reusable upgrade prompt

```text
Analyse my request and identify the lowest prompting level that should produce a reliable result.
If the request needs a higher level, upgrade it one step at a time.
Return:
1. the chosen level,
2. the upgraded prompt,
3. the context or examples still missing,
4. the verification checks,
5. any action that requires my approval.
Do not invent facts. Mark unknowns as [VERIFY].
```

## Source

Adapted from Jonathan Parsons, “There are 9 levels of prompting”: https://www.linkedin.com/posts/jonathan-parsons-marketing_there-are-9-levels-of-prompting-most-people-share-7533079857199529984-JQO1/
