# AyurChain Trace

> A web application prototype for supply-chain traceability and role-based workflows.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=black)

## Project overview

AyurChain Trace explores digital recordkeeping and traceability for Ayurvedic products. The application includes role-specific dashboards for collectors, laboratories, processors, manufacturers, regulators, consumers and administrators.

## Project highlights

- Role-based web application workflows and authentication screens
- QR scanning interface and traceability views
- Analytics dashboards and structured supply-chain records
- React frontend powered by a Supabase integration

## Development

```bash
git clone https://github.com/pssecurity1233/ayurchain-trace.git
cd ayurchain-trace
npm ci
npm run dev
```

Configure your own development Supabase project and appropriate environment variables before connecting to backend services. Do not commit privileged keys or real user records.

```bash
npm run lint
npm run build
```

## Technology

React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Supabase and Recharts.

## Documentation

- [User guide](USER_GUIDE.md)
- [Frontend source](src/)
- [Supabase project files](supabase/)
- [Lovable project editor](https://lovable.dev/projects/9120f868-1e6f-4225-a400-481b5fa5cad3)

## Status

Development prototype. Authentication, data access policies, traceability claims and deployment security require validation before production use.

## Contribute

**First task** · Check keyboard navigation and form labels across the collector and consumer dashboards. Use a development account and fictional records.

[Check existing issues](https://github.com/pssecurity1233/ayurchain-trace/issues) before opening a report. Include the environment, steps to reproduce, expected result and observed result. Omit credentials, personal records and confidential findings.

For a pull request, use a focused branch, describe the change and include the checks you ran. Keep unrelated formatting changes separate.
