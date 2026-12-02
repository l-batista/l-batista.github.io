---
layout: page
title: Digital AI Intake Portal
subtitle: Scores and ranks AI use cases, recommends how to deliver each one, and turns approved ones into version-controlled project charters
---

[← Back to portfolio home](/)

**[JavaScript · WebLLM · WebGPU · SheetJS · Claude]**

[Open the tool](/assets/css/ai-intake-portal.html) (runs in Chrome or Edge, no install; the optional AI assistant downloads a small model the first time you use it)

<p class="tool-cta-inline">Want to use this at your organization? <a href="https://www.linkedin.com/in/luisgbatista/" target="_blank" rel="noopener">Reach out on LinkedIn</a></p>

![The ranked backlog with priority, pattern, risk tier, net benefit and payback for each use case](/assets/css/intake-01-backlog.png)

## The problem

Once a company approves a GenAI tool and starts talking about agents, requests arrive from everywhere. A deposit operations manager emails about refund requests. Someone in compliance wants help with KYC refreshes. A relationship manager asks whether AI could price loans. Each request lands in a different inbox, written a different way, and the AI delivery team has to decide what to build first with no common way to compare them. The usual answer is a spreadsheet, a weekly triage call and a lot of follow-up questions.

The trouble shows up after the request is logged:

- **Everything looks like an agent.** Work that an approved tool like Copilot could handle today, or that really needs an approval workflow, gets queued for an expensive custom build.
- **Rankings are hard to defend.** Without a shared scoring method, the request with the most senior sponsor tends to win, and nobody can explain the order to the teams waiting.
- **Risk shows up late.** The fact that a process touches customer data, sends output to customers or decides on credit often surfaces in design, weeks after approval.
- **Dollar figures don't compare.** Each submitter estimates savings their own way, so two business cases built on the same hours can be miles apart.
- **The charter starts from a blank page.** After approval, someone retypes the request into a project charter, and the scope and dates agreed at kickoff end up scattered across emails.

None of these steps is hard on its own. Together they make intake slow and hard to audit, which is a problem for a bank that has to show regulators how it governs AI.

## What the tool does

The Digital AI Intake Portal gives a bank's AI delivery team one front door for automation requests. A business team describes a use case through a short guided form. The tool scores it on value and feasibility, assigns a risk tier, recommends the cheapest delivery pattern that fits, estimates the financial return and places it on a ranked backlog. Once a use case is approved, the tool drafts a project charter from the same information and keeps track of every change to it after kickoff. A small AI model runs inside the browser to help read and write, while rules make every decision. The tool opens with eleven fictional banking use cases so the backlog is never empty.

### Submitting a use case

- **Four short steps.** Basics, then volume, effort and cost, then inputs and systems, then data and customer impact. Each step checks that required answers are filled in before moving on.
- **AI fills in the form from the description.** The submitter writes how the process works today, clicks one button, and the in-browser model suggests answers for the later steps: volume, who does the work, inputs, systems and customer impact. Every suggestion is labeled and needs a click to accept, and nothing leaves the computer.

![Step 1 of the form with the AI suggestion panel listing proposed answers for each later question](/assets/css/intake-02-submit-ai.png)

- **A live preview.** As the submitter answers, the value, feasibility, priority, net benefit, risk tier and recommended pattern update underneath the form, so nobody waits for a triage call to learn where the request stands.

![Step 4 of the form with AI-suggested answers marked and the live preview of scores underneath](/assets/css/intake-03-preview.png)

- **Dollars are estimated by the tool.** Submitters are only asked for one optional figure, the avoidable losses a fix would prevent each year, such as chargebacks or fines. Labor savings come from the hours and the assumptions in Settings.

### Ranking the backlog

- **One priority score out of 25.** Priority is Value (1 to 5) multiplied by Feasibility (1 to 5). Value comes from estimated net benefit per year, with small bumps for customer-facing work, high error rates and regulatory exposure. Feasibility comes from how digital the inputs are, how stable the rules are and whether the systems have APIs.
- **Seven delivery patterns, cheapest first.** The rules check an existing GenAI tool first, then workflow automation, RPA, Intelligent Document Processing, a small AI-powered tool and finally an agent. A request too small or too unclear to automate is labeled "not a good AI candidate."
- **Help where the reader needs it.** Every column header has a question mark that explains the term on hover, from each line of business to what separates a Tier 1 use case from a Tier 2.

