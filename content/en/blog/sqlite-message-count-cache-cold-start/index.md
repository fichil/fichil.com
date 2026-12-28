---
title: "Why a SQLite Count Took 12 Seconds to Fill the Cache and 33–48 ms to Repeat"
date: 2026-12-28T00:00:00+08:00
publication_date: 2026-12-28
slug: "sqlite-message-count-cache-cold-start"
draft: false
tags: ["SQLite", "Caching", "Transactions", "Performance Testing"]
categories: ["Backend Engineering"]
description: "A group message count took 12.21 seconds on the first read and 33–48 ms on five repeats. A rollback and a second writer showed when we could trust the cached result."
ai:
  schema_version: 1
  problem: "Every refresh classified each message in a group again to compute two counts."
  symptoms:
    - "The first count with a cache could be slow even when subsequent reads took milliseconds."
  evidence:
    - "One diagnostic run took 12.21 seconds on the first read and 33–48 ms on five repeats. The last count matched a fresh calculation."
  root_cause: "Classification depended on message content and processing state. The old path repeated that work even for unchanged messages."
  resolution_steps:
    - "Keep each classification in a SQLite temporary table keyed by message ID. Fill gaps before aggregating."
    - "Have temporary triggers on the same connection remove affected classifications when inputs change."
  verification:
    - "With 100 messages, a single state change triggered one reclassification. A rollback restored the count."
    - "An independent three-row test reproduced a stale count after a write from another connection."
  limitations:
    - "The timings cover the count alone. Temporary triggers cannot keep the count current across independent writers."
  applies_to:
    - "Repeated counts over mostly unchanged messages with control over writes on the same database connection."
  keywords: ["SQLite temporary tables", "message counts", "cache invalidation", "transaction rollback"]
---

The first time we asked how many messages in a group needed attention, the answer took **12.21 seconds**. The next five timed reads took 33–48 milliseconds each. We then bypassed the cache and counted again. That took 2.65 seconds and gave us the same totals as the last cached read.

We had been investigating slow replies. These timings came from just two counters on the dashboard, one for pending messages and one for messages still waiting.

The five fast reads made a good case for caching. Someone who opened the dashboard once and left would have seen only the slowest read.

## What a refresh used to do

The dashboard needed both the message content and its processing state to decide which counter, if any, to increment. A message could move out of the pending count without a single change to its text. On every refresh, the old code made that decision again for every message in the group.

We kept each decision in a [SQLite temporary table](https://www.sqlite.org/tempfiles.html), keyed by message ID. A refresh filled in missing classifications and then tallied the group. We still had to count across the group. We saved the work of interpreting unchanged messages.

On the first read the table was empty, so every message needed both a classification and a new entry. We call that a cold read. A warm read can reuse entries. Here, “cold” and “warm” refer only to this table.

## The most useful test result was zero

We added temporary triggers to the two source tables. A trigger removes the affected entry in the same transaction as a relevant change to message content or processing state. The next count fills the gap.

In a regression test we tracked the pending total and the number of calls to the classification function.

1. Start with 100 pending messages. The first count made 100 calls. A repeat made zero.
2. Mark one message as processed inside a transaction. The pending count fell to 99. The function ran once.
3. Roll back the transaction. The count returned to 100, with zero calls.

That last zero told us that the rollback had restored the old classification too. An implementation that started from scratch every time could have passed a test that checked only the totals.

## Report the first read separately

In a separate benchmark with 25,000 synthetic messages, three runs of the old code had a median of about 595 ms. The new path took about 570 ms on its first read. The median of five warm reads was about 16 ms. A single measurement after updating one message came in at about 21 ms.

The first reads in the two experiments were very different. In the opening experiment, we ran the uncached comparison last. We cannot attribute the entire gap to filling the table. We also cannot translate a faster count into a claim about how much sooner someone received a reply.

## What happens when another connection writes?

A [SQLite temporary trigger](https://www.sqlite.org/lang_createtrigger.html) fires only for the connection that created it. We tested the consequence with three synthetic rows, two of them pending.

Connection A populated its cache. Connection B marked one pending row as processed and committed. Back on A, the cache still said **2**. A fresh count of the source rows said **1**. Clearing and rebuilding the cache brought both counts to **1**.

Before using this design, I would list every writer to those two tables. If other connections can change the inputs, arrange for those writes to invalidate the cached decisions too, or count from the source when the number must be exact. Then make the second connection change one row and check what the original dashboard shows.
