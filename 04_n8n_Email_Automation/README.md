# n8n — College Registration Email Automation

## What is n8n?
n8n is a node-based workflow automation platform that connects forms, APIs, email services, and AI models to automate repetitive tasks.

## What I Learned
- Building event-driven workflows using triggers, action nodes, and response nodes.
- Connecting Gmail credentials safely in n8n (exported workflow JSONs store credential references, not raw passwords).
- Passing form submission data dynamically between nodes.

## What I Built
- **Workflow:** *College Registration Email Automation* (3-node workflow)
  1. `Student Registration Form` (Form Trigger)
  2. `Send Confirmation Email` (Gmail node)
  3. `Registration Confirmation` (Form Ending node)
- **Workflow JSON:** [`College Registration Email Automation.json`](./College%20Registration%20Email%20Automation.json)
- **Google Drive Link:** https://drive.google.com/file/d/1j6WgmXUBQ4O2srytcX63uo1s7XtTVbAv/view?usp=sharing