![The pattern help pop-up open over the backlog, explaining each of the seven patterns](/assets/css/intake-06-help.png)

- **A value versus feasibility matrix.** Every use case appears as a numbered dot, colored by risk tier, with the quick wins in the top right corner. Clicking a dot opens the use case.

![Value versus feasibility matrix with numbered dots colored by risk tier and a ranked key](/assets/css/intake-05-matrix.png)

### Reviewing a use case

- **Every score is explained.** The detail page shows how value, feasibility, risk tier and pattern were reached, line by line, along with the financial estimate: labor savings, avoidable losses, running cost, net benefit, build cost and payback.
- **Flags instead of hidden penalties.** A payback longer than 24 months raises a "needs a business case" flag rather than quietly lowering the score. Unknown APIs, thin descriptions and Tier 1 work without a human approval step are flagged the same way.
- **AI explanation on request.** The model can write a plain-English rationale for the recommended pattern and suggest questions to ask the submitter. It cannot change the pattern or the tier.
- **A governance card.** One click drafts the governance record for the automation: purpose, systems and data, risk tier, human approval points, failure handling, monitoring plan, owner and review cadence, with any gaps listed.

![The detail page for a new use case with its scores, flags and the explanation of each score](/assets/css/intake-04-detail.png)

### From approval to an agreed charter

- **A draft charter at approval.** When a use case is set to Approved, the Project charters tab drafts a twelve-section charter from the intake data: executive summary, problem statement, objectives and success measures, scope, solution approach, business case, timeline, stakeholders, risks and controls, open items, approval and version history.
- **Built for the pattern.** Success measures, stakeholders and the indicative timeline change with the pattern and the risk tier. An agent gets a longer build and test phase and a Model Risk Management sign-off line; a workflow fix gets a short plan.

![A project charter for the KYC periodic refresh use case, showing its version badge and opening sections](/assets/css/intake-07-charter.png)

- **Updated after kickoff.** The delivery lead edits scope, start date, phase lengths, named stakeholders and success measures once they are agreed, then marks the charter as agreed. That version becomes the baseline.
- **Change control after agreement.** Any later edit requires a reason, creates a new version marked as waiting for sponsor approval, and adds an entry to the version history describing what changed, such as a go-live date moving by two weeks.

![The change request form for an agreed charter, with a required reason field](/assets/css/intake-09-change.png)

![Charter version history showing the draft, the edits after kickoff, the agreed baseline and a later change](/assets/css/intake-08-versions.png)

- **Ready to share.** A charter can be downloaded as a page that prints cleanly, or copied as text. In a real deployment, sponsor approval would run through an email workflow; in the demo, the "Mark as agreed" button stands in for that step.

### Tuning the assumptions

- **Every dollar figure can be changed.** Settings holds a loaded hourly cost for each line of business and, for each pattern, a build cost, a yearly running cost and the share of hours it typically frees up. Changing any of them re-ranks the backlog right away.
- **Value against feasibility.** A slider shifts the weight between the two, so a delivery team can show leadership how the order changes if they favor quick wins over big returns.
- **Exports.** The backlog exports to Excel or JSON, and a JSON file can be imported back.

![Financial assumptions in Settings, with hourly costs by line of business and costs by pattern](/assets/css/intake-10-assumptions.png)

## How to think about it

The tool is the front door of an AI program. It doesn't build anything itself. Its job is to turn loosely written requests into comparable, auditable decisions, and to carry those decisions into the project that follows.

**Rules decide, the model explains.** Every score, tier and pattern comes from written rules, so the same answers always produce the same ranking and anyone can trace why. The AI model reads the description to pre-fill the form, writes explanations and drafts text. Its replies are checked against the allowed answers and thrown away if they don't fit. That split is what a bank's model risk team will ask about first.

