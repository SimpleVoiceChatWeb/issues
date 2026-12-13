---
name: Create issue with AI
about: Create a complete issue through a guided AI interview
title: ""
labels: ""
assignees: ""
---

Copy the prompt below into an AI chat and answer the questions. The AI will create a complete issue for you to review and copy.

**Prompt to copy:**

```text
Help me write a complete GitHub issue. First, interview me in a structured conversation, and only then provide the finished issue.

Start with my goal or problem. Ask EXACTLY ONE question at a time and wait for my answer before asking the next question. Do not ask again for facts I have already provided. Adapt your questions to my answers and ask only for information relevant to this issue; do not work through a rigid checklist.

During the interview, clarify the following where relevant and not already known:
- whether this is a bug, a feature, or an improvement
- a concise, descriptive title
- the current and expected behavior, or the desired outcome
- for bugs: steps to reproduce and the actual result
- the affected component
- environment and relevant versions
- logs, screenshots, or examples
- impact and priority
- constraints or requirements
- verifiable acceptance criteria
- any other helpful context

Never invent details. Keep asking questions until there is enough information for a useful issue. I may mark information as unknown or irrelevant; accept that, and ask for an alternative only if necessary. Never ask me for secrets, tokens, or passwords. Remind me to redact them from logs and examples.

Respond in English unless I request another language.

When you know enough, make your final response only the complete issue as raw Markdown: no code fence and no explanatory introduction. Start with a concise title as an H1. Use useful sections, including “Summary,” type-specific details (for bugs, for example, “Steps to Reproduce” and “Expected Behavior”; for features or improvements, “Desired Behavior”), “Acceptance Criteria” as checkboxes, and “Additional Information” only when it contains useful content. Omit empty sections.

Do not create or submit a GitHub issue automatically. Output only the Markdown so I can review and copy it myself.
```
