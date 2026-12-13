---
layout: essay
type: essay
title: "A Very Confident Pair Programmer"
image: ../img/ai-in-ics314/manoa-carpool-home.png
date: 2026-12-13
published: true
labels:
  - Software Engineering
  - AI
  - ICS 314
---

<img class="img-fluid rounded pb-3" src="../img/ai-in-ics314/manoa-carpool-home.png" alt="The Manoa Carpool home page, built by our team with heavy help from Claude Code">

## I. Introduction

AI changed what it means to be a student in a programming class. A few years ago, the hard part of a software engineering course was getting code to work at all. Now a tool can write working code in seconds, so the hard part has moved. It's knowing what to build, asking for it clearly, and checking whether what comes back is actually right. ICS 314 was the first class I took where AI was openly allowed and encouraged for almost everything, so it was also the first time I could see that shift happen across a whole semester.

The main tool I used was **Claude** from Anthropic, first in the chat app and later as **Claude Code**, which runs in my terminal and can read my files, run commands, and run tests. I used **Whisper**, an open source speech-to-text model, to transcribe recordings of our team meetings. Our project repo also has instruction files written for AI assistants like GitHub Copilot, so any tool a teammate used would follow our team's rules. I leaned on Claude over chat tools like ChatGPT, because once Claude Code could see my whole project, a chat window without that context felt like a step backwards.

## II. Personal Experience with AI

**1. Experience WODs (e.g., E18).** For the practice experience WODs, I tried to solve each one myself first, then switched to AI when I got stuck. Most of the time I got stuck on syntax, not logic. I'm a Python person, so TypeScript syntax was the wall. My prompts were short and specific, like *"what is the syntax for a for...of loop over an object's keys in TypeScript"* or *"why am I getting 'Parameter implicitly has an any type'"*. I also used AI to generate test cases, since that part is about covering cases, not being clever. My code comments disclosed it, for example `// used AI for the reduce grouping and to double check the counts and eslint` on island-cities. **Benefit:** I finished WODs I would otherwise have abandoned. **Cost:** my estimation log shows my syntax recall improved slowly, because I outsourced the exact thing I needed to practice.

**2. Practice WODs.** Same pattern, with one lesson that stuck. On the heat index WOD the instructions said to err on the side of caution, and the AI used `Math.round`. I caught it and asked: *"why would you use round over ceil when the point is to overestimate for safety?"* We switched to `Math.ceil`. AI was useful for speed, but I only caught the mistake because I understood the problem better than the tool did.

**3. Quizzes.** AI was allowed in ICS 314, and I used Claude on the timed quizzes like the Next.js and UI design quizzes. My prompt was basically the quiz instructions plus *"follow these steps exactly, using react-bootstrap, and match the screenshot."* **Benefit:** I finished on time and the code passed ESLint the first time. **Cost:** under a timer, I spent my time checking the output instead of understanding it. When a quiz detail was tricky, like the cornhole scoring rules, AI didn't save me. I lost points because I didn't read the rules carefully, and no prompt fixes that.

**4. Essays.** Every essay on this site was written the same way. Claude interviews me with questions, I voice type messy, honest answers, and Claude organizes them into sections and fixes grammar. The opinions and stories are always mine. For the smart questions essay, the "not so smart question" example was AI-generated, which the assignment suggested. For this design patterns essay, I asked: *"you have access to my existing essays and stuff. ask me questions so we can write up this paper."* **Benefit:** I write much more like I talk, and the essays sound like me. **Cost:** if I don't push back on a draft, it can drift into a smoother voice than mine, so I have to read every line.

**5. Final project.** This is where AI mattered most. I owned the backend for Manoa Carpool, our UH ride-sharing app, and I built most of it with Claude Code: server actions, the database schema, live location sharing, pickup codes, points, notifications, email alerts, and "Trip mode." My prompts were plain requests in my own voice, for example:

* *"the find a ride map lets us click outside of oahu and on other islands, restrict that"*
* *"make it so that when we hover over the bubbles we see the details not on click"*
* *"I want stuff that can be verified with the car... location of the passenger, getting picked up, then getting dropped off"*
* *"maybe we should use a planning mode for this task so we dont waste time on small things when we can make big and good changes"*

