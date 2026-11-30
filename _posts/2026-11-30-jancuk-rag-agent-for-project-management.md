---
layout: post
title: "Jancuk: Designing a Retrieval-Grounded Assistant for Architecture Projects"
date: 2026-11-30
category: Blog
description: "Reference architecture for Jancuk, an in-house retrieval-grounded chat assistant designed for document-heavy data and information architecture projects."
excerpt: "How we designed Jancuk, an in-house chat assistant that retrieves from project documents and team chats, cites its sources, and keeps people in control."
---

## The problem

Multi-month architecture engagements accumulate material long before final deliverables are written. On a data and information architecture project for a national financial regulator, the challenge is rarely a shortage of records. It is finding and checking answers quickly across all the places project knowledge settles.

Across drafting cycles and reviews, scope details, governance rules, and working decisions spread across shared project files and fast-moving team chats. A definition agreed in one document gets refined in another and debated in a group thread weeks later. Searching folders by filename breaks down once a project spans more than a hundred active files, and scrolling through chat history to verify a detail takes senior time away from architecture work.

We wanted a design that lets people ask plain questions in the flow of work and verify every answer against the underlying records.

## What Jancuk is

Jancuk is an in-house chat assistant running on our own infrastructure. It is a general-purpose assistant that serves several workstreams, and this post describes its project-facing design for a document-heavy architecture engagement.

People reach Jancuk through ordinary messaging apps, in both group channels and direct messages. Instead of asking team members to switch to a separate search portal, the assistant sits inside the same chat channels where questions naturally come up. Behind the messaging interface, it connects to a retrieval layer scoped to the project's documents and conversation history, and it suggests follow-up steps for a person to review rather than acting on its own.

## How it works

The architecture separates two kinds of project records—formal documents and informal chat—into distinct indexes, merges their results without a separate reranking step, and routes questions between language models based on complexity.

![Jancuk architecture: people message Jancuk behind access controls; Jancuk routes models, merges semantic document search and keyword chat search, and cites sources.](/assets/images/blog/jancuk-rag-agent-for-project-management/jancuk-architecture.svg)

At the retrieval layer, Jancuk draws from two sources:

- Project documents: roughly 140 shared project files indexed for semantic search in an embedded vector database.
- Chat history: team conversation history indexed for keyword search using full-text matching.

When a question arrives, the assistant queries both indexes in parallel and merges the two result lists into a single ranked context. Project documents are prioritised above chat history so formal specifications carry more weight than passing remarks. There is no separate reranking model between retrieval and answer generation; ranking relies directly on the merged result order and source priority.

To generate an answer, Jancuk routes between a small language model and a large language model depending on the complexity of the question. Straightforward lookups stay on the smaller model, while questions that draw across multiple documents escalate to the larger model. Every answer names the source documents it used, allowing any reader to open the referenced file and check the wording directly.

## Design choices

Three architectural choices shape how the assistant behaves:

- Grounded answers that name their sources: Language models can produce fluent text that drifts from the record. Rather than promising automated fact-checking, the design grounds each prompt in retrieved passages labelled with their source document names and returns that source list with the answer. Naming the sources makes verification fast for the person reading the reply.
- Model routing by complexity: Routing between a small and a large language model keeps routine single-source lookups lightweight while reserving larger model capacity for questions that span several documents. Both models work from the same retrieved context and follow the same source-naming pattern.
- Two kinds of search, merged with document priority: Formal project documents and informal chat behave differently. Semantic search over the document index handles phrasing that shifts across drafts, because two sections may describe the same governance concept in different words. Keyword search over the chat index handles exact terms, names, and short references that appear in conversation. Merging both lists while prioritising documents ensures that chat context supplements formal records without overriding them.

## Keeping people in control

On a regulatory architecture project, convenience without clear boundaries creates unnecessary risk. The design places explicit operational and human controls around who can reach the assistant, what tools it can run, and how decisions are made:

- Allowlist and audit log: Only approved senders may message the assistant. Requests from anyone outside the allowlist are dropped and recorded in an audit log.
- Rate limiting: Message volume is capped per sender to prevent runaway loops or accidental flooding.
- Confirmation before multi-step plans: When a request involves a multi-step plan, the assistant pauses for explicit human confirmation before executing the steps.
- Sandboxed code tools: Any code-reading or editing tools are confined to a separate, sandboxed working copy, with file access restricted to approved paths.
- Daily model budget: A daily budget caps model calls so automated or repeated queries cannot exhaust capacity unexpectedly.
- Human in the loop: Jancuk recommends options and drafts responses, and a person decides what to accept, edit, or send.

## Work with us

If you are running a document-heavy transformation or regulatory reporting programme and want practical knowledge tooling that keeps people in control, we would be glad to talk. [Get in touch](/#contact).
