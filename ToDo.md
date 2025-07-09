✅ To-Do Checklist

🔧 Development

🌐 User Experience Enhancements
 Dark/Light Theme Toggle (save preference in localStorage)
 Drag & Drop Query Builder (for non-technical users)
 Data Table with Pagination & Export (CSV, XLS, JSON)
 Real-time Oracle Alerts Panel (poll /api/metrics or use WebSockets)


🧠 AI / GPT

 Prompt Templates for GPT NL2SQL
e.g., "Get revenue by region last quarter" → optimized query templates

 Query Optimization Feedback using GPT
e.g., "Suggest indexes or reduce table scans"

 Explain SQL in Plain English
GPT translates raw SQL into human-readable explanation

📤 CI/CD & Secrets

📈 Dashboard + Visualization
 Dynamic Dashboard Generator
Let users upload a file or connect a table and auto-generate Grafana panels

 Grafana Snapshot Sharing
Generate and share read-only dashboard snapshots via unique URL

 Historical Chart Playback
Time slider to animate changes over time


📘 Wiki / Docs


🔐 Enterprise Features

 SSO Integration (Okta, Google, LDAP)
 Audit Logs with activity history (IP, action, timestamp)
 Field-level Data Masking (e.g., mask sensitive info for Viewers)
 Rate Limiting + IP Whitelist for API endpoints

⚙️ Developer Experience

 Live Reload + Hot Module Replacement (HMR)
 Unit + E2E Testing Suite (Jest + Playwright or Cypress)
 Role-Based Test Scenarios (simulate Admin/Viewer actions)
 Versioned API + Docs (OpenAPI Swagger updates by release)

 Deployment Automation

 Multi-Environment Support (dev, staging, prod)
 Secrets from Vault (e.g., HashiCorp Vault or AWS Secrets Manager)
 Docker Image Tags for GitHub Releases
 One-click Deployment Script (make deploy or shell UI)