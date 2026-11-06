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

### Resources

- [Company-wide framework 🔑](https://docs.google.com/spreadsheets/d/1rw7wEUvigrD_0Vb50Bzz35BQxo58tFwHhDJAS7v5pLU/edit?gid=1253823157#gid=1253823157) for levels and titles.
- Keep a [brag document](https://jvns.ca/blog/brag-documents/): neither you nor your manager will remember everything you did. This [template 🔑](https://docs.google.com/spreadsheets/d/1yPZeLhkFjlEMUfstDvOXxQXLqBKmr-I-xD0uUwdO2Zc/edit#gid=0) includes real examples from Artsy engineers.
- Levels as ownership versus scope, after [honeycomb.io](https://www.honeycomb.io/blog/engineering-levels-at-honeycomb/): each level encompasses the previous ones, and one can stretch in either direction. Predates Senior Staff.

  <img src="./images/artsy-career-ladder.png" width="600" title="Artsy career ladder visualisation" alt="Artsy career ladder visualisation">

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

A manager's role at Artsy balances people management with team delivery. As a people manager, they hire, retain, grow, and manage the performance of their reports. They are also expected to significantly impact their teams' success through their own technical contribution and/or delivery management: any non-coding work that helps the team ship faster, with better quality, and with more impact. Managers shape opportunities into discrete initiatives or experiments, bringing their mix of product context and technical insight, build alongside their teams, and hold engineers to end-to-end ownership of outcomes. As managers grow, their scope expands from one team to many, and from managing engineers to managing managers.

### Levels at a glance

- Engineering Manager 1 (M2): Transitioning from an individual contributor role; focused on learning to manage people.
- Engineering Manager 2 (M3): Manages a full team; shapes opportunities into initiatives and multiplies the team's delivery.
- Senior Engineering Manager (M4): Raises impact per person across multiple teams; drives engineering-wide improvements; may start managing managers.
- Director of Engineering (M5): Manages engineering managers; accountable for the technical roadmap and the cost and output of their organization.
- Senior Director of Engineering (M6): Sets engineering's operating model; consistent company-wide impact.

### Evaluation criteria

- People & Business Leadership
  - Nature and level of strategy used in people direction
  - Level of analysis and judgment applied to business issues
- Impact
  - Nature and level of accountability for results
  - Level and type of impact made via decisions and people direction
- Influence
  - Nature and level of influence on projects, strategy, and internal and external contacts
  - Size and complexity of the organization managed
- Discretion
  - Nature of guidance received
  - Nature of guidance provided to others

### People & Business Leadership

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">People &amp; business leadership</td>
      <td class="border-top">Engineering Manager 1</td>
      <td class="border-top">Engineering Manager 2</td>
      <td class="border-top">Senior Engineering Manager</td>
      <td class="border-top">Director of Engineering</td>
      <td class="border-top">Senior Director of Engineering</td>
    </tr>
    <tr>
      <td>Hiring</td>
      <td>
        <ul>
          <li>Owns a hiring pipeline for a junior role (job description, sourcing, interviews, closing, onboarding) with manager support.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Owns and improves a hiring pipeline; fills roles with strong, diverse candidates in reasonable time.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Optimizes engineer hiring across pipelines.</li>
          <li>Owns an engineering manager hiring pipeline with manager support.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives and improves engineering manager hiring.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives Director hiring.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Coaching and growth</td>
      <td>
        <ul>
          <li>Manages Engineer 1 through Senior Engineer 1; ensures reports have the skills their team needs and grow toward the next level.</li>
          <li>Runs effective 1:1s and development conversations; participates in calibration.</li>
          <li>Connects reports' work to OKRs and company goals.</li>
          <li>Sets each report concrete growth goals, such as shipping in an unfamiliar system or adopting and sharing a new workflow.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Coaches senior engineers in line with team goals.</li>
          <li>Helps engineers find their strengths and lean into them.</li>
          <li>Creates regular chances for the team to hear from customers and learn the business.</li>
          <li>Expects curiosity and experimentation; recognizes autonomy, learning, and collaboration in feedback and calibration.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Starts managing engineering managers.</li>
          <li>Grows senior and staff engineers into multipliers for their teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Coaches engineering managers to be effective communicators and managers of people.</li>
          <li>Ensures engineering managers manage their teams toward results.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Manages Directors and engineering managers; grows engineering leaders.</li>
          <li>Balances direction and empowerment so teams make decisions aligned with company and engineering strategy.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Performance</td>
      <td>
        <ul>
          <li>Provides timely, actionable feedback.</li>
          <li>Addresses performance issues with manager support.</li>
          <li>Holds engineers to owning quality and results end-to-end.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Addresses performance issues promptly and with empathy.</li>
          <li>In calibration, weighs initiative alongside what reached production and how well it runs.</li>
          <li>Names gaps in pace, breadth, or ownership directly and kindly.</li>
        </ul>
      </td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>

### Impact

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Impact</td>
      <td class="border-top">Engineering Manager 1</td>
      <td class="border-top">Engineering Manager 2</td>
      <td class="border-top">Senior Engineering Manager</td>
      <td class="border-top">Director of Engineering</td>
      <td class="border-top">Senior Director of Engineering</td>
    </tr>
    <tr>
      <td>Delivery</td>
      <td>
        <ul>
          <li>Reports consistently deliver high-quality work.</li>
          <li>Builds alongside the team, especially tools that remove toil or improve velocity.</li>
          <li>Monitors team health and delivery.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Shapes opportunities into discrete initiatives or experiments, bringing product context and technical insight.</li>
          <li>Works with the team to meet its goals; measurably accelerates delivery and impact over the quarter.</li>
          <li>Removes busywork so engineers spend their time shipping, with autonomy over how.</li>
          <li>Runs the team in the open and asynchronously by default; adds meetings only when they earn their place.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Leads teams through ambiguity and complex issues; aligns strategy with company priorities.</li>
          <li>Measurably accelerates delivery and impact across multiple teams.</li>
          <li>Expects more impact per person and wider scope from each team; invests in tooling that removes toil across teams.</li>
          <li>Pushes for user-focused impact and urgency; experiments with ways to be more efficient.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives execution of large, complex Product &amp; Technology initiatives.</li>
          <li>Accountable for a long-term technical roadmap that supports business needs and unlocks growth.</li>
          <li>Cost-justifies the organization's investments; grows leverage per person rather than headcount.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Guides leaders to set ambitious goals and keep improving how quickly, effectively, and healthily they execute.</li>
          <li>Drives execution of company-wide initiatives.</li>
          <li>Sets engineering's operating model; accountable for its cost and output against company goals.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Team health</td>
      <td>
        <ul>
          <li>Surfaces team dysfunctions in retrospectives or manager forums.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Resolves team health issues in their own and their reports' teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Identifies and addresses issues across multiple teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Identifies and addresses issues across teams and disciplines.</li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
    <tr>
      <td>Engineering-wide improvement</td>
      <td>&nbsp;</td>
      <td>
        <ul>
          <li>Leads some engineering-wide improvements.</li>
          <li>Spreads quality and delivery practices between teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Regularly drives engineering-wide improvements.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Proactively identifies and drives engineering-wide improvements.</li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>

### Influence

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Influence</td>
      <td class="border-top">Engineering Manager 1</td>
      <td class="border-top">Engineering Manager 2</td>
      <td class="border-top">Senior Engineering Manager</td>
      <td class="border-top">Director of Engineering</td>
      <td class="border-top">Senior Director of Engineering</td>
    </tr>
    <tr>
      <td>Cross-functional partnership</td>
      <td>
        <ul>
          <li>Gets high-quality feedback on reports from partners and teammates.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Strong partnership with product; gives feedback on team strategy.</li>
          <li>Drives team-wide improvements with partners.</li>
          <li>Uses partner input to make staffing decisions that balance business needs and reports' growth.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Strong collaboration with Product &amp; Technology leadership.</li>
          <li>Influences partners and senior engineers to drive improvements across teams.</li>
          <li>Understands the business model and economics well enough to propose where people and spend go.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives Product &amp; Technology changes with its leadership team.</li>
          <li>Builds a network across the company to understand its business needs.</li>
          <li>Gives feedback on and influences company strategy.</li>
          <li>Writes the strategy and operating documents their organization runs on.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Builds collaboration with organizations outside Product &amp; Technology.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Leadership community</td>
      <td>
        <ul>
          <li>Active in the engineering manager community and its forums.</li>
          <li>Identifies team staffing needs.</li>
        </ul>
      </td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
      <td>
        <ul>
          <li>Active in cross-org leadership.</li>
          <li>Delegates to increase impact through others.</li>
        </ul>
      </td>
      <td>&nbsp;</td>
    </tr>
  </tbody>
</table>

### Discretion

<table class="data-table">
  <tbody>
    <tr>
      <td class="border-top">Discretion</td>
      <td class="border-top">Engineering Manager 1</td>
      <td class="border-top">Engineering Manager 2</td>
      <td class="border-top">Senior Engineering Manager</td>
      <td class="border-top">Director of Engineering</td>
      <td class="border-top">Senior Director of Engineering</td>
    </tr>
    <tr>
      <td>Autonomy</td>
      <td>
        <ul>
          <li>Sets reports' growth paths with manager support.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sets reports' growth paths with minimal guidance.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Drives engineer reports' careers autonomously; engineering manager reports' with manager support.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Sets goals, staffing, and budget for their area with leadership, then executes without supervision.</li>
          <li>Plans and scales their organization.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Influences company strategy and results through leadership input and ownership of key business operations.</li>
          <li>Develops new ideas, solutions, and market opportunities from expertise and business understanding.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>Scope</td>
      <td>
        <ul>
          <li>A few direct reports.</li>
          <li>A transitional step for an established senior engineer; internal only, with growth to Engineering Manager 2 expected within about 18 months.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>A full team of engineers.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Multiple teams; may include engineering managers.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Engineering managers and their teams.</li>
        </ul>
      </td>
      <td>
        <ul>
          <li>Directors, engineering managers, and their organizations.</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
