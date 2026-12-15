[![Eric Rusch, Business Systems Analyst](sorting-line.svg)](https://errusch.github.io/automation-roi/)

I started at Pitney Bowes troubleshooting logistics software and eventually led our North American contact center migration from Avaya to Genesys PureConnect Cloud. Part of my job was planning how we’d test the new system with the agents who’d be using it every day.

On the automation side, I was the business decision maker for four to six projects at a time. I’d sit with the agents to see what they were doing manually and review problems with the developers during testing. I built a tracker in Excel with VBA so that after we went live, I could show executives each week how often the agents used the tools and how much time they saved.

I used fictional examples and simulated data for the projects below.

[Connect with me on LinkedIn](https://www.linkedin.com/in/errusch/)

[![Signal Desk, a tool for reviewing meeting notes](signal.svg)](https://errusch.github.io/requirements-analyst/)

## Who can approve a $300 refund?

The service desk says an agent can issue up to $500 without approval. Finance says $250. Before I write a test for either amount, I’d ask whether both teams are talking about the same kind of refund.

[Signal Desk](https://errusch.github.io/requirements-analyst/) uses a small AI model in your browser to sort meeting notes. You can check the original wording as you edit the requirements and tests, then download a copy of your review. The [project files](https://github.com/errusch/requirements-analyst) explain how the model works and what it can miss.

[![Midnight Cutover, an enterprise SaaS implementation](midnight.svg)](https://errusch.github.io/saas-implementation/)

## Moving three support teams to a new service desk

Milwaukee passed 11 out of 12 tests. The one that failed is enough for me to hold off on switching that team over. When an agent transfers a critical ticket to the next shift, the supervisor gets the alert eight minutes late.

Detroit is missing 28 open tickets. I’d start with Duluth, where all 3,600 tickets came over and every test passed. You can [see how the transfer was tested](https://errusch.github.io/saas-implementation/#requirements/BR02), [rerun the failed tests](https://errusch.github.io/saas-implementation/) or [check how the teams did after the switch](https://errusch.github.io/saas-implementation/#adoption).

[Project brief (PDF)](https://errusch.github.io/saas-implementation/brief.pdf) · [Implementation workbook (Excel)](https://errusch.github.io/saas-implementation/implementation.xlsx) · [Project files](https://github.com/errusch/saas-implementation)

## Deciding what to automate with $45,000

Once I set aside $32,000 for invoice matching and shipping labels, I have $13,000 left. Order entry would save more time than returns, but it costs $16,000 to set up. Dropping shipping labels to make room for it would cost us $7,580 in estimated value the first year.

<p>
  <a href="https://errusch.github.io/automation-roi/?pick=order"><img width="49%" src="order.svg" alt="Compare order entry, with $9,950 in estimated net value"></a>
  <a href="https://errusch.github.io/automation-roi/?pick=returns"><img width="49%" src="returns.svg" alt="Compare returns, with $6,650 in estimated net value"></a>
</p>

Automating returns makes sense to me if the team uses the tool for 80% of eligible requests. [At 55%](https://errusch.github.io/automation-roi/?adoption=55), I’d keep the $13,000. You can [change the assumptions](https://errusch.github.io/automation-roi/) or [read the two-page analysis](https://errusch.github.io/automation-roi/case-study.pdf).

I included the [invoice process map](https://errusch.github.io/automation-roi/#workflows/invoice) so you can see what happens if someone sends the same invoice twice. You can also check [which cases the SQL query excludes](https://github.com/errusch/automation-roi/blob/main/analysis/baseline.sql) from the savings estimate.

## More about my work

At Rusch Consulting, I interviewed stakeholders to find out where work was getting held up and presented my recommendations to executives. The tools I’ve used include Excel, VBA, Power BI, Jira and Visio.
