---
title: The Artsy Engineering Ladder
description: Career development at Artsy
---

# Engineering Ladder

This documents Artsy's Engineering Ladder, a framework to help evaluate performance, goals, and compensation for engineers at Artsy. It is synced up with the Artsy [company-wide framework 🔑](https://docs.google.com/spreadsheets/d/1rw7wEUvigrD_0Vb50Bzz35BQxo58tFwHhDJAS7v5pLU/edit?gid=1253823157#gid=1253823157) for levels and titles.

This document is open and evolving. We encourage you to submit issues or start an RFC to suggest changes and ensure our framework is doing the best it can to help Artsy fairly evaluate compensation and career growth for engineers.

## Tracks

The Engineering Ladder encapsulates two tracks—an individual contributor (IC2–IC8) and manager track (M2–M6). The manager track is available to engineers who have reached Senior Engineer on the individual contributor ladder.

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

Individual contributors build and operate what we ship and have no direct reports. As they grow, the scale of the outcomes they own and the systems they shape increases: the scope of direct impact widens, and so does the sphere of influence. Increased mastery is necessary but not sufficient to expand impact.

At every level we expect:

- **Outcomes over output.** Production is what counts. We celebrate what reaches end users, or what enables that. Engineers are proactive and own what they ship end-to-end: quality, operations, side effects, and follow-ups.
- **Learning and growth.** Technology changes fast, so we expect a similar pace of learning. We value curiosity and breadth over a fixed profile or toolset.
- **Systems thinking.** Our environment is complex and our team is lean, so we value simplicity and repeatable, robust workflows that let us move quickly and experiment safely.

### Levels at a glance

- Engineer 1 (IC2): Delivers effectively on their own work.
- Engineer 2 (IC3): An effective, self-directed team member.
- Senior Engineer 1 (IC4): Drives change and impact across a significant portion of their team.
- Senior Engineer 2 (IC5): Drives change and impact across their whole team and into adjacent teams.
- Staff Engineer (IC6): Drives change and impact across multiple teams and the shared platform.
- Senior Staff Engineer (IC7): Drives change and impact across the full Product & Technology organization.

