# CreditFlow

AI agents that draft a commercial credit memo, with a credit officer making the final call.

My team (Group 5) built CreditFlow in **Intelligent Frontiers: Building the Next Generation of AI Agents for Enterprise**, an IBM x York University Career | Fit program supported by RBC (May 11 to June 22, 2026). Our case was commercial lending at CIBC: a loan request can sit for weeks while an analyst pulls the numbers and writes the memo by hand. CreditFlow has a manager agent hand the request to specialist agents, then files a first draft for a person to approve.

**Try the prototype:** https://mzkmajlish.github.io/creditflow/

![The credit desk prototype after one run](docs/credit-desk.png)

## What is in this repo

| File | What it is |
| --- | --- |
| `index.html` | The credit desk prototype I built for the project. One file, no build step. |
| `docs/pitch-deck.pdf` | The 14 slides the team presented on June 22, 2026. |
| `docs/watsonx-demo-*.jpg` | Two stills from the team demo running on IBM watsonx Orchestrate. |

The watsonx Orchestrate agents themselves are not in this repo. What is here is the browser prototype and the pitch.

## The prototype

Open `index.html`, or use the link above. Enter a borrower and eight financial figures and press Run.

- A manager agent splits the memo into five jobs: data retrieval, financial analysis, risk and covenants, drafting, and compliance. Each step is written to an audit trail.
- Six ratios are computed in the browser from your inputs: Debt/EBITDA, DSCR, current ratio, EBITDA margin, revenue growth and facility loan-to-value.
- The ratios are scored against a fixed rubric to give an indicative grade, and three covenants are checked with their headroom.
- A six-section memo is drafted, and nothing is final until a person clicks Approve or Request changes.
- The recommendation follows the numbers. A covenant breach or a B+ grade is not recommended for approval, and a BB is referred to senior credit.
- If revenue, the facility amount, debt service or current liabilities are missing, it asks for them instead of running.

What is real and what is simulated: the ratios, the grade, the covenant checks and the flags are calculated from whatever you type in. The agent steps, the retrieval and the source list are scripted to show how the workflow would run. The sample borrower is made up.

There is also a Live AI switch that asks a language model to write the memo wording from the computed figures. It needs an API proxy, so the public demo falls back to the built-in draft.

### How the grade is worked out

Each ratio lands in a band.

| Ratio | Strong | Acceptable | Watch |
| --- | --- | --- | --- |
| Debt / EBITDA | 2.5x or less | 3.5x or less | 4.5x or less |
| DSCR (EBITDA / debt service) | 1.75x or more | 1.35x or more | 1.15x or more |
| Current ratio | 1.5x or more | 1.2x or more | 1.0x or more |
| EBITDA margin | 18% or more | 10% or more | 5% or more |
| Revenue growth | 8% or more | 2% or more | -2% or more |
| Facility loan-to-value | 60% or less | 75% or less | 85% or less |

Strong scores 2, acceptable 1, watch 0, and anything worse scores -1. The total sets the grade: 9 or more is BBB, 6 or more is BBB-, 3 or more is BB+, 0 or more is BB, and below that is B+.

Covenants checked: Debt/EBITDA at most 3.75x, DSCR at least 1.25x, current ratio at least 1.10x.

## What ran on watsonx Orchestrate

For the final presentation the team showed a manager agent in IBM watsonx Orchestrate working with three specialists: borrower evaluation, credit memo drafting and compliance review. In the recorded run no financials were on file, so the draft flagged what was missing instead of inventing numbers, and left the decision with the credit analyst and committee.

![Draft memo in the watsonx Orchestrate demo](docs/watsonx-demo-draft-memo.jpg)

![Compliance review in the watsonx Orchestrate demo](docs/watsonx-demo-compliance-review.jpg)

## Team

Group 5: Bryan Liao, Anna Ananth, Ruiya Sun and Md Zihan Khan Majlish. Mentor: Utkarsh Pandey, IBM. I opened the pitch with the problem and built the prototype in this repo.

## Note

This is a student project. It is not affiliated with CIBC, IBM or RBC, it uses no real bank data, and nothing in it is financial advice.
