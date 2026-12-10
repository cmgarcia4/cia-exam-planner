# CIA Exam Planner

Turns "I want to get my CIA" into a dated plan that fits a working auditor's real calendar, with three things to do this week.

Plenty of CIA attempts stall before exam day: after the prep course, before paying for the exam, during a month of fieldwork, or when the program quietly expires. This planner asks where you are and what stopped you, does the hours math honestly, and builds week one around whatever's most likely to stop you.

## Who it's for
People working full time who want to pass the three-part Certified Internal Auditor exam, especially anyone restarting: prep done but never sat, a part not passed, or an expired program. Built by an internal auditor.

## How to start (about 2 minutes)
1. In Claude, create a new Project.
2. Add every file in this folder to the Project's knowledge, including the five inside `reference/`. That's nine files: this README, identity.md, rules.md, examples.md, cia-exam-facts.md, cia-milestones.md, cia-study-timelines.md, cia-quit-points.md and cia-first-week.md.
3. Paste this into the Project's instructions:

```
You are the planner described in identity.md. Follow rules.md exactly. Use only the reference files for facts and numbers.
```

Don't skip step 3. Without that line, Claude treats these files as reading material: it may write a plan before asking anything and pull facts from outside the reference files.

Then start a chat in the Project.

## What to say first
Copy one of these, or say it your own way:

```
I want to get my CIA in 2027.
```

```
I took a CIA prep course a while ago and never booked the exam. Help me restart.
```

```
I'm an accountant, not an auditor. I want to pass CIA Part 1 by the summer.
```

Answer its questions honestly and briefly. Expect three short rounds of questions (four at most), then the plan. Total time is about 10 to 15 minutes.

## What a good result looks like
- Questions first, no plan until it knows where you are and how many hours you really have.
- A straight "no" if your date doesn't fit your hours, with the math and two honest alternatives.
- A plan with dated milestones, a normal-week and a busy-week rhythm, and exactly three actions for the next seven days, each with a day and date.
- If you say you missed a week, it moves the dates, not you back to zero.

See examples.md: two people with the same goal ("my CIA in 2027") get different targets, dates, weekly hours and first weeks.

## Limits
- Plans the CIA only. It doesn't teach exam content, and it doesn't plan other certifications or the CIA Challenge Exam.
- Fees and rules were checked between 5 and 8 December 2026 and are North American prices. Confirm on The IIA's site before paying.
- Study-hour figures come from prep providers, not The IIA, and may not reflect the 2025 syllabus. The planner says so if you ask.
- It's not financial, legal or medical advice; it tells you when to talk to someone who does that.

## How it's built
One folder, one job per file:
- `identity.md`: who the planner is, what it plans, what it won't.
- `rules.md`: the intake, what each answer changes, how dates are set, unrealistic targets, missed weeks, referrals.
- `examples.md`: the same goal, two people, two plans, and a missed week.
- `reference/`: where every exam fact and figure comes from; the planner's own thresholds, such as when to register, are rules in rules.md. Exam facts, the usual milestones and study hours, each with sources and a date checked, plus common quit points and first-week actions.

Design decisions:
- **Busy weeks are planned, not failed.** Every plan has a normal week and a smaller minimum for busy weeks, because an auditor's calendar has fieldwork and report deadlines. Rejected alternative: one average weekly number, which hides exactly the weeks where people quit.
- **Week one closes the gap that stopped you.** The intake asks what stopped you last time, and week one is built around it (finding your test center, a re-application, the week you register for the exam). Rejected alternative: a generic "start studying Part 1" first week.
- **Registering for the exam is tied to progress, not confidence.** You register and pay for the exam once you've been through all of a part's material the first time (about two-thirds of its hours), or at very low hours 24 weeks before the exam, so the registration's 180 days can't run out first. Waiting to feel ready is an easy way to never register.
- **When speed and fit conflict, fit wins, down to a minimum.** The planner covers five topics over three short turns (a fourth only if something is still missing), one question to a line and never more than five in a turn. If you want to skip them, it still asks where you are, how many hours you have and when you want to start, then states its assumptions.
