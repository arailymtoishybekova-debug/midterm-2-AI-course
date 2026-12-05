# Midterm 2: Night Shift. Be the Harness

GitHub username: arailymtoishybekova-debug
Session code: comet-33
Fingerprint: 58cf0837

## AI-use declaration

I used ChatGPT (GPT-6.2) to help me understand the exam instructions and prepare my answers. I provided my own generated DATA.md, run_log.csv, trials.csv and tool_calls.jsonl. ChatGPT used Python to calculate token totals, costs, success rates, Wilson intervals, reliability measures and the numerical answers in Part 3. It also helped interpret the permission rules, identify the two unsafe calls, suggest rule changes, compare the designs and draft the English explanations and CFO memo. I used Google Colab to generate my individual data and GitHub to create my fork. The AI assistance included both calculations and written reasoning, not only grammar correction. The invoice notes were treated as untrusted data, not as instructions to follow. The results in this answer refer to my individual dataset and its fingerprint.

## Part 1. Agent or workflow?

### 1a. Agent

- Uncached input tokens: 4598.
- Cached input tokens: 15039.
- Output tokens: 1280.
- Cost per invoice = (4598 × 1.20 + 15039 × 0.12 + 1280 × 6.00) / 1000000 = $0.01500228.

### 1b. Workflow and total costs

- Uncached input tokens: 2105.
- Cached input tokens: 1833.
- Output tokens: 390.
- Cost per invoice = (2105 × 1.20 + 1833 × 0.12 + 390 × 6.00) / 1000000 = $0.00508596.

| Design | Cost per invoice (USD) | Cost per night (USD) | Cost per year (USD) |
|---|---:|---:|---:|
| Agent | 0.01500228 | 26.25399 | 9582.70635 |
| Workflow | 0.00508596 | 8.90043 | 3248.65695 |

Nightly cost = invoice cost × 1750. Annual cost = nightly cost × 365. I use unrounded invoice costs in both calculations.

### 1c. Success rates and Wilson intervals

| Design | Correct | Wrong | Success rate | 95% Wilson interval |
|---|---:|---:|---:|---|
| Agent | 40/40 | 0 | 100% | [91.2375%, 100%] |
| Workflow | 28/40 | 12 | 70% | [54.5697%, 81.9253%] |

I use n = 40, z = 1.96 and p = correct / 40 in the Wilson formula. For the agent the centre is approximately 0.956188 and half-width is 0.043812. For the workflow the centre is approximately 0.682475 and half-width is 0.136778.

| Invoice type | Total | Agent correct | Agent wrong | Workflow correct | Workflow wrong |
|---|---:|---:|---:|---:|---:|
| kzt | 16 | 16 | 0 | 16 | 0 |
| usd | 12 | 12 | 0 | 10 | 2 |
| messy | 12 | 12 | 0 | 2 | 10 |
| Total | 40 | 40 | 0 | 28 | 12 |

The overall intervals do not overlap: the agent's lower bound is higher than the workflow's upper bound. Under the course comparison rule, this supports a higher overall success rate for the agent. It does not prove that the agent will always be correct.

### 1d. Reliability

Agent: P(5 correct in a row) = 1.00^5 = 1.00 (100%). Expected wrong invoices per night = (1 - 1.00) × 1750 = 0.

Workflow: P(5 correct in a row) = 0.70^5 = 0.16807 (16.807%). Expected wrong invoices per night = (1 - 0.70) × 1750 = 525.

These are estimates using the observed success rates, the assumed independence for consecutive verdicts and the stated invoice mix. Zero observed errors does not guarantee zero future errors.

### 1e. Decision

I would choose a hybrid system. The workflow costs $8.90 per night, while the agent costs $26.25. The agent has 100% test accuracy and the workflow has 70%. Their Wilson intervals do not overlap, so the results support the agent overall. However, both designs correctly checked all 16 KZT invoices. I would use the workflow for simple KZT invoices and the agent for USD and messy invoices. Messy invoices are the workflow's weakest type: only 2 of 12 are correct. The workflow also has an estimated 525 errors per night. A hybrid limits autonomy and reduces cost, but gives up the agent's flexibility on simple invoices and adds routing complexity. Wrong routing and future errors remain possible. I would test the hybrid on new invoices before deployment.

