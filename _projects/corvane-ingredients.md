---
title: Corvane Ingredients
subtitle: A Global Salesforce Implementation, Planned and Run as a Project
summary: A planned Salesforce implementation for a fictional global ingredients company, run in sprints with Jira and Confluence, from business case to release.
status: in-progress
status_label: In Progress · Sprint 0 (Planning)
featured: false
order: 2
card_date: 2026–27
card_date_label: In Progress
card_description: A global Salesforce implementation planned and run as a project, with a Jira backlog, Confluence documentation and milestone gates.
tags: [Salesforce Admin, Project Management, Sales Cloud, Service Cloud, Jira, Confluence]
role: "Salesforce Administrator and Project Lead: business case, backlog, build, testing and release"
org: Two Developer Edition orgs (Dev and Prod) · practice data
period: December 2026 – present
tools: Jira, Confluence, Flow Builder, Lightning App Builder, Data Loader, Gearset
stats:
  - value: "4"
    label: Regions
  - value: "4"
    label: Currencies
  - value: "10"
    label: Epics
  - value: "9"
    label: Sprints
---

<p class="case-context">Corvane Ingredients is a fictional B2B company that makes bakery and snack ingredients and sells them in four regions to three types of customer: food manufacturers, own-label producers and distributors. The project uses free Developer Edition orgs, test users and practice data. This page shows the plan and progress so far; it is updated at each milestone.</p>
<p class="case-opening">One Salesforce org replaces regional spreadsheets and separate tools for sales, service, customer success and marketing. The project is run like a company project: a business case, a project plan, a Jira backlog of epics and user stories, a Confluence space for decisions and risks, and a milestone gate at the end of every sprint.</p>
<p style="margin-top:8px;font-size:1rem;font-weight:400"><strong>Status, December 2026:</strong> Sprint 0 (planning). The plan, the Jira backlog for Sprint 1 and the Confluence space are complete; the build starts in Sprint 1.</p>

<!-- PROJECT SECTION -->

<p>Corvane grew by buying regional distributors, and each region kept its own price lists, support inbox and customer files. The business case lists eight problems:</p>

<ul>
  <li><strong>Prices:</strong> Prices sit in regional spreadsheets, often in the wrong currency.</li>
  <li><strong>Ownership:</strong> No clear owner per region, and global customer groups are split across regions.</li>
  <li><strong>Response Times:</strong> Technical support response times are not tracked.</li>
  <li><strong>Renewals:</strong> Supply agreements renew late, and at-risk customers are missed.</li>
  <li><strong>Leads:</strong> Trade-show and web leads are lost or reach the wrong region.</li>
  <li><strong>Consent:</strong> Marketing consent is unknown.</li>
  <li><strong>Releases:</strong> Changes made directly in production have broken processes.</li>
  <li><strong>Access:</strong> Access is granted case by case.</li>
</ul>

<!-- PROJECT SECTION -->

<p>The plan answers the problems with ten epics, delivered in nine one-week sprints. Each epic belongs to a milestone, and each milestone has a gate that must be met before the next stage starts.</p>

<div class="roadmap" aria-label="Project milestones">
  <div class="roadmap-head"><strong>Milestones</strong><span>0 of 9 milestones passed · M0 in progress</span></div>
  <div class="roadmap-bar" aria-hidden="true"><span style="width:4%"></span></div>
  <ol class="roadmap-steps">
    <li class="is-current"><span class="roadmap-top"><span class="roadmap-id">M0</span><span class="roadmap-state">In Progress</span></span><strong>Plan Approved</strong><span class="roadmap-sprint">Sprint 0</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M1</span><span class="roadmap-state">Planned</span></span><strong>Foundation</strong><span class="roadmap-sprint">Sprint 1</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M2</span><span class="roadmap-state">Planned</span></span><strong>Sales and Marketing</strong><span class="roadmap-sprint">Sprint 2</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M3</span><span class="roadmap-state">Planned</span></span><strong>Service and Success</strong><span class="roadmap-sprint">Sprint 3</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M4</span><span class="roadmap-state">Planned</span></span><strong>Automation and Screens</strong><span class="roadmap-sprint">Sprint 4</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M5</span><span class="roadmap-state">Planned</span></span><strong>Security and UAT</strong><span class="roadmap-sprint">Sprint 5</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M6</span><span class="roadmap-state">Planned</span></span><strong>Release 1.0</strong><span class="roadmap-sprint">Sprint 6</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M7</span><span class="roadmap-state">Planned</span></span><strong>Extensions</strong><span class="roadmap-sprint">Sprint 7</span></li>
    <li><span class="roadmap-top"><span class="roadmap-id">M8</span><span class="roadmap-state">Planned</span></span><strong>Portfolio</strong><span class="roadmap-sprint">Sprint 8</span></li>
  </ol>
