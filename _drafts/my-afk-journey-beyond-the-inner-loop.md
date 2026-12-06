---
title: "My AFK Journey: Beyond the Inner Loop"
comments: true
date: 2026-12-06 19:57:00 +1300
categories:
  - general
tags:
  - ai
  - automation
image: /images/cover.jpg
published: false
---

Over the last few months, something interesting has happened to the way I work as an engineer. I find myself spending less time navigating dashboards and more time simply having conversations.

Sometimes those conversations are with an AI. Sometimes they are with another person, with an AI participating alongside us.

In my previous posts, [AI Coding Frameworks](https://weiyentan.github.io/2026/ai-coding-frameworks/) and [How My AFK Engineering Workflow Actually Works](https://weiyentan.github.io/2026/how-my-afk-engineering-workflow-actually-works/), I described how I built a system for away-from-keyboard (AFK) software development.

This is the next part of that journey. It is less about getting agents to write code and more about how I have learned to work with the system around them.

## Beyond the Inner Loop

The foundation of my AFK workflow is still traditional software engineering. Events travel through Kafka, Event-Driven Ansible evaluates rules, and AWX triggers the appropriate jobs. OpenCode and its agents are responsible for the development and review work at defined points in that process.

I call this the **inner loop**. The AI operates within the software foundations rather than being responsible for the foundations themselves.

Once I had that loop working, a different set of questions started occupying my time. How do I know whether work is progressing? What happens when something fails? How do I investigate and improve the system without going back to manually supervising every step?

That is where the outer loop comes in.

## Did the Job Actually Start?

A fairly typical question I ask ChatGPT these days is whether an AWX job actually started.

Previously, I would have opened AWX, found the relevant job, checked its output, and then worked out which other system I needed to look at next. I might end up switching between a repository, application logs and the automation dashboard before I had enough information to understand what happened.

Now I can ask the question conversationally. Through Model Context Protocol (MCP) tools, ChatGPT can query AWX, look at job output, inspect GitHub or GitLab repositories and investigate other parts of my environment.

The interesting part is what happens after the first answer. Did the development job finish? Did the reviewer start? Did the expected event reach the gateway? What does the code say should happen at that point?

I have found this particularly useful while working on the execution watcher and recovery mechanism in my AFK system. A job completing successfully does not necessarily mean that the next stage of the workflow has been triggered. I need to distinguish between what AWX reports and what the event-driven system has actually recorded.

Being able to investigate those different sources in a single conversation helps me work through that problem. The AI can compare the available evidence, look at the relevant code and help me understand where the failure might be. I can challenge its interpretation or ask it to dig further.

Once I understand the problem, I can turn that conversation into an issue and feed the issue back into the AFK workflow for implementation and review.

The outer loop therefore does not replace the inner loop. It gives me a way to operate and continuously improve it.

## From Dashboards to Conversations

A while back, I came across the suggestion that the age of the dashboard might begin to fall away. I am starting to understand what that means in practice.

When I introduce a new tool into my environment, one of the first things I now look for is whether it has an MCP server or an API that I can expose to my outer-loop agents.

I still need the underlying monitoring, logs and operational records. Dashboards are useful, particularly when I want to see trends or understand a system at a glance. But they are no longer always the first place I go.

Quite often, my primary interface is voice. I can talk through an engineering problem, ask the AI to inspect a system, and follow up on what it finds. If the explanation is easier to understand visually, I can ask for a diagram.

There is a subtle but important difference here. I am not asking an AI to guess what is happening in my infrastructure. I am asking it to use tools to retrieve the information that I would otherwise have had to find myself.

The conversation is becoming the interface to my engineering environment.

## Where Does the Memory Live?

In my previous post, I described how the repository itself acts as durable memory for development agents. Architectural Decision Records (ADRs), specifications and context files give a fresh agent the information it needs to understand a project.

That still works well for decisions that belong to a single repository.

However, as my AFK environment has grown, I have found that some of the decisions do not belong to any one repository. The gateway, automation playbooks, event-driven rules and agent execution components all interact with one another. An architectural decision about how those systems communicate may affect several repositories.

For that kind of information, I have been using Confluence.

I can document an overarching strategy, an integration contract or an operational procedure in one central location. My conversational agent can retrieve that documentation through MCP, and other agents can use CLI access to retrieve relevant context where configured.

This means that I do not have to rely on the AI remembering a conversation from a few weeks ago. I can give it access to the place where that conversation's important decisions were recorded.

What I have noticed in my own interactions with ChatGPT is that it can refer back to the documentation and use that knowledge alongside the information it retrieves from other tools. It has become much more useful to me as an engineering assistant because it is grounded in my environment.

There are now two complementary levels of memory: repository-level context for individual projects, and shared documentation for the systems and decisions that span them.

**The model does not have to remember everything. It needs to know how to find the relevant information.**

## A Note on Models and Cost

One side effect of separating the inner and outer loops is that I do not need to use the same model for everything.

I see a lot of discussion about which model is the most capable, and complaints about changes to ChatGPT's usage limits or model availability. My own experience is somewhat different.

I am not primarily using ChatGPT to perform the heavy programming work. Much of that workload, and the associated token consumption, is handled through OpenCode using models such as DeepSeek. ChatGPT is primarily my conversational interface for investigating, planning, discussing and operating the system.

Because I have grounded that interface with MCP tools and shared documentation, I often find that a lighter model is sufficient for the work I am asking it to do. More complicated investigations still benefit from stronger reasoning when necessary.

I have not personally experienced the same loss of useful functionality that some people describe. That is not a claim that other people's experiences are wrong. It reflects the way I have distributed the work between the two loops.

For me, the useful question is not simply which model is best. It is what I am asking the model to do, and what context and tools I have given it to do that work.

## Engineering Together

Another part of this journey has been learning how to use AI when working with another person. ChatGPT works well for much of my individual outer-loop work, but when it comes to bringing an AI into a shared conversation, tools such as OpenClaw, OpenBot and Hermes Agent give us other ways to collaborate.

Rather than each of us having a separate conversation with our own AI and then trying to reconcile the results, my colleague and I can discuss an idea together with an AI participating in the same conversation.

I tend to think of these tools primarily as outer-loop agents. That does not mean they cannot write code. It means that, in my workflow, their greatest value is in helping us investigate, discuss, design and agree on what needs to be done, rather than acting as the primary mechanism for implementing software. I already have an inner loop built around OpenCode and the engineering processes that support it.

One of the things that has become fundamental to the way we work is [Matt Pocock's skills](https://github.com/mattpocock/skills), particularly `grill-with-docs`.

I previously thought about grilling primarily as a way to get the AI aligned with what I wanted. Working with my colleague has made me appreciate that there is another kind of alignment that matters just as much: alignment between the people involved.

We may both agree that we want to build a particular feature, but that does not necessarily mean we have the same understanding of its behaviour, its boundaries or the architecture behind it. The grilling process helps bring those differences out into the open before we start implementing anything.

The AI can ask questions, challenge assumptions and help us document what we agree on. It is not there to decide which of us is right. It helps us reach a shared understanding and preserve the reasoning behind our decisions.

What has surprised me is how much this improves subsequent conversations as well. When we return to a subject later, the AI can refer to the decisions, terminology and context we have already captured in the Git repository. We do not have to start from scratch every time or hope that the agent remembers what we meant.

It almost feels as though the AI has become smarter. The underlying model may not have changed at all, but its understanding of our project has. It has durable artefacts that explain not only what we are building, but also why we have chosen to build it that way. In our experience, that makes its responses more accurate and better aligned with what we actually want.

Once that understanding is captured in documentation and translated into implementation issues, the inner loop can take over. The quality of that handover matters just as much as the quality of the code that comes out of it.

## Bringing the Two Loops Together

The way I currently think about the relationship is something like this:

```text
         Engineers
    Voice / shared rooms
            |
            v
        Outer loop <------> Shared knowledge
    Conversational agents  Confluence / Git
            |
            +-------------> MCP / CLI tools
            |                   |
            |              Inspect evidence
            |                   ^
            v                   |
     Agreed decisions           |
       and issues               |
            |                   |
            v                   |
        Inner loop              |
     Kafka / EDA / AWX          |
            |                   |
            v                   |
    OpenCode development        |
         and review ------------+
```

The inner loop is where defined work gets executed. The outer loop is where I investigate, make decisions, collaborate with other people and decide what work should enter the system next. The results from execution become evidence that I can use in subsequent conversations.

Documentation connects both loops, giving people and agents a shared place to understand what has already been decided.

## What Has Changed for Me

When I started this journey, I was interested in how I could get AI to develop software without having to supervise every step.

I am still interested in that, but I have come to appreciate that the experience around the automation is just as important as the automation itself.

I can have a conversation about a failed job, inspect the systems involved, understand the source code, document a decision and create an issue without spending the entire process switching between applications. I can also have that conversation with my colleague and use AI to help us clarify what we are trying to achieve together.

I have not stopped being an engineer. I still need to understand the architecture, challenge assumptions, validate the evidence and own the decisions. What has changed is the way I interact with the systems and people around me.

The inner loop gave me a way to automate development. The outer loop is giving me a different way to work as an engineer.

That, for me, has been the most interesting part of the journey so far.
