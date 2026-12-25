# AI-Assisted Operations Co-pilot for Small Businesses

An individual final year project at Universiti Teknologi Malaysia (UTM).

**Project status:** Requirements and system design established; implementation underway, with business validation planned.

## About the project

Small businesses often manage their daily operations across spreadsheets, messages, forms and other disconnected tools. This can make it difficult to know what has been recorded, which payments are outstanding, what tasks staff need to complete and how the business is performing.

The Operations Co-pilot is a web-based platform designed to bring that information into one workspace. Instead of expecting every business to use the same workflow, it uses reusable core services and guided industry-specific templates.

My initial research involved interviews and follow-up discussions with two businesses in Johor Bahru: a car rental business and a food business. Their different workflows inform the first two templates, while the wider goal is to support small businesses across industries.

## What the platform is designed to do

| Feature | Purpose |
| --- | --- |
| Business workspaces | Keep each business's records separate and provide staff with role- and assignment-specific access. |
| Operational records | Manage rental bookings, food orders, assigned work and their statuses. |
| Payments and dashboards | Record verified payments, track outstanding amounts and show income summaries. |
| Operational alerts | Identify exceptions such as overdue rentals, unpaid balances and upcoming vehicle services. |
| Spreadsheet onboarding | Import existing Google Sheets data in read-only mode or start with a guided template. |
| AI-assisted field mapping | Suggest how unfamiliar spreadsheet columns match business fields, then allow owners to review and approve the proposed mappings. |

## System architecture

The proposed architecture follows a modular monolith: a React frontend, a Python/FastAPI backend and a PostgreSQL database. External integrations are isolated behind adapters so ordinary business operations do not depend on an AI provider being available.

```mermaid
flowchart TB
    Owner["Business owner"] --> UI["React web application"]
    Staff["Staff"] --> UI
    UI -->|"HTTPS / REST API"| API["FastAPI backend"]
    subgraph Backend["Application services"]
        API --> Auth["Authentication and authorisation"]
        Auth --> Records["Operational records and payments"]
        Auth --> Fleet["Vehicle and service management"]
        Auth --> Reports["Alerts and reporting"]
        Auth --> Imports["Spreadsheet import and review"]
    end
    Records --> DB[("PostgreSQL")]
    Auth --> DB
    Fleet --> DB
    Reports --> DB
    Imports --> DB
    Imports -->|"Read-only OAuth"| Sheets["Google Sheets API"]
    Imports -->|"Masked metadata only"| AI["LLM API"]
    Reports --> Mail["Email adapter"]
```

## How the AI-assisted import works

AI is used for language understanding, not for authorising changes, inventing missing business data or calculating financial totals. Deterministic validation checks required fields and row integrity, and owners retain control over the final import.

```mermaid
flowchart TD
    A["Owner chooses a Google Sheet"] --> B["Read data with permission"]
    B --> C["Stage imported data"]
    C --> D["Mask sensitive information"]
    D --> E["LLM suggests column mappings"]
    E --> F["Owner reviews or edits mapping"]
    D --> M["Manual mapping fallback"]
    M --> F
    F --> G["Validate mappings and required fields"]
    G --> H{"Valid and approved?"}
    H -->|"No"| F
    H -->|"Yes"| I["Validate rows and review errors"]
    I --> J{"Ready to import?"}
    J -->|"No"| F
    J -->|"Yes"| K["Commit approved valid records"]
    K --> L["Operational dashboard"]
```

The source spreadsheet is not modified. Personal identifiers and private contact details are excluded from external AI requests. Missing required fields are flagged for the owner rather than guessed by the model.

## Initial business templates

| Car rental | Food operations |
| --- | --- |
| Vehicle availability and rental booking | Order creation and fulfilment |
| Assigned runners and handovers | Assigned cooks and delivery drivers |
| Rental statuses and verified payments | Order statuses and verified payments |
| Overdue returns and service reminders | Outstanding payments and income monitoring |

Both templates share a common foundation for access control, data management, payments, reporting and alerts.

## Selected technology stack

| Layer | Technology |
| --- | --- |
| Frontend | React, HTML, CSS |
| Backend | Python, FastAPI, Pydantic |
| Database | PostgreSQL, SQLAlchemy |
| Integrations | Google Sheets API, Google OAuth, external LLM API |
| Development | Git, Agile incremental development, planned automated tests |

The AI provider, dependency versions and hosting environment will be confirmed during implementation.

## Development roadmap

- [x] Interview business owners and identify operational requirements.
- [x] Define the initial scope, user stories and use cases.
- [x] Design the application architecture, API contracts and relational data model.
- [x] Specify functional, security and acceptance test cases.
- [ ] Build the workspace, authentication and authorisation foundation.
- [ ] Implement rental and food operations, staff assignments and payment tracking.
- [ ] Integrate spreadsheet imports and AI-assisted mapping.
- [ ] Add alerts, dashboards and end-to-end integration tests.
- [ ] Conduct prototype acceptance trials with participating businesses and refine the system.

The design baseline includes 18 user stories, 19 use cases and 73 planned test cases. Implementation and testing results will be added as the project progresses.

## Why I chose this project

I've experienced running a small food business myself, and I wanted to explore how software could reduce the everyday friction of managing one. My goal is to make a useful application rather than simply add AI to existing business software. The intelligence should help owners organise their information while keeping the underlying records reliable and under their control.

## Author

**Abdelrahman Elfatih Abdelrahman Ahmed**  
Bachelor of Computer Science (Software Engineering) with Honours, UTM

[GitHub](https://github.com/abdelrahmanelfatih) · [LinkedIn](https://www.linkedin.com/in/abdelrahman-alfadni/)
