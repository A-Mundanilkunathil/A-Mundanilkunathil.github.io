---
layout: essay
type: essay
title: "The Unwritten Rules of the Road"
image: ../img/unwritten-rules-of-the-road/carpool-patterns.png
date: 2026-12-10
published: true
labels:
  - Software Engineering
  - Design Patterns
  - Manoa Carpool
---

<img class="img-fluid rounded pb-3" src="../img/unwritten-rules-of-the-road/carpool-patterns.png" alt="Three phone screenshots of a Manoa Carpool trip: the rider's pickup code, the arrived pop-up with Finish trip, and the +15 points celebration">

## Carpools run on rules nobody writes down

If you have ever carpooled with friends, you know there are rules nobody ever says out loud. You don't sit on your phone the whole ride. Whoever drives picks the music. If you live a block off the route, you can just say "drop me off here," and nobody gets mad. Nobody wrote those rules down, but everybody follows them, because they are the solutions that keep working every time a few people share a car.

That is the easiest way I have found to explain design patterns. A design pattern is a known, named solution to a problem that keeps coming up in software. It is not code you copy. It is more like an unwritten rule that experienced developers already follow, and that someone eventually wrote down and gave a name: Singleton, Facade, Observer. The name is the useful part. When I say "that's a Facade," another developer knows the whole shape of the solution without me explaining it from scratch.

## My pattern: work backwards from the outcome

Before the textbook patterns, I have to admit that the pattern I follow most is not in any book. I try to work backwards from the outcome. I figure out what the product has to end up becoming, what it should look and feel like, and what it has to do, and then I build backwards from that.

For Manoa Carpool, our final project, the outcome was clear from day one. In a real carpool you don't want to be on your phone. So unlike almost every other app, the goal of this app is for you to spend as **little** time on it as possible. Setup is the slow part, and we can't avoid that. But once you are in the car, all the app should do is run in the background, check that you are where you say you are, and let you tap one button at the end.

That goal decided a lot of our design. It is also where the textbook patterns come in, because "one button" only works if a lot of complicated stuff is hiding behind it.

## Singleton: one car, not five

Picture five friends who all live in Kaimukī and all have a 9 AM class. If they each drive alone, that is five cars, five parking spots, and a lot of circling the parking structure. If they share one car, everybody gets there and campus has four fewer cars.

The Singleton pattern is the one-car version of a resource in code: there is exactly one instance of something, and everybody shares it. In Manoa Carpool, that something is the database client. `src/lib/prisma.ts` creates a single `PrismaClient`, and 36 files across the app and the tests import that same instance instead of making their own. This matters on Vercel, where the app runs as serverless functions. If every request opened its own database client and connection pool, we would run out of connections the same way a parking structure runs out of spots at 9 AM. One shared client keeps everyone in the same car.

## Facade: "just drop me off at Puck's"

When a rider says "just drop me off at Puck's," they are not thinking about the route, the turns, or traffic. The driver handles all of that. The rider gets a simple sentence, and the complicated part stays hidden.

That is the Facade pattern: one simple interface in front of a complicated system. Our best example is the **Finish trip** button. To the user it is one tap. Behind it, the `finishRide` server action:

* checks the phone's GPS against the drop-off, with some grace for weak GPS,
* makes sure the rider was actually checked in with their pickup code,
* checks whether the other person's phone shows they traveled too, so one tap can finish the ride for both people,
* retries safely if the driver and rider tap at the same moment,
* awards points to the driver and the rider, with a daily cap,
* and sends the notifications and emails.

None of that shows up on the screen. The user just sees a celebration and "+15 points." Each piece lives in its own module (`rideCompletion.ts`, `points.ts`, `notify.ts`, `email.ts`), and the Facade is what lets a student finish a ride without thinking about any of them. That is the "spend as little time as possible on the app" outcome turned into code.

## Flexibility vs. abuse

The hardest part of this project was not any single pattern. It was keeping the app flexible without letting people abuse it. Uber and Lyft can't let you say "actually, drop me at my friend's place" in the middle of a ride. A carpool can, and that flexibility is a big part of why a student carpool should feel better than a rideshare. But every bit of flexibility is also a way to cheat. If finishing a ride is easy, someone can fake rides from their couch to farm points.

That tension is where most of my hardest thinking went, and patterns helped by giving each concern a home. The Facade keeps the user's side simple, so we can change the drop-off mid-ride or finish with one tap. All the anti-abuse checks live behind it, where they can get as strict as they need to be without the user ever seeing them.

## So, what design patterns have I used?

If someone asked me in an interview, I would say this: I have used Singleton to share one database client across a serverless app, and Facade to hide a dozen checks behind one "Finish trip" button. But the pattern I rely on most is working backwards from the outcome, and the outcome for Manoa Carpool was an app you barely have to touch. Good design patterns, like the unwritten rules of the road, are the ones you only notice when someone breaks them.

## How AI was used for this essay

I voice typed my answers, and Claude organized them, fixed grammar, and found the code files for the examples. The ideas are mine. The header image is a screenshot from Manoa Carpool.
