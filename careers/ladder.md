---
title: The Artsy Engineering Ladder
description: Career development at Artsy
---

# Engineering Ladder

This documents Artsy's Engineering Ladder, a framework to help evaluate performance, goals, and compensation for engineers at Artsy. It is synced up with the Artsy [company-wide framework 🔑](https://docs.google.com/spreadsheets/d/1rw7wEUvigrD_0Vb50Bzz35BQxo58tFwHhDJAS7v5pLU/edit?gid=1253823157#gid=1253823157) for levels and titles.

This document is open and evolving. We encourage you to submit issues or start an RFC to suggest changes and ensure our framework is doing the best it can to help Artsy fairly evaluate compensation and career growth for engineers.

## Tracks

The Engineering Ladder encapsulates two tracks—an individual contributor (IC2–IC8) and manager track (M2–M6). The manager track is available to engineers who have achieved an "IC5 Senior Engineer" level on the individual contributor ladder.

| Individual Contributor | Artsy IC Level | Artsy M Level | Manager                        |
| ---------------------- | -------------- | ------------- | ------------------------------ |
| Intern                 | Intern         |               |                                |
| Engineer 1             | IC2            |               |                                |
| Engineer 2             | IC3            |               |                                |
| Senior Engineer 1      | IC4            | M2            | Engineering Manager 1          |
| Senior Engineer 2      | IC5            | M3            | Engineering Manager 2          |
| Staff Engineer         | IC6            | M4            | Senior Engineering Manager     |
| Senior Staff Engineer  | IC7            | M5            | Director of Engineering        |
| Principal Engineer     | IC8            | M6            | Senior Director of Engineering |

## Individual Contributors

Individual contributor engineers define a "maker" role at Artsy where a person is responsible for writing code on a regular basis and has no direct reports. As an individual contributor engineer grows at Artsy the scale and impact of the code they write and systems they maintain is expected to increase.

From one level to another, the scope of direct impact gradually increases and so does the sphere of influence. Increased mastery is a necessary condition but isn't sufficient to expand impact.

Production is what counts. We celebrate what reaches end users, or what enables that, and judge impact by outcomes rather than output. At every level, engineers are expected to be proactive and to own what they ship end-to-end: quality, operations, side effects, and follow-ups. Technology changes fast, so we expect a similar pace of learning and growth: we value curiosity and breadth over a fixed profile or toolset. Our environment is complex and our team is lean, so we value systems thinking, simplicity, and repeatable, robust workflows that let us move quickly and experiment safely.

```
Scope of impact:     Self     >        Team          >  Teams  > Org
Level          : Eng 1, Eng 2 > Sen Eng 1, Sen Eng 2 >  Staff  > Sen Staff
```

### tl;dr

- Engineer 1 (IC2): Focuses on being an effective individual contributor.
- Engineer 2 (IC3): Is an effective team member.
- Senior Engineer 1 (IC4): Consistently drives change and impact across a significant portion of their team.
- Senior Engineer 2 (IC5): Consistently drives change and impact across their whole team and into adjacent teams.
- Staff Engineer (IC6): Drives change and impact across multiple teams and the shared platform.
- Senior Staff Engineer (IC7): Drives change and impact across the full Product, Data, Design, and Engineering (PDDE) organization.

