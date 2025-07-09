🧠 Oracle Dashboard Wiki

📘 This documentation is GitHub Wiki and Confluence ready. Use it to navigate and manage your Oracle Dashboard deployment.

Welcome to the official documentation for the Oracle Dashboard – a modern, GPT-powered analytics platform built with RooCode AI roles. This wiki provides a complete guide for developers, analysts, and administrators.

📘 Overview 
Oracle Dashboard is an AI-enhanced analytics solution for querying, visualizing, and managing Oracle databases (10g–21c). It combines:
React frontend with TailwindCSS
FastAPI or Node.js backend
Oracle Database connectivity via EZConnect or TNS
JWT-based authentication and RBAC
GPT integration for natural language SQL
Grafana for time-series and tabular analytics

📁 Key Components 
Frontend
Framework: React + Tailwind + ShadCN
Pages: Login, Dashboard, Roles, Settings

Components:
GPTQueryAssistant: Converts natural language → SQL
ChartCard, QueryEditor, RoleManager
Backend
Language: Node.js (Express) or Python (FastAPI)

Routes:
/api/query, /api/nl2sql, /api/login, /api/metrics, /api/roles

Auth: JWT with middleware for role access

NLP: GPT API integration for NL2SQL
Oracle Integration
Uses oracledb or cx_Oracle
Connection via:
EZConnect (env-based)
TNS (tnsnames.ora configured)

Dashboard
Grafana OSS container

Dashboards:
Sales Performance
Inventory Overview
Financial Summaries
Customer Metrics

🚀 Getting Started 
1. Clone Repository
git clone https://github.com/Ebret/Oracle-Dashboard
cd Oracle-Dashboard

2. Configure Environment
Copy .env.template → .env and populate with Oracle + GPT values:
cp backend/.env.template backend/.env
3. Run Locally with Docker
docker-compose up --build

4. Access App
Frontend: http://localhost:3000
Grafana: http://localhost:3088 (admin/admin)
File Uploads: http://localhost:8088

🔒 Roles & Permissions 
Role
Access
Admin
Full control
Analyst
Dashboard & query use
Viewer
Read-only dashboards

📤 File Uploads 
Directory: /uploads
Supported: .csv, .xls, .xlsx, .txt
Managed via nginx:alpine container

🧠 GPT Natural Language Query 
Route: /api/nl2sql
Input: Prompt like “Top 5 products by sales this month”
Output: Oracle-compatible SQL
API Key: Set OPENAI_API_KEY in .env

🧰 Developer Notes 
Backend validated with validate-env.js
All environment variables injected from .env
Uses Monaco SQL Editor in frontend
JWT stored in localStorage with auto-refresh

📚 Additional Resources 
Grafana Provisioning Docs
Oracle EZConnect Info
OpenAI API Reference

Built with ❤️ by RooCode – AI Roles: PM, BA, Architect, PO, SM, Dev

