---
layout: post
title: "Jancuk: Our RAG Agent for Project Management"
date: 2026-11-27
category: Blog
description: "How Algoway built Jancuk, an in-house retrieval-augmented AI assistant for a document-heavy data and information architecture engagement."
excerpt: "How we built Jancuk, our in-house RAG assistant for a national financial regulator's data and information architecture engagement—and how we keep people in control."
---

## The problem

Multi-month architecture engagements accumulate paperwork long before final deliverables are written. On a data and information architecture (*Arsitektur Data dan Informasi*) engagement for a national financial regulator, the challenge is rarely a shortage of material. It is keeping track of all the places that material settles over months of work.

Across workshops and drafting cycles, project knowledge fragments across shared cloud folders, meeting transcripts, minutes, governance frameworks, clause references, and fast-moving team chats. A scope detail agreed in one document gets refined in a workshop, debated in group chat, and checked against an earlier regulation weeks later. Searching folders by filename breaks down once an engagement spans dozens of active files, and scrolling through weeks of group messages to verify a decision wastes senior time.

We needed a way for the team to ask plain questions across the engagement's actual records without turning consulting work into manual filing.

## What Jancuk is

Jancuk is our in-house AI assistant scoped to one client engagement. It sits inside the team's group chat, answers questions from the project's documents and conversation history, and runs on our own infrastructure.

When someone asks a question in a project channel, routing rules maintained by the team direct the request to the right assistant for that workstream. Behind the chat interface sits a retrieval-augmented generation layer backed by an index built specifically for that engagement. It can also suggest follow-up actions, though it never executes them on its own.

## How it works

Jancuk connects three project sources into one searchable index alongside the team's broader knowledge workflow, with explicit human gates before anything leaves the team or becomes permanent record.

![Jancuk architecture: project team queries Jancuk in group chat; Jancuk retrieves from a hybrid semantic and lexical RAG layer over indexed project documents, meeting notes, and chats alongside the team's vault and curated wiki; human approval gates sit on outbound messages, durable notes, and feature controls.](/assets/images/blog/jancuk-rag-agent-for-project-management/jancuk-architecture.svg)

We index three sources for the engagement:

- Shared project documents synced from our cloud document store, including word-processing files, PDFs, spreadsheets, slide decks, transcripts, and plain-text notes.
- Local files such as meeting transcripts, minutes of meetings, and one-off documents triggered manually or via an administrative command.
- Team chat messages read from our group chat message store, together with transcribed voice notes indexed for search.

Syncing runs overnight on a set cadence: a daily incremental sync for changed project documents, a weekly full refresh, and daily chat indexing. Each indexed passage stores metadata—file name, file type, modification time, source category, project tags, entity references, and a content hash for de-duplication.

Retrieval combines semantic and lexical search on top of an embedded vector database with built-in full-text indexing. A vector search runs alongside a full-text search, and results across multiple tables—covering source files, projects, contacts, and reference collections—are merged using Reciprocal Rank Fusion. Both paths earn their keep on regulatory work: semantic search answers meaning-based questions when wording shifts across drafts, while lexical search locates exact article numbers and clause references.

Alongside Jancuk's project document and chat index, our team runs two broader knowledge layers. A project vault holds short-lived project state—decisions, plans, and session notes—capturing what just happened. A version-controlled wiki holds durable concepts—capturing what something means—checked by automated lint rules, including a requirement that each wiki page stays smaller than the vault note it distills. Volatile state stays in the vault so durable references stay compact.

## How we use it day to day

In daily practice, Jancuk earns its keep as a fast lookup tool across messy, multi-format project records rather than an automated project manager. We rely on it for five routine tasks:

- Document question-answering across shared files, such as checking what a scope or governance document says about a specific topic.
- Exact article and clause lookup, using lexical search to pinpoint cited regulatory provisions.
- Meeting recall over indexed transcripts and minutes to verify what came up in an earlier workshop.
- Daily chat recall across team group conversations when someone needs to check an earlier decision without scrolling through long threads.
- Searching transcribed voice notes, making spoken updates searchable alongside written records.

We keep the claim modest: Jancuk helps people retrieve what is already in the project's records, and the team still owns every deliverable and decision.

## Keeping people in control

On a regulatory engagement, speed without accountability is a liability. We built explicit human controls around what the assistant can send, store, or change:

- Explicit send approval: when the assistant drafts a client message, it stops at a draft and waits for explicit lead approval before anything is sent.
- Feature kill switch: leadership can switch off underperforming features cleanly—backing up settings first—while keeping core retrieval intact.
- Suggestions rather than unprompted action: features built to surface follow-ups only recommend options such as replying, forwarding, or archiving, leaving execution to a person.
- Human-maintained routing: the rules mapping group chats and knowledge bases to assistants are maintained by people.
- Curated memory: assistants can propose session summaries, but only a person decides what becomes a durable vault note, and wiki updates must pass automated lint checks and version control before landing.

## What we learned

Running an internal tool on real consulting work exposes where design assumptions break down. Six honest limits shape how we use Jancuk today:

- We switched off an earlier morning digest. An audit showed it was not surfacing material matters because of an incompatible calendar call, expired email tokens, model-call quota caps, group limits biased toward high-volume chats, and unfinished stub sections. Switching it off kept the rest of the system clean.
- Lexical search does not stem Indonesian words. Inflected forms do not automatically match in full-text queries, so we accepted that gap and leaned on the semantic side of hybrid search instead of maintaining custom stemming.
- Chat indexing is noisy and rebuilds are slow. An internal review graded chat-triage noise precision at 1 out of 5, worsened by a classification step that failed open and stored messages as knowledge when a call failed. Changing chunking or index settings also requires a full rebuild taking multiple days.
- Operational discipline matters as much as retrieval quality. An upstream SDK upgrade once broke imports and took the retrieval service down for days, earlier reviews caught duplicate running processes, and we learned that health checks must inspect actual index content rather than merely whether a service responds.
- Saying no to scope creep protects the budget. We cancelled a proposed codebase-navigation expansion after estimates showed roughly a 40x cost increase without clear user benefit.
- There is no built-in hallucination guard. Retrieval narrows the language model's context to the project's own records, and the team still verifies answers directly against source documents.

## Work with us

If you are running a document-heavy transformation or regulatory reporting programme and want practical knowledge tooling that keeps people in control, we would be glad to talk. [Get in touch](/#contact).
