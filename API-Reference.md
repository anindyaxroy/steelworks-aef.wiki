# API Reference

Base URL: `http://localhost:3001`

## Endpoints

### Health
`GET /api/health` — returns service status

### Systems
| Endpoint | Description |
|---|---|
| `GET /api/systems` | All systems (filter: domain, recommendation, riskLevel, wave, search) |
| `GET /api/systems/:id` | Single system with full assessment |
| `GET /api/systems/meta/domains` | List of all domains |

### Assessment
| Endpoint | Description |
|---|---|
| `GET /api/assessment/framework` | Scoring dimensions, weights, rules |
| `GET /api/assessment/heatmap` | Domain × dimension average scores |
| `GET /api/assessment/scorecard` | Current vs North Star gap analysis |
| `GET /api/assessment/portfolio` | Full portfolio assessment |

### Dashboard
`GET /api/dashboard/executive` — KPIs for executive view

### Initiatives
| Endpoint | Description |
|---|---|
| `GET /api/initiatives` | All initiatives (filter: wave, status) |
| `GET /api/initiatives/plan` | Wave-based migration plan |
| `GET /api/initiatives/value-effort` | Value vs effort matrix data |
| `GET /api/initiatives/roadmap` | Quarterly roadmap |

### Other
| Endpoint | Description |
|---|---|
| `GET /api/capabilities` | Business capability maturity |
| `GET /api/target-components` | North Star architecture components |