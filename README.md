# Eric Rusch

I started at Pitney Bowes troubleshooting logistics software. Later, when I led our North American move from Avaya to Genesys PureConnect Cloud, I taught the contact center teams how to turn their day-to-day work into test cases.

I managed four to six automation projects at a time with Accenture. The agents walked me through their work and we wrote job aids together. I worked with the developers to turn those job aids into process designs. After launch, I reported usage and time savings to executives every week.

At Rusch Consulting, I led systems integrations and advised clients on where AI could help. [Connect with me on LinkedIn](https://www.linkedin.com/in/errusch/).

## Work samples

I built these examples with fictional companies and simulated data.

### [Who can approve a $250 refund?](https://errusch.github.io/requirements-analyst/)

The service desk says you need a manager for anything **over $250**. Finance says **$250 or more**. If the system asked for approval on a $300 refund, both teams would tell me it worked.

Try changing the amount by a penny in [Signal Desk](https://errusch.github.io/requirements-analyst/). You can trace each rule back to the meeting and record who approved the final wording. I’d settle that question before asking a developer to automate it.

### [The alert that came eight minutes late](https://errusch.github.io/saas-implementation/#launch/D17)

Milwaukee passed 11 of 12 tests. The one that failed happened at shift change.

[![The critical ticket opened at 23:50 UTC. After a transfer at 23:58, the system restarted the clock. The alert due at 00:05 arrived at 00:13.](alert-timeline.svg)](https://errusch.github.io/saas-implementation/#launch/D17)

I’d keep Milwaukee on email until the next supervisor gets the alert at the original deadline. Detroit still has 28 missing tickets. Duluth accounted for all 3,600 and passed every test, so I’d start there.

[Choose the desks that can switch tonight](https://errusch.github.io/saas-implementation/) or [check when each team can take over support](https://errusch.github.io/saas-implementation/#adoption). The [launch brief](https://errusch.github.io/saas-implementation/brief.pdf) and [Excel workbook](https://errusch.github.io/saas-implementation/implementation.xlsx) include the evidence behind that call.

### [Would I spend the last $13,000 on returns?](https://errusch.github.io/automation-roi/?adoption=60)

Invoice matching and shipping labels cost $32,000 of the $45,000 setup budget. A return takes ten minutes by hand. If the team uses the tool on 60% of eligible returns, getting that down to three minutes adds about $1,138 in first-year value after costs.

[Make it four minutes](https://errusch.github.io/automation-roi/?adoption=60&minutes=6) and we’re $1,225 short. Before spending the money, I’d time a few returns all the way through the final check. The [business case](https://errusch.github.io/automation-roi/case-study.pdf) explains how I’d run the pilot.

### [Who follows up with Northwind?](https://github.com/errusch/agent-deployment-readiness-lab)

Northwind’s onboarding request names the person who manages the account. It never says who at Northwind can answer questions. The agent can flag the missing contact. The account owner still has to find the right person.

The [offline example](https://github.com/errusch/agent-deployment-readiness-lab#run-the-example-offline) shows what the reviewer gets. My [pilot plan](https://github.com/errusch/agent-deployment-readiness-lab/blob/main/docs/pilot.md) compares that work with a basic field check and a manual review.
