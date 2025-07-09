// ===================== README.md =====================

# 🧠 Oracle Dashboard (RooCode Boilerplate)

A modern, mobile-ready, user-friendly Oracle dashboard that connects via EZConnect or TNS, allowing users to run SQL queries, monitor performance, and manage roles.

# 📊 Grafana-based Data Analytics Platform

A comprehensive data analytics and visualization platform similar to Amazon QuickSight, built using Grafana as the frontend dashboard and connected to Oracle Database 10g Standard Edition using TNS (via tnsnames.ora).

---

## 📐 Architecture

```
Frontend (React + Tailwind + GPT Plugin) <--> Backend (Node.js OR FastAPI)
     ↘                               ↙
       Oracle DB 10g–21c via EZConnect or TNS
```

* Frontend: React + TailwindCSS + ShadCN
* Backend: Node.js (Express) or FastAPI
* Auth: JWT with role-based access control (RBAC)
* Charts: Recharts + Grafana OSS
* Oracle Drivers: oracledb (Node) or cx\_Oracle (Python)
* Editor: Monaco SQL Editor
* AI: GPT Plugin for NL2SQL translation
* Mobile-first responsive design

## 📁 Folder Structure

```
.
├── backend
├── frontend
├── grafana
├── uploads/
├── .github/workflows
├── docker-compose.yml
├── deploy.sh / deploy.ps1
├── swagger.yaml
├── docs/
└── README.md
```

## 🚀 Features

### 🧑‍💼 Frontend & Visualization

* Grafana OSS dashboards
* Natural Language to SQL (GPT plugin)
* Interactive filters & analytics panels

### 🔒 Security

* JWT Auth
* Role-based Access Control (RBAC)
* Environment-configurable credentials

### 🔧 Backend Integration

* Oracle 10g–21c via TNS & EZConnect
* NL2SQL OpenAI integration
* Upload endpoint for CSV/XLSX/TXT

### 📈 Dashboards

* Sales, Inventory, Customers, Financials

---

## 🚀 Deployment

### Local

```bash
docker-compose up --build
```

### Production (Sample)

Use Render, Railway, Vercel (for frontend), or private VPS.

### GitHub Pages (for frontend docs)

```bash
git subtree push --prefix frontend/dist origin gh-pages
```

---

## 🔒 Security

* API keys via `.env`
* Role checks in backend middleware
* Login/token refresh endpoint

---

## 🔁 Continuous Integration

* GitHub Actions for backend/frontend CI
* Deploy job on main branch push
* Lint + test runners for each module

---

## ⚙️ Automation

* Dockerized setup
* Shell scripts (`deploy.sh`, `deploy.ps1`)
* Auto TNS config injection
* Optional Oracle health check in `/api/metrics`

---

## 📄 Pages

| Section          | Description                     |
| ---------------- | ------------------------------- |
| Architecture     | Platform structure overview     |
| Folder Structure | Codebase layout                 |
| Features         | Module breakdown                |
| Docker Setup     | Local deployment                |
| GitHub CI/CD     | Continuous integration & deploy |
| API Endpoints    | Swagger/Postman ready           |
| Security         | JWT, role, credential handling  |
| Deployment       | Local & cloud options           |
| Dashboards       | Grafana panel use cases         |
| To-Do            | Ongoing roadmap                 |

---

> Built with ❤️ using RooCode AI Roles (PM, BA, Architect, PO, SM, Dev)
