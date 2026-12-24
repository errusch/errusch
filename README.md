# Senior business systems analyst

I spent eight years at Pitney Bowes, and now I lead systems integrations at JW Strategy Partners. I'm looking for a senior business analyst or implementation role. You can reach me on [LinkedIn](https://www.linkedin.com/in/errusch/).

## Pitney Bowes

I started in technical support, where I deployed hardware and software for customers, trained their users and helped them after launch. In 2019, I became the lead for business systems and global process support, and I reviewed business policies and processes with agents and supervisors in several business units.

My favorite projects there were the automations I managed with Accenture, because I got to work with both the business and the technical team. We used Automation Anywhere to take over manual keystrokes for our back office and client success agents. I had four to six projects going at a time, and these are the steps we followed.

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1011px)" srcset="pictures/steps-phone-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1179px)" srcset="pictures/steps-middle-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/steps-still.svg">
  <source media="(max-width: 1011px)" srcset="pictures/steps-phone.svg">
  <source media="(max-width: 1179px)" srcset="pictures/steps-middle.svg">
  <img src="pictures/steps.svg" width="100%" alt="A process map of an automation project with a row each for the agents, Accenture's developers and the stakeholders. One line runs through seven steps. Discovery (agents): I sat with them to learn their workflow, and we wrote job aids together. Process design (developers): We met every day, and I led them in turning the job aids into a process design document. Build (developers): They built the automation in the test environment, and we reviewed it for defects. Demo (stakeholders): I showed them the automation, and they approved it for testing. UAT (stakeholders): I led user acceptance testing with test cases and scripts. Go-live (agents): After a controlled release, the automation took over their manual keystrokes. Results (stakeholders): I shared the metrics every week in an Excel dashboard.">
</picture>
</p>

The dashboard showed that the automations saved more than 3,300 hours of manual work a year, worth $124,000.

Another project I worked on there was our North American contact center's move from Avaya to Genesys PureConnect Cloud. I led user acceptance testing through go-live and trained employees to write the test cases for their teams.

## JW Strategy Partners

Our clients are small and midsize organizations. I ask the people who do the work where it slows down and compare what they need with what their systems can do. Then I present the options to the executives and lead the integration from requirements through rollout.

I also look for tasks that employees repeat every day and set up AI tools for them. I wrote the approval rules for an AI agent that revised sales materials, and a person had to review any price change it proposed. I built a knowledge base that puts official sources first and flags conflicting information.

For our own team, I designed a tool that scores the operational risk of a business. We based the scoring rules on stakeholder interviews and data on similar businesses.

## My latest project: Request to Launch

Request to Launch is a tool for the handoff of a software deal from sales to the team that has to launch it. It reads the customer's request, the vendor's proposal and the contract. Then it lists the requirements with the page each one came from and flags the places where the three don't agree. A person approves each requirement before it becomes a task in Jira, and a person marks its test as passed. The tool also keeps the deal in Salesforce up to date.

I tested it on public records from a Florida city that was buying a document management system. The tool found 45 requirements in 161 pages. It also caught that the contract includes support in the license and then charges $13,799.94 for it two pages later.

The project also has a dry run on paper of how the launch would go in seven city departments, 28 weeks from kickoff to closeout. In it, the data migration fails its first check, so go-live has to move from February 2 to February 10. This picture plays all 28 weeks, and you can click it to go through them yourself.

<p>
<a href="https://errusch.github.io/request-to-launch/status.html">
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1011px)" srcset="pictures/launch-phone-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1179px)" srcset="pictures/launch-middle-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/launch-still.svg">
  <source media="(max-width: 1011px)" srcset="pictures/launch-phone.svg">
  <source media="(max-width: 1179px)" srcset="pictures/launch-middle.svg">
  <img src="pictures/launch.svg" width="100%" alt="The 161 pages of the request, the proposal and the contract, with the 45 requirements marked in yellow. The marks turn into 45 lines on a calendar of 28 weeks. On January 8, 5,941 of 403,030 files are missing, and go-live has to move from February 2 to February 10. The second check passes on January 20. By February 12, all 45 requirements have passed their tests. The picture is labeled dry run on paper.">
</picture>
</a>
</p>

I picked the problem and set the rules for what a person has to approve. Claude Code wrote the code and drafted the launch documents, and I sent the first list of requirements back because it had no owners, due dates or history. Everything is in the [request-to-launch repository](https://github.com/errusch/request-to-launch#readme), including the [project plan](https://github.com/errusch/request-to-launch/blob/main/launch/01-project-plan.md) and the [requirements traceability matrix](https://github.com/errusch/request-to-launch/blob/main/launch/02-requirements-traceability-matrix.md).
