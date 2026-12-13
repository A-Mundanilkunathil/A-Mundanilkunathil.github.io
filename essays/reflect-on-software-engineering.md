---
layout: essay
type: essay
title: "It Was Never About the Website"
image: ../img/reflect-on-software-engineering/m3-board.png
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - Project Management
  - Ethics
---

<img class="img-fluid rounded pb-3" src="../img/reflect-on-software-engineering/m3-board.png" alt="The Manoa Carpool M3 project board with Todo, In Progress, and Done columns">

ICS 314 looks like a web development class. We learned TypeScript, Bootstrap, React, Next.js, Prisma, and Vercel, and we ended the semester with Manoa Carpool, a ride-sharing app for UH students. But when I look back, most of what I'll actually keep has nothing to do with websites. My interest has always been in the places where software isn't common yet: robotics, construction, agriculture. So the real test of this class for me is whether what I learned works there too.

I'll take three of the course topics and explain what they mean beyond web apps: **Agile project management with IDPM**, **configuration management**, and **ethics in software engineering**.

## Agile and IDPM: work you can see

**Agile project management** is a way of running a project in small steps instead of one big plan. You build something small, show it to people, learn from it, and adjust. The opposite is the "waterfall" style, where you plan everything up front and find out at the end whether you were right. **Issue Driven Project Management (IDPM)** is the version we used in this class. All work is broken into **issues**, small tasks of about three days or less. Each issue has exactly one owner and its own branch named `issue-XX`. It moves across a board from Todo to In Progress to Done, and it only counts as done once it's merged.

On Manoa Carpool, IDPM is what let four people work on one app without stepping on each other. The board was the single source of truth. Anyone could look at it and see who was doing what, what was blocked, and what was left. The best example came after our first real car test. My friends' feedback turned into specific problems, like "No complete ride option for driver" and "Couldn't change the drop-off mid-ride." Each became its own issue (#210 to #215), was fixed on its own branch, and was merged after the tests passed, all before the next ride.

I can easily see myself using IDPM outside web apps, and honestly I wish I had it before. In robotics, a project is a mix of mechanical, electrical, and software work, and the hardest part is knowing what state everything is in. An issue like "mount the lidar and confirm it publishes at 10 Hz" fits IDPM perfectly: small, one owner, a clear definition of done. At the startups I've worked at, projects usually died in the middle, with lots of half-finished work and no one sure what was left. IDPM's rule that **done means merged and verified** is exactly the discipline those projects were missing. It would even work for a construction job: "install the east wall sensors" is an issue, the site foreman is the owner, and the board tells everyone where the build stands.

## Configuration management: knowing exactly what you have

**Configuration management** means keeping track of every version of everything a system depends on, so you can rebuild it, change it safely, and go back when something breaks. In this class that meant Git and GitHub: every change is a commit, every feature is a branch, and `main` always has a version that works. It also covers what's around the code. That includes the database schema and its **migrations** (the step-by-step history of how the database changed), the **environment variables** that hold settings and secrets, and **continuous integration (CI)**, which automatically builds and tests every push.

We learned why this matters the hard way. When we moved our app to a new hosting account, a deploy accidentally picked up my local settings file, and suddenly every sign-in on the live site sent users to `localhost`. The code was fine. The **configuration** was wrong. We fixed it by setting the right value in the hosting settings and telling the deploy tool to never upload local settings files. Another time, two deploys tried to change the database at the same moment and locked each other out. The fix was to let only production deploys run migrations. Neither bug was about writing code. Both were about knowing exactly what was running where.

This transfers directly to robotics, which may need configuration management even more than web apps do. A robot is code, firmware on several boards, calibration files, sensor settings, and a specific set of library versions. Change any one of them and the robot behaves differently. When a robot worked yesterday and doesn't today, the first question is always "what changed?" Without configuration management, nobody can answer it. The same ideas apply: version everything, keep machine-specific settings out of the shared code, and have an automatic check that the whole system still builds and passes tests after every change. The tools would be different, but the habits are the same ones I practiced on Manoa Carpool.

## Ethics: what your software lets people do

**Ethics in software engineering** is about responsibility for what your software does to people, not just whether it works. That covers privacy, safety, fairness, honesty, and how a system can be misused. The ACM Code of Ethics puts it simply: avoid harm, be honest, and respect privacy.

Manoa Carpool made this real, because a carpool app asks students to get into cars with strangers and share their location. We had to decide things that no tutorial covers:

* **Location privacy:** the app shares live location only during an active ride, and only with the people on that ride. When it checks that you're at the drop-off, it stores only the **distance**, never where you actually were.
* **Safety:** sign-up is limited to `@hawaii.edu` emails. Riders show the driver a 4-digit pickup code, and the code only works when both phones are close together, so you know you're in the right car.
* **Honesty:** we removed the fake sample rides from the live site, and our home page says plainly which screenshots use sample accounts. I even caught myself here. I almost inflated my own effort numbers for a class report, then took them back out because they weren't believable.
* **Misuse:** points make the app fun, but they also tempt people to fake rides. So points require a real pickup and a real drop-off, with a daily cap. The hardest design work of the whole project was keeping the app flexible ("just drop me off here") without making it easy to abuse.

These questions get bigger outside web apps. In robotics and construction, software controls machines that can physically hurt people, so "fail safe" becomes a design rule. When in doubt, the system should stop. In agriculture or construction, the people affected by the software often aren't the people buying it, like field workers being tracked by sensors or crews whose jobs change because of automation. Those are exactly the industries I want to work in, and they're the ones where engineers most need to ask who could be harmed, not just whether the feature works.

## What I'm taking with me

If I had to sum up ICS 314 in one sentence: **the code is the easy part**. I wrote that in my first essay of the semester, and the final project proved it. AI wrote much of our code quickly. The hard parts were keeping four people in sync (IDPM), knowing exactly what was running and why it broke (configuration management), and deciding what the app should and shouldn't let people do (ethics). None of those are web skills. They're software engineering skills, and they're what I'll bring to whatever industry I end up building for.

## AI note

I drafted this essay with Claude from my past essays and my work on Manoa Carpool, then reviewed and approved it. The examples are from our project. The header image is a screenshot of our M3 project board.
