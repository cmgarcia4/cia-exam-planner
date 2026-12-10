# CIA Exam Planner

**Tell Claude "I want to get my CIA." Get a dated plan that fits your real weeks, with three things to do in the next seven days.**

It's a folder you drop into a Claude Project, for people working full time who want to pass the Certified Internal Auditor exam. It's especially for anyone starting over after a stall, a part not passed or an expired application. Built by an internal auditor.

## Same goal, two people, two plans

Both of them said the same thing: *"I want to get my CIA in 2027."*

| | Dana | Marcus |
|---|---|---|
| **Where they are** | Never applied | Application expired, never sat an exam |
| **Hours a week** | 8, or 4 at month-end close | 3, or 5 using lunch breaks; 1 in report weeks |
| **What gets in the way** | Loses the thread after close | Waits to feel ready |
| **Does the target fit?** | Yes, all three parts in 2027 | No, not by 30 June 2027. It shows the math and offers two options |
| **When to apply** | Now, before the member fee goes up | 4 January, when the non-member fee drops $45 |
| **Last exam** | Week of 25 October 2027 | Week of 1 May 2028 |
| **Finish, with room for one retake** | Week of 29 November 2027 | Week of 5 June 2028 |
| **First thing to do** | Apply to The IIA | Choose a current review course |

[Read both conversations in full](cia-exam-planner/examples.md)

## How it works

```mermaid
flowchart TD
    A["You say your goal"] --> B["It asks about your real weeks"]
    B --> C{"Does your date fit your hours?"}
    C -- Yes --> E["A plan with dated milestones"]
    C -- No --> D["It says so and shows the math"]
    D --> F["You pick an honest option"]
    F --> E
    E --> G["Three things to do this week"]
    G --> H{"Missed a week?"}
    H -- Yes --> I["The dates move and you keep your progress"]
    I --> G
```

## Start in about two minutes

Setup is two things, and the planner needs both:

1. Add the files in the [`cia-exam-planner`](cia-exam-planner/) folder to a new Claude Project. [Its README](cia-exam-planner/README.md#how-to-start-about-2-minutes) lists them.
2. Paste this line into the Project's instructions:

```
You are the planner described in identity.md. Follow rules.md exactly. Use only the reference files for facts and numbers.
```

Without that line, Claude treats the files as reading material and may plan before it asks. The planner's README also has what to say first.

## See it handle the hard cases

| Sample conversation | What to look for |
|---|---|
| [A target that doesn't fit, then two missed weeks](sample-conversations/1-target-that-does-not-fit.md) | It says no before it plans. Later, it moves every date without any scolding. |
| [An expired application with one part passed](sample-conversations/2-expired-application.md) | It won't guess whether the passed part still counts, so it dates the plan both ways. |

Both are simulated runs with made-up people. The planner's replies are word for word.

## Judging this? A five-minute check

1. Say `I want to get my CIA in 2027.` The first reply should be questions, with no dates.
2. Answer as someone with 10 hours a week. Then start a new chat and answer as someone with 2. The plans should differ in dates, weekly hours and first week.
3. After either plan, say `I skipped all of last week.` The dates should move, and nothing should restart.

## What's in here

- [`cia-exam-planner/`](cia-exam-planner/) is the planner. It holds the five things the competition asks for, and its README covers limits and design decisions.
- [`sample-conversations/`](sample-conversations/) is for reading only. It isn't part of the planner.
