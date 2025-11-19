# Working Backwards: Real Scenarios Where Understanding Beat Building

Actual scenarios that illustrate this principle in action.

---

## Scenario 1: The Microservices Migration Nobody Needed

**The Rush to Build:**
A mid-sized e-commerce company's engineering team proposed breaking their monolithic Rails application into microservices. The pitch was compelling: "Netflix does it. Amazon does it. We need to scale." They estimated 9 months and 6 engineers to decompose the monolith into 15+ services using Kubernetes.

**What they didn't ask:**
- Who's the customer here?
- What problem are they facing?
- What outcome would make their life better?

**The actual problem when someone finally asked:**
Customers were complaining about slow checkout—taking 8-12 seconds to complete a purchase. The team assumed this required architectural changes. They thought the monolith couldn't scale.

**What working backwards revealed:**
- A product manager interviewed 50 recent customers
- The real complaint: The checkout form had 23 fields across 4 pages
- Checkout was slow because of *cognitive load*, not technical performance
- The backend processed checkout in 200ms—plenty fast

**The simple solution:**
- Reduced form fields from 23 to 8 (most weren't legally required)
- Condensed 4 pages into 1
- Added auto-fill for returning customers
- Time to implement: 2 weeks
- Result: Checkout time dropped to 2-3 seconds, conversion rate increased 18%

**The lesson:** Nine months of microservices work would have solved a problem that didn't exist while ignoring the actual customer pain.

---

## Scenario 2: The Real-Time Dashboard That Wasn't

**The Rush to Build:**
A SaaS analytics company decided to rebuild their reporting dashboard using WebSockets and a real-time streaming architecture. The engineering lead was excited about Apache Kafka, Redis Streams, and pushing live data to thousands of concurrent users.

Estimated effort: 6 months, complete rewrite of the data pipeline.

**What they didn't ask initially:**
- Do customers actually need real-time data?
- What are they using the dashboard for?
- When do they look at it?

**Working backwards—what the customer success team discovered:**
- 89% of users checked their dashboard once per day, typically in the morning
- The remaining 11% checked it 2-3 times per day
- Nobody was sitting watching the dashboard update in real-time
- The current "refresh" button worked fine; the problem was something else

**The actual problem:**
- Users wanted reports ready when they arrived at work (9 AM their timezone)
- Current system only updated at midnight UTC
- A user in Tokyo saw yesterday's data until noon
- A user in California saw stale data until 5 PM

**The simple solution:**
- Changed batch processing to run based on user timezone
- Added scheduled email summaries at 8:55 AM user local time
- Improved cache warming so dashboards loaded in <1 second on first view
- Time to implement: 3 weeks
- Result: User satisfaction scores jumped 42%

**The real-time streaming architecture?** Shelved. Turned out customers wanted timely data, not real-time data. Huge difference.

---

## Scenario 3: The Performance Problem That Was Actually a UX Problem

**The Rush to Build:**
A mobile banking app's engineering team wanted to rewrite their transaction history screen in React Native with heavy optimization: virtualized lists, aggressive caching, background prefetching, and local database indexing.

Why? Users complained it was "slow and frustrating."

**What they didn't ask deeply enough:**
- When exactly do users feel it's slow?
- What are they trying to accomplish?
- What does "frustrating" actually mean?

**Working backwards—what user research uncovered:**
They did something unusual: watched 30 users actually use the app via screen recording with permission, then interviewed them.

**What they discovered:**
- The transaction list loaded in 1.2 seconds (objectively fast)
- But the screen was blank white for that entire 1.2 seconds
- Users thought the app was frozen or broken
- They would tap repeatedly, sometimes closing and reopening the app
- The "frustration" wasn't speed—it was **uncertainty**

**The actual problem:**
No loading feedback. Users couldn't tell if anything was happening.

**The simple solution:**
- Added a skeleton screen showing the layout structure while loading
- Showed the last-viewed transactions from cache instantly
- Added a subtle animation indicating fresh data was loading
- Time to implement: 4 days
- Result: Complaints dropped 73% even though actual load time barely changed

**The rewrite?** Unnecessary. They'd spent weeks planning to optimize something that was already fast enough. The problem was perception, not performance.

---

## Scenario 4: The AI Feature Nobody Asked For

**The Rush to Build:**
A project management tool startup decided to add AI-powered automatic task prioritization. The CTO was excited about implementing a machine learning model that would analyze task metadata and suggest optimal work order.

Planned tech stack: Python ML pipeline, TensorFlow, feature engineering from 47 different signals, A/B testing framework.

Timeline: 4 months of ML engineering work.

**What they didn't ask:**
- Are customers struggling with prioritization?
- If so, what specifically makes it hard?
- Would AI actually help or add confusion?

**Working backwards—what happened:**
The CEO insisted on talking to 20 customers before building anything.

**What customers actually said:**
- "I don't need AI to tell me what's important—my boss does that"
- "The problem isn't knowing what to prioritize, it's having too much work"
- "I'd love if the system could just show me what's overdue and what's due today"
- "Sometimes I can't find tasks because they're buried in different projects"

**The actual problem:**
- Information fragmentation across projects
- No simple way to see "everything I personally need to do today"
- Task details hidden behind multiple clicks
- Overdue items got lost in the interface

**The simple solution:**
- Created a "My Work" view aggregating all assigned tasks
- Added filters: overdue, today, this week, blocked
- Showed key task details inline (no clicking required)
- Added browser notifications for approaching deadlines
- Time to implement: 2 weeks
- Result: Daily active usage increased 34%, customer testimonials specifically praised this feature

**The AI prioritization?** Still on the backlog. Might build it someday. But turns out simple information architecture solved the real problem.

---

## Scenario 5: The Scale Problem That Wasn't a Scale Problem

**The Rush to Build:**
A social media startup was experiencing database slowdowns. The lead engineer proposed migrating from PostgreSQL to a distributed NoSQL database (Cassandra), implementing read replicas, adding a caching layer with Redis, and rewriting critical queries.

Estimated effort: 5-6 months, high risk of bugs and data migration issues.

**What they didn't ask properly:**
- Where exactly is the slowness happening?
- Who's experiencing it?
- What are they doing when it happens?

**Working backwards—what the data showed:**
They instrumented their queries and analyzed user sessions for a week.

**What they found:**
- 94% of queries ran in under 50ms
- The slow queries were concentrated: one specific API endpoint
- That endpoint was used by their internal customer support tool
- Support agents were searching all users without pagination or limits
- A single search could scan 2 million rows

**The actual problem:**
- Internal tooling had no query limits
- Support agents didn't know their searches were expensive
- The main customer-facing app was fast; internal tools were slow
- They were about to rebuild the entire database for 12 support agents

**The simple solution:**
- Added pagination and search limits to internal tools
- Created indexed views for common support queries
- Added search hints to guide support agents to efficient queries
- Cached common lookup operations
- Time to implement: 1 week
- Result: 99th percentile query time dropped from 45 seconds to 800ms

**The Cassandra migration?** Cancelled. PostgreSQL was never the problem. Unlimited queries were the problem.

---

## The Pattern Across All Scenarios

Notice what happened in each case:

1. **Smart engineers identified a technical solution** (microservices, real-time streaming, ML, database migration)
2. **They assumed they understood the problem** (scale, performance, features)
3. **They were excited about the technology** (new, interesting, resume-worthy)
4. **Someone finally asked customer-focused questions** (what, why, when, who)
5. **The real problem was completely different** (UX, information architecture, internal tooling)
6. **The simple solution took weeks instead of months**
7. **Customer satisfaction improved more than the complex solution would have**

---

## The Framework: Questions Before Code

Here's the actual process that prevented waste in these scenarios:

### 1. Define the customer explicitly
Not "users" or "customers" in abstract. Name them.
- Is it end users? Which segment?
- Is it internal teams?
- Is it your own engineers?

**In the checkout scenario:** "People trying to complete a purchase on mobile devices"
**In the dashboard scenario:** "Marketing managers checking campaign performance"

### 2. Observe them experiencing the problem
Not surveys. Not analytics alone. Watch them struggle.
- Screen recordings with permission
- In-person observation
- Support ticket analysis with patterns
- Customer success team interviews

**In the banking app scenario:** Watching users tap repeatedly on a blank screen was worth more than a month of performance optimization planning.

### 3. Ask what outcome they want
Not what feature. What does success look like to them?

**In the project management scenario:**
- Bad question: "Would you like AI prioritization?"
- Good question: "Tell me about a time you felt overwhelmed by your task list. What would have helped?"

### 4. Measure the current state honestly
Not assumptions. Not "it feels slow." Real numbers.

**In the database scenario:** Instrumenting queries revealed the problem was isolated, not systemic.

### 5. Consider the simplest intervention
What's the smallest thing that could improve the outcome?

**In every scenario above:** The simple solution was 10-20x faster to implement than the complex one.

### 6. Ship, measure, learn
Don't aim for perfect. Aim for better.

---

## Why Smart Engineers Still Rush to Build

Understanding why this happens helps prevent it:

### The technology is genuinely exciting
Kubernetes *is* cool. Rust *is* fast. ML *is* fascinating. But cool technology solving the wrong problem creates zero customer value.

### Building feels productive
Writing code gives immediate feedback. Understanding problems feels ambiguous and slow. But understanding is the real work.

### We're trained to think technically
Engineering education focuses on implementation. Nobody teaches a class called "Understanding What to Build 101."

### Career incentives are misaligned
"Rebuilt the platform in microservices" sounds better in interviews than "Removed 15 form fields and increased conversion 18%." But guess which created more business value?

### We underestimate simple solutions
There's an assumption that big problems need big solutions. Often they need clear thinking instead.

---

## The Uncomfortable Truth

The hardest part of working backwards isn't the methodology. It's the ego management.

You have to be willing to:
- Admit you don't understand the problem yet
- Throw away weeks of planning when you learn something new
- Choose boring technology that works over exciting technology that impresses
- Let a simple solution feel anticlimactic
- Give credit to understanding over building

But here's what you get in return:
- Solutions that ship in weeks instead of months
- Higher customer satisfaction
- Less technical debt
- More trust from stakeholders
- Actual impact instead of just impressive architecture

---

## Start Here

Next time you're excited to build something, pause and answer these honestly:

1. Can you name three specific people who have this problem?
2. Have you watched them experience it?
3. What do they say they want? (Not what you think they need)
4. What's the simplest thing you could do to help them?
5. Can you test that simple thing in under two weeks?

If you can't answer these, you don't have a building problem yet.

You have an understanding problem.

And that's exactly where you should start.
