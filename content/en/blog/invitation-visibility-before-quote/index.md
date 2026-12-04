---
title: "Why Invited Carriers Couldn’t See a Tender Before Quoting"
date: 2026-12-04T09:10:00+08:00
publication_date: 2026-12-04
slug: "invitation-visibility-before-quote"
draft: false
tags: ["SQL", "LEFT JOIN", "Access Control", "Regression Testing"]
categories: ["Backend Engineering"]
description: "A carrier list hid newly published tenders until a quote existed. Here is how a read-only comparison exposed the filter and how the fix preserved the invite and quote boundaries."
ai:
  schema_version: 1
  problem: "An invited carrier could not see a newly published tender before submitting its first quote in a test environment."
  symptoms:
    - "Older, already-quoted tenders appeared. The new tender was missing for two invited carriers who had not quoted."
  evidence:
    - "A read-only comparison returned zero rows with the running filter and one expected row per invited carrier with the revised filter."
  root_cause: "A WHERE condition compared the carrier on an optional quote row. With no quote, the comparison evaluated to unknown and dropped the eligible tender."
  resolution_steps:
    - "Use the authenticated carrier to check invitation scope and keep the existing publication, organization, and quote ownership rules."
    - "Use a left join for optional quote details within the carrier's scope."
  verification:
    - "Check visibility before a quote exists, continued access to existing quotes, and exclusion outside the permitted carrier scope."
    - "After the test deployment, verify the unquoted status and open the quote form."
  limitations:
    - "Verification covered test-environment list visibility and opening the quote form. Production and submitting a new quote were outside scope."
  applies_to:
    - "SQL lists that offer a first action before the record created by that action exists."
  keywords: ["SQL", "LEFT JOIN", "NULL", "invitation scope", "quote ownership"]
---

A carrier opened its tender list in a test environment and saw older tenders it had already quoted on. A new tender, published and sent to that carrier, was missing. The carrier needed to see the tender before it could submit its first quote.

## Compare the invitation with the list result

The published tender had active invitations for two carriers. Neither had submitted a quote for it. A read-only comparison using the filter from the running build returned zero rows for the new tender in both cases. With the revised filter, each comparison returned the expected row. Keeping the tender and invitations fixed isolated the difference to the list query.

## Follow the filter to the optional quote

The query used a left join to attach quote details when they existed. Without a match, the join still produced a row, with the quote columns set to `NULL`. A later filter compared the quote’s carrier with the signed-in carrier. For a row without a quote, that equality evaluated to unknown, so the `WHERE` clause discarded it. MySQL documents this behavior under [outer join simplification](https://dev.mysql.com/doc/refman/8.4/en/outer-join-simplification.html).

The list was therefore treating a submitted quote as a prerequisite for seeing the tender. That broke the first step of the workflow, even though the invitation was already valid.

## Keep eligibility separate from quote ownership

The change used the carrier identity already established by the application to check the invitation scope. The query still applied the existing rules for published tenders, organization scope, and quote ownership. Quote details were available when the current carrier had a matching quote.

The simplified example below shows the two relationships. The carrier value comes from the authenticated session. The validation of the invitation’s status and the rest of the application’s scope rules are omitted here.

```sql
FROM tenders t
JOIN invitations i
  ON i.tender_id = t.id
 AND i.carrier_id = :carrier
LEFT JOIN quotes q
  ON q.tender_id = t.id
 AND q.carrier_id = i.carrier_id
```

A filter in `ON` can restrict which quote is attached while preserving the invitation row. The invitation and the existing scope rules are still needed to decide whether the tender belongs in the list.

## Check the three outcomes

- **Invited, no quote yet.** The read-only comparison recovered the missing result for both invited carriers. In the deployed test build, a carrier saw the tender marked “Not quoted” and could open the quote form.
- **Invited, quote already exists.** Existing quote results and the historical list passed regression checks.
- **Outside the permitted carrier scope.** A read-only negative check confirmed that a mismatched carrier scope did not return the tender.

The verification covered the test environment, list visibility and opening the quote form. It did not extend to production or to submitting a new quote. For any list that offers a user’s first action on a record, include the eligible case where the row produced by that action does not exist yet.
