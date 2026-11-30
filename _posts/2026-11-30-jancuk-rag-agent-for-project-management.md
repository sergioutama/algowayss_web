---
layout: post
title: "Jancuk: A RAG Assistant for Long, Document-Heavy Projects"
date: 2026-11-30
category: Blog
description: "How Jancuk, our in-house RAG assistant, is designed to let a project team ask questions of its own documents and chats, see the sources behind each answer, and stay in control."
excerpt: "Long projects bury their own decisions in documents and chat. Jancuk is our design for an assistant that answers from the project's own records, names its sources, and leaves the decisions to people."
---

## The problem

A long project forgets what it has decided. Months in, someone asks a simple question: what did we agree about this definition, and where is it written? The answer exists. It sits in a scope document, was refined in a later draft, and was qualified in a group chat some weeks after that. Finding it means opening folders, scrolling back through chat history, and usually interrupting the senior person who remembers where to look.

On a data and information architecture project for a public-sector client in financial services, the shortage was never records. Scope details, governance rules and working decisions were spread across well over a hundred shared project files and fast-moving team chats. Searching folders by filename stops working at that size, and checking a detail by hand takes senior time away from architecture work.

Jancuk is our design for that problem: an AI assistant placed on top of the project's document repository and reached from the chat the team already uses. It uses retrieval-augmented generation (RAG), which means it looks up passages in the project's own records before it writes an answer. It is designed to do three things: answer plain questions in the flow of work, name the documents each answer was drawn from so a person can check it, and leave every decision with a person.

## What Jancuk is

Jancuk is an in-house chat assistant that we built and run ourselves. It is a general-purpose assistant that serves several workstreams; this post describes the design of its project-facing side, for a document-heavy architecture engagement. This is a design note: it explains how the assistant is put together and why, and it does not report usage figures or results.

People reach Jancuk through ordinary messaging apps. Instead of asking team members to switch to a separate search portal, the assistant sits inside the same chat channels where questions naturally come up. Behind the messaging interface, it connects to a retrieval layer over the project's documents and conversation history, and it suggests follow-up steps for a person to review.

## How it works

The design keeps two kinds of project record, formal documents and informal chat, in separate indexes, and merges what each returns before a language model writes the answer.

![Jancuk architecture: people message Jancuk behind access controls; Jancuk routes models, merges semantic document search and keyword chat search, and cites sources.](/assets/images/blog/jancuk-rag-agent-for-project-management/jancuk-architecture.svg)

At the retrieval layer, Jancuk draws from two sources:

- Project documents: the project's shared files, well over a hundred of them, indexed for semantic search.
- Chat history: team conversation history indexed for keyword search using full-text matching.

When a question arrives, the assistant queries both indexes and merges the two result lists into a single ranked context. Project documents are prioritised above chat history so formal specifications carry more weight than passing remarks. There is no separate reranking model between retrieval and answer generation; ranking relies directly on the merged result order and source priority.

To generate an answer, Jancuk routes between a small and a large language model, depending on how complex the question is. Answers come back with the names of the source documents they were drawn from, so a reader can open the file and check the wording directly.

## Design choices

Three architectural choices shape how the assistant behaves:

- **Answers you can check.** Language models can produce fluent text that drifts from the record. Rather than promising automated fact-checking, the design grounds each prompt in retrieved passages labelled with their source document names and returns that source list with the answer. Naming the sources makes verification fast for the person reading the reply.
- **Simple questions stay light.** Routing between a small and a large language model keeps simple single-source lookups lightweight while reserving larger model capacity for questions that span several documents.
- **The formal record comes first.** Formal project documents and informal chat behave differently. Semantic search over the document index handles phrasing that shifts across drafts, because two sections may describe the same governance concept in different words. Keyword search over the chat index handles exact terms, names, and short references that appear in conversation. Merging both lists, with documents weighted higher, lets chat context supplement the formal records.

## Keeping people in control

On a project for a regulated client, convenience without clear boundaries creates unnecessary risk. The design places explicit operational and human controls around who can reach the assistant, what tools it can run, and how decisions are made:

- **Allowlist and audit log.** Only approved senders may message the assistant. Requests from anyone outside the allowlist are dropped and recorded in an audit log.
- **Rate limiting.** The number of messages the assistant accepts is capped.
- **Confirmation before multi-step plans.** When a request involves a multi-step plan, the assistant pauses for explicit human confirmation before executing the steps.
- **Sandboxed code tools.** Any code-reading or editing tools are confined to a separate, sandboxed working copy.
- **Daily model budget.** A daily budget caps the number of model calls.
- **Human in the loop.** Jancuk recommends options, and a person decides what to act on.

## What a setup like this needs

The pattern does not depend on a particular product. A project that wants something similar needs five things:

- A document repository that is reasonably organised, and permission to index it. Check the project's confidentiality terms first.
- An index over those documents.
- An assistant placed where the team already talks, behind a list of who may use it.
- Answers that name their sources, so checking an answer means opening the named document, not searching for it.
- Human confirmation for anything beyond answering a question, and a cap on how much the assistant may spend.

## Work with us

If your programme has outgrown its folder structure, the same pattern can sit on top of your own document repository: an index of your documents, an assistant your team can ask in the flow of work, answers that name their sources, and controls that keep people in charge. If you would like to explore what that would look like for your project, we would be glad to talk. [Get in touch](/#contact).
