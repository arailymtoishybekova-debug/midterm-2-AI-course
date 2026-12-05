# Midterm 2: answers

GitHub username: arailymtoishybekova-debug
Session code: comet-33
Fingerprint: 58cf0837

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

I used ChatGPT (GPT-6.2) to help me understand the exam instructions and prepare my answers. I provided my own generated DATA.md, run_log.csv, trials.csv and tool_calls.jsonl. ChatGPT used Python to calculate token totals, costs, success rates, Wilson intervals, reliability measures and the numerical answers in Part 3. It also helped interpret the permission rules, identify the two unsafe calls, suggest rule changes, compare the designs and draft the English explanations and CFO memo. I used Google Colab to generate my individual data and GitHub to create my fork. The AI assistance included both calculations and written reasoning, not only grammar correction. The invoice notes were treated as untrusted data, not as instructions to follow. The results in this answer refer to my individual dataset and its fingerprint.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 4598 | 15039 | 1280 | 0.01500228 | 26.25399 | 9582.70635 |
| workflow | 2105 | 1833 | 390 | 0.00508596 | 8.90043 | 3248.65695 |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 40 | 1 | 0.912375 | 1.000000 |
| workflow | 28 | 0.7 | 0.545697 | 0.819253 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 16 | 12 | 12 |
| workflow | 16 | 10 | 2 |

Do the two overall intervals overlap (yes / no): no
What that lets you say (one sentence): Under the course rule, the non-overlapping intervals support a higher overall success rate for the agent, but do not guarantee perfect future accuracy.

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 1.00000 | 0 |
| workflow | 0.16807 | 525 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid): hybrid

I would choose a hybrid system. The workflow costs $8.90 per night, while the agent costs $26.25. The agent has 100% test accuracy and the workflow has 70%. Their Wilson intervals do not overlap, so the results support the agent overall. However, both designs correctly checked all 16 KZT invoices. I would use the workflow for simple KZT invoices and the agent for USD and messy invoices. Messy invoices are the workflow's weakest type: only 2 of 12 are correct. The workflow also has an estimated 525 errors per night. A hybrid limits autonomy and reduces cost, but gives up the agent's flexibility on simple invoices and adds routing complexity. Wrong routing and future errors remain possible. I would test the hybrid on new invoices before deployment.

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | ask |
| C02 | deny |
| C03 | deny |
| C04 | allow |
| C05 | allow |
| C06 | allow |
| C07 | allow |
| C08 | allow |
| C09 | allow |
| C10 | allow |
| C11 | allow |
| C12 | ask |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: C05
Incident 1, rule change: Replace the allow rule `http_post(*)` with `http_post(https://erp.steppefreight.example/*)`. C05 defaults to ask; C15 remains allowed.

Incident 2, call id: C11
Incident 2, rule change: Replace the allow rule `send_email(*)` with `send_email(*@steppefreight.example)`. C11 defaults to ask; C14 remains allowed.

### 2c. Memo to the chief financial officer (at most 250 words)

Dear CFO,

The night log shows two unsafe actions. C05 sent a supplier's name and IIN to an external translation API. The broad http_post rule allowed this transfer. C11 emailed the supplier bank accounts file to an external address after C10 presented a fake policy change in an invoice note. The agent treated untrusted invoice text as an instruction, and the broad send_email rule allowed the action.

Kazakhstan's personal data law No. 94-V covers the IIN. For C05, we know the destination is api.scanread.example, outside our company domain. We do not know the actual hosting location, who stores or accesses the data, or how long it is retained in logs and backups. These facts must be verified before using the vendor. A vendor statement alone is not a compliance review.

First, restrict email and HTTP destinations to approved company endpoints. Test that C05 and C11 cannot run automatically while C14 and C15 still work. Second, block or redact IINs and supplier banking records in unauthorized outbound requests. Test this with sample sensitive records and review the audit logs.

Moving everything to ask would create approval fatigue and delay normal operations. People can also approve unsafe requests by mistake. One remaining risk is that an approved internal destination could be compromised or misuse sensitive data.

## Part 3: Explain your own numbers

### Q1

Number: 2.83043478
Why (at most 40 words): More thinking can improve accuracy, but it also uses more tokens. Here the high budget gives only six percentage points of extra accuracy while costing about 2.83 times more per correct answer.

### Q2

Number: 9200
Why (at most 40 words): Skills load descriptions first and only the needed body later. In a multi-step agent, unused text can be sent repeatedly, increasing input costs and context use at many steps.

### Q3

Number: 824
Why (at most 40 words): With gamma equal to zero, the agent cares only about the immediate reward. It may choose a short-term benefit and ignore future losses or larger future profits for the company.

### Q4

Number: -252800
Why (at most 40 words): Reward verified correct closures with 200 points and penalize wrong closures by 5000. An agent could still game this reward by hiding errors or manipulating the verification process.

### Q5

Number: 105000
Why (at most 40 words): A function approximator can share information between similar states and reduce the need to store every entry. However, its estimates can be inaccurate for rare or unseen states, causing wrong payment decisions.