_Note: This ladder is heavily inspired by [Better's Technical Career Ladder](https://better.engineering/technical-career-ladder/) and [Rent the Runway's Engineering Ladder](https://dresscode.renttherunway.com/blog/ladder), which we believe have the appropriate levels of specificity to enable meaningful career development conversations._

### Evaluation criteria

- Knowledge Leadership
  - Level of knowledge in a specific business area
  - Breadth and depth of technical and soft skills
- Impact
  - Nature and impact of problems solved and decisions made
  - Value delivered to the business and team
- Influence
  - Nature and level of influence on projects, strategy, and internal and external contacts
  - Effect on people around you and team dynamics
- Discretion
  - Nature of guidance received
  - Nature of guidance provided to others

### Bragging Document

It can be helpful to maintain a bragging document to really understand the ladder and also to get your work recognized. Julia Evans has put it really well in her [blog post](https://jvns.ca/blog/brag-documents/) explaining that neither you nor your manager will remember everything you did. To help you track your work and also get alignment with your manager on where you are standing in terms of performance you can use this [template](https://docs.google.com/spreadsheets/d/1yPZeLhkFjlEMUfstDvOXxQXLqBKmr-I-xD0uUwdO2Zc/edit#gid=0) as a base for your bragging. It also contains some real world bragging examples of fellow Artsy engineers.

### Visualisation

To help with the visualisation of the ladder we have created this visual, inspired by [honeycomb.io](https://www.honeycomb.io/blog/engineering-levels-at-honeycomb/). It is not perfect but it allows for a quick overview of the levels in terms of impact as well as ownership. We wanted to show that each level encompasses the previous levels and there is flexibility in how to interpret and operate on each level based on individual interests. As mentioned in the linked article "...someone might operate at a higher level of ownership in a smaller scope or at a smaller level of ownership at a larger scope, or somewhere in between. Of course, there is value in growing in both dimensions, but it is more common to stretch in one direction or the other at any given point."

<img src="./images/artsy-career-ladder.png" width="600" title="Artsy career ladder visualisation" alt="Artsy career ladder visualisation">

### Knowledge Leadership

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Knowledge leadership</td>
      <td class="border-top">Engineer 1</td>
      <td class="border-top">Engineer 2</td>
      <td class="border-top">Senior Engineer 1</td>
      <td class="border-top">Senior Engineer 2</td>
      <td class="border-top">Staff Engineer</td>
      <td class="border-top">Senior Staff Engineer</td>
    </tr>
    <tr>
      <td>Technical understanding</td>
      <td>
        <ul>
          <li>Broad CS fundamentals.</li>
          <li>Learns Artsy conventions (design system, Tech Radar).</li>
          <li>Ships code all the way to production.</li>
          <li>Uses basic debugging, error-reporting, and monitoring tools.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Applies Artsy conventions consistently.</li>
          <li>Handles basic security, performance, and scalability concerns via existing patterns or input.</li>
          <li>Traces production issues across layers.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Deep in own area; familiar with shared systems.</li>
          <li>Troubleshoots end-to-end with data, logs, and metrics.</li>
          <li>Designs for security, performance, and scalability across systems.</li>
          <li>Understands how the systems they touch interact and fail.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Knows production infrastructure end-to-end; regularly improves testing, deployment, monitoring, and alerting.</li>
          <li>Effective across more than one stack or layer.</li>
          <li>Sees the platform as a system: dependencies, failure modes, and side effects across teams.</li>
          <li>Advanced grasp of security, performance, scalability, and reliability; makes room to invest in them.</li>
          <li>Leaves systems better than found; makes it easier for others to contribute.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Recognized expert in several domains; effective across the entire stack and multiple platforms.</li>
          <li>Builds, operates, and evolves the complex, large-scale systems others build on.</li>
          <li>Designs for resilience so teams can experiment safely.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Authority on the platform's architecture across all stacks and products.</li>
          <li>Takes on the organization's hardest technical problems.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Technical decision-making</td>
      <td>
        <ul>
          <li>Builds APIs, tests, and components from examples or with guidance.</li>
          <li>Knows when to take shortcuts and when to pay them back.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Balances shipping against investing.</li>
          <li>Picks the right layer or system for a need; prefers simple, proven solutions.</li>
          <li>Designs small-to-medium features within one application.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sound build-vs-buy judgment within a service.</li>
          <li>Chooses approaches consistent with Artsy's technical direction.</li>
          <li>Designs medium-to-large features across system boundaries; articulates tradeoffs against alternatives.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Trusted to think through every aspect of a problem; weighs input and decides.</li>
          <li>Makes and socializes decisions that cross team boundaries.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes engineering's technical roadmap and architecture; anticipates org-level technical issues.</li>
          <li>Weighs business impact, cost, and risk; chooses the simplest approach that serves the whole platform.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sets multi-year technical strategy with leadership, tied to business direction.</li>
          <li>Decides the organization's hardest build, buy, or retire questions.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Code quality</td>
      <td>
        <ul>
          <li>Readable, tested code without obvious bugs.</li>
          <li>Makes time for small, file-level refactors.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Correct, idiomatic code, mergeable with minimal guidance.</li>
          <li>Makes time for straightforward refactors.</li>
          <li>Uses tests, QA, and monitoring to gain confidence, not out of obligation.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Matches rigor to the product's maturity: a new experiment and an established product get the bar each needs.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sets and holds the team's quality bar: testing, performance, readability, and shared tech debt.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Track record of sweeping stability, performance, and scalability gains across services.</li>
          <li>Reduces complexity and cost across the platform; retires what no longer earns its keep.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Raises the quality bar for the whole organization through standards, tooling, and example.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Learning and growth</td>
      <td>
        <ul>
          <li>Curious: seeks out new product areas and technologies; learns quickly from code, docs, and teammates.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Follows technology trends via practice meetings, lunch and learns, and reading.</li>
          <li>Picks up new systems and tools as the work demands.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Current on the landscape within their area; evaluates new technology responsibly, or chooses to stay put.</li>
          <li>Deliberately broadens across stacks and systems; moves where the need is.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Tracks the broader landscape; judges when to adopt, wait, or retire, and brings proven options to the team.</li>
          <li>Keeps pace with fast-changing tools; teaches what they learn.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Strong, well-argued opinions on technologies and their place at Artsy; drives adoption or retirement across teams.</li>
          <li>Models fast learning across domains; sets the example for a curious engineering culture.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Anticipates industry shifts and positions Artsy's platform ahead of them.</li>
          <li>Grows the organization's capacity to learn and adapt.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Impact

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Impact</td>
      <td class="border-top">Engineer 1</td>
      <td class="border-top">Engineer 2</td>
      <td class="border-top">Senior Engineer 1</td>
      <td class="border-top">Senior Engineer 2</td>
      <td class="border-top">Staff Engineer</td>
      <td class="border-top">Senior Staff Engineer</td>
    </tr>
    <tr>
      <td>Scope of impact</td>
      <td>
        <ul>
          <li>Self: an effective individual contributor.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Team: an effective team member.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives change across a significant portion of the team.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives change across the whole team and into adjacent teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives change across multiple teams and the shared platform.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives change across the full Product, Data, Design, and Engineering (PDDE) organization.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Team and platform impact</td>
      <td>
        <ul>
          <li>Delivers small, scoped tasks; checks direction early and often.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Makes small improvements to shared tools and libraries beyond immediate product work.</li>
          <li>Automates repetitive steps in their own workflow.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Identifies and delivers infrastructure and product improvements within the team's deliverables.</li>
          <li>Starts from the problem; proposes solutions and refines them iteratively with partners.</li>
          <li>Turns one-off fixes into repeatable, robust workflows and shares them.</li>
          <li>Contributes to team planning: backlog prioritization, OKRs, roadmap.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes problems into well-sequenced work with clear context; refines direction as the work unfolds.</li>
          <li>Proposes product and infrastructure improvements backed by customer and business insight, and leads them when best placed to.</li>
          <li>Accelerates the team with technical plans, spikes, proofs of concept, and better tooling.</li>
          <li>Refines the team's workflows so improvements compound.</li>
          <li>Drives architecture changes beyond the team when needed.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes the product and platform roadmap with ideas grounded in customer and business understanding.</li>
          <li>Removes toil and multiplies velocity for many teams through tooling and platform investment.</li>
          <li>Improves how engineering improves: methods and workflows that spread across the org.</li>
          <li>Bonus: promotes Artsy's engineering brand (writing, speaking, open source).</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes the organization's roadmap and investment priorities with leadership.</li>
          <li>Builds Artsy's engineering reputation externally.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Outcomes</td>
      <td>
        <ul>
          <li>Sees own changes through to production and confirms they work.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Reliably delivers on the team's critical path; owns each change through release and follow-up.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Delivers significant business value toward team goals.</li>
          <li>Leads month-scale initiatives involving 2–3 engineers or high complexity.</li>
          <li>Breaks ambiguous problems into incremental, value-first steps.</li>
          <li>Owns outcomes end-to-end: quality, operations, side effects, and follow-ups.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Leads multi-month initiatives spanning several systems or teams, such as a new technology or a migration, from idea to measured result in production.</li>
          <li>Ties initiatives to business metrics and reports on results.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Repeatedly moves product or business top-line metrics across multiple teams.</li>
          <li>Leads the organization's largest migrations and platform shifts to completion.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Accountable for the outcomes of org-wide, multi-quarter initiatives.</li>
          <li>Unlocks new business capabilities through technology.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Influence

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Influence</td>
      <td class="border-top">Engineer 1</td>
      <td class="border-top">Engineer 2</td>
      <td class="border-top">Senior Engineer 1</td>
      <td class="border-top">Senior Engineer 2</td>
      <td class="border-top">Staff Engineer</td>
      <td class="border-top">Senior Staff Engineer</td>
    </tr>
    <tr>
      <td>Team influence</td>
      <td>
        <ul>
          <li>Builds relationships; participates in team rituals.</li>
          <li>Works in the open: clear, timely progress updates in shared channels.</li>
          <li>Takes part in code review, QA, and releases.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Offers constructive observations in retrospectives.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Suggests process changes.</li>
          <li>Owns retro action items.</li>
          <li>Facilitates team ceremonies.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Organizes retrospectives and team discussions; makes the team more effective, driving change without formal authority.</li>
          <li>Role model for the team's standards and ways of working.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Improves how multiple teams work together.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes how the whole engineering organization works.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Engineering influence</td>
      <td>&nbsp;</td>
      <td>
        <ul>
          <li>Helps other engineers within their area.</li>
          <li>Interviews; gives prompt, thoughtful feedback.</li>
          <li>Gives constructive pull request feedback.</li>
          <li>Joins technical conversations in the team.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Mentors others in their area.</li>
          <li>Participates in practice-level decisions.</li>
          <li>Rallies a small cross-team group around a concrete problem.</li>
          <li>Sought out to advise and unblock work in their part of the stack.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Mentors engineers beyond their own team.</li>
          <li>Runs technical interviews well: mitigates bias, assesses clearly, represents Artsy.</li>
          <li>Shapes team-wide culture (events, rituals); sets up internal training and knowledge sharing.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Multiplies others: facilitates cross-team work, mentors senior engineers, fills knowledge gaps with training.</li>
          <li>Sought out across engineering for design input, review, and guidance.</li>
          <li>Takes responsibility for engineering culture and morale.</li>
          <li>Shapes hiring strategy, improves the interview process, and sells Artsy to candidates.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Recognized technical leader across PDDE; the tie-breaker on contested technical questions.</li>
          <li>Develops the next generation of staff engineers.</li>
          <li>Shapes the organization's hiring bar and leveling.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Cross-functional collaboration</td>
      <td>
        <ul>
          <li>Learns how product, design, data, and the business shape the team's work.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Collaborates well with engineers and partners across product, design, data, and the business.</li>
          <li>Shapes scope and tradeoffs for small-to-medium features with partners, adjusting as they learn.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Trusted by partners across functions to ship reliably, decide technically, and explore together.</li>
          <li>Contributes in adjacent areas (product thinking, design, data) when the work needs it.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Proactively partners across functions and teams to drive outcomes.</li>
          <li>Leads efforts spanning product, design, data, and engineering when best placed to, regardless of title.</li>
          <li>Knows the customers and business context behind the team's work well enough to make tradeoffs.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Trusted advisor to product and business leaders; shapes ambiguous initiatives from the start.</li>
          <li>Understands the business model, customers, and key metrics; speaks to them fluently.</li>
          <li>Represents all of engineering to leadership.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Peer to leaders across PDDE in shaping strategy.</li>
          <li>Translates business strategy into technical strategy, and back.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Communication</td>
      <td>&nbsp;</td>
      <td>
        <ul>
          <li>Debates risky or costly tradeoffs while staying flexible.</li>
          <li>Constructive even in strong disagreement.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Clear and concise, pitched to the audience.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Assumes positive intent; models empathetic communication.</li>
          <li>Writes proposals, plans, and updates that others can act on without a meeting.</li>
          <li>Presents the team's work to non-technical audiences and leadership.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Unambiguous, concise, and persuasive with any audience, including executives.</li>
          <li>Writes the documents that align teams: strategies, proposals, postmortems.</li>
          <li>Encourages ideas and redirects them constructively; handles emotion and defensiveness graciously.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Communicates technical strategy so the whole organization understands and acts on it.</li>
          <li>Represents Artsy engineering externally.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

### Discretion

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Discretion</td>
      <td class="border-top">Engineer 1</td>
      <td class="border-top">Engineer 2</td>
      <td class="border-top">Senior Engineer 1</td>
      <td class="border-top">Senior Engineer 2</td>
      <td class="border-top">Staff Engineer</td>
      <td class="border-top">Senior Staff Engineer</td>
    </tr>
    <tr>
      <td>Autonomy</td>
      <td>
        <ul>
          <li>Sequences assigned tickets with guidance; finds more when done.</li>
          <li>Understands team mission, goals, and backlog.</li>
          <li>Works autonomously on small tickets with light supervision.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Self-directed; steady progress without constant input.</li>
          <li>Knows when to ask for help and how to get unblocked.</li>
          <li>Understands the business rationale for the team's work and where the business is heading.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Weighs business impact against technical strategy in planning.</li>
          <li>Owns complex tasks end-to-end.</li>
          <li>Fluent in team priorities and business OKRs.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Runs multi-month initiatives with little supervision; manager checks in on outcomes, not tasks.</li>
          <li>Sets the team's technical priorities in line with business goals.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Understands Artsy's business model, customers, and economics; decides based on them.</li>
          <li>Sets medium-term technical direction for multiple teams; influences business direction.</li>
          <li>Self-directs toward the highest-leverage problems across teams.</li>
          <li>Spreads understanding of business priorities and how the work fits the bigger picture.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Operates with the autonomy of a senior leader; accountable for org-wide technical direction.</li>
          <li>Partners with leadership on business strategy.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Initiative</td>
      <td>
        <ul>
          <li>Flags blockers early; picks up the next thing without waiting to be asked.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Fixes what they notice (bugs, flaky tests, rough edges) without being asked.</li>
          <li>Ships small changes quickly; observes and adjusts.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Bias for action: act, learn, adjust.</li>
          <li>Jumps on outages.</li>
          <li>Persistent through roadblocks; pulls in others as needed.</li>
          <li>Solves problems outside their focus area; interprets the role broadly.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Identifies the team's most important problems and starts on them without being asked.</li>
          <li>Takes responsibility for the team's results, not just their own tasks.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives org-level change: spots a critical need, rallies people, sees it through to completion.</li>
          <li>Leads multi-team technical projects; delegates and holds people accountable for results.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Initiates and lands org-wide shifts, such as platform consolidation or new capabilities, with lasting results.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Management relationship</td>
      <td>
        <ul>
          <li>Sets the 1:1 agenda.</li>
          <li>Raises issues and obstacles early.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Brings problems with likely causes.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Brings observations with constructive proposals.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Partners on engineering-wide initiatives; proposes problems and solutions.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Partners with their manager as a peer on org priorities; brings action plans, not just problems.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Peer to engineering leadership on org strategy, structure, and priorities.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>

## Engineering Management

A manager’s role at Artsy balances people management responsibilities with team delivery responsibilities. As a people manager, they are responsible for hiring, retaining, growing and managing the performance of their reports. Additionally, they're expected to significantly impact teams' success through their own technical contribution and/or delivery management. Delivery management is broadly defined here as any non-coding activity that will help the team ship faster, with better quality, and with increased impact (for instance: improving team processes, mitigating risks around release planning, facilitating internal and external communication). As an engineering manager grows at Artsy, their scope of impact will increase from one team to multiple teams and from managing ICs to managing ICs and other EMs.

### tl;dr

- Engineering Manager 1: Transitional from an Individual Contributor role, the main focus is learn how to manage people.
- Engineering Manager 2: Proficient at managing 6+ Individual Contributors and act as a delivery multiplier on their team.
- Senior Engineering Manager: Has meaningful delivery impact across multiple teams and starts having engineering org wide impact, can start learning how to manage managers.
- Director of Engineering: Proficient at managing Engineering Managers and has consistent engineering org wide impact.
- Senior Director of Engineering: Has consistent company wide impact.

### Evaluation criteria

- People & Business Leadership
  - Nature and level of strategy used in people direction
  - Level of analysis and judgment applied to business issues
- Impact
  - Nature and level of accountability for results
  - Level and type of impact made via decisions and people direction
- Influence
  - Nature and level of influence on projects, strategy, and internal and external contacts
  - Size and complexity of managing organizations
- Discretion
  - Nature of guidance received
  - Nature of guidance provided to others

### Engineering Management Ladder

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Artsy Level</td>
      <td class="border-top">Title</td>
      <td class="border-top">People & Business Leadership</td>
      <td class="border-top">Impact</td>
      <td class="border-top">Influence</td>
      <td class="border-top">Discretion</td>
    </tr>
    <tr>
      <td class="border-top">M2</td>
      <td class="border-top">Engineering Manager 1</td>
      <td class="border-top">
        <ul>
          <li>Can own a hiring pipeline (including: JD, sourcing, interview process, closing, onboarding) for a junior role with support from their manager.</li>
          <li>Can manage effectively Engineering 1, 2 and Senior Eng 1 ICs, ensure engineers have the skills needed to support their team and help them grow to the next level.</li>
          <li>Can address performance issues with support from their manager.</li>
          <li>Knows how to run 1:1s effectively; facilitates constructive development conversations and reviews; and participates in Engineering Calibration.</li>
          <li>Ensures engineers understand how the work they are doing ladders up to OKRs & wider company goals.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Ensures that their reports consistently deliver high quality work.</li>
          <li>Active contributor in a given product / platform team.</li>
          <li>Proactively monitors team health and delivery.</li>
          <li>Identifies team dysfunctions and, where necessary, makes them visible in contexts such as team retrospectives or manager forums.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Builds strong ties to the rest of the engineering manager community and activity participates in manager-wide forums.</li>
          <li>Knows how to get high quality feedback from PMs and other members of their reports' teams.</li>
          <li>Identifies team staffing needs.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Will usually have 2-4 direct reports.</li>
          <li>Provides timely, actionable feedback.</li>
          <li>Enlists support from their manager to establish the right growth path for their reports.</li>
          <li>This is usually a transitional step into management for an established Senior Engineer. This level is internal only (i.e. we won't hire into this level) and we expect EM1 to grow to EM2 within ~18m or so.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="border-top">M3</td>
      <td class="border-top">Engineer Manager 2</td>
      <td class="border-top">
        <ul>
          <li>Can own a hiring pipeline and drive improvements to successfully fill open roles with high quality candidates without compromising on diversity within a reasonable timeline.</li>
          <li>Effectively coaches senior engineers in a way that lines up with team goals.</li>
          <li>Knows how to help engineers identify their superpowers and increase their impact by leaning into their strengths.</li>
          <li>Addresses performance issues in a timely manner and with empathy.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Works closely with the team to meet the sprint goals; significantly accelerates the delivery and increases the impact of the team throughout the quarter.</li>
          <li>Effectively addresses team health issues both in their own and their reports' teams when need be.</li>
          <li>Leads some engineering wide improvements.</li>
          <li>Partners effectively with the core team to get their team to a higher performing state.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Develops strong collaboration with PMs and can give feedback on the teams' strategy.</li>
          <li>Facilitates cross pollination to improve quality and delivery processes.</li>
          <li>Leverages insights from XFN partners to make globally optimal staffing decisions, aligning business needs with their reports' growth opportunities.</li>
          <li>Can effectively collaborate with XFN partners to drive team wide improvements.</li>
          <li>Knows how best to leverage strong technical guidance and / or effective delivery management to accelerate team's impact.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Will usually have 6+ Eng IC Reports.</li>
          <li>Establishes the right growth path for their reports with minimal guidance from their manager.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="border-top">M4</td>
      <td class="border-top">Senior Engineering Manager</td>
      <td class="border-top">
        <ul>
          <li>Optimizes Eng IC hiring at scale and across pipelines.</li>
          <li>Starts managing Engineering Managers.</li>
          <li>Can own a EM hiring pipeline with support from their manager.</li>
          <li>Can grow senior and staff engineers to have a multiplier effect on their team.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Can navigate and lead teams through ambiguous situations, tackle complex issues, and align strategy with company priorities.</li>
          <li>Significantly accelerates the delivery and increases the impact of multiple teams.</li>
          <li>Guides teams to provide maximum, user-focused impact. Pushes team to demonstrate greater sense of urgency. Constantly experiments with ways to become more efficient.</li>
          <li>Regularly drives engineering wide improvements.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Develops strong collaboration with PDDE Leadership team members.</li>
          <li>Can successfully influence XFN partners and senior engineers to drive improvements across teams.</li>
          <li>Suggest optimal resource allocation given business goals and constraints.</li>
          <li>Knows how to combine technical guidance, delivery management and coaching to increase teams' impact.</li>
          <li>Proactively identifies issues across multiple teams and effectively addresses them.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Get supports from their manager to establish the right growth path for their EM reports, autonomously drives career of all their ICs reports.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="border-top">M5</td>
      <td class="border-top">Director of Engineering</td>
      <td class="border-top">
        <ul>
          <li>Manage and coach Engineering Managers to be effective communicators and managers of their people.</li>
          <li>Can drive and improve EM hiring pipeline.</li>
          <li>Ensures that EMs are mentoring and managing teams effectively towards results.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Proactively identifies and drives engineering wide improvements.</li>
          <li>Proactively identifies issues across teams and disciplines and effectively addresses them.</li>
          <li>Drives execution of large & complex PDDE initiatives.</li>
          <li>Is accountable for long term technical roadmap to support the business needs and unlock growth.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Drives PDDE changes in close partnership with PDDE Leadership team.</li>
          <li>Actively participates in cross-org leadership activities.</li>
          <li>Leverages network across the company to develop strong empathy for the various business needs.</li>
          <li>Can give effective feedback on and influence company strategy.</li>
          <li>Regularly delegates and increases own impact by helping others to achieve more.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Works in partnership (provides input and data) with leadership to set goals and objectives for area of responsibility.</li>
          <li>Plans the growth of their organization and scales the team.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td class="border-top">M6</td>
      <td class="border-top">Senior Director of Engineering</td>
      <td class="border-top">
        <ul>
          <li>Can manage Directors as well as EMs.</li>
          <li>Can drive Director hiring pipeline.</li>
          <li>Grows engineering leaders.</li>
          <li>Provides the right balance of direction and empowerment so EMs and teams make decisions that are aligned with the company and engineering strategy and goals.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Guide teams and their leaders in setting aggressive OKRs and goals that maximize impact while continually improving their ability to execute more quickly, effectively, and healthily towards delivering results.</li>
          <li>Drives execution of company-wide initiatives.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Builds effective collaboration with other organizations outside of PDDE.</li>
        </ul>
      </td>
      <td class="border-top">
        <ul>
          <li>Influences future strategy and results through input to leadership teams and management of key business operations.</li>
          <li>Develops innovative ideas, solutions and market opportunities by integrating expertise in area and understanding of the business and market.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
