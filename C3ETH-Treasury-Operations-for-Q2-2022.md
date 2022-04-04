Implement a payment plan for the C3ETH core team, an early-stage (in development) Decentralised-Autonomous-Organisation (DAO).

### Description


Implement a payment plan for the C3ETH core team, an early-stage (in development) Decentralised-Autonomous-Organisation (DAO).

The Cardano Catalyst Community (C3) Eastern Town Hall (ETH) is a community group building Cardano and Catalyst communities in the Eastern Hemisphere. It includes developing communities in Indonesia, Vietnam, Korea, East Africa, New Zealand and Australia. It also includes the largest community of Ada holders, Japan.

The core team numbers around ten/twelve, and it receives funding from funded Catalyst proposals. The project objective is to set up and establish a new compensation plan for the core team and a payment strategy for active community members. Document the details and implement them.

The second iteration in the experiment in figuring out how to structure work, tasks, and culture in a decentralised manner. How do we structure incentives and implement the payment scheme to maximise team cohesion, activity, and build community?

### Scope: Medium


This project will explore manual approaches to implementing bonding-curve like token distributions, incentives and compensation for a distributed team.

The focus of this project is the C3ETH core-team compensation plan and related activities for March-May 2022. It also includes the payment schedule for community translation payments, NFT badges (for the translations and core-team members), and the payment schedule for Catalyst Innovate.

The experimental period is three months, running from March 2022 to May 2022, with some cleanup and closing in June 2022.

### Changelog post


During the Fund 7 quarter, we (the C3ETH core team) set out to continue our experiments in building a Decentralised Organisation. This quarter we experimented with a four-tier compensation structure, plus a process for handling expenses.

The first step was digging more into an agile planning process using GitHub issues to run our organisation and learning to plan and size tasks that contribute towards total compensation.

We've implemented a Core-Team universal payments scheme to attend team meetings, host the Townhalls, and participate in project planning working sessions.

We minted and sent out C3ETH unique community NFT badges for contributions. We've also extended payments to community members for contributing to translations tasks.

To ensure we built a good culture in the C3ETH, we've also implemented a gift/praise programme (inspired by [Coordinape](https://coordinape.com/) and [SouceCred](https://sourcecred.io/) ) using Cardano native tokens.

### Brief / Why


The C3ETH Core team is distributed across seven countries working part-time to build the Cardano community and network across the Pacific, Asia, and East Africa. We get funded through community grants via Project Catalyst. As a minimum, the awarding of these grants requires certain activities outlined in the grant proposals. The intention is the grants to pay for the activities. The core team needs to balance the fair distribution of effort and compensate those completing the various tasks. At this early developmental stage of the team, it is pivotal to the operation that we experiment with designs and implementations for project planning, incentive, and compensation structures.

### Current Problems


In the Fund6 quarter, the compensation plan was kept simple; a standard payment plan acted as a kind of Universal Income. The plan paid a standard amount each week with a minimal commitment to contribute to the Townhalls, Team meetings and a commitment to work on and see to completion the funded proposals. An initial sizeable weekly payment was made for December and then reduced for January and February. A small number of team members did not honour their commitment to the core team, withdrawing soon after December payments had been made. Others contributed a significant amount of time to make sure things happened.

### Goals / Outcome


Over the next quarter (April-June), implement and run an experimental process for team and community incentives and compensation that is more equitable, low overhead, and contributes to building the core teams capability and growing the Eastern Town Hall.

### Recommended approach

1. **Standard Weekly Payments** for Core-Team members (Suggest $100-$150USD). In accepting the payments, team members agree to (apologies aside) attend weekly team meetings, prepare and host Eastern Town Hall biweekly events and MOST crucial help in the team planning process.
2. **Task focused compensation**: Work proceeds by completing tasks. These tasks are sized using the "T-Shirt" sizing method and grouped into two-week cycles. They can include tasks for community building activity such as "Two weeks of social media presence/activity for the Vietnam community", or "Complete Fund 7 March 2022 Progress Report." A quarterly budget is assigned (per fund/proposal) to tasks and completed tasks paid from these budget pools.
3. **Community Tasks:** To help build the community tasks with well-defined outputs, such as "Translate fund eight challenge Self-Sovereign Identity", can be completed by community members.
4. **Team/Community Praise:** Standard payments and task-focused payments are perfunctory and don't build a team or community alone. To help build a culture of trust, we also need to build a means to recognise contributions beyond just doing stuff. Kindness, doing the extra, just being there, or sharing knowledge are all part of building a solid team that gets stuff done.
5. **Expenses:** Team members will incur additional expenses. The core team should approve these expenses before incurring the expense.

### Phases / Scope

1. Put the monthly payments to core team members in place, focusing on the team working on the planning process.
2. Implement a planning process using Github Issues (and T-Shirt Sizing) to map out and organise the tasks accountable but fair.
3. Implement a community payment scheme and NFT Badges for contributions to the Eastern Town Hall, starting with the payments and NFT Badge for translations.
4. Plan and implement a praise/gift system to enable core-team members to reward others in the team and community for contributing to the Eastern Townhall.

### Research


We will start experimenting with a praise system inspired by the [CommonStack](https://commonsstack.org/), [SourceCred](https://sourcecred.io/), and [Coordinape.](https://coordinape.com/) Further research details will be added.

[https://en.wikipedia.org/wiki/Dragon_kill_points](https://en.wikipedia.org/wiki/Dragon_kill_points)

[https://darkmatterlabs.notion.site/01-Reimagining-Pay-40a3a4c7795d407db4b733c64f47ba47](https://darkmatterlabs.notion.site/01-Reimagining-Pay-40a3a4c7795d407db4b733c64f47ba47)

[https://vitalik.eth.limo/general/2022/01/26/soulbound.html](https://vitalik.eth.limo/general/2022/01/26/soulbound.html)

[https://mintkudos.xyz/](https://mintkudos.xyz/)

[https://tokenengineeringcommunity.github.io/website/](https://tokenengineeringcommunity.github.io/website/)

[https://commonsstack.org/](https://commonsstack.org/)

[https://sourcecred.io/](https://sourcecred.io/)

[https://coordinape.com/](https://coordinape.com/)

### Engineering comments

This is an early experimental stage. The majority of the activity will be performed manually. A simple script for fund 6 was developed to make the standard payments and pay expenses. Further script development work will be needed to make the task-based and community payments.

Praise/Gift payments can be made using Native Assets on the Cardano Blockchain. It is recommended this is done on the testnet, although that will require people to become familiar with connecting to the testnet with Dedalus or Yori.
