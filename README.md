# AI SOC Analyst

An AI-powered Security Operations Center (SOC) analyst workflow built using n8n and Google Gemini.

## Overview

This project analyzes cybersecurity alerts and generates SOC-style incident analysis automatically.

## Features

- Security alert analysis
- MITRE ATT&CK mapping
- Severity assessment
- Investigation recommendations
- AI-powered incident response guidance

## Tech Stack

- Docker Desktop
- WSL2
- n8n
- Google Gemini API

## Workflow

Security Alert
↓
Edit Fields
↓
AI Agent
↓
Google Gemini Chat Model
↓
SOC Analysis Output

## Sample Alert

Input:

Multiple failed login attempts detected from IP 192.168.1.100 against the administrator account.

Output:

- Severity: High
- Attack Type: Brute Force
- MITRE ATT&CK: T1110.001
- Recommended Actions:
  - Enable MFA
  - Review authentication logs
  - Block malicious source IP

## Skills Demonstrated

- AI Automation
- Security Operations (SOC)
- Prompt Engineering
- Docker
- n8n Workflows
- Incident Analysis
- MITRE ATT&CK Framework

## Author

Christopher Adade
Cybersecurity Student




## Repository Contents

| File | Description |
|------|-------------|
| README.md | Project documentation |
| ai-soc-analyst-workflow.json | Exported n8n workflow |
| workflow.png.png | Workflow architecture screenshot |

## How to Use

1. Install n8n.
2. Import `ai-soc-analyst-workflow.json`.
3. Configure Google Gemini API credentials.
4. Run the workflow with a security alert input.
5. Review the generated SOC analysis report.

## Learning Outcomes

This project demonstrates:

- Security Operations Center (SOC) workflows
- AI-assisted incident analysis
- MITRE ATT&CK mapping
- Prompt engineering
- Workflow automation with n8n
- Integration with Google Gemini

## Future Improvements

- Integrate with SIEM platforms
- Real-time alert ingestion
- Threat intelligence enrichment
- Slack or Teams notifications
- Automated incident ticket creation
