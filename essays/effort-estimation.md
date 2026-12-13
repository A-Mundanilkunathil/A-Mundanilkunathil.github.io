---
layout: essay
type: essay
title: "Measure Twice, Commit Once"
image: ../img/effort-estimation/effort-tracker.png
date: 2026-12-12
published: true
labels:
  - Software Engineering
  - Project Management
  - Manoa Carpool
---

<img class="img-fluid rounded pb-3" src="../img/effort-estimation/effort-tracker.png" alt="The Manoa Carpool effort tracker: estimated, actual, coding, non-coding, and AI minutes for each team member">

## The numbers first

Across the three milestones of Manoa Carpool, I recorded effort on 56 issues. Overall I estimated about 81 hours and recorded about 54, which is **0.76x** on the 39 issues with both numbers. So I overestimated by about a quarter. But that total hides two very different stories. In Milestone 1, my nine small setup issues came in at 5.0 hours estimated against 5.2 actual, almost spot on. In Milestone 3, coding came in at about half of what I estimated, and most of the remaining time went to work that wasn't coding at all. This essay is about why.

## How I made my estimates

My estimates came from comparing a new issue to one I had already done. That habit started with the WOD estimation logs earlier in the semester, where I wrote down minutes estimated versus actual for every assignment (8 versus 15, 10 versus 13, 25 versus 19:50). Those logs taught me that my first guess is usually about syntax, while the real time goes somewhere I didn't predict.

For the project, the M1 issues were small and familiar: deploy to Vercel, set up the template, finalize the Prisma schema. I estimated them in minutes from the WODs and was close. For M3 I estimated by size, using earlier features as the yardstick. A small fix like fitting the notification list on a phone was an hour. A new feature with a server action, a page, and a test, like ratings or the pickup code, was two to three hours. The big one, Trip mode, was five hours. Small issues were easier to estimate well, which is one more reason IDPM says to keep issues to a few days or less.

## Was estimating worth it?

Yes, even when the number was wrong, because estimating forced me to think about scope before writing code. When I estimated Trip mode at five hours, I realized it was really five features at once: the trip card, new finish rules, rider points, alerts, and fixes from the audit. So I split it into five issues (#216 to #220). The estimate was what told me the issue was too big.

It also helped the team plan around a deadline. The night before our first real car test, we had about 90 minutes. Rough estimates let us pick which five fixes we could actually ship before people got in the car, and which ideas had to wait.

## What tracking taught me

The most useful thing tracking showed me is that **coding is no longer the slow part**. With AI writing most of the code, a feature I estimated at three hours took about an hour and a half of coding. What took the time was everything around the code: planning, testing on real phones, driving the actual car test, reading teammates' feedback, and deciding as a team how strict the app should be. Moving our hosting to my own Vercel account (#196) was about 30 minutes of coding and two hours of non-coding work. That included setting up the database, environment variables, email, and redirects, and checking that nothing broke for the team.

That changed how I estimate. For my last few issues I stopped estimating "how long to write this" and started estimating "how long until this works in a real car with real phones." The coding part shrank and the testing part grew.

## How I tracked, honestly

I have to be honest that my tracking was not consistent. In M1, I logged time as I worked, and those numbers are accurate. In M3, things moved fast: dozens of issues over a few days, merged one after another before a live test. I did not log time live. Instead, I rebuilt the M3 numbers at the end of the milestone from the commit history (when each issue's commits started and ended, and how big they were), plus my memory of the planning and testing around them.

The commit history only shows when code was written, not the time we spent thinking through problems together: group discussions, the car test, and reviewing feedback. My first instinct was to multiply all my non-coding time by 2.5 to cover that. When I saw the result next to my teammates' numbers, it added up to about 75 hours of M3 work in roughly three days, which I could not physically have spent. So I took the multiplier back out. About half of my non-coding time was AI-assisted, mostly planning and organizing with Claude. My M1 numbers are accurate to a few minutes. My M3 numbers are honest reconstructions that I'd trust to within maybe 30 to 50 percent per issue, and the totals are closer than any single issue.

## What I'd change next time

Track live, with a tool. The rebuild at the end was more work than tracking would have been, and less accurate. Next time I would run a timer like WakaTime for coding and Toggl for non-coding, or at least post a start and stop comment on each issue the way the course suggests. I would also estimate non-coding time separately from the start, since that is the part I keep underestimating. My pattern from the WODs held all the way through the project: my bottleneck keeps moving, and only tracking shows me where it went.

## How I used AI for estimating and tracking

* **Tool:** Claude Code with Claude Opus 5.5, the same assistant I used to build most of the M3 features.
* **What it did:** At the end of M3, I asked it to draft estimated, coding, and non-coding hours for my issues from the git history. It counted commits, lines changed, and the time span for each issue, then proposed one table for all of them.
* **My prompts:** I chose the option to "draft from git history." After reviewing the table, I wrote: "looks good yeah, but can you multiply it by 2.5 thanks. the non coding due to time to think collectively yeah." When it asked how much of the non-coding work was AI-assisted, I said half. After seeing the totals, I reversed the multiplier: "yeah [remove] the 2.5x then."
* **Time:** about 10 minutes of prompting and about 15 minutes reviewing the table. The AI then filled in the board fields and issue descriptions in a few minutes.
* **What I accepted and changed:** I accepted the estimates and coding hours as drafted. I added a 2.5x multiplier to every non-coding number, then removed it again once the AI pointed out that the totals were higher than the days I actually worked. The lesson for me is that the AI was good at the bookkeeping, but checking whether the numbers were believable was my job, and I almost got it wrong.

## AI note

I used Claude to draft this essay from my project data, my past essays, and my estimation logs. I reviewed and approved it. The header image is a screenshot of our team's effort tracker issue.