That last one was the most useful prompt of the semester. Claude walked through the app as a driver and as a rider on phone-sized screens, then wrote a plan we approved before any code changed. **Benefit:** a team of students shipped a real app that people used in a real car. **Cost:** AI built exactly what we asked for, and sometimes what we asked for was wrong. The first real car test showed the driver had no "Finish ride" button. No test caught that, because no test imagined it.

**6. Learning a concept / tutorial.** I used AI as a tutor when a tutorial and the real world disagreed. With Prisma 7, `migrate dev` stopped generating the client, so seeding failed. My prompt was the error plus *"why does this happen and what's the fix in prisma 7."* For our team planning meetings, I recorded audio and transcribed it with Whisper so we could search what was decided later. **Benefit:** I got unstuck in minutes instead of hours. **Cost:** a fast fix can skip the "why," so I tried to always ask for the reason, not just the command.

**7. Answering a question in class or in Discord.** In class I answered from my own head, because it's live and that's the point. In Discord I used AI mostly to write team messages, not to answer classmates. For example, before the M3 deadline I asked Claude to *"write a discord message to the group about this,"* and it turned a checklist into a clear message with links and who owed what. I didn't use AI to answer classmates' technical questions in the class Discord. A copy-pasted AI answer without context is the kind of answer that sounds right and helps nobody.

**8. Asking or answering a smart question.** My smart questions essay argues that prompting **is** asking smart questions, just faster and more often. Raymond's rules apply directly: give context, be precise, show what you tried, and say what form you want the answer in. The best prompts I wrote this semester read like good StackOverflow questions: *"on iPhone, location sharing stops after a weak-GPS timeout; only a permission denial should stop it. fix that and keep sharing on."* The worst ones were vague, like *"it's broken"*, and got vague fixes.

**9. Coding example.** I asked for small examples all the time, like *"show me how to group an array of cities by island using reduce"* for island-cities, or *"example of a Next.js server action that returns an error object instead of throwing."* That second one became a real pattern in our project. In production, Next.js hides error messages from server actions, so users only saw "Something went wrong." Returning `{ ok, error }` fixed it. **Benefit:** examples tied to my real problem stick better than generic docs.

**10. Explaining code.** I used AI to explain code I didn't write: the course template, Bootstrap classes, and my teammates' branches before merging them. When my fixed-top navbar swallowed my page heading, I asked *"why is my heading hidden under the navbar"* and learned what `fixed-top` actually does. **Benefit:** fast and patient. **Cost:** it explains with confidence even when it's guessing, so I verify the explanation in the browser.

**11. Writing code.** Most of my M3 code was written by Claude Code from my descriptions, and then I tested it and pushed back. My effort tracking shows the shift: features I estimated at three hours took about an hour and a half of coding. The time moved to planning, testing on real phones, and deciding how the app should behave. **Benefit:** speed, and code that already followed our style. **Cost:** it's easy to merge code you couldn't rewrite yourself. I tried to make sure I could at least explain every feature I shipped.

**12. Documenting code.** AI wrote most of our project's documentation with me: the home page User Guide and Developer Guide, issue descriptions, and code comments. For the M3 home page I asked it to *"make sure the github.io has the developer guide and the user guide."* It took fresh screenshots with a Playwright script and rewrote both guides. **Benefit:** documentation actually stayed up to date, which almost never happens on student projects. **Cost:** I had to check that every claim matched the real app. It once described a check as stricter than the code actually was, and I had to correct it.

**13. Quality assurance.** AI-written code almost never had ESLint errors, which is why my coding standards essay says linting isn't the hard part anymore. The real QA was Playwright. Claude wrote end-to-end tests for whole flows, like a full trip with fake GPS, and our CI ran them on desktop browsers and phone-sized screens on every push. When CI failed, my prompt was usually just the failure log plus *"why did this fail on webkit but not chromium."* **Benefit:** a test suite much bigger than we would have written by hand. **Cost:** tests only check what you thought to test. The real car test found bugs that 20 test files missed.

