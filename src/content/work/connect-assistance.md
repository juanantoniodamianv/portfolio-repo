---
title: Connect Assistance
subtitle: Senior Software Engineer · Apr 2025 - Present
publishDate: 2026-12-22 00:00:00
img: /assets/work-experiences/connect-assistance.jpeg
img_alt: A screenshot of the Connect Assistance website
description: |
  Senior Software Engineer working on production operations across EOS, Helios, and Connect App: dispatch, scheduling, integrations, and voicebot workflows for roadside, home, and travel assistance.
tags:
  - Node.JS
  - TypeScript
  - Next.js
  - React
  - Angular
  - Dispatch

---

> [Connect Assistance](https://connect.pr/) is a 24/7 roadside, travel, concierge and home assistance company

Based in Puerto Rico with branches in Costa Rica, Panama, Colombia and Mexico, this company offers their services through various business and retail channels, including auto distributors, insurance companies, and car rentals, as well as yearly memberships sold directly to consumers.

Connect Assistance operates across five countries in the Americas. The product work is operational: services have to be created, scheduled, assigned, and completed with rules that change by country, account, and service type.

##### Current role at Connect Assistance
Senior Software Engineer

April 2025 to Present

I work on the production ecosystem behind assistance operations: EOS, Helios, and Connect App. The focus is business logic that has to hold in real time, not isolated screens.

##### Recent work
- Hybrid dispatch and suggested-provider flows, including preferred providers, invitations, expiration windows, and fallback when no provider accepts.
- Scheduling logic that has to respect calendars, service type, and account configuration.
- Integrations between Helios Dispatch, EOS, and Connect App, including reuse of existing case views across products.
- Voicebot workflows connected to operational rules, such as proposing appointment windows, confirming services, and applying cancellation rules when contact fails.
- Production fixes around data that breaks automation: missing coordinates, case linkage, dispatch status, and CSV ingestion.
- Cross-app consistency so the same business rule behaves the same way in dispatch, customer, and provider interfaces.

##### Previous role at Connect Assistance
Backend and Frontend Developer

November 2020 to June 2023 · 2 yrs 8 mos

##### EOS and earlier platform work
EOS is a B2B platform that presents assistance services to providers and insurers. One of the main features I developed on this platform was the ability to generate payment invoices for suppliers. Providers with access can generate invoices for services that are pending payment. This streamlines the company's accounting process, as previously suppliers had to go to the company's office to submit their invoices.

The company has a presence in five countries in the Americas, each with its own specific business model. I developed features that adapt to each business model, such as:
- A job for a worker to automatically generate invoices
- Calculation of taxes (each country has its own specific percentage)

I also designed and implemented feature flags from scratch. The team chose a minimal in-house approach adapted to our needs. It is based on components and pages, related to branch, user type, and role. This speeds up releasing new features to a certain type of user, and also quickly disables components or pages in case of error.

##### Responsibilities during the first period
  - Transitioned multiple projects from JavaScript to TypeScript
    - Conducted analysis and created interfaces and types to facilitate the transition.
  - Configured Mezmo logs for backend applications.
  - Implemented unit testing for several processes that are core to the company system.
  - Developed feature flags from scratch, utilizing in React components and routes.
  - Created a reconciliation script to ensure consistency between PostgreSQL and MongoDB records in a legacy project.
  - Implemented collections of configuration records in a NoSQL database:
    - Messages: Configuration that establishes acceptance criteria for triggering messages (SMS, WhatsApp, or email) to clients.
    - Add-ons: Configuration that establishes acceptance criteria for creating service assistance add-ons.
  - Improved and added new features to a system utilized by suppliers, insurers, and accountants. Technologies used include Node.js, Prisma ORM (with Postgres), React, and AWS (S3, SQS).
  - Successfully implemented and configured several objects and workflows within Salesforce.
  - Observability: Implemented New Relic and Sentry dashboards to monitor and track errors in several systems

##### Some of the tools I frequently utilized in my day-to-day work
  - React, Angular, Next.js, NodeJS development with TypeScript
  - Relational databases: PostgreSQL with Prisma and Sequelize ORMs
  - NoSQL databases: MongoDB with Mongoose
  - AWS: S3, SQS, Lambda, AppRunner and Amplify
  - Salesforce: workflows and email alerts
  - Observability: New Relic, Sentry, Datadog, CloudWatch (AWS) and Mezmo
  - Deployment: AWS AppRunner, AWS Amplify, Netlify, Heroku
  - CI/CD: GitHub Actions, CircleCI
  - Version Control: Git, GitHub
  - Testing: Jest
