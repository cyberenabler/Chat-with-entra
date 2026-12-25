# Chat-with-entra
A custom AI security agent powered by Azure OpenAI and Microsoft Graph API to analyze and secure Microsoft Entra ID environments.
This project builds a custom AI agent powered by Azure OpenAI and the Microsoft Graph API. Instead of generic advice, it inspects your Entra ID configurations to pinpoint risks and suggest security fixes.
Here is the structure for your README:
Chat with Your Entra: AI Security Assistant
Overview
An intelligent AI agent that bridges Azure OpenAI with Microsoft Graph API to analyze and secure Microsoft Entra ID environments.
Architecture & Workflow
 * AI Layer: Azure OpenAI processes natural language queries.
 * Graph API: Fetches tenant configuration, user roles, and conditional access policies.
 * Analysis: Inspects the data against security baselines to highlight misconfigurations and risks.
Key Features
 * Automated Security Auditing: Scans roles, apps, and policies.
 * Natural Language Interface: Ask complex security questions directly.
 * Actionable Remediation: Provides clear steps to resolve identified issues.
Getting Started
 * Set up Azure OpenAI and App Registration in Entra ID with MS Graph permissions.
 * Configure your environment with necessary credentials and connection strings.
 * Run the agent to start querying your tenant's security posture.
Recruitment Highlights
 * Technical Breadth: Blends AI orchestration with identity and access management.
 * Security-First Focus: Demonstrates skills in hardening cloud environments.

[User Query]
   │
   ▼
[Local Machine: Python AI Agent]
   │
   ├──► (1) Requests Scope & Authenticates
   │           │
   │           ▼
   │     [Pearson Tenant (Target)]
   │           │
   │           ▼
   │     (2) Graph API Queries & Data Retrieval
   │           │
   │           ▼
   ├──► [Local Machine: Python AI Agent]
   │           │
   │           ▼ (3) Sends Data + Context
   │     
   │     [Cybersteps Tenant (Brain)]
   │           │
   │           ▼
   │     (4) Azure OpenAI Analysis (GPT-4o)
   │           │
   │           ▼
   │     [Local Machine: Python AI Agent]
   │           │
   │           ▼ (5) Formulates Response
   ▼
[User Output: Risks, Reports & Fixes]

Lab Execution Flow
 * Stage 1 (Connect): Register App in Pearson Tenant -> Grant Microsoft Graph Permissions (User.Read.All, Directory.Read.All).
 * Stage 2 (Data Access): Implement Tool-Calling/MCP -> Enable agent to query live tenant data dynamically.
 * Stage 3 (Audit Logic): Program Detection Rules -> Audit for Legacy Auth, no MFA, and over-privileged Service Principals.
 * Stage 4 (Validate): Run agent against EntraGoat Lab -> Generate Audit Report, Source Code, and Reflections.
