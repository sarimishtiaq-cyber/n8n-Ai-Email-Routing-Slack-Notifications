# AI Email Classification & Slack Routing (n8n)

Automatically classify incoming business emails using AI and instantly
notify the correct team on Slack.

------------------------------------------------------------------------

## 🚀 Workflow Overview

``` mermaid
flowchart LR
A[Gmail Trigger] --> B[AI Agent]
B --> C{Switch}

C --> D[General Inquiry]
C --> E[Support]
C --> F[Sales]
C --> G[Service]
C --> H[Billing]
C --> I[HR / Careers]

D --> J[Slack Notification]
E --> J
F --> J
G --> J
H --> J
I --> J
```

------------------------------------------------------------------------

## ✨ Main Use Cases

-   Automatically classify incoming business emails using AI.
-   Route emails to the correct department.
-   Notify teams instantly on Slack.
-   Eliminate manual inbox triaging.
-   Reduce missed customer inquiries.

------------------------------------------------------------------------

## ⚙️ How It Works

### 1. Gmail Trigger

Monitors a Gmail inbox and starts the workflow whenever a new email
arrives.

### 2. AI Email Classification

An OpenAI-powered AI Agent analyzes the email and classifies it into one
of these categories:

-   Support
-   Sales
-   Service
-   Billing
-   HR / Careers
-   General Inquiry (fallback)

### 3. Smart Routing

A Switch node routes the email to the appropriate branch based on the
predicted category.

### 4. Slack Notifications

The relevant Slack channel or user receives a notification containing
the email summary for immediate follow-up.

------------------------------------------------------------------------

## 📂 Workflow Steps

1.  Receive a new email via Gmail Trigger.
2.  Send the email snippet to the AI Agent.
3.  Parse the structured AI response.
4.  Route the email using a Switch node.
5.  Send a Slack notification to the appropriate team.

------------------------------------------------------------------------

## 🎯 Benefits

-   Zero manual email sorting
-   Faster response times
-   AI-powered classification
-   Real-time Slack alerts
-   Easy to scale
-   Consistent routing accuracy

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   n8n
-   Gmail Trigger
-   OpenAI GPT-4.1 Mini
-   AI Agent
-   Structured Output Parser
-   Switch Node
-   Slack

------------------------------------------------------------------------

## 💼 Perfect For

-   Customer Support Teams
-   Sales Teams
-   Customer Success
-   Finance & Billing
-   HR & Recruitment
-   Managed Service Providers
-   SaaS Companies
-   Digital Agencies

------------------------------------------------------------------------

## 🔧 Configuration

Configure the following credentials before running:

-   Gmail OAuth
-   OpenAI API Key
-   Slack API

------------------------------------------------------------------------

## 📸 Workflow Screenshot

    docs/workflow.png

------------------------------------------------------------------------

## 📁 Import Workflow

    gmail-email-category-routing-workflow.json
