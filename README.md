# Social Media Content Automation using n8n

## Project Overview
An AI-powered social media content automation workflow built using n8n and Google Gemini. The system automates article summarization, LinkedIn post generation, and publishing to LinkedIn.

## Technologies Used
- n8n – Workflow Automation
- Google Gemini API – AI-powered content generation
- Google Sheets – Trigger and input management
- LinkedIn API – Automated post publishing
- Google Chat – Notifications (if configured in the workflow)

## Key Features
- Automated article input through Google Sheets.
- AI-powered article summarization using Google Gemini.
- Extraction of important insights and actionable tips.
- Professional LinkedIn post generation.
- Automatic LinkedIn publishing.
- Workflow-based integration of multiple services.

## Workflow
1. Receive article information through Google Sheets.
2. Generate an article summary using Gemini.
3. Create an engaging LinkedIn post using a second Gemini node.
4. Publish the generated content through LinkedIn.
5. Send notifications through Google Chat, if enabled.

## Project Files
- `social-media-content-automation.json` – Exported n8n workflow.
- `screenshots/` – Workflow and output screenshots.

## Setup Instructions
1. Install or access n8n.
2. Import the workflow JSON file.
3. Configure your Google Gemini API credentials.
4. Connect your Google Sheets account.
5. Configure your LinkedIn OAuth credentials.
6. Configure Google Chat credentials if using notifications.
7. Test the workflow before enabling automatic execution.

## Security Note
API keys, OAuth secrets, access tokens, and personal account information are not included in this repository. Configure your own credentials in n8n.

## Author
B.Tech Computer Science and Engineering – Artificial Intelligence and Machine Learning
