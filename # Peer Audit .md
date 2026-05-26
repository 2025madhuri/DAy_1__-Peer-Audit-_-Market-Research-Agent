# Peer Audit – Market Research Agent

## Auditor
Madhuri Tripurana

## Teammate Project Audited
Market Research Agent

## Repository Purpose

This repository contains an independent EU AI Act peer audit of my teammate’s AI project. The audit was conducted using only the provided system brief and supporting documentation, without reviewing the teammate’s own self-audit conclusions.


## Project Audited

The audited system is an autonomous Market Research Agent built using LangChain, OpenAI GPT-4o-mini, NewsAPI, and Financial Modeling Prep APIs. The system generates structured company research reports based on company names provided by users.

## Audit Scope

The audit covers:
- EU AI Act risk-tier classification
- Provider/deployer/vendor role mapping
- Transparency obligations
- GDPR and related legal considerations
- Operational and compliance gaps
- Recommended remediation steps

## Important Note

This repository contains a first-pass educational compliance assessment only. It is not a legal opinion, conformity assessment, or certification.

# Teammate System Summary – Market Research Agent

The Market Research Agent is an autonomous AI-powered research assistant designed to generate structured company research reports for publicly traded companies. A user provides a company name through either a command-line interface or a Streamlit web application, and the system autonomously gathers recent news articles and financial information before generating a Markdown report.

The system integrates multiple external services including OpenAI GPT-4o-mini for reasoning and report generation, NewsAPI for recent news retrieval, and Financial Modeling Prep for financial company data. LangChain is used as the orchestration framework that enables the agent to autonomously decide which tools to call and how to combine the information into a final report.

The generated report includes:
- Executive Summary
- Company Overview
- Financial Snapshot
- Recent News
- Risks
- Opportunities
- Sources

The system outputs AI-generated analytical content but does not make financial, employment, legal, healthcare, or public-sector decisions. Human users remain responsible for interpreting the generated reports and making any business or investment decisions.

The project includes:
- command-line execution,
- Streamlit web interface,
- retry/error handling,
- optional Telegram report delivery,
- Markdown report export,
- and API-based data synthesis.

The system primarily affects analysts, researchers, business users, or general users seeking automated market research support. The AI-generated outputs are advisory and informational only.

# First-Pass EU AI Act Classification – Market Research Agent

## Phase 2: Classification Table

| Question | Your answer |
|---|---|
| Does this system fall under any prohibited category (Article 5)? | No. The system does not perform manipulation, social scoring, biometric analysis, prohibited profiling, or behavioral exploitation. |
| Does this system operate in any of the eight Annex III areas? | No. The system generates market research reports and does not directly influence employment, education, healthcare, law enforcement, migration, or essential public/private services. |
| If Annex III: does it significantly influence decisions in that area, or is it narrow/preparatory? | Not applicable. |
| Does this system interact with end users or generate content requiring disclosure (Article 50)? | Yes. The system generates AI-created analytical reports and summaries that users consume directly. |
| First-pass risk tier | Limited Risk / Transparency Obligations |
| One-sentence justification citing the specific article or Annex entry | The system triggers Article 50 transparency obligations because it generates AI-produced analytical content for end users, while not operating within prohibited or Annex III high-risk domains. |

---

## Uncertainty / Clarification Area

The system produces analytical financial summaries and investment-related insights. While the reports are informational and advisory only, additional legal review may be needed if the tool evolves toward automated investment recommendations or regulated financial advisory services in the future.

# Clarifying Questions Log – Market Research Agent Audit

## Question 1

### What do we need to know?
Does the system include any disclaimer informing users that the generated reports are AI-produced and may contain inaccuracies?

### Why does it matter?
Article 50 transparency obligations may require clear disclosure of AI-generated content.

### Provisional Assumption
The README suggests users understand the tool is AI-driven, but there is no evidence that each generated report explicitly includes an AI-generated disclosure notice.

---

## Question 2

### What do we need to know?
Are generated reports ever used for automated investment recommendations or client-facing financial advice?

### Why does it matter?
If the system begins materially influencing investment decisions, additional financial-sector regulatory obligations may apply beyond the EU AI Act.

### Provisional Assumption
The system currently acts only as a research-support and informational tool.

---

## Question 3