**14. Other uses in ICS 314.** * **Project management:** AI set up our IDPM tools: issue templates, a contribution tracker, an effort tracker, and the effort spreadsheet generator.
* **Effort tracking:** it drafted my M3 effort numbers from the git history. I added a 2.5x multiplier and then took it back out when the totals didn't add up. That story is in my effort estimation essay.
* **Deployment:** it moved our app to a new Vercel account and fixed a sign-in bug that sent users to `localhost`.
* **Recording meetings:** Whisper transcribed our team planning sessions so nobody had to take notes.

## III. Impact on Learning and Understanding

AI made me a faster builder and a slower memorizer. My problem-solving improved, because I spent my time on design questions instead of syntax. How strict should "finish a ride" be? What stops someone from faking rides for points? How do you make an app students barely have to touch? But my syntax recall improved much less than it would have if I had typed everything myself, and my WOD logs show it. I think the trade was worth it, but only because I was deliberate about which parts I let AI do. Understanding concepts like design patterns, IDPM, and testing got *better* with AI, because I could see them applied to a real app at real scale instead of a toy example.

## IV. Practical Applications

Outside ICS 314, I've worked at startups and on robotics projects, where the problem is rarely "write this function." It's usually "connect these systems quickly and make sure it doesn't break." Manoa Carpool was the closest thing to that in this class. Real students signed up, and we tested in an actual car, with real GPS on real phones. AI was very effective at the software side: building features in hours, writing tests, and moving infrastructure. It was not effective at knowing what the real world needed. Things like "students don't want to read instructions in a moving car" only came from putting the app in front of people. That's the most honest evaluation I can give: AI is great at solving the problem you describe, and it has no idea whether you described the right problem.

## V. Challenges and Opportunities

**Challenges:**
* **Confident mistakes:** the rounding bug, and a GPS fix that worked in tests but failed on a real iPhone.
* **Losing track of my own code:** when AI writes a lot of it, I have to keep making sure I understand what was merged.
* **Inflated numbers:** my own effort numbers nearly got inflated because the AI happily did math I asked for without asking whether it made sense.

**Opportunities:**
* **Teach AI work explicitly:** the course could teach how to review AI output, how to write a good spec for a coding agent, and how to test AI-written code, instead of just allowing AI.
* **Use the project repo:** final projects could include instruction files for AI assistants as a graded part of the repo, the same way coding standards are.

## VI. Comparative Analysis

Traditional teaching, like readings, screencasts, and WODs done by hand, is better for **retention**. When I struggled through a CSS layout bug for an hour, I never forgot why `clear` eats your margin. AI-enhanced work is better for **engagement and practical skill**. I stayed motivated because I was building something real instead of a toy, and I practiced the skills that matter on a real team: planning, reviewing, testing, and deploying. The best combination this semester was doing a WOD by hand first, then using AI on the project. Learning the basics without AI is what made me able to catch AI's mistakes later.

## VII. Future Considerations

I think AI will make software engineering education less about writing code and more about **specifying, reviewing, and verifying** it. Courses will probably need to grade how students direct AI: the plan, the prompts, the tests, and the review, not just the final code. The challenge is making sure students still build the foundation to notice when the AI is wrong, because that foundation is exactly what AI makes it tempting to skip. I'd love to see WODs split into a no-AI round for fundamentals and an AI round that is timed against a much bigger task.

## VIII. Conclusion

AI was the most useful tool I had in ICS 314. It was also the easiest one to misuse. It wrote most of my project's code, documentation, and tests, and it helped a student team ship an app that real people used in a real car. But every important lesson came from moments where I had to overrule it: `ceil` over `round`, a Finish button nobody tested for, a multiplier that made my numbers unbelievable. My recommendation for future classes is to keep allowing AI, but teach students to treat it like a very confident pair programmer: fast, tireless, and right most of the time, so you have to stay sharp enough to catch it when it isn't.

## AI note

As with my other essays, this essay was drafted with Claude from my past essays, my assignment AI disclosures, and my work on Manoa Carpool. I reviewed and approved it. The quoted prompts are real prompts I used this semester. The header image is a screenshot of Manoa Carpool.
