# Task 1 – Decision Template (8 problems)

**Mapping:** calculation → Python function · exact lookup → SQL · fixed rule → if/else · prediction from history → ML · answer from documents → RAG + LLM · multi-step process → Agent

| Problem | Input | Output | Constraints | Recommended tool | Why | Human approval needed? |
|---|---|---|---|---|---|---|
| ⚠️ **Leave balance lookup** | Employee ID (structured) | A number (days) | Exact, real-time, cheap, must be correct | SQL | Exact lookup by key in the HR database; an LLM could guess a wrong balance. | No |
| ⚠️ **Invoice tax calculation** | Invoice amount + tax rate/state | A number (tax amount) | Exact to the paisa, auditable, zero tolerance | Python function | Deterministic arithmetic; ML/LLM can make small errors and cannot be audited. | No (review exceptions only) |
| Resume screening | Resume text/PDF + job description | Shortlist / match score | Fairness, explainability, high volume | Rules for must-haves + embeddings/LLM ranking | Must-have filters are rules; ranking needs language understanding. Bias risk means a human decides. | Yes |
| HR policy Q&A | Question text + policy PDFs | Short answer with citation | Grounded in documents, up-to-date, low latency | RAG + LLM | Answer comes from documents; retrieval keeps it grounded and updatable without retraining. | No for routine; escalate sensitive topics |
| Predicting attrition | Structured employee history | Probability of leaving | Explainability, fairness, privacy | ML model (e.g. Random Forest) | Prediction from historical data; needs labelled outcomes. Results affect people, so keep explainable. | Yes |
| Auto-reply to emails | Free-text email + context | Draft reply text | Tone, factual accuracy, brand risk | LLM (with templates / RAG for facts) | Generates language; a wrong fact or tone is costly, so drafts are approved before sending. | Yes (at least initially) |
| Monthly payroll run | Salary, attendance, tax rules | Payslips and bank file | Exact, regulated, audit trail | Python functions / rules (+ SQL) | Fixed rules and calculations; any error is a legal and trust issue. | Yes – payroll manager signs off before release |
| Onboarding workflow across 4 systems | New-hire trigger + system APIs | Accounts/tasks created in 4 systems | Multi-step, error handling, audit | Workflow automation / Agent | Multi-step process across tools; use fixed workflow where steps are known, agent only where steps vary. | Yes at key steps (access, payments) |

## Most often wrongly solved with an LLM (highlighted ⚠️)
1. **Invoice tax calculation** – people ask an LLM to “calculate” numbers; LLMs predict text, not arithmetic, so results can be slightly wrong and cannot be audited. Use a Python function.
2. **Leave balance lookup** – it is a database lookup; an LLM may invent or misread a balance. Use SQL (an LLM can at most turn the question into the SQL query, which is then executed and checked).

*(Honourable mention: monthly payroll run – same reasons, higher stakes.)*
