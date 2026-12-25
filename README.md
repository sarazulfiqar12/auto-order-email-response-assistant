
Automated AI Email Triage & Draft Assistant (n8n + Groq)

An automated email response workflow built in n8n using Groq LLMs and Gmail. It monitors incoming emails, classifies intent into Orders vs. Inquiries/Complaints, and generates structured, ready-to-send Gmail drafts.

How It Works

1. Email Trigger: Watches incoming Gmail messages (Gmail Trigger).
2. Intent Classification: Routes emails using n8n's Text Classifier into two distinct paths:
	• Order Branch: New purchase requests and order confirmations.
	• Inquiry Branch: General questions, support issues, and customer complaints.
3. Structured AI Drafting: Each branch uses a Basic LLM Chain powered by Groq (llama-3.3-70b-versatile) paired with a Structured Output Parser to guarantee clean JSON outputs (subject and body).
4. Automated Gmail Drafts: Maps the parsed subject line and reply body directly into Gmail Create Draft nodes for safe human review before sending.

Tech Stack

• Workflow Automation: n8n
• LLM Inference: Groq (llama-3.3-70b-versatile)
• Email Integration: Gmail API (OAuth2)
