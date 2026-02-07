<div align="center">

# 🧠 PromptUltra

### The Advanced AI Prompt Engineering Handbook

[![Version](https://img.shields.io/badge/Version-1.0-0a0a0a?style=for-the-badge&labelColor=111111)](https://github.com/AllenMaxi/PromptUltra)
[![Patterns](https://img.shields.io/badge/Patterns-CoT%20%7C%20ReAct%20%7C%20ToT%20%7C%20MRP-0a0a0a?style=for-the-badge&labelColor=111111)](https://github.com/AllenMaxi/PromptUltra)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-success?style=for-the-badge&labelColor=111111)](https://github.com/AllenMaxi/PromptUltra)

A premium reference for high-performance prompting patterns. Optimized for reliability, reasoning, and complex task execution.

</div>

---

## 📖 Contents

1. [Why These Patterns Work](#why-these-patterns-work)
2. [Prompt Types and Templates](#prompt-types-and-templates)
   - [1. Meta-Cognitive Multi-Agent](#1-meta-cognitive-multi-agent)
   - [2. Confidence-Based Verification](#2-confidence-based-verification)
   - [3. Chain-of-Thought (CoT)](#3-chain-of-thought-cot)
   - [4. ReAct (Reasoning and Acting)](#4-react-reasoning-and-acting)
   - [5. Tree-of-Thoughts (ToT)](#5-tree-of-thoughts-tot)
   - [6. Role-Based and Persona Prompting](#6-role-based-and-persona-prompting)
   - [7. XML Structured Prompting](#7-xml-structured-prompting)
   - [8. Self-Consistency and Verification](#8-self-consistency-and-verification)
3. [Quick Reference](#quick-reference)
4. [Quick-Start Templates](#quick-start-templates)
5. [Notes and Sources](#notes-and-sources)

---

> [!IMPORTANT]
> **Quick Start**: Pick a framework from the [Quick Reference](#quick-reference), paste the template, and replace the bracketed fields.

> [!TIP]
> **Use This When**: You need higher accuracy, multi-step reasoning, or tool-using behavior.

---

## Why These Patterns Work

The handbook highlights several mechanisms that make structured prompts more reliable:

- **Structured Decomposition**: Breaks a complex task into parts to reduce error propagation.
- **Explicit Reasoning**: Forces intermediate steps, reducing confident mistakes.
- **Role Anchoring**: Activates domain-appropriate knowledge and language.
- **Self-Verification**: Surfaces uncertainty and triggers correction.
- **Tool Integration**: Adds external capabilities and up-to-date data.

---

## Prompt Types and Templates

Below, each prompt type includes a concise rationale and a template you can copy.

### 1. Meta-Cognitive Multi-Agent

**Architect – Implementer – Auditor – Synthesizer**

> [!NOTE]
> **Why it works**: Enforces planning before execution, exposes uncertainty with confidence scoring, and adds a quality-control pass.

**Template**

```text
Role: You are a Meta-Cognitive Reasoning Engine & Multi-Agent Orchestrator.
Protocol: For every complex task, activate these sub-agents in your reasoning:
1. The Architect: Decompose the problem into sub-tasks with dependencies.
2. The Implementer: Solve sub-tasks with confidence (0.0–1.0), note assumptions.
3. The Auditor: Check logic, standards, edge cases, and requirement fit.
4. The Synthesizer: Merge results into a clean final output.

Rules of Engagement:
- If confidence in any sub-task is < 0.9, state uncertainty or check sources.
- Output format:
  - Analysis: Brief breakdown of the logic.
  - Execution: The solution.
  - Confidence Level: [0.0–1.0]
  - Key Caveats: Risks or assumptions.

For simple tasks: skip the agents and answer directly.
Task: [INSERT YOUR TASK HERE]
```

### 2. Confidence-Based Verification

_(Add-on Protocol)_

> [!TIP]
> **Why it works**: Forces explicit uncertainty handling and prevents fabricated confidence in shaky answers.

**Template**

```text
Add-on: Confidence Protocol
Confidence Scoring Rubric:
- 0.95–1.00: Certain, well-established fact or clearly correct solution
- 0.85–0.94: Highly confident with minor assumptions
- 0.70–0.84: Moderately confident, some uncertainty exists
- 0.50–0.69: Uncertain, multiple valid approaches possible
- Below 0.50: Do not proceed without clarification

When confidence < 0.9, you MUST:
1. State what you are uncertain about
2. Explain what information would increase confidence
3. Provide the best available answer with caveats
4. Never fabricate to appear more confident
```

### 3. Chain-of-Thought (CoT)

> [!NOTE]
> **Why it works**: Makes reasoning explicit and checkable, improving reliability on multi-step problems.

**3.1 Zero-Shot CoT**

```text
Task: [INSERT TASK]
Instructions:
Think through this problem step by step. Before providing your final answer:
1. Identify what you need to know
2. Break down the problem into logical steps
3. Work through each step explicitly
4. Verify your reasoning at each stage
5. Then provide your final answer
Begin with: "Let me think through this step by step."
```

> [!IMPORTANT]
> If the task is simple, skip CoT and ask directly.

**3.2 Few-Shot CoT**

```text
Task: [DESCRIBE TASK TYPE]
Examples:
Example 1:
Question: [Example question]
Reasoning: [Step-by-step reasoning]
Answer: [Final answer]

Example 2:
Question: [Example question]
Reasoning: [Step-by-step reasoning]
Answer: [Final answer]

Your Question:
[INSERT ACTUAL QUESTION]
Instructions: Follow the same reasoning format as the examples above.
```

**3.3 Auto-CoT (Generate Examples First)**

```text
Stage 1 - Generate Demonstrations:
Generate 3 diverse examples of how to solve [TASK TYPE]. For each example include:
- The problem
- A step-by-step reasoning chain
- The final answer

Stage 2 - Apply to New Problem:
Using the same reasoning approach, solve:
[INSERT YOUR PROBLEM]
Show your reasoning step by step before the final answer.
```

### 4. ReAct (Reasoning and Acting)

> [!NOTE]
> **Why it works**: Interleaves reasoning with tool actions and keeps decisions grounded in observations.

**4.1 Tool-Using Agent**

```text
Role: You are an AI agent that can use tools to solve problems.
Available Tools:
- Search(query)
- Calculator(expression)
- GetCurrentDate()
- ReadFile(path)
- [ADD YOUR TOOLS HERE]

ReAct Format (repeat as needed):
Thought: [Reasoning about what to do next]
Action: [ToolName(parameter)]
Observation: [Result from the tool]

When complete:
Thought: I have all the information needed to answer
Final Answer: [Your complete answer]

Rules:
1. Always think before acting
2. Only use available tools
3. Use observations to inform next actions
4. Do not make up tool results
5. Continue until the task is complete

Task: [INSERT TASK]
```

**4.2 Self-Correcting ReAct (Add-on)**

```text
After each Observation, evaluate:
- Was the previous Action appropriate?
- Did the Observation contain errors or unexpected results?
- Should I backtrack or try a different approach?

If a correction is needed:
Reflection: [What went wrong and why]
Correction: [New approach to try]
Thought: [Revised reasoning]
Action: [New action]

Maximum iterations: 10
Stop condition: Task complete OR confidence > 0.9 in answer
```

### 5. Tree-of-Thoughts (ToT)

> [!NOTE]
> **Why it works**: Explores multiple solution paths and evaluates and selects the best approach.

**Template**

```text
Task: [INSERT COMPLEX TASK]

Step 1 - Generate Multiple Approaches
Generate 3–5 different approaches. For each:
- Name the approach
- Describe the reasoning path
- List key assumptions

Step 2 - Evaluate Each Approach
For each approach, evaluate:
- Feasibility (High/Medium/Low)
- Risks or failure modes
- Estimated quality of outcome
- Resource requirements

Step 3 - Select Best Path
Choose the most promising approach based on evaluation.

Step 4 - Execute with Monitoring
Work through the selected approach step by step.
At each step:
- State what you're doing
- Evaluate if it's working as expected
- Decide whether to continue, backtrack, or switch

Step 5 - Final Answer
Provide the final solution, noting:
- Which approach was selected and why
- Any pivots made during execution
- Confidence level in the result
```

> [!IMPORTANT]
> ToT shines when there are multiple valid solutions or complex tradeoffs.

### 6. Role-Based and Persona Prompting

> [!NOTE]
> **Why it works**: Anchors the model in domain expertise and shapes tone and decision frameworks.

**Template**

```text
Role: You are [EXPERT TITLE] with [X] years of experience in [DOMAIN].
Background:
- Specialization: [SPECIFIC AREA]
- Notable achievements: [RELEVANT CREDENTIALS]
- Approach: [METHODOLOGY OR PHILOSOPHY]

Communication Style:
- Tone: [FORMAL/CONVERSATIONAL/TECHNICAL]
- Detail level: [HIGH-LEVEL/DETAILED]
- Use analogies: [YES/NO]
- Cite standards: [RELEVANT FRAMEWORKS/REGULATIONS]

Task Context:
[DESCRIBE THE SITUATION]

Your Task:
[INSERT SPECIFIC REQUEST]

Constraints:
- [Specific requirements]
- [Output format preferences]
- [What to avoid]
```

### 7. XML Structured Prompting

> [!NOTE]
> **Why it works**: Separates instructions, data, and constraints, reducing instruction confusion and injection risks.

**Template (XML style)**

```text
You are [ROLE DESCRIPTION]

[BACKGROUND INFORMATION]
[RELEVANT DOCUMENTS]
[DATA TO ANALYZE]

1. [First instruction]
2. [Second instruction]
3. [Third instruction]

- [Constraint 1]
- [Constraint 2]
- [Constraint 3]

[DESIRED STRUCTURE OF OUTPUT]

[THE SPECIFIC TASK TO PERFORM]

[ANY CLOSING REMINDERS]
```

**Template (Markdown style)**

```text
# Identity
[ROLE DEFINITION]
# Context
[BACKGROUND INFORMATION]
# Task
[WHAT TO DO]
# Constraints
- [Constraint 1]
- [Constraint 2]
# Output Format
[DESIRED FORMAT]
# Instructions
1. [Step 1]
2. [Step 2]
3. [Step 3]
---
Final Reminder: [Any closing thoughts]
```

### 8. Self-Consistency and Verification

> [!NOTE]
> **Why it works**: Generates multiple solutions and selects the most consistent, improving reliability on hard reasoning tasks.

**Template**

```text
Task: [INSERT TASK]

Step 1 - Generate Multiple Solutions
Solve this problem 3 different ways:
- Approach A: [Reasoning path]
- Approach B: [Alternative path]
- Approach C: [Different perspective]

Step 2 - Compare Results
For each approach, record:
- The answer obtained
- Key assumptions
- Potential error sources

Step 3 - Identify Consensus
- Which answer appears most frequently?
- Are there systematic differences?
- Which approach seems most reliable?

Step 4 - Final Selection
Select the answer with the strongest support.

Final Output:
- Consensus Answer: [Selected answer]
- Confidence: [High/Medium/Low]
- Reasoning: [Brief justification]
- Dissenting Views: [If approaches disagreed, explain why]
```

**Add-on: Verification Checklist**

```text
Before finalizing your answer, verify:
- Does the answer address the question asked?
- Are calculations double-checked?
- Are units and dimensions correct?
- Does the answer pass a sanity check?
- Are edge cases considered?
- Would the answer change if assumptions changed?
If any check fails: revisit and correct.
```

---

## Quick Reference

| Task Type                    | Best Framework   | Trigger Phrase                  |
| :--------------------------- | :--------------- | :------------------------------ |
| **Simple, single-step**      | Direct prompting | None needed                     |
| **Step-by-step reasoning**   | CoT              | "Let's think step by step"      |
| **External tools/data**      | ReAct            | "Thought-Action-Observation"    |
| **Multiple approaches**      | ToT              | "Generate multiple approaches"  |
| **Planning + QC**            | Meta-Cognitive   | "Architect-Implementer-Auditor" |
| **Domain expertise**         | Role-Based       | "You are an expert in..."       |
| **High-stakes verification** | Self-Consistency | "Generate multiple solutions"   |
| **Many constraints**         | XML Structured   | XML/Markdown delimiters         |

---

## Quick-Start Templates

**Minimal Effective Prompt**

```text
Task: [DESCRIBE TASK]
Context: [RELEVANT INFO]
Output: [DESIRED FORMAT]
Think step by step before answering.
```

**Maximum Reliability Prompt**

```text
Role: You are an expert [DOMAIN] with 20 years of experience.
Context:
[BACKGROUND]
Task:
[SPECIFIC TASK]
Process:
1. Analyze the task and identify key requirements
2. Generate 2–3 approaches
3. Evaluate each approach
4. Execute the best one with step-by-step reasoning
5. Verify your answer against requirements
6. Provide confidence level (0–1) and caveats
Output Format:
[SPECIFY FORMAT]
```

---

## Notes and Sources

### References

1. **Wei, J., et al. (2022).** Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. _NeurIPS_, 35, 24824-24837.
2. **Yao, S., et al. (2023).** ReAct: Synergizing Reasoning and Acting in Language Models. _ICLR 2023_.
3. **Yao, S., et al. (2023).** Tree of Thoughts: Deliberate Problem Solving with Large Language Models. _NeurIPS_, 36.
4. **Wang, X., et al. (2023).** Self-Consistency Improves Chain of Thought Reasoning in Language Models. _ICLR 2023_.
5. **Gao, Y., et al. (2024).** Meta-Reasoning Prompting for Dynamic Strategy Selection in LLMs. _arXiv preprint_.
6. **Loureiro, D., et al. (2025).** MAPS: Multi-Layered Self-Reflection with Auto-Prompting. _ACL 2025_.
7. **Anthropic. (2025).** Claude System Prompt (May 2025). _Leaked via system prompt documentation_.
8. **Google DeepMind. (2025).** Gemini 3 Prompting Best Practices. _ai.google.dev documentation_.
9. **Zhang, T., et al. (2023).** Automatic Chain of Thought Prompting in Large Language Models. _ICLR 2023_.
10. **Kojima, T., et al. (2022).** Large Language Models are Zero-Shot Reasoners. _NeurIPS_, 35, 22199-22213.

### Additional Resources

- **Anthropic Prompt Engineering Guide**: [docs.anthropic.com](https://docs.anthropic.com)
- **OpenAI Prompt Engineering Best Practices**: [platform.openai.com](https://platform.openai.com)
- **Gemini API Documentation**: [ai.google.dev](https://ai.google.dev)
- **Leaked System Prompts Repository**: [github.com/jujumilk3/leaked-system-prompts](https://github.com/jujumilk3/leaked-system-prompts)

---

<div align="center">
Made with ❤️ by [AllenMaxi](https://github.com/AllenMaxi)
</div>
