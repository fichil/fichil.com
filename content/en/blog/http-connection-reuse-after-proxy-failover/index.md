---
title: "Why HTTP Requests Kept Using the Old Route After Proxy Failover"
date: 2026-12-18T09:10:00+08:00
publication_date: 2026-12-18
slug: "http-connection-reuse-after-proxy-failover"
draft: false
tags: ["HTTP", "Connection Pooling", "Proxies", "Failover"]
categories: ["Backend Engineering"]
description: "Four requests returned HTTP 200. Matching each one to a live proxy connection showed why a retry took the new route while an ordinary request stayed on the old one."
ai:
  schema_version: 1
  problem: "An application could still send a successful request over an old connection after the proxy switched routes."
  symptoms:
    - "An ordinary call and a retry both succeeded after the switch but took different routes."
  evidence:
    - "In an isolated exercise, matching client connections to active proxy records placed the ordinary call on A and the retry on B."
  root_cause: "The local proxy address stayed the same, so the worker could reuse a client with an open connection through the old route."
  resolution_steps:
    - "Include a route generation in the client reuse decision. Use a temporary client for ordinary calls during a route check."
    - "Let a bounded retry wait for its own check within the original deadline."
  verification:
    - "All 70 backend regression tests passed. In isolation both the retry and the first ordinary request after the switch used B."
    - "Two synthetic production requests succeeded over the same connection."
  limitations:
    - "The production check covered reuse on a stable route. It did not measure a change in failure rates for real traffic."
  applies_to:
    - "Workers reuse clients behind a fixed proxy address and the proxy exposes the route of each active connection."
  keywords: ["HTTP connection pool", "proxy failover", "route verification", "retry deadline"]
---

The proxy said it had switched from route A to route B. An ordinary request succeeded. A retry with a time limit succeeded too. Both returned HTTP 200, yet the proxy's active connections showed that only the retry had taken B.

Had we checked just the last request, we would have signed off on a broken switchover.

## Follow the worker that already has a connection

In an isolated exercise, we called the two outbound routes A and B. We sent two requests from the same worker to establish that it could reuse a connection. Then we switched the proxy to B while the connection through A was still usable.

For each response, we took the local source port from the client connection. We matched it against the proxy's active connections, checking the destination host and proxy group as well. That gave us the outbound route for the individual request.

| Request | Target | Used |
| --- | --- | --- |
| 1. First call | A | A |
| 2. Repeat call | A | A |
| 3. After switch | B | A |
| 4. Retry | B | B |

All four responses were HTTP 200. The third call reused the connection from the first two. The retry opened a separate one. **The third call was the revealing test.** It gave a worker with an existing connection a chance to use it again.

## Two routes behind one address

The application always connected to the same local proxy address. The proxy chose how to reach the upstream service. To avoid setting up a connection on every call, the worker kept an HTTP client whose connection pool held open connections for later requests.

The client's reuse rules had no way to see a change inside the proxy. New connections could go through B while the worker still had a usable connection through A. The proxy reported its current selection correctly, and the application reported a successful response. Neither observation told us where that response had come from.

## Make route checks visible to the worker

We added a **route generation**, an identifier that changes when the process monitoring the routes starts a new check. It gives the worker a way to recognize a client left over from an earlier check, even when the proxy address stays the same.

- **On a stable route**, the worker can reuse a client if the generation and the other reuse conditions still match.
- **During a check**, an ordinary request gets a temporary client that closes after use. This avoids the old connection. The proxy may still be deciding which route to use.
- **Once the check finishes**, the next lookup closes the old client if the generation has changed. Subsequent calls can reuse its replacement.

A retry had a separate constraint. It could wait for the route check associated with its task, but the clock started at the first failure. Waiting consumed that same allowance. In one test we kept the check open until the deadline expired and verified that the retry sent no request.

## Start the retry before the switch finishes

For the retest we changed the order. After two calls on A, we started the retry while the route check was still in progress. Once the proxy selected B, we checked the retry and sent another ordinary request from the original worker.

Both went through B. All 70 backend regression tests passed. They included checks that the temporary client closed, the old client was retired and its replacement could still be reused on a stable route.

After deployment, two synthetic production calls returned HTTP 200 over the same connection. That confirmed normal reuse. We tested the switch in isolation, and the production calls gave us no estimate of how much the failure rate changed for real traffic.

For the next failover test, I'd keep one working connection to the old route. Once the proxy reports the switch, give the worker holding that connection one more ordinary request and trace where it goes.
