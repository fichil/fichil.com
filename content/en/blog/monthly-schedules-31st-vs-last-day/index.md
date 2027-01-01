---
title: "Why a Schedule Set for the 31st Skips February"
date: 2027-01-01T09:10:00+08:00
publication_date: 2027-01-01
slug: "monthly-schedules-31st-vs-last-day"
draft: false
tags: ["Scheduling", "Calendar Arithmetic", "Regression Testing"]
categories: ["Backend Engineering"]
description: "With January 31 as the previous cutoff, one extra checkbox moved the next date from March 31 to February 28. Short months and leap years reveal what a recurring schedule actually means."
ai:
  schema_version: 1
  problem: "A monthly report meant to run on the last day of every month would skip February if the user selected the 31st."
  symptoms:
    - "Starting at midnight on January 31, 2027, the preview jumped to midnight on March 31."
  evidence:
    - "Keeping the 31st selected and adding the last day of the month moved the next cutoff to midnight on February 28."
  root_cause: "A fixed day matches a number. The last day depends on the length of the month. Storing only 31 loses that distinction."
  resolution_steps:
    - "Preserve existing day numbers and save the last-day choice separately. Include days 28 through 31 as candidates only when that option is selected."
    - "Visit valid candidate dates in order and accept a fixed day or a requested month end. A date that qualifies twice yields one cutoff."
  verification:
    - "Checked previews in common and leap years, then saved and reopened the configuration."
    - "An independent calendar check compared six rules over 4,800 months. All 28,800 comparisons agreed."
  limitations:
    - "The checks covered dates and configuration previews. They did not simulate retries, concurrent execution or daylight saving changes."
  applies_to:
    - "Monthly schedules combining fixed days and the last day at a single time of day in one time zone."
  keywords: ["last day of the month", "31st", "leap year", "next cutoff"]
---

In a test of a monthly reporting schedule, I set the previous cutoff to **midnight on January 31, 2027**. With the 31st selected, the preview jumped straight to **March 31**. I left the 31st checked and added “Last day of the month.” The next cutoff moved back to **February 28**.

Both answers were correct. If you need a report every month, only the second schedule covers February.

## January hides the difference

Set up either schedule in early January and the preview says January 31. Even a successful January report tells you very little about which rule the system saved.

Move the starting point to the January cutoff itself and look two dates ahead.

| Selection | Next two cutoffs |
| --- | --- |
| 31st | Mar 31, May 31 |
| Last day | Feb 28, Mar 31 |
| Both | Feb 28, Mar 31 |

The first row matters when upgrading an existing scheduler. Someone may have chosen the 31st precisely to skip short months. Converting every saved 31 to “last day” would add reports in February and April for that user.

## Keep the two choices separate

We left existing day numbers alone and added a separate last-day option to the monthly editor. Someone who needs two cutoffs a month can now pick the 15th and the last day together.

The calculation starts with the selected day numbers. When the last-day option is on, add 28 through 31 to the set of candidates. Those four numbers cover every possible end of a month.

Visit valid candidate dates in order, starting strictly after the previous cutoff. Accept a date if its number was explicitly selected. Also accept it if the last-day option is on and the date ends the month. Stop at the first match.

Take the 15th and the last day at 18:00. Suppose the previous cutoff was February 15, 2028. The 28th makes the candidate list, but tomorrow is still February. The next match is **February 29 at 18:00**.

March tests a different property. With both the 31st and the last day selected, March 31 qualifies twice. Visiting each date once gives us a single cutoff. Asking for the next one after that takes us to April 30.

## Save the rule and check the preview again

In the test environment we selected the 15th and the last day, keeping the default time of 23:59:59. Starting from February 15, 2027, the preview showed February 28 at the same time. We then changed the year to 2028 and the time to 18:00. That produced the leap-day result above. We saved the settings, read them back and reopened the editor. The selections and times agreed.

I also checked the calendar logic in a separate program. One implementation filtered candidate dates. The other walked forward one day at a time and identified the last day by asking whether tomorrow belonged to a different month. Both honored explicitly selected days. I compared the complete lists for each month.

The check covered 4,800 months from 2000 through 2399. I tried the 31st alone, the last day alone, and the last day paired in turn with the 15th, 28th, 29th and 31st. **All 28,800 comparisons agreed.** In 2,000 months there was no 31st. In the other 2,800 the 31st coincided with the last day.

This was a date check for a single cutoff time in one time zone. It didn't simulate daylight saving changes. A single date on the calendar also tells us nothing about whether two workers might both process it.

My first test for a monthly schedule now starts on **January 31**. I check whether February appears, then count the entries for March. A January preview alone would let both rules pass.
