# Automated ATS Workflow with n8n

This repository contains an n8n workflow to automate the tracking of job applications in an Applicant Tracking System (ATS). 
It is designed to help HR teams and recruiters manage applications efficiently by integrating email triggers, data parsing, and automated updates.

## Features
- Automatically triggers workflow when new emails arrive
- Parses candidate information from emails
- Integrates with ATS systems to update application status
- Fully customizable JSON workflow for n8n

## How to Use
1. Import the JSON workflow into your n8n instance.
2. Configure credentials for your email and ATS integrations.
3. Activate the workflow and monitor automated processing.

## Notes
- Ensure your n8n instance has access to required APIs and email accounts.
- Only the workflow JSON is included; sensitive credentials should be configured in your local environment.
