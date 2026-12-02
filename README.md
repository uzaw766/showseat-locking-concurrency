# Design Movie Ticket Booking System LLD: ShowSeat Modeling, Three Seat-Locking Strategies, and the Concurrency Follow-Ups That Decide the Interview (With a $99/Year Practice Plan)

The movie ticket booking system (think BookMyShow or Fandango) looks like a simple CRUD exercise: pick a movie, pick seats, pay, get a ticket. Interviews are won or lost in the concurrency section, and the CRUD scaffolding rarely decides anything. What the interviewer actually wants to see is three things: how you handle concurrent resource allocation when two users grab the same seat, how you model a booking's state machine with time-bound holds, and how you separate static data (Seat) from dynamic data (ShowSeat).

This article walks through the full design: a requirements scope that fits a 60–90 minute round, the entity model that most candidates get wrong, three competing approaches to seat locking with their trade-offs, the booking lifecycle with TTL expiry, dynamic pricing, and the follow-up questions about Redis caching and virtual waiting rooms. At the end, if you want structured practice for this and similar machine coding rounds, I'll cover what AlgoMonster's Low-Level Design course costs and which plan makes sense.

> **Quick pick:** AlgoMonster Pro includes a dedicated Low-Level Design course alongside its DSA pattern library, at **$99/year** or **$189 lifetime** (both currently shown at 50% off on its pricing page; there is also a free tier). 👉 [See AlgoMonster Pro's current price and full course list](https://algo.monster/subscribe?fpr=li69)

## AlgoMonster plans at a glance

This question is one of several LLD problems commonly asked at Amazon, Flipkart, Ticketmaster, and Paytm, and it usually appears as a machine coding or hands-on round rather than a whiteboard sketch. If you're building a practice plan around it, here is the full current plan lineup from AlgoMonster's pricing page:

| Plan | Price & billing | What you get | Link |
| --- | --- | --- | --- |
| Free | $0 | Limited AI assistant usage, community support | [Try the free tier first](https://algo.monster?fpr=li69) |
| Pro – Yearly | **$99/year**, billed annually (shown as roughly $8.25/month) | Core Patterns, Company Question Banks, AI Coding Interviews, the Low-Level Design course, Foundation, LLM Fundamentals, Agentic Workflows, plus free updates | [Get Pro Yearly at the current 50%-off price](https://algo.monster/subscribe?fpr=li69) |
| Pro – Lifetime | **$189 one-time** ($378 list price) | Same content as Yearly, no renewals ever | [Get Pro Lifetime for a single payment](https://algo.monster/subscribe?fpr=li69) |

Two things worth knowing before you pick: there is no monthly plan, so full access means committing to at least a year, and the 50% discount is displayed as a "limited-time offer" with no stated end date. Prices on this platform have also moved around; more on that in the practice section below.

## Step 1: Scope the requirements before writing any code

A common way to lose this interview early is to accept every requirement the interviewer mentions. Four functional requirements is the right scope for a 60–90 minute session. As one detailed LLD walkthrough put it: "Anything more and you'll run out of time before covering concurrency — which is where interviews are actually won or lost."

A workable functional set:

1. Browse movies, theatres, and shows (search by city or date)
2. View a seat map and select seats
3. Temporarily hold selected seats with a time-bound window (10 minutes is the standard answer)
4. Complete payment, and support cancellation that releases seats back to inventory

Two non-functional requirements that matter more than they look:

- **No double-booking.** Concurrent seat selection must be handled correctly. This is the core of the interview.
- **Near real-time availability.** Seat availability must reflect changes quickly without hammering the database.

Seat categories (Regular / Premium / Recliner, or Silver / Gold / VIP) are worth including because they give you a natural hook for the Strategy pattern in pricing. Explicitly declare payment gateway integration out of scope or simulated; spending twenty minutes designing a payment abstraction before you've touched seat locking is a losing trade.

## Step 2: Model the entities, and get ShowSeat right

The full entity list: **Movie, Theatre, Screen, Seat, Show, ShowSeat, Booking, Payment, User**. The one that trips up most candidates is ShowSeat.

ShowSeat is the join entity between Show and Seat, and it holds everything dynamic: the current availability status, the computed final price, and the lock state. The mistake is putting `SeatStatus` on the Seat entity. The same physical seat has different availability across different shows, so its status cannot live on Seat itself. A dictionary of seat IDs mapped to statuses on the Show class also works, but a ShowSeat entity maps directly to a database table you can query and lock efficiently.

A practical field layout for a seat in this design:

- `seat_id`, `row`, `number` — physical identity
- `category` — Silver, Gold, VIP, or your equivalent
- `base_price` — the static price
- `status` — AVAILABLE / HELD / BOOKED
- `held_by`, `held_until` — who holds it and until when
- `booked_by` — set on payment confirmation

Three statuses are enough: AVAILABLE, HELD (temporarily reserved, expires on timeout), and BOOKED (payment confirmed). Similarly, a Booking moves through PENDING, CONFIRMED, CANCELLED, and EXPIRED.

One more modeling note: Movie is a pure catalog entity. It's read-heavy and rarely changes, which makes it a good candidate for independent caching that stays out of your booking write path.

## Step 3: Seat locking — the section the interview actually tests

There are three defensible implementations of seat holds, and good interviews end with you explaining the trade-off between them rather than insisting one is "the answer."

### Option 1: Showtime-level lock with all-or-nothing holds

Take a single lock per showtime. Inside the lock, validate that every requested seat is available; if even one isn't, throw and hold nothing. This all-or-nothing behavior prevents the nasty partial state where a user thinks they got seats 5A and 5B but only got 5A. Once validated, mark all seats HELD with a `held_until` timestamp ten minutes out.

Expiry can be handled lazily: whenever availability is checked, a HELD seat whose `held_until` has passed flips back to AVAILABLE. At low traffic this needs no background cleanup at all. At high traffic, add a background job scanning for expired holds.

This approach is simple and correct. Its cost is throughput: one long transaction for the entire showtime means users booking unrelated seats in the same screen wait on each other.

### Option 2: Seat-level locks with ordered acquisition and rollback

Give each seat its own lock, so concurrency checks stay localized instead of locking the whole show. The critical detail is deadlock prevention: sort the requested seat IDs before acquiring locks. That guarantees concurrent threads requesting overlapping seats always acquire them in the same order, so nobody ends up holding seat A while waiting on seat B that someone else holds while waiting on A.

If any single seat fails to reserve, run an immediate rollback releasing every seat already acquired in that transaction. This design supports much higher concurrency than Option 1 but requires you to handle deadlocks, partial acquisitions, and rollback paths correctly, which is exactly the kind of complexity an interviewer will probe.

### Option 3: A dedicated lock service with two-pass checking

The sharpest version of this design separates the lock service from the booking flow and changes *when* locking happens. Seats clicked in the UI acquire no lock at all; you just show a warning like "Complete booking soon or seats may be taken." Locking on every click would hammer the lock service and block seats for users who are only browsing. The lock is acquired when the user hits "Proceed to Payment."

The locking service itself uses a two-pass strategy keyed on `showId:seatId`:

- **Pass 1:** check every requested seat before locking any. If one is already locked, fail fast rather than partially locking.
- **Pass 2:** all clear, so lock them all with a 10-minute TTL.

Register this service as a singleton. With in-memory storage, one instance means one source of truth for lock state; two instances under the same process would let the same seat get double-booked.

### The database layer: optimistic locking

For any of the above backed by a real database, optimistic locking on the status column is the standard answer:

sql
UPDATE seats SET status='held' WHERE seat_id=? AND status='available';
-- proceed only if rows_affected == 1


If the row count is 0, another transaction won the seat and you return a conflict. It's worth also being able to name the conceptual ladder here: pessimistic locking (lock before you act), optimistic locking (act, then verify with a version or status check), and distributed locks (Redis or ZooKeeper when the lock must span service instances). Knowing when each applies is a frequent follow-up on its own.

## Step 4: The booking lifecycle and why the TTL expiry job is not optional

The pipeline runs in two phases:

1. **Create booking:** lock seats (all-or-nothing), transition them to HELD/RESERVED, create a Booking in PENDING state with a 10-minute expiry.
2. **Confirm or expire:** on payment success, confirm the booking, flip seats to BOOKED, and release the operational lock since the permanent database state now makes it redundant. On payment timeout or cancellation, transition to EXPIRED or CANCELLED and release all held seats back to AVAILABLE.

Confirmation must re-check the TTL. If the booking window elapsed while the user was on the payment page, the confirm call should fail and the seats should be released, never confirmed against a stale hold.

The background expiry job deserves explicit mention in your interview. Without it, failed bookings hold seats hostage until the lock naturally expires, and depending on your design the lock may not expire at all if nothing reads it. A scheduled task that scans for stale PENDING bookings, unlocks their seats, and marks them EXPIRED closes that loop. In a demo setup you can shrink the TTL to 1.5 seconds and script the whole story: user A reserves two seats successfully, a concurrent request for one overlapping seat fails and rolls back cleanly, user C's booking expires after the TTL, and user D immediately books the same seats. That five-line sequence demonstrates every property the interviewer cares about.

## Step 5: Pricing strategy and the patterns to name out loud

Pricing is where you show the Strategy pattern. A `PricingStrategy` interface with concrete implementations keeps pricing logic decoupled from core models:

- Silver base $100, Gold $150, VIP $250
- Weekend multiplier ×1.25 (`isWeekend ? base * 1.25 : base`)

Surge pricing, weekend pricing, and a plain base strategy are all valid interchangeable implementations, and a pricing context can select one at runtime without the booking service knowing or caring which is active.

The pattern map for the whole design, which you should be able to justify per instance:

- **Strategy** for pricing (and potentially payment methods)
- **State** for the Booking state machine (PENDING / CONFIRMED / EXPIRED / CANCELLED) so seat operations match the transaction flow
- **Singleton** for the lock service or booking service, so there is one source of truth for lock state
- **Observer** for post-confirmation side effects: publishing a BookingConfirmedEvent lets email, SMS, and loyalty-point handlers run independently of the booking flow

## Step 6: The follow-up questions that separate offers from rejections

Once the core design stands, interviewers push on scale:

- **Redis seat map cache.** Cache seat availability per show, populate it when the show is created, and invalidate or update it on every status change. The three states (AVAILABLE / RESERVED / BOOKED) render directly from cache.
- **Virtual waiting room.** For high-demand sales (the "Taylor Swift effect"), queue users before they hit the seat map so a thundering herd doesn't take down the booking database.
- **Refund ladder.** A concrete policy beats vague talk: more than 24 hours before showtime, full refund; more than 4 hours, 50%; within 4 hours, no refund.

Four takeaways worth reciting to yourself before the round: put `SeatStatus` on ShowSeat, not Seat; make seat locking all-or-nothing, because partial locks cause ghost reservations; lock on "Proceed to Payment," not on seat click; and never skip the TTL expiry background job. Get those four right and you'll handle every follow-up an interviewer throws at you.

## Practicing this question: what AlgoMonster costs and who each plan fits

Reading one walkthrough rarely makes this stick. Machine coding rounds reward having implemented the two-pass lock, the rollback path, and the expiry job with your own hands, and that takes a structured set of problems rather than one. AlgoMonster is a pattern-based prep platform: roughly 48 reusable code templates, a flowchart for mapping an unfamiliar problem to its pattern, Speedrun drills for rapid recall, and an AI teaching assistant. Its site claims over a million developers have used it, and Pro bundles a dedicated Low-Level Design course together with Core Patterns, Company Question Banks, AI Coding Interviews, Foundation, LLM Fundamentals, and Agentic Workflows, with free updates to that content. A few verified specifics worth weighing:

- **No monthly plan.** If you only want two weeks of access before an interview, the free tier (limited AI assistant usage, community support) is your only non-annual option.
- **Lifetime beats Yearly from year two.** $189 one-time versus $99/year means the lifetime plan pays for itself in just under two years, and it removes any renewal-price uncertainty entirely.
- **Prices move on this platform.** Independent reviews have quoted Pro Yearly as high as $149 and Lifetime as high as $459, and AlgoMonster's own comparison blog once listed the annual plan at $119 while the pricing page showed $99. Treat any number, including mine, as that day's price.
- **Not everything is bundled.** Partner courses such as Quant SWE Interview Prep are sold separately.

👉 [Open AlgoMonster's pricing page to compare Yearly and Lifetime side by side](https://algo.monster/subscribe?fpr=li69)

If you're interviewing this season and mostly need the DSA patterns plus one LLD pass, Yearly at $99 is the rational pick. If you're earlier in your prep, want the AI-focused courses too, or simply dislike renewal churn, the $189 lifetime plan is cheaper within two years. If you've never touched this material, start free and confirm the format works for you before paying anything.
