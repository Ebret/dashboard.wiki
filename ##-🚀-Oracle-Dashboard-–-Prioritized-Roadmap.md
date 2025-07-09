## 🚀 Oracle Dashboard – Prioritized Roadmap

| Priority | Feature                            | Effort | Impact | Dependencies                  | Description                                               |
| -------- | ---------------------------------- | ------ | ------ | ----------------------------- | --------------------------------------------------------- |
| ✅ High   | Dynamic Dashboard Generator        | High   | High   | Oracle + Grafana + Upload UI  | Auto-generates Grafana panels based on uploaded table/CSV |
| ✅ High   | SSO Integration (Google/LDAP/Okta) | High   | High   | JWT auth layer                | Enterprise login with SSO provider integration            |
| ✅ High   | Real-time Alerts Panel             | Med    | High   | `/api/metrics` or Grafana API | Show live database health or query errors in dashboard    |
| ✅ High   | API Rate Limiting & IP Whitelist   | Low    | High   | API Gateway or middleware     | Prevent misuse of public-facing APIs                      |
| ✅ High   | One-click Deploy (`make deploy`)   | Low    | High   | Docker Compose                | Simple entry-point script for all environments            |

\| ⚡ Medium | Drag & Drop Query Builder            | Med    | Med    | Monaco Editor / Schema Parser   | Let users build queries without writing SQL                                 |
\| ⚡ Medium | Field-level Masking (RBAC Filter)    | Med    | Med    | Role middleware                 | Mask columns for viewer/non-admin roles                                     |
\| ⚡ Medium | Snapshot Sharing in Grafana          | Low    | Med    | Grafana API                     | Share snapshots of dashboard panels via link                                |
\| ⚡ Medium | GPT: SQL Explainer                   | Low    | Med    | GPT API                         | Explains complex queries in layman's terms                                  |
\| ⚡ Medium | File Export Options (CSV/XLSX/JSON)  | Low    | Med    | Query Result Table              | Download query results in multiple formats                                  |

\| 🧪 Low    | Hot Reload / HMR in Dev              | Low    | Low    | Frontend dev config             | Improve development cycle experience                                        |
\| 🧪 Low    | E2E Testing (Playwright/Cypress)     | High   | Low    | Login flow, dashboards          | Full browser automation for regression testing                              |
\| 🧪 Low    | Multi-environment CI/CD              | Med    | Low    | GitHub Actions matrix builds    | Support staging and production deployments                                 |
\| 🧪 Low    | Secrets from Vault                   | High   | Med    | Vault/AWS/GCP integration       | Externalize sensitive config outside `.env`                                 |
\| 🧪 Low    | API Versioning + Docs                | Low    | Low    | Swagger                          | Maintain backwards compatibility and public documentation                   |

### ✅ Legend

* **Effort**: Low / Med / High (based on dev time/complexity)
* **Impact**: Low / Med / High (based on user or business value)
* **Dependencies**: Key libraries, APIs, or modules that must be available first

---

Would you like this roadmap imported to a **GitHub Project Board** with labels and task cards auto-created?
