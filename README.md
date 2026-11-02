# Kanakku

**Kanakku** is a student-focused personal finance concept aimed at helping users understand spending, build better money habits and make informed day-to-day financial decisions.

The project explores a finance-awareness experience that can combine transaction understanding, categorisation, budgets and spending insights across mobile and web interfaces.

<blockquote>
Project status: planning / early-stage concept. The feature list below describes the intended product direction, not a claim that every feature is already implemented.
</blockquote>

## The problem

Students often receive a limited monthly allowance, scholarship or stipend but have little visibility into where their money goes. Small daily purchases can add up, and manual expense tracking is easy to forget.

## Product direction

Kanakku aims to help users:

- Understand income and expenses in one place.
- Organise transactions into useful categories.
- Review spending patterns over time.
- Set budgets and monitor progress.
- Receive practical, understandable financial insights.

## Planned capabilities

### Core experience

- Transaction capture and review.
- Expense categorisation.
- Monthly dashboard and summaries.
- Budget tracking.
- Spending-pattern insights and notifications.

### Longer-term ideas

- Optional multi-device sync.
- AI-assisted explanations of spending patterns.
- Personal finance coaching and reminders.
- Shared contracts and types across client applications.

These capabilities should be released incrementally with clear user consent and transparent handling of financial data.

## Proposed technology direction

| Layer | Planned technology |
| --- | --- |
| Mobile | Flutter |
| Web | Next.js |
| API | NestJS |
| Database | MongoDB |
| Infrastructure | Docker, Nginx |
| Shared code | TypeScript contracts and shared packages |

The final implementation may evolve as the architecture is validated.

## Intended monorepo layout

```text
kanakku/
├── apps/
│   ├── mobile/
│   └── web/
├── services/
│   └── api/
├── packages/
│   ├── shared-types/
│   ├── constants/
│   └── api-contracts/
├── docs/
└── infrastructure/
```

Directories may be added as the implementation progresses.

## Development status

This repository is currently a product and architecture starting point. Setup commands will be added when the application workspaces and package scripts are in place.

## Principles

- Privacy and user consent for any financial data access.
- Never request UPI PINs, OTPs, passwords or banking credentials.
- Keep imported transaction data reviewable and correctable.
- Clearly distinguish estimates and automated suggestions from verified financial records.
- Design for reliable offline use before depending on network connectivity.

## Roadmap

1. Finalise product scope and user journeys.
2. Establish monorepo tooling and shared contracts.
3. Implement the transaction model and secure API.
4. Build the mobile and web foundations.
5. Add categorisation, budgets and reporting.
6. Test sync, duplicate handling and data recovery.

## License

No license is currently specified. All rights reserved unless a license is added to this repository.
