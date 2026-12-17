# Eric Rusch

I started at Pitney Bowes troubleshooting logistics software. When I led our North American move from Avaya to Genesys PureConnect Cloud, I taught the contact center teams how to turn their day-to-day work into test cases.

I managed four to six automation projects at a time with Accenture. The agents showed me what they were doing manually. We wrote job aids together, then I worked with the developers to turn those into process designs. After launch, I reported usage and time savings to executives every week.

At Rusch Consulting, I led systems integrations and advised clients on how they could use AI.

[Connect with me on LinkedIn](https://www.linkedin.com/in/errusch/)

## Work samples

I built these examples with fictional companies and simulated data.

### [Who can approve a $300 refund?](https://errusch.github.io/requirements-analyst/)

The service desk says the limit is $500. Finance says it’s $250. Before I ask a developer to put either amount in the system, I’d check whether the two teams are talking about the same kind of refund.

I built [Signal Desk](https://github.com/errusch/requirements-analyst#who-can-approve-a-300-refund) so you can compare the original notes with the draft requirements and catch a mistake before it makes its way into a test.

### [An alert that came eight minutes late](https://errusch.github.io/saas-implementation/#requirements/BR02)

Milwaukee passed 11 of 12 tests. A critical ticket changed hands eight minutes into a 15-minute deadline, and the system gave the next shift another 15 minutes. That one failure would keep Milwaukee on the old system.

![The ticket arrived at 23:50 UTC and changed hands at 23:58. The alert came at 00:13 instead of 00:05.](alert-timeline.svg)

Detroit is missing 28 tickets. I’d start with Duluth, where all 3,600 tickets came over and all 12 tests passed. In Midnight Cutover you can [rerun the failed tests](https://errusch.github.io/saas-implementation/) or [check adoption after the switch](https://errusch.github.io/saas-implementation/#adoption).

The [launch brief (PDF)](https://errusch.github.io/saas-implementation/brief.pdf) explains the decision. The [Excel workbook](https://errusch.github.io/saas-implementation/implementation.xlsx) lets you change the test results and check which teams qualify. [View the project files](https://github.com/errusch/saas-implementation).

### [Where I’d spend the last $13,000](https://errusch.github.io/automation-roi/)

In Automation ROI, invoice matching and shipping labels take $32,000 of the $45,000 budget. [Order entry](https://errusch.github.io/automation-roi/?pick=order) saves more time than [returns](https://errusch.github.io/automation-roi/?pick=returns), but it costs $16,000. Giving up shipping labels to afford it would cut the first year’s estimated value by $7,580.

I’d spend the remaining $13,000 on returns if the team used the tool for 80% of eligible requests. [At 55%](https://errusch.github.io/automation-roi/?adoption=55), I’d keep the money. The estimate depends on how much other work the team can take on in the time it gets back.

The [business case (PDF)](https://errusch.github.io/automation-roi/case-study.pdf) includes a four-week pilot. You can also [follow a duplicate invoice](https://errusch.github.io/automation-roi/#workflows/invoice) through the process or [check which cases the SQL query excludes](https://github.com/errusch/automation-roi/blob/main/analysis/baseline.sql).
