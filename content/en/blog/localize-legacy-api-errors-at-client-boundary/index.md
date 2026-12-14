---
title: "Localizing Mobile Errors from a Legacy API"
date: 2026-12-11T09:10:00+08:00
publication_date: 2026-12-11
slug: "localize-legacy-api-errors-at-client-boundary"
draft: false
tags: ["Internationalization", "API Contracts", "Mobile", "Regression Testing"]
categories: ["Frontend Engineering"]
description: "A mobile app showed the same English login error in three languages. A client-side mapping restored actionable messages and kept empty results out of the error path."
ai:
  schema_version: 1
  problem: "A multilingual mobile app displayed English errors even when users selected Chinese or Indonesian."
  symptoms:
    - "Login failures could expose the server's English text."
    - "Network failures and page-level validation could also display fixed-language messages."
  evidence:
    - "The login request used a fixed locale and the legacy API supplied error text without a separate reason code for invalid credentials."
    - "Three invalid login attempts against the test server returned the same English error while the updated UI displayed each selected language."
  root_cause: "The client treated server prose and hard-coded strings as display-ready. Setting the request language alone could not localize a server response that stayed in English."
  resolution_steps:
    - "Pass the selected language on requests where the API accepts it and choose displayed copy using the active UI language."
    - "Map recognized failures to local messages, retaining verified details, and use an operation-specific fallback for unrecognized errors."
    - "Keep successful empty responses on the ordinary empty-state path."
  verification:
    - "The standard build and 81 browser checks passed."
    - "Test-server login covered all three languages. Pickup, delivery confirmation, and network failures used controlled browser cases."
  limitations:
    - "The change was verified in a local browser build and committed locally. Deployment and native Android or iOS testing were outside this verification."
  applies_to:
    - "Localized clients that must continue to consume text-only errors from a legacy API."
  keywords: ["error localization", "locale", "legacy API", "empty state", "Problem Details"]
---

Changing the language of a mobile app ought to change its error messages too. In this case, a driver could switch the interface to Chinese or Indonesian and still see an English message after an unsuccessful login. Network timeouts and validation before submitting a pickup had their own fixed-language messages. Ordinary labels followed the language setting. Error handling depended on where the failure came from.

## Trace the message from request to screen

The login request sent a fixed locale, the value that tells a service which language the client prefers. The client then displayed the returned error text directly. That endpoint could return an English message for invalid credentials without a separate reason code.

Sending the active locale was worth correcting, since some responses can honor it. The test server gave us the evidence for handling the display separately. It still returned the same English message on three invalid login attempts, one per interface language. The app needed its own way to render that recognized failure.

## Preserve the reason when the client recognizes it

The fix addressed API failures, network failures, and local validation. The active interface language determines the displayed wording in all three paths.

For a recognized API failure, the client selects a translated message. When the match can reliably extract a detail, such as the affected reference in a duplicate pickup, the translated message keeps that detail and the relevant next step. A network timeout has its own translated message. Local form validation can use the translation resources directly because the page already knows which rule failed.

An unrecognized server response gets a short message for the current operation, such as “Pickup failed.” This gives up some specificity and avoids guessing the cause from unfamiliar text. A successful response with an empty task list follows the ordinary empty-state path. Treating that result as a failure would turn an idle screen into an error.

## Check the same failure across all three languages

The standard build passed, along with 81 browser checks. The login checks used the local build against the test server. All three invalid attempts returned the same English error, while the page displayed the appropriate Chinese, English, or Indonesian message.

The pickup, delivery confirmation, and network failure cases used controlled responses. Those checks covered the known-error message, the generic fallback, and successful empty results without changing real records. The change was committed locally. Deployment and native Android or iOS behavior were outside the verification.

## Move the error identity into the contract when possible

Matching known text can bridge a legacy contract while the client and server release independently. Each text match depends on the server wording, so treat it as a compatibility rule with tests. If the API can evolve, give each failure a stable identifier and make display text a separate concern. RFC 9457 uses a problem type identifier and advises clients to avoid parsing human-readable detail. [RFC 9457, sections 3.1.1 and 3.1.4](https://www.rfc-editor.org/rfc/rfc9457.html#section-3.1)