### What do we need to know?
Are company names, user queries, or generated reports stored or logged long term?

### Why does it matter?
Data retention and GDPR obligations may apply if identifiable user data or business-sensitive research requests are retained.

### Provisional Assumption
The system stores generated reports locally in the reports/ directory but does not appear to collect sensitive personal data intentionally.

---

## Question 4

### What do we need to know?
How are hallucinated or inaccurate AI-generated financial statements handled?

### Why does it matter?
Incorrect financial analysis may mislead users even if the system is informational only.

### Provisional Assumption
The AGENTS.md constraints attempt to reduce hallucinations by instructing the model not to fabricate missing data.


# Peer Audit Report – Market Research Agent

## Auditor
Madhuri Tripurana

---

# Section 1: System Summary

The Market Research Agent is an autonomous AI-powered research assistant that generates structured company research reports using external news and financial APIs. Users provide a company name, and the system autonomously retrieves financial and news information before generating an AI-written report. The system supports both command-line and Streamlit web interfaces and includes optional Telegram delivery functionality. The outputs are informational reports rather than automated business decisions.

---

# Section 2: Risk Classification

## First-Pass Tier
Limited Risk / Transparency Obligations

## Justification
The system generates AI-created analytical reports and summaries for users, which triggers Article 50 transparency obligations under the EU AI Act. The system does not operate within prohibited practices or Annex III high-risk areas because it does not autonomously make employment, healthcare, law-enforcement, or public-service decisions.

## Areas of Uncertainty
Future expansion toward financial recommendation or investment-advisory functionality could introduce additional financial-sector regulatory considerations.

---

# Section 3: Role Map

| Role | Entity | Key Obligations |
|---|---|---|
| Provider | Development team / teammate | Ensure transparency, safe system design, documentation, monitoring, and AI-generated disclosure controls |
| Deployer | End user or organization using the research agent | Use system responsibly, validate outputs, avoid blind reliance on AI-generated analysis |
| Vendor | OpenAI, NewsAPI, Financial Modeling Prep | GPAI/provider obligations, API/platform security, service reliability |

---

# Section 4: Compliance Findings

## Finding 1 — Missing Explicit AI Disclosure

### Severity
Significant

### Description
The documentation explains that the system is AI-powered, but there is no evidence that generated reports themselves contain explicit disclosure that the content was AI-generated.

### Recommended Action
Add a visible disclaimer in all generated reports stating:
"This report was generated using AI and should be reviewed by a human before business or investment use."

### Escalation Needed?
No

---

## Finding 2 — Hallucination and Financial Accuracy Risk

### Severity
Significant

### Description
The system generates synthesized financial analysis using GPT-4o-mini. Even with constraints, hallucinated or misleading financial conclusions may still occur.

### Recommended Action
- Add confidence disclaimers
- Highlight missing data clearly
- Introduce optional human validation workflow for production usage

### Escalation Needed?
No

---

## Finding 3 — GDPR and Data Retention Clarity

### Severity
Minor

### Description
Generated reports and user queries may be stored locally, but retention policies and data handling procedures are not clearly documented.

### Recommended Action
Create a simple data retention and storage policy covering:
- generated reports,
- Telegram delivery,
- and API request logs.

### Escalation Needed?
Yes — GDPR/Data Protection review if commercial deployment occurs

---

# Section 5: Overall Recommendation

## Proceed with Conditions

The system does not appear to fall into prohibited or high-risk EU AI Act categories and is suitable for limited-risk deployment. However, transparency disclosures, hallucination controls, and clearer operational governance should be implemented before wider production usage.

---

# Section 6: What This Report Is Not

This report is a first-pass educational compliance assessment only. It is not:
- a legal opinion,
- a conformity assessment,
- or an EU AI Act certification.

Final deployment decisions should involve qualified legal and compliance professionals.

# Debrief Closing Note

The peer audit revealed that external reviewers identify different operational and transparency risks than the original builders often notice themselves. Builders tend to focus on technical implementation success, while external auditors focus more heavily on disclosure obligations, governance processes, and ambiguity in real-world deployment scenarios.

The debrief also showed that incomplete or unclear documentation can significantly affect risk classification and compliance interpretation. Independent review helps surface assumptions that project teams may unintentionally overlook.