**The cheapest pattern that works wins.** Most requests are smaller than they look. Checking for an existing GenAI tool and a workflow fix before RPA, document processing or an agent keeps the delivery team's build capacity for the work that needs it, and shows the business that the team won't push AI where it isn't needed.

**Dollars come from assumptions, not guesses.** Submitters tend to overstate savings and each calculates them differently, so the tool estimates labor savings itself from hours and editable cost assumptions. Dollars replace raw hours inside Value rather than sitting next to them, so the same hours aren't counted twice. Payback works as a trigger for a business case, not a score.

**Risk sets the review path, not the rank.** A Tier 1 use case still ranks on its value and feasibility. The tier decides how much review it needs: model risk sign-off, a human fallback and a quarterly review cadence. A valuable but sensitive idea doesn't get buried.

**The model runs on the user's computer.** The AI assistant runs in the browser through WebGPU, so there is no API key and no description leaves the machine. It downloads once, about 1 GB, and is cached after that. Browsers without WebGPU get the same tool on rules alone.

**A charter is a living document.** The first draft is generated at approval because that is when the information exists. Real scope and dates come later, at kickoff, so the charter has to accept edits, lock an agreed version and log every change after that with a reason.

**Scope cuts for the demo.** There are no logins, no shared database, no system integrations and no email approvals. In production, the same design would sit behind the bank's single sign-on, store submissions in a shared database such as Dataverse or a SharePoint list, route model calls through the bank's approved AI gateway or Copilot Studio, and send charters for approval through Power Automate.

**Known limits.** The dollar defaults are illustrative, not real bank costs, and every figure says so. A small model is good at pulling facts out of a clear description and weaker on vague ones, which is why every suggestion needs a click. The AI features need a recent version of Chrome or Edge on a computer with a GPU.

## How to build something similar

I built this with Claude as a portfolio piece for AI delivery roles. If you want to build an intake or prioritization tool of your own with AI, this is the sequence I'd follow.

1. **Start from the job, not the technology.** I listed the responsibilities in an AI delivery role and asked for tools the person in that role would actually deliver. Intake and prioritization came first, because it is the first thing that role would need to set up.
2. **Have the ideas rated by a reviewer that didn't write them.** A separate AI agent scored five ideas on how feasible they were to build and how well they would demo. Its main advice, to let rules make the decisions and keep the AI to suggestions and explanations, shaped the whole design.
3. **Decide where the computing power lives.** Everything except the language model is light work for any browser. The open question was where the model should run, so I compared a cloud API, a desktop app and an in-browser model before choosing the browser.
4. **Write the reference document before the code.** Components, scoring rules, risk tiers, sample data and a three-minute demo script were settled in a shared document first, and kept up to date as the tool grew.
5. **Use it like a newcomer would.** Clicking through the first version led to small but important changes: opening on the submission form, showing priority as a score out of 25, explaining why someone would press the AI button, and adding help pop-ups for every column.
6. **Let the domain questions drive the next version.** Asking "what if a Copilot prompt would do?" added three cheaper patterns. Asking "how much will it save?" added the financial model. Asking "what happens after approval?" added charters, and asking "how do the agreed dates get back in?" added versions and change control.
7. **Test the rules against expected answers.** Every sample use case has a pattern and tier it should land on, and a headless browser checked those after every change, along with the form, the charter versions and the exports. The AI steps were tested with a stand-in that returns fixed answers, so the checks on model replies and the rules-only fallback could be run without a GPU.

You don't need to be a developer to build something like this. You do need to know how the work runs today and be willing to keep the AI's role small enough that people can trust the results.

## Try it for yourself

[Open the Digital AI Intake Portal](/assets/css/ai-intake-portal.html) in Chrome or Edge. It opens on the submission form; the Backlog tab already holds eleven fictional banking use cases, and three of them have charters ready to edit under Project charters. To try the AI assistant, write a description in step 1 and click **Load AI model and suggest**. The first load downloads about 1 GB and takes a few minutes. Everything you enter stays in your browser. All teams, names and dollar figures are fictional, and the costs are illustrative defaults you can change in Settings.

{% include tool-cta.html %}

[← Back to portfolio home](/)
