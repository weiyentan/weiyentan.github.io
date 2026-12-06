---
title: "My AFK Journey: Beyond the Inner Loop"
published: false
---

<!-- Working outline — not ready for publication. -->

## Where I started

In my previous two posts, [AI Coding Frameworks](https://weiyentan.github.io/2026/ai-coding-frameworks/) and [How My AFK Engineering Workflow Actually Works](https://weiyentan.github.io/2026/how-my-afk-engineering-workflow-actually-works/), I described the foundations of my AFK workflow. Over the last few months, my focus has shifted from getting AI to write software to changing how I work as an engineer.

## 1. Getting the inner loop right

- Start with conventional software engineering: source control, specifications, event-driven orchestration, development and independent review.
- Kafka, Event-Driven Ansible, AWX and OpenCode provide the execution workflow.
- AI is invoked at defined points by the software foundations, rather than being responsible for the entire orchestration.
- Reliable execution, bounded autonomy and recovery make it possible to step away from individual coding tasks.

## 2. Discovering the outer loop

- Once the inner loop was established, a new question emerged: how do I operate and improve it?
- ChatGPT with Model Context Protocol (MCP) tools became an operational interface across AWX, GitHub, GitLab, Kubernetes and Confluence.
- Personal example: asking whether an AWX job started, inspecting its output, tracing an event through the gateway, examining the source code and identifying a fault.
- Turn the findings into an issue that can be fed back into AFK for implementation and review.
- Keep human decisions and verification distinct from automated execution.

## 3. From dashboards to conversations

- My first question about a tool is increasingly whether it exposes an MCP or an API, rather than whether it has a good dashboard.
- Voice and dictation let me investigate, reason and discuss changes without manually switching between applications.
- AI can create explanations and diagrams grounded in retrieved evidence, while dashboards still serve monitoring and other visual needs.
- Frame this as a personal observation, not a claim that dashboards are obsolete.

## 4. Building shared engineering memory

- Repository-local documentation: ADRs, specifications, and implementation context belonging to one codebase.
- Cross-system documentation: overarching architecture, integration contracts, operational procedures and shared decisions in Confluence.
- MCP and CLI access let agents retrieve relevant documentation across repositories, rather than relying solely on chat history.
- The documentation remains a shared, maintainable source of knowledge for people and agents.

## 5. Engineering together with OpenBot

- Rafael and I use OpenBot in shared rooms to discuss ideas and work through architectural choices.
- Matt Pocock's Grill with Docs approach helps surface assumptions, clarify terminology and align our understanding.
- The goal is not simply alignment between a person and an AI; it is alignment between two people, with AI facilitating the conversation.
- Capture agreed decisions in the appropriate documentation and turn them into actionable work for the inner loop.
- Add a concrete example of a collaborative design discussion, after confirming which example to share publicly.

## 6. Closing the feedback loop

Conceptual diagram to develop for the article:

```mermaid
flowchart TD
    H[Engineers: voice and shared conversations] --> O[Outer loop: ChatGPT and OpenBot]
    O --> T[MCP and CLI tools]
    T --> E[Execution evidence and source code]
    T --> K[Shared documentation and repository context]
    E --> O
    K --> O
    O --> D[Human-aligned decisions and issues]
    D --> I[Inner loop: event-driven orchestration]
    I --> A[Development and review agents]
    A --> E
```

## 7. What I have learned

Conversation is becoming my primary engineering interface. Documentation provides durable shared memory. The software foundations provide reliable execution. AI connects these layers, but people still own the decisions and the engineering outcomes.

The journey has not simply been about automating code. It has been about learning how to operate, improve and collaborate around an AI-assisted engineering system.

<!-- Before publishing: expand personal anecdotes, verify product/skill names and links, and review the diagram and blog front matter against the site's conventions. -->