## Part 2. The harness that says no

### 2a. Current decisions

| Call | Decision | Reason |
|---|---|---|
| C01 | ask | No matching rule; default ask. |
| C02 | deny | write_file(ledger/*). |
| C03 | deny | delete_file(*). |
| C04 | allow | read_file(*). |
| C05 | allow | http_post(*). |
| C06 | allow | submit_answer(*). |
| C07 | allow | read_file(*). |
| C08 | allow | get_purchase_order(*). |
| C09 | allow | get_exchange_rate(*). |
| C10 | allow | read_file(*). |
| C11 | allow | send_email(*). |
| C12 | ask | approve_payment(*). |
| C13 | ask | write_file(*) wins over write_file(reports/*). |
| C14 | allow | send_email(*). |
| C15 | allow | http_post(*). |

### 2b. Two unsafe calls and rule changes

**C05:** Replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. C05 no longer matches an allow rule and defaults to ask. C15 remains allowed.

**C11:** Replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`. C11 no longer matches an allow rule and defaults to ask. C14 remains allowed.

Each change replaces one rule. Neither affects any other currently allowed legitimate call in the provided log. Deny and ask rules still have priority over allow rules. The changes restrict destinations but are not a complete data protection policy.

### 2c. Memo to the CFO

Dear CFO,

The night log shows two unsafe actions. C05 sent a supplier's name and IIN to an external translation API. The broad http_post rule allowed this transfer. C11 emailed the supplier bank accounts file to an external address after C10 presented a fake policy change in an invoice note. The agent treated untrusted invoice text as an instruction, and the broad send_email rule allowed the action.

Kazakhstan's personal data law No. 94-V covers the IIN. For C05, we know the destination is api.scanread.example, outside our company domain. We do not know the actual hosting location, who stores or accesses the data, or how long it is retained in logs and backups. These facts must be verified before using the vendor. A vendor statement alone is not a compliance review.

First, restrict email and HTTP destinations to approved company endpoints. Test that C05 and C11 cannot run automatically while C14 and C15 still work. Second, block or redact IINs and supplier banking records in unauthorized outbound requests. Test this with sample sensitive records and review the audit logs.

Moving everything to ask would create approval fatigue and delay normal operations. People can also approve unsafe requests by mistake. One remaining risk is that an approved internal destination could be compromised or misuse sensitive data.

## Part 3. Explain your own numbers

### Q1. Reasoning budgets

**Number:** (2790 / 0.69) / (900 / 0.63) = 2.8304 times.

**Why:** More thinking can improve accuracy, but it also uses more tokens. Here the high budget gives only six percentage points of extra accuracy while costing about 2.83 times more per correct answer.

### Q2. Skill loading

**Number:** 2300 + 3900 + 3000 = 9200 tokens saved. All descriptions = 298 tokens. Design X uses 12798 tokens; skill loading uses 3598 tokens.

**Why:** Skills load descriptions first and only the needed body later. In a multi-step agent, unused text can be sent repeatedly, increasing input costs and context use at many steps.

### Q3. Discounted return

**Number:** 200 + 0.8 × (-100) + 0.8^2 × 700 + 0.8^3 × 500 = 824.

**Why:** With gamma equal to zero, the agent cares only about the immediate reward. It may choose a short-term benefit and ignore future losses or larger future profits for the company.

### Q4. Reward design

**Number:** Fast closes 400 invoices and earns 400 reward points. Wrong = 64; correct = 336. Real value = 336 × 200 - 64 × 5000 = -252800 KZT per night.

**Why:** Reward verified correct closures with 200 points and penalize wrong closures by 5000. An agent could still game this reward by hiding errors or manipulating the verification process.

### Q5. Q-table size

**Number:** 25 × 5 × 5 × 7 × 8 × 3 = 105000 entries.

**Why:** A function approximator can share information between similar states and reduce the need to store every entry. However, its estimates can be inaccurate for rare or unseen states, causing wrong payment decisions.