</div>

<div class="solution-list">
  <div class="solution-item">
    <h3>Global Foundation (Milestone M1)</h3>
    <p>Four currencies with GBP as the corporate currency, business hours for each region, a regional role hierarchy and a user for each persona. Global customer groups become parent accounts with their regional companies linked underneath, and the first account load uses External IDs.</p>
  </div>
  <div class="solution-item">
    <h3>Sales and Marketing (Milestone M2)</h3>
    <p>Territories by region, one product catalogue with a price book per region, quotes in the customer's currency, and discount approvals by level: Regional Sales Director above 10% and Deal Desk above 20%. Web and trade-show leads are routed to the right regional queue.</p>
  </div>
  <div class="solution-item">
    <h3>Service, Customer Success and Automation (Milestones M3 and M4)</h3>
    <p>Entitlements and milestones for Standard and Premium support, with warnings before a response deadline is missed. A customer health score and a scheduled Flow that creates a renewal opportunity 90 days before a contract ends. Screen Flows with fault paths, Dynamic Forms, quick actions and mobile pages follow in M4.</p>
  </div>
  <div class="solution-item">
    <h3>Security, Release and Extensions (Milestones M5 to M7)</h3>
    <p>One minimum-access profile with permission set groups by job, recorded marketing consent, and a validated release from the Dev org to the Prod org with smoke tests and a rehearsed rollback. An Agentforce agent, CPQ basics and an integration test follow after Release 1.0.</p>
  </div>
</div>

<!-- PROJECT SECTION -->

<p>Each choice is recorded in a decision log with the options considered and the reason. These decisions are already made:</p>

<div class="case-decision">
  <h3>Why a Hybrid Method</h3>
  <p>Milestone gates give the sponsor clear sign-off points, and one-week sprints keep the work small and testable. A gate is passed only when its criteria are met, not when the calendar says so.</p>
</div>

<div class="case-decision">
  <h3>Why Two Orgs and Gearset Instead of Change Sets</h3>
  <p>Free orgs have no sandbox, and change sets only work between a sandbox and its own production org. Gearset can compare, validate, deploy and roll back between any two orgs, so a second Developer Edition org plays the role of production.</p>
</div>

<div class="case-decision">
  <h3>Why a Picklist Instead of Account Record Types</h3>
  <p>Food manufacturers, own-label producers and distributors all buy the same ingredients. Two record types were first planned, then replaced by one Customer Type picklist with field history: the differences were too small to justify a second page layout.</p>
</div>

<div class="case-decision">
  <h3>Why a Report Instead of a Roll-Up Summary</h3>
  <p>A global group's total revenue cannot come from a roll-up summary field, because Parent Account is a lookup, not a master-detail relationship. A report grouped by Parent Account shows won revenue and open pipeline as separate figures.</p>
</div>

<!-- PROJECT SECTION -->

<p>Every user story has Given / When / Then acceptance criteria, and a story counts as done only when its tests pass and are logged with evidence. The testing strategy covers:</p>

<div class="test-grid">
  <div><strong>Positive and Negative</strong><span>The right thing happens, and the wrong thing is stopped</span></div>
  <div><strong>Permission</strong><span>Each persona checked with Login As against what they should see and do</span></div>
  <div><strong>Bulk</strong><span>Every Flow tested with at least 200 records</span></div>
  <div><strong>UAT and Smoke Tests</strong><span>A real person follows a script; key tests re-run in Prod after the release</span></div>
</div>

<p>Test results and the problems found and fixed will be added here as each sprint finishes.</p>

<!-- PROJECT SECTION -->

<p><strong>Progress So Far:</strong> business case, project plan, business rules, personas and access design; a Jira project with ten epics, nine sprints and the Sprint 1 user stories; a Confluence space with the decision log, RAID log, test log and report templates.</p>
<p><strong>Limitations:</strong> Corvane and its data are fictional, and no live business results will be measured. Free orgs have two full user licences, so personas are tested by activating users in turn. CPQ and Agentforce depend on separate practice orgs.</p>
<p><strong>Next Steps:</strong> create the Dev org and start Sprint 1: currencies, business hours, the role hierarchy, users, the Customer Type field and the first account load.</p>
