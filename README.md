# Senior business systems analyst

I lead systems integrations at JW Strategy Partners. Before that I spent eight years at Pitney Bowes, where I led the North American move from Avaya to Genesys PureConnect Cloud and ran four to six automation projects at a time with Accenture.

<a href="https://errusch.github.io/request-to-launch/status.html">
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1011px)" srcset="pictures/launch-phone-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1179px)" srcset="pictures/launch-middle-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/launch-still.svg">
  <source media="(max-width: 1011px)" srcset="pictures/launch-phone.svg">
  <source media="(max-width: 1179px)" srcset="pictures/launch-middle.svg">
  <img src="pictures/launch.svg" width="100%" alt="161 pages of a Florida city's software contract documents, with the passages behind 45 requirements marked in yellow. The marks fly off the pages and become 45 lines on a calendar of 28 weeks. On January 8, 5,941 of 403,030 files are missing after the records were moved, and go-live moves from February 2 to February 10. The second check passes on January 20. All 45 requirements pass, and the project closes on March 13, 2026. The picture is labeled dry run on paper.">
</picture>
</a>

## Request to Launch

One page of a Florida city's software contract says support is included in the license. Two pages later, the same contract charges $13,799.94 for it over Years 2 and 3.

My newest project is a tool that finds conflicts like that one before the work starts. It reads the customer's request, the vendor's proposal and the contract, and lists the requirements with the page each one came from. Then it follows them in Jira until every test has passed and keeps the deal in Salesforce up to date. A person approves each task before it goes to Jira, and only a person can mark a test as passed. I set those rules, and Claude Code wrote the code.

The contract is public record. The picture above is my dry run of the launch on paper, with a data load that fails in January and a go-live that moves by six business days. You can [play it and stop at any week](https://errusch.github.io/request-to-launch/status.html), [see how the tool works](https://github.com/errusch/request-to-launch#readme) or open the [project plan](https://github.com/errusch/request-to-launch/blob/main/launch/01-project-plan.md), the [requirements traceability matrix](https://github.com/errusch/request-to-launch/blob/main/launch/02-requirements-traceability-matrix.md) and the [decision log](https://github.com/errusch/request-to-launch/blob/main/launch/03-issue-and-decision-log.md).

## 5,941 files are missing. What would you do?

It's January 8 in the dry run, and go-live is set for February 2. The city's records were just loaded into the new system, and the check failed. 5,941 of 403,030 files are missing, and 5,622 of those first came from an older system called Fortis. In a sample of 400 records, 11 are wrong, and the limit is 4.

<details>
<summary><b>Go live on February 2 and repair the records afterward</b></summary>
<br>

A document's type decides how long the city has to keep it. A record with the wrong type could be destroyed too early. The City Clerk also decided in October that nothing goes live with a serious defect open.
</details>

<details>
<summary><b>Load only the 5,941 missing files</b></summary>
<br>

The 5,622 from Fortis can't go in yet. Fortis stored document types as codes, and the table that explains the codes wasn't exported. The other 319 were damaged before the move. The wrong records would stay wrong.
</details>

<details>
<summary><b>Load all 41,206 files from Fortis again</b></summary>
<br>

The dry run takes this one. Go-live moves six business days. The city pays $2,100 for the 14 hours it takes to get the table and match its codes, and the vendor does the second load at its own cost. The next check finds 2 wrong records in 400, and all seven departments go live on February 10. The 319 damaged files are public records too, so the City Clerk keeps them in a closed folder with a list.

[See how that week looked](https://errusch.github.io/request-to-launch/status.html#2026-01-09)
</details>

## At JW Strategy Partners

I interview employees at small and midsize organizations to find out where work slows down, map their processes and compare what they need with the software they already have. Then I present the options to executives and lead the integration from requirements through rollout.

I also implement AI tools. For an agent that revises sales materials I wrote the approval rules, so a person reviews every price change it proposes. I built a knowledge base that puts official sources first and flags information that conflicts, and I tested its updates to make sure searches still found the right sources.

## At Pitney Bowes

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1011px)" srcset="pictures/hours-phone-still.svg">
  <source media="(prefers-reduced-motion: reduce) and (max-width: 1179px)" srcset="pictures/hours-middle-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="pictures/hours-still.svg">
  <source media="(max-width: 1011px)" srcset="pictures/hours-phone.svg">
  <source media="(max-width: 1179px)" srcset="pictures/hours-middle.svg">
  <img src="pictures/hours.svg" width="100%" alt="A calendar of eight-hour workdays, one square for each day of manual work the automations took over. The squares fill one person's whole year and a second person's until August. That's 3,300 hours and $124,000 in effort a year.">
</picture>
</p>

The people who did this work walked me through it, and we wrote job aids together. While Accenture's developers built the automations, I met with them every day to answer questions and make the business decisions. After launch, a tracker I built in Excel measured how much each automation was used and what it saved, and I reported the results to executives every week.

For the move to Genesys I trained employees to write the test cases for their own teams, and I led user acceptance testing in Jira through a successful go-live.

I'm looking for a senior business analyst or implementation role. [Connect with me on LinkedIn](https://www.linkedin.com/in/errusch/).