_Note: This ladder was originally based on [Rent the Runway's Engineering Ladder](https://dresscode.renttherunway.com/blog/ladder)._

### Evaluation criteria

- Knowledge
  - Depth in their areas and breadth across the stack, product, and business
  - Technical and soft skills
- Impact
  - Nature and impact of problems solved and decisions made
  - Value delivered to the business and team
- Influence
  - Nature and level of influence on projects, strategy, and internal and external contacts
  - Effect on people around you and team dynamics
- Discretion
  - Degree of autonomy and nature of guidance received
  - Nature of guidance provided to others

### Visualisation

Each level encompasses the previous ones, and there is flexibility in how to operate at each: someone might take more ownership in a smaller scope, or less ownership in a larger scope. The visual below, inspired by [honeycomb.io](https://www.honeycomb.io/blog/engineering-levels-at-honeycomb/), shows this. It predates the Senior Staff level.

<img src="./images/artsy-career-ladder.png" width="600" title="Artsy career ladder visualisation" alt="Artsy career ladder visualisation">

### Resources

- [Company-wide framework 🔑](https://docs.google.com/spreadsheets/d/1rw7wEUvigrD_0Vb50Bzz35BQxo58tFwHhDJAS7v5pLU/edit?gid=1253823157#gid=1253823157) for levels and titles.
- Keep a [brag document](https://jvns.ca/blog/brag-documents/): neither you nor your manager will remember everything you did. This [template 🔑](https://docs.google.com/spreadsheets/d/1yPZeLhkFjlEMUfstDvOXxQXLqBKmr-I-xD0uUwdO2Zc/edit#gid=0) includes real examples from Artsy engineers.

### Knowledge

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Knowledge</td>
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
          <li>Applies CS fundamentals (data structures, databases, client/server, networking) in everyday work.</li>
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
          <li>Go-to person for their area; changes shared systems with little help.</li>
          <li>Troubleshoots end-to-end with data, logs, and metrics.</li>
          <li>Designs for security, performance, and scalability across systems.</li>
          <li>Anticipates failure modes and side effects of their changes in designs and reviews.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Knows production infrastructure end-to-end; regularly improves testing, deployment, monitoring, and alerting.</li>
          <li>Has shipped and operated changes in more than one stack or layer.</li>
          <li>Spots cross-team dependencies, failure modes, and side effects early, and plans around them.</li>
          <li>Finds and fixes security, performance, scalability, and reliability problems before they surface; gets that work on the roadmap.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Go-to expert in several domains; has shipped and operated changes across the stack and on multiple platforms.</li>
          <li>Builds, operates, and evolves the complex, large-scale systems others build on.</li>
          <li>Puts in place the guardrails (isolation, rollback, observability) that let teams experiment safely.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>The reference on platform architecture across all stacks and products; others check major decisions with them.</li>
          <li>Takes on and resolves the organization's hardest technical problems.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Technical decision-making</td>
      <td>
        <ul>
          <li>Builds APIs, tests, and components from examples or with guidance.</li>
          <li>Flags the shortcuts they take and follows up to pay them back.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Makes and explains ship-versus-invest calls on their own work.</li>
          <li>Picks the right layer or system for a need; prefers simple, proven solutions.</li>
          <li>Designs small-to-medium features within one application.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Makes build-versus-buy calls within a service that hold up.</li>
          <li>Chooses approaches consistent with Artsy's technical direction.</li>
          <li>Designs medium-to-large features across system boundaries; articulates tradeoffs against alternatives.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Owns design decisions for the team's larger initiatives; seeks input, decides, documents the reasoning.</li>
          <li>Makes cross-team decisions and writes them up so other teams can act.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Authors the technical roadmap and major architecture decisions; names org-level risks before they become incidents.</li>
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
          <li>Readable, tested code that rarely needs fixes after merge.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Correct, idiomatic pull requests that merge after few review rounds.</li>
          <li>Makes time for straightforward refactors.</li>
          <li>Chooses the tests, QA, and monitoring that fit each change, and can say what each gives them.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Matches rigor to the product's maturity: a new experiment and an established product get the bar each needs.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sets and enforces the team's quality bar in review and planning; drives down shared tech debt.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Measurable stability, performance, or scalability gains across several services.</li>
          <li>Has retired or consolidated systems, cutting platform complexity and cost.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Standards and tooling they introduced are in use across the organization.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Learning and growth</td>
      <td>
        <ul>
          <li>Ramps up quickly on new areas of the codebase and product; asks good questions.</li>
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
          <li>Evaluates new technology in their area with a written assessment, or makes the case to stay put.</li>
          <li>Has taken on work in an unfamiliar stack or system within the past year.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Tracks the broader landscape; judges when to adopt, wait, or retire, and brings proven options to the team.</li>
          <li>Adopts new tools and workflows as they emerge; teaches them through demos, docs, or pairing.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Has driven adoption or retirement of a technology across teams, with a written rationale.</li>
          <li>Regularly works in new domains and shares what they learn across engineering.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Anticipates industry shifts and positions Artsy's platform ahead of them.</li>
          <li>Establishes practices (training, forums, experimentation time) that raise the organization's pace of learning.</li>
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
          <li>Own work.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Own team.</li>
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
          <li>Drives change across the full Product & Technology organization.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Team and platform impact</td>
      <td>
        <ul>
          <li>Improves the docs, tests, and setup they touch; leaves it better than they found it.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Improves shared tools and automates repetitive steps beyond immediate product work.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Delivers infrastructure and product improvements; turns one-off fixes into repeatable workflows others can use.</li>
          <li>Contributes to team planning: backlog prioritization, OKRs, roadmap.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes problems into well-sequenced work with clear context; refines direction as the work unfolds.</li>
          <li>Proposes product and infrastructure improvements backed by customer and business insight, and leads them when best placed to.</li>
          <li>Speeds up the team with plans, spikes, tooling, and workflows the team keeps using.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Ideas they proposed are on the product or platform roadmap, backed by customer and business evidence.</li>
          <li>Tooling, platform work, or methods they introduced are used by multiple teams and reduce toil.</li>
          <li>Bonus: promotes Artsy's engineering brand (writing, speaking, open source).</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes the organization's roadmap and investment priorities with leadership.</li>
          <li>Represents Artsy engineering externally: talks, writing, open source, partnerships.</li>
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
          <li>Regularly delivers work that moves the team's goals, and can point to the results.</li>
          <li>Leads month-scale initiatives involving 2–3 engineers or high complexity.</li>
          <li>Starts from the problem; breaks it into incremental, value-first steps, refining with partners.</li>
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
          <li>Has delivered technology that opened a new business capability or market.</li>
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
          <li>Participates in team rituals; known and trusted by teammates.</li>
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
          <li>Proposes process changes, some of which the team adopts.</li>
          <li>Owns retro action items.</li>
          <li>Facilitates team ceremonies.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Organizes retrospectives and team discussions; has changed how the team works without formal authority.</li>
          <li>Their work is the example others point to for the team's standards.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Has changed how multiple teams work together: shared processes, interfaces, or rituals.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Org-wide processes, standards, or forums trace back to them.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Engineering influence</td>
      <td>&nbsp;</td>
      <td>
        <ul>
          <li>Helps teammates: thoughtful code review, technical discussion, support in their area.</li>
          <li>Interviews; gives prompt, thoughtful feedback.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Mentors others in their area.</li>
          <li>Sought out beyond the team to advise, unblock, and rally people around a concrete problem.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Mentors beyond their own team; sets up training and knowledge sharing.</li>
          <li>Runs technical interviews well: mitigates bias, assesses clearly, represents Artsy.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Multiplies others: facilitates cross-team work, mentors senior engineers, fills knowledge gaps with training.</li>
          <li>Sought out across engineering for design input, review, and guidance.</li>
          <li>Notices engineering culture and morale problems and leads the fixes.</li>
          <li>Shapes hiring and the interview process; sells Artsy to candidates.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Recognized technical leader across Product & Technology; the tie-breaker on contested technical questions.</li>
          <li>Grows the next staff engineers; shapes the hiring bar and leveling.</li>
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
          <li>Works directly with product, design, data, and business partners; they get what they need from them.</li>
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
          <li>Brings in partners from other functions and teams early, unprompted.</li>
          <li>Leads efforts spanning product, design, data, and engineering when best placed to, regardless of title.</li>
          <li>Can explain the customer and business context behind the team's work, and uses it to make tradeoffs.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Product and business leaders bring them in at the start of ambiguous initiatives.</li>
          <li>Can explain the business model, customer segments, and key metrics, and how their work moves them.</li>
          <li>Represents all of engineering to leadership.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Peer to leaders across Product & Technology in shaping strategy.</li>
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
          <li>Writes and speaks clearly for the audience: detail for engineers, outcomes for partners.</li>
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
          <li>Works autonomously on small tickets with light supervision; checks direction early and often.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Plans and sequences own work; steady progress without daily direction.</li>
          <li>Knows when to ask for help and how to get unblocked.</li>
          <li>Can explain why the team's work matters to the business.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Weighs business impact against technical strategy in planning.</li>
          <li>Owns complex tasks end-to-end.</li>
          <li>Can explain the team's priorities and OKRs, and how their work ladders up.</li>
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
          <li>Sets medium-term technical direction for multiple teams, grounded in the business; influences business direction.</li>
          <li>Picks the highest-leverage problems across teams without being pointed at them.</li>
          <li>Explains business priorities so engineers can connect their work to the bigger picture.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Operates with the autonomy of a senior leader; accountable for org-wide technical direction.</li>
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
          <li>Acts on incomplete information, then learns and adjusts.</li>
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